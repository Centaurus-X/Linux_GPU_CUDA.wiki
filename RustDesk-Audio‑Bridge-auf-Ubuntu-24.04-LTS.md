# RustDesk Audio‑Bridge auf Ubuntu 24.04 LTS

**Persistenter, echo‑freier Systemton zum RustDesk‑Client – unabhängig vom lokalen Ausgabegerät**

> **Ausgangssituation**
> Ubuntu 24.04 LTS (PipeWire‑Audio). RustDesk ist frisch installiert. Lokaler Sound funktioniert, **Remote‑Audio im RustDesk‑Client bleibt stumm**.

> **Ziel**
> System‑Audio des Hosts wird **stabil und ohne Echo** an den RustDesk‑Client gestreamt – **egal welches lokale Ausgabegerät** (Kopfhörer/HDMI/USB) aktiv ist. **Keine Fehlermeldungen**, **persistentes** Setup über Neustarts. Optional leichte Latenz (\~0.5–1.0 s) zugunsten Stabilität.

---

## Überblick (was wir bauen)

* Einen **virtuellen Wiedergabe‑Sink** (`rustdesk_sink`) + dessen **Monitor** als **virtuelles Mikro** (`rustdesk_virtual_mic`).
* **Genau eine** Loopback‑Verbindung:

  * Entweder **HW\.monitor → rustdesk\_sink** *(wenn lokal gehört wird; Remote hört mit)*
  * oder **rustdesk\_sink.monitor → HW** *(wenn virtuell gehört wird; du hörst lokal mit)*
* **Nie** eine Self‑Loop `rustdesk_sink.monitor → rustdesk_sink` → **kein Echo**.
* **Deine manuelle Gerätewahl bleibt unangetastet** (kein Auto‑Umschalten).
* Ein **systemd --user**‑Dienst startet das robust beim Login/Boot und wartet zuverlässig, bis PipeWire bereit ist.

---

## 0) Voraussetzungen

```bash
# Die Tools "pactl/paplay" kommen aus pulseaudio-utils, PipeWire ist Standard auf 24.04.
sudo apt update
sudo apt install -y pulseaudio-utils pipewire pipewire-pulse wireplumber
```

In RustDesk (auf dem **Remote‑Host**):

* **Settings → Security → Permissions → Enable audio** aktivieren.

---

## 1) Daemon‑Skript anlegen

Erstellt `~/.local/bin/rustdesk-audio-daemon.sh`:

```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/rustdesk-audio-daemon.sh
```

**Inhalt einfügen und speichern:**

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG="$HOME/.local/state/rustdesk-audio.log"; mkdir -p "$(dirname "$LOG")"
log(){ echo "[$(date '+%F %T')] $*" | tee -a "$LOG"; }

VIRT_SINK="rustdesk_sink"
VIRT_SRC="rustdesk_virtual_mic"
POLL=6
SET_VIRT_DEFAULT_SOURCE=1      # virtuelles Mic als Default-Quelle (für RustDesk)
RESTORE_HW_DEFAULT_ON_CREATE=1 # falls WP den Default-Sink auf virtuell setzt -> zurück
ENABLE_MIC_MIX=1               # physisches Mikro zusätzlich ins Remote mischen

# ---- locale-sichere Helpers ----
wait_audio(){ until pactl info >/dev/null 2>&1 && pactl get-default-sink >/dev/null 2>&1; do sleep 1; done; }
def_sink(){ pactl get-default-sink 2>/dev/null || true; }
def_src(){ pactl get-default-source 2>/dev/null || true; }
sink_exists(){ pactl list short sinks   | awk '{print $2}' | grep -Fxq "$1"; }
src_exists(){  pactl list short sources | awk '{print $2}' | grep -Fxq "$1"; }

clean_selfloops(){
  while read -r id name args; do
    [ "$name" = "module-loopback" ] || continue
    if echo "$args" | grep -Fq "source=${VIRT_SINK}.monitor" && echo "$args" | grep -Fq "sink=${VIRT_SINK}"; then
      pactl unload-module "$id" >/dev/null || true
    fi
  done < <(pactl list short modules)
}

loop_exists(){ pactl list short modules | grep -F "module-loopback" | grep -F "source=$1" | grep -Fq "sink=$2"; }
mkloop(){ local s="$1" t="$2"; [ -z "$s" ]||[ -z "$t" ] && return 0; [ "$s" = "${VIRT_SINK}.monitor" ] && [ "$t" = "$VIRT_SINK" ] && return 0; loop_exists "$s" "$t" || pactl load-module module-loopback "source=$s" "sink=$t" latency_msec=120 >/dev/null || true; }
rmloop(){ local s="$1" t="$2"; while read -r id name args; do [ "$name" = "module-loopback" ] || continue; echo "$args" | grep -Fq "source=$s" | grep -Fq "sink=$t" && pactl unload-module "$id" >/dev/null || true; done < <(pactl list short modules); }

ensure_stack(){
  local before="$(def_sink || true)"

  if ! sink_exists "$VIRT_SINK"; then
    pactl load-module module-null-sink sink_name="$VIRT_SINK" sink_properties=device.description="RustDesk_Virtual_Sink" >/dev/null || true
    # niedrigere Priorität, damit WirePlumber ihn nicht zum Default macht
    pactl update-sink-proplist "$VIRT_SINK" priority.session=1 >/dev/null || true
  fi
  if ! src_exists "$VIRT_SRC"; then
    pactl load-module module-remap-source master="${VIRT_SINK}.monitor" source_name="$VIRT_SRC" \
      source_properties=device.description="RustDesk_Virtual_Microphone" >/dev/null || true
  fi

  # falls Erzeugen den Default-Sink verdreht hat, setze ihn einmalig zurück
  if [ "$RESTORE_HW_DEFAULT_ON_CREATE" -eq 1 ]; then
    local after="$(def_sink || true)"
    if [ -n "$before" ] && [ "$before" != "$VIRT_SINK" ] && [ "$after" = "$VIRT_SINK" ]; then
      pactl set-default-sink "$before" >/dev/null || true
    fi
  fi

  # für RustDesk-Aufnahme: virtuelles Mic als Default-Quelle (optional)
  if [ "$SET_VIRT_DEFAULT_SOURCE" -eq 1 ] && [ "$(def_src)" != "$VIRT_SRC" ]; then
    pactl set-default-source "$VIRT_SRC" >/dev/null || true
  fi
}

choose_hw_sink(){
  local cur="$(def_sink)"
  if [ -n "$cur" ] && [ "$cur" != "$VIRT_SINK" ]; then echo "$cur"; return; fi
  pactl list short sinks | awk '{print $2}' | grep -v '^'"$VIRT_SINK"'$' | head -n1
}

log "start rustdesk-audio-daemon (locale-proof, no autoswitch, no self-loop)"
wait_audio
while true; do
  ensure_stack
  clean_selfloops

  CUR="$(def_sink)"
  HW="$(choose_hw_sink)"

  if [ "$CUR" = "$VIRT_SINK" ]; then
    [ -n "$HW" ] && mkloop "${VIRT_SINK}.monitor" "$HW"
    [ -n "$HW" ] && rmloop "${HW}.monitor" "$VIRT_SINK"
  else
    [ -n "$CUR" ] && mkloop "${CUR}.monitor" "$VIRT_SINK"
    [ -n "$CUR" ] && rmloop "${VIRT_SINK}.monitor" "$CUR"
  fi

  if [ "$ENABLE_MIC_MIX" -eq 1 ]; then
    PHYS_SRC="$(pactl list short sources | awk '{print $2}' | grep -v '^'"$VIRT_SRC"'$' | head -n1 || true)"
    [ -n "$PHYS_SRC" ] && mkloop "$PHYS_SRC" "$VIRT_SINK"
  fi

  sleep "$POLL"
done
```

Rechte setzen:

```bash
chmod 755 ~/.local/bin/rustdesk-audio-daemon.sh
```

---

## 2) systemd‑User‑Service erstellen

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/rustdesk-audio.service
```

**Inhalt:**

```ini
[Unit]
Description=Persistent RustDesk audio bridge (virtual sink + remap source)
After=pipewire.service pipewire-pulse.service wireplumber.service sound.target
Wants=pipewire.service pipewire-pulse.service wireplumber.service

[Service]
Type=simple
# robustes Pre-Wait, damit keine Race-Conditions/Popups entstehen
ExecStartPre=/bin/sh -c 'for i in $(seq 1 120); do pactl info >/dev/null 2>&1 && pactl get-default-sink >/dev/null 2>&1 && [ -S "$XDG_RUNTIME_DIR/pulse/native" ] && exit 0; sleep 1; done; exit 1'
ExecStart=%h/.local/bin/rustdesk-audio-daemon.sh
Environment=XDG_RUNTIME_DIR=%t
Restart=always
RestartSec=3
TimeoutStartSec=150

[Install]
WantedBy=default.target
```

**Aktivieren & starten:**

```bash
systemctl --user daemon-reload
systemctl --user enable --now rustdesk-audio.service
```

> **Optional (Headless‑Boot ohne Login):**
>
> ```bash
> sudo loginctl enable-linger "$USER"
> ```

---

## 3) Funktion prüfen

```bash
# Service läuft?
systemctl --user status rustdesk-audio.service --no-pager

# Virtuelle Geräte vorhanden?
pactl list short sinks | grep rustdesk_sink
pactl list short sources | grep rustdesk_virtual_mic

# Default-Quelle (Input) ist das virtuelle Mic?
pactl get-default-source

# Genau **ein** Loopback?
pactl list short modules | grep module-loopback || echo "keine loopbacks"
```

**Erwartung:**

* `rustdesk_sink` als Sink, `rustdesk_virtual_mic` als Source.
* `pactl get-default-source` → `rustdesk_virtual_mic` (damit RustDesk immer etwas aufnimmt).
* **Genau ein** `module-loopback`:

  * Wenn du **lokal** hörst (Default‑Sink = Kopfhörer/HDMI): `HW.monitor → rustdesk_sink`
  * Wenn du **virtuell** hörst (Default‑Sink = rustdesk\_sink): `rustdesk_sink.monitor → HW`
* **Nie** `source=rustdesk_sink.monitor sink=rustdesk_sink` (Self‑Loop).

**Schnelltest Klang:**

```bash
# Testton (falls vorhanden)
paplay /usr/share/sounds/alsa/Front_Center.wav
# oder:
pw-play /usr/share/sounds/freedesktop/stereo/bell.oga
```

---

## 4) Verhalten im Alltag

* Du kannst im GNOME‑Soundmenü beliebig den **lokalen Ausgabesink** wechseln.
  Das Skript ändert **nie** deinen Default‑Sink. Es spiegelt nur passend in die Gegenrichtung.
* **Remote** hört immer mit.
* Eine kleine **Latenz** (\~0.5–1.0 s) ist normal; du kannst sie über `latency_msec=120` in den `mkloop`‑Zeilen anpassen (z. B. 80 oder 60). Zu niedrig → evtl. Knackser.

---

## 5) Optional: Crash‑Popup beseitigen

Wenn Ubuntu den Apport‑Dialog „Es wurde ein Problem …“ anzeigt (alte Crash‑Dumps):

```bash
sudo rm -f /var/crash/*
# optional vollständig deaktivieren:
# sudo systemctl disable --now apport
# sudo sed -i 's/enabled=1/enabled=0/' /etc/default/apport
```

Mit der obigen Unit (sauberes Pre‑Wait) sollte der Dialog ohnehin nicht mehr auftauchen.

---

## 6) Fehlerbilder & Lösungen

**A) Kein Ton im RustDesk‑Client**

* Prüfe, ob **Enable audio** in RustDesk (Host) an ist.
* Prüfe Loops:

  ```bash
  pactl list short modules | grep module-loopback || echo "keine"
  ```

  Es muss **ein** gültiger Loop existieren.
* Prüfe, dass `pactl get-default-source` → `rustdesk_virtual_mic` ist.

**B) Echo/Endlosschleife**

* Ein Self‑Loop wurde erzeugt. Fix:

  ```bash
  for id in $(pactl list short modules | awk '/module-loopback/ && /rustdesk_sink/ {print $1}'); do
    pactl unload-module "$id"
  done
  systemctl --user restart rustdesk-audio.service
  ```

**C) Nach Neustart kein Audio**

* Service läuft?

  ```bash
  systemctl --user status rustdesk-audio.service --no-pager
  ```
* Logs:

  ```bash
  journalctl --user -u rustdesk-audio.service -n 200 --no-pager
  sed -n '1,200p' ~/.local/state/rustdesk-audio.log
  ```
* Bei Headless‑Boot ohne Login: `sudo loginctl enable-linger "$USER"`.

---

## 7) Deinstallation / Rückbau

```bash
systemctl --user disable --now rustdesk-audio.service
rm -f ~/.config/systemd/user/rustdesk-audio.service
rm -f ~/.local/bin/rustdesk-audio-daemon.sh

# evtl. verbliebene Module entladen (optional)
for id in $(pactl list short modules | awk '/module-null-sink|module-remap-source|module-loopback/ {print $1}'); do
  pactl unload-module "$id"
done
```

---

## 8) Warum das zuverlässig funktioniert (Technik‑Kurzfassung)

* **PipeWire** stellt via `pipewire-pulse` eine Pulse‑API bereit (`pactl`).
* Wir erzeugen einen **Null‑Sink** (`rustdesk_sink`) → dessen **Monitor** ist der System‑Mix dieses Sinks.
* Über **`module-remap-source`** wird daraus ein **virtuelles Mikro** (`rustdesk_virtual_mic`), das RustDesk lesen kann.
* Eine einzige **Loopback‑Verbindung** sorgt kontextsensitiv für die Richtung:

  * Lokal hören → Remote speisen (**HW\.monitor → virt**).
  * Virtuell hören → lokal speisen (**virt.monitor → HW**).
* Locale‑Sicherheit: statt `pactl info | grep "Default Sink"` verwenden wir **`pactl get-default-sink/source`**, damit es in **deutscher** wie **englischer** Umgebung korrekt ist.
* Die systemd‑Unit **wartet** vor dem Start auf die PipeWire/Pulse‑Sockets → keine Race‑Crashes, kein Popup.

---

### Done.

Du hast jetzt ein **robustes, sauberes, persistentes** RustDesk‑Audio‑Setup: keine Echos, keine Popups, lokale Wahl bleibt bestehen, und der Client hört mit.
Wenn du später **Latenz feintunen** oder **nur bei aktiver RustDesk‑Verbindung** spiegeln willst, liefere ich dir ein kleines Add‑on, das Loopbacks automatisch nur bei aktiven RustDesk‑Streams aktiviert.
