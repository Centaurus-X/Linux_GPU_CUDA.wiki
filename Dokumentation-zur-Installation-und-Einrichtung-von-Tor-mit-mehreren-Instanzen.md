# Inhaltsverzeichnis

    [Einführung](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#einf%C3%BChrung)
    [Voraussetzungen](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#voraussetzungen)
    [Installation von Tor](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#installation-von-tor)
    [Erstellen des Konfigurationsskripts](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#erstellen-des-konfigurationsskripts)
    [Ausführen des Konfigurationsskripts](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#ausf%C3%BChren-des-konfigurationsskripts)
    [Überprüfen der Tor-Instanzen](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#%C3%BCberpr%C3%BCfen-der-tor-instanzen)
    [Firewall-Konfiguration](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#firewall-konfiguration)
    [Verwendung der Tor-Instanzen im lokalen Netzwerk](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#verwendung-der-tor-instanzen-im-lokalen-netzwerk)
    [Zusätzliche Empfehlungen](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#zus%C3%A4tzliche-empfehlungen)
    [Fehlerbehebung](https://github.com/Centaurus-X/Linux_GPU_CUDA/wiki/Dokumentation-zur-Installation-und-Einrichtung-von-Tor-mit-mehreren-Instanzen/_edit#fehlerbehebung)


Einführung

Tor (The Onion Router) ermöglicht anonyme Kommunikation im Internet durch Weiterleitung des Datenverkehrs über mehrere Knotenpunkte (Relays). Durch das Einrichten mehrerer Tor-Instanzen auf einem Server kannst du unterschiedliche SocksPorts und ControlPorts verwenden, um parallele, unabhängige Tor-Zirkulationen zu betreiben.
Voraussetzungen

    Ein Server mit Linux-Betriebssystem (z.B. Ubuntu, Debian).
    Root-Zugriff oder die Möglichkeit, Befehle mit sudo auszuführen.
    Grundlegende Kenntnisse in der Nutzung der Kommandozeile.

Installation von Tor

    Tor-Repository hinzufügen

    Es ist empfehlenswert, das offizielle Tor-Repository zu nutzen, um die aktuellste Version zu erhalten.

# Tor GPG-Schlüssel hinzufügen
sudo apt install -y gnupg2
curl https://deb.torproject.org/torproject.org/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/tor-archive-keyring.gpg

# Tor Repository hinzufügen
echo "deb [signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/tor.list

Tor und notwendige Pakete installieren

sudo apt update
sudo apt install -y tor deb.torproject.org-keyring

Tor-Dienst starten und aktivieren

sudo systemctl start tor
sudo systemctl enable tor

Hinweis: Nach der Installation wird ein Standard-Tor-Dienst auf SocksPort 9050 und ControlPort 9051 eingerichtet. Da wir mehrere Instanzen konfigurieren werden, ist es ratsam, diesen Standarddienst zu deaktivieren, um Portkonflikte zu vermeiden.

    sudo systemctl stop tor
    sudo systemctl disable tor
    sudo pkill tor

Erstellen des Konfigurationsskripts

Um die Einrichtung mehrerer Tor-Instanzen zu automatisieren, erstelle ein Bash-Skript, das die Konfigurationsdateien, Datenverzeichnisse und Systemd-Dienste für jede Instanz erstellt.

    Erstelle das Skript

nano setup_tor_instances.sh

Füge den folgenden Inhalt ein:


    #!/bin/bash

    # Anzahl der Tor-Instanzen
    NUM_INSTANCES=6

    # Basispfade und Startports definieren
    BASE_SOCKS_PORT=9050
    BASE_CONTROL_PORT=9150  # Separater Bereich für ControlPorts, um Überschneidungen zu vermeiden
    BASE_DATA_DIR="/var/lib/tor"
    BASE_CONFIG_DIR="/etc/tor"

    # Benutzer und Gruppe für Tor-Prozesse
    tor_user="debian-tor"
    tor_group="debian-tor"

    # Erstellen und Konfigurieren der Tor-Instanzen
    for i in $(seq 1 $NUM_INSTANCES); do
      SOCKS_PORT=$((BASE_SOCKS_PORT + i - 1))
      CONTROL_PORT=$((BASE_CONTROL_PORT + i - 1))
      DATA_DIR="${BASE_DATA_DIR}-${i}"
      CONFIG_FILE="${BASE_CONFIG_DIR}/torrc-${i}"

      echo "Einrichten von Tor-Instanz $i:"
      echo " - SocksPort: 0.0.0.0:$SOCKS_PORT"
      echo " - ControlPort: 0.0.0.0:$CONTROL_PORT"
      echo " - DataDirectory: $DATA_DIR"
      echo " - ConfigFile: $CONFIG_FILE"

      # DataDirectory erstellen
      if [ ! -d "$DATA_DIR" ]; then
        sudo mkdir -p "$DATA_DIR"
        sudo chown -R $tor_user:$tor_group "$DATA_DIR"
      fi

      # Konfigurationsdatei erstellen
      sudo tee "$CONFIG_FILE" > /dev/null <<EOF
    SocksPort 0.0.0.0:$SOCKS_PORT
    DataDirectory $DATA_DIR
    ControlPort 0.0.0.0:$CONTROL_PORT
    CookieAuthentication 0
    EOF

    done

    # Systemd-Service-Dateien für jede Instanz erstellen
    for i in $(seq 1 $NUM_INSTANCES); do
      SERVICE_FILE="/etc/systemd/system/tor@${i}.service"
      CONFIG_FILE="${BASE_CONFIG_DIR}/torrc-${i}"

      echo "Erstellen der Service-Datei für Tor-Instanz $i: $SERVICE_FILE"

      sudo tee "$SERVICE_FILE" > /dev/null <<EOF
    [Unit]
    Description=Tor instance $i
    After=network.target

    [Service]
    Type=simple
    User=$tor_user
    Group=$tor_group
    ExecStart=/usr/bin/tor -f $CONFIG_FILE
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target
    EOF

    done

    # Systemd-Daemon neu laden
    sudo systemctl daemon-reload

    # Alle Dienste stoppen (falls bereits gestartet)
    for i in $(seq 1 $NUM_INSTANCES); do
      sudo systemctl stop tor@${i} 2>/dev/null
    done

    # Alle Dienste starten und aktivieren
    for i in $(seq 1 $NUM_INSTANCES); do
      echo "Starten von Tor-Instanz $i: tor@${i}.service"
      sudo systemctl start tor@${i}
      sudo systemctl enable tor@${i}
    done

    # Status aller Instanzen überprüfen
    echo -e "\nStatus der Tor-Instanzen:"
    for i in $(seq 1 $NUM_INSTANCES); do
      echo -e "\nStatus von Tor-Instanz $i:"
      sudo systemctl status tor@${i} --no-pager
    done

    # Zusammenfassung
    echo -e "\nAlle $NUM_INSTANCES Tor-Instanzen wurden erfolgreich eingerichtet!"
    echo "Nutze die folgenden Ports für die Socks-Verbindungen:"
    for i in $(seq 1 $NUM_INSTANCES); do
      SOCKS_PORT=$((BASE_SOCKS_PORT + i - 1))
      echo " - Instanz $i: 0.0.0.0:$SOCKS_PORT"
    done

    echo "Nutze die folgenden Ports für die Control-Verbindungen:"
    for i in $(seq 1 $NUM_INSTANCES); do
      CONTROL_PORT=$((BASE_CONTROL_PORT + i - 1))
      echo " - Instanz $i: 0.0.0.0:$CONTROL_PORT"
    done




Speichere und beende den Editor:

    Drücke Strg + X, dann Y und Enter, um die Datei zu speichern und den Editor zu verlassen.

Mache das Skript ausführbar:

    chmod +x setup_tor_instances.sh

Ausführen des Konfigurationsskripts

    Führe das Skript mit Root-Rechten aus:

sudo ./setup_tor_instances.sh

Was das Skript macht:

    Erstellt separate DataDirectories für jede Tor-Instanz (/var/lib/tor-1 bis /var/lib/tor-6).
    Erstellt separate Konfigurationsdateien (/etc/tor/torrc-1 bis /etc/tor/torrc-6) mit eindeutigen SocksPorts und ControlPorts.
    Erstellt und konfiguriert Systemd-Service-Dateien für jede Tor-Instanz.
    Startet und aktiviert alle Tor-Instanzen.
    Überprüft den Status jeder Instanz und gibt eine Zusammenfassung der verwendeten Ports aus.

Erwartete Ausgabe:

    Einrichten von Tor-Instanz 1:
     - SocksPort: 0.0.0.0:9050
     - ControlPort: 0.0.0.0:9150
     - DataDirectory: /var/lib/tor-1
     - ConfigFile: /etc/tor/torrc-1
    ...
    Erstellen der Service-Datei für Tor-Instanz 1: /etc/systemd/system/tor@1.service
    ...
    Starten von Tor-Instanz 1: tor@1.service
    ...

    Status der Tor-Instanzen:

    Status von Tor-Instanz 1:
    ● tor@1.service - Tor instance 1
         Loaded: loaded (/etc/systemd/system/tor@1.service; enabled; preset: enabled)
         Active: active (running) since Mon 2025-01-13 20:34:50 UTC; 2s ago
       Main PID: 6215 (tor)
          Tasks: 5 (limit: 4613)
         Memory: 21.7M (peak: 21.7M)
            CPU: 355ms
         CGroup: /system.slice/system-tor.slice/tor@1.service
                 └─6215 /usr/bin/tor -f /etc/tor/torrc-1
    ...

    Alle 6 Tor-Instanzen wurden erfolgreich eingerichtet!
    Nutze die folgenden Ports für die Socks-Verbindungen:
     - Instanz 1: 0.0.0.0:9050
     - Instanz 2: 0.0.0.0:9051
     ...
    Nutze die folgenden Ports für die Control-Verbindungen:
     - Instanz 1: 0.0.0.0:9150
     - Instanz 2: 0.0.0.0:9151
     ...

Überprüfen der Tor-Instanzen

Nach dem Ausführen des Skripts kannst du den Status jeder Tor-Instanz überprüfen:

for i in $(seq 1 6); do
  sudo systemctl status tor@${i} --no-pager
done

Beispielhafte Ausgabe:

● tor@1.service - Tor instance 1
     Loaded: loaded (/etc/systemd/system/tor@1.service; enabled; preset: enabled)
     Active: active (running) since Mon 2025-01-13 20:34:50 UTC; 2s ago
   Main PID: 6215 (tor)
      Tasks: 5 (limit: 4613)
     Memory: 21.7M (peak: 21.7M)
        CPU: 355ms
     CGroup: /system.slice/system-tor.slice/tor@1.service
             └─6215 /usr/bin/tor -f /etc/tor/torrc-1
...

Stelle sicher, dass alle Instanzen den Status "active (running)" anzeigen.
Firewall-Konfiguration

Da die Tor-Dienste nun auf 0.0.0.0 lauschen, müssen die entsprechenden Ports für den Zugriff aus dem lokalen Netzwerk freigegeben werden.
Beispiel mit UFW (Uncomplicated Firewall)

    Installiere UFW (falls nicht bereits installiert):

sudo apt install -y ufw

Aktiviere UFW (falls noch nicht aktiviert):

sudo ufw enable

Erlaube eingehenden Verkehr für die SocksPorts und ControlPorts aus dem lokalen Netzwerk

Angenommen, dein lokales Netzwerk verwendet das Subnetz 192.168.1.0/24, passe dies entsprechend an:

# Erlaube SocksPorts (9050-9055)
for port in {9050..9055}; do
  sudo ufw allow from 192.168.1.0/24 to any port $port proto tcp
done

# Erlaube ControlPorts (9150-9155)
for port in {9150..9155}; do
  sudo ufw allow from 192.168.1.0/24 to any port $port proto tcp
done

Überprüfe die Firewall-Regeln:

sudo ufw status numbered

Beispielhafte Ausgabe:

    Status: active

    To                         Action      From
    --                         ------      ----
    9050/tcp                   ALLOW       192.168.1.0/24
    9051/tcp                   ALLOW       192.168.1.0/24
    ...
    9150/tcp                   ALLOW       192.168.1.0/24
    9151/tcp                   ALLOW       192.168.1.0/24
    ...

Verwendung der Tor-Instanzen im lokalen Netzwerk

Nachdem die Tor-Instanzen eingerichtet und die Firewall entsprechend konfiguriert wurde, kannst du die Tor-Dienste von anderen Geräten im lokalen Netzwerk verwenden.
Konfiguration eines Clients (z.B. Linux- oder Windows-Rechner)

    Proxy-Einstellungen konfigurieren:
        SocksProxy: IP_DES_TOR-Servers (z.B., 192.168.1.100)
        Port: Einer der SocksPorts (9050 bis 9055) je nach gewünschter Tor-Instanz.

    Beispiel:
        Tor@1: 192.168.1.100:9050
        Tor@2: 192.168.1.100:9051
        ...
        Tor@6: 192.168.1.100:9055

    Anwendung eines spezifischen Tor-Proxys:

    Bei Bedarf kannst du spezifische Tor-Instanzen für bestimmte Anwendungen nutzen, indem du die entsprechenden Proxy-Einstellungen auswählst.

Zusätzliche Empfehlungen

    Authentifizierung für ControlPorts (Optional):

    Auch wenn der Zugang intern abgesichert ist, ist es ratsam, eine Authentifizierung für die ControlPorts einzurichten, um unerwünschte Steuerbefehle zu verhindern.

        Generiere ein gehashtes Passwort:

tor --hash-password "dein_passwort"

Die Ausgabe sieht etwa so aus:

16:04:53.356 [notice] Tor 0.4.8.10 running on Linux with Libevent 2.1.12-stable, OpenSSL 3.0.13, Zlib 1.2.11
16:04:53.356 [notice] Tor can't help you if you use it wrong! Learn how to be safe at https://www.torproject.org/docs/tor-manual.html.en
16:04:53.356 [notice] Read configuration file "/etc/tor/torrc-1".
16:04:53.357 [warn] ControlPort is open, but no authentication method has been configured.  This means Tor can not communicate with control port via password or cookie.
16:04:53.357 [notice] Opening Socks listener on 0.0.0.0:9050
16:04:53.357 [notice] Opening Control listener on 0.0.0.0:9150
16:04:53.357 [notice] CookieAuthentication 0
16:04:53.357 [notice] Hashing password.
16:04:53.360 [notice] Hashed ControlPassword is 16:0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF01234567

Bearbeite die torrc-Datei der gewünschten Instanz:

sudo nano /etc/tor/torrc-1

Füge die folgende Zeile hinzu (ersetze den Beispiel-Hash durch deinen eigenen):

HashedControlPassword 16:0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF01234567

Speichere die Datei und starte die Tor-Instanz neu:

    sudo systemctl restart tor@1.service

Überwachung der Tor-Logs:

Behalte die Logs im Auge, um den Zustand der Tor-Instanzen zu überwachen und eventuelle Fehler schnell zu erkennen.

    sudo journalctl -u tor@1.service -f
    sudo journalctl -u tor@2.service -f
    # ... und so weiter für alle Instanzen

    Automatisierte Überprüfung:

    Erwäge die Einrichtung von Monitoring-Tools oder Cron-Jobs, die regelmäßig den Status der Tor-Instanzen überprüfen und dich bei Problemen benachrichtigen.

Fehlerbehebung
Problem: Eine Tor-Instanz startet nicht korrekt und zeigt einen "failed (Result: exit-code)" Status.

Lösungsansätze:

    Portkonflikte prüfen:

        Stelle sicher, dass keine anderen Prozesse die in der torrc-Datei definierten SocksPorts oder ControlPorts verwenden.

sudo netstat -tulnp | grep -E "9050|9150"

Beende eventuell vorhandene Prozesse, die die Ports blockieren:

    sudo pkill tor

Konfigurationsdatei überprüfen:

    Stelle sicher, dass die torrc-Datei korrekt formatiert ist und keine Syntaxfehler enthält.

    sudo tor -f /etc/tor/torrc-1

    Hinweis: Dieser Befehl zeigt etwaige Konfigurationsfehler an, ohne den Dienst zu starten.

Dateiberechtigungen prüfen:

    Stelle sicher, dass die Tor-Prozesse Lesezugriff auf die torrc-Dateien und Schreibzugriff auf die DataDirectories haben.

    sudo chown -R debian-tor:debian-tor /var/lib/tor-*
    sudo chown -R debian-tor:debian-tor /etc/tor/torrc-*

Logs der betroffenen Tor-Instanz analysieren:

    Untersuche die detaillierten Logs der Tor-Instanz, die nicht startet.

        sudo journalctl -u tor@1.service --no-pager

        Achte auf spezifische Fehlermeldungen und gehe entsprechend vor.

Zusammenfassung

    Installation und Einrichtung: Das bereitgestellte Skript automatisiert die Einrichtung mehrerer Tor-Instanzen mit eindeutigen Ports und DataDirectories.
    Überprüfung: Mit dem aktualisierten Python-Testskript kannst du die Erreichbarkeit und IP-Rotation jeder Instanz überprüfen.
    Sicherheit: Optional kannst du Authentifizierung für die ControlPorts einrichten, um zusätzlichen Schutz zu gewährleisten.
    Netzwerkkonfiguration: Stelle sicher, dass die Firewall die notwendigen Ports für den Zugriff aus dem lokalen Netzwerk freigibt.