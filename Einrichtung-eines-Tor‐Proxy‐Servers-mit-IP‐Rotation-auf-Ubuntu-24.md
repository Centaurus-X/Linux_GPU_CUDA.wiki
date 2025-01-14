## Inhaltsverzeichnis:


1. Einleitung
2. Voraussetzungen
3. Installation von Tor
4. Konfiguration von Tor

    Bearbeiten der torrc-Datei
    Generieren eines Hashed Control Passwords

5. Starten und Überprüfen des Tor-Dienstes
6. Sicherheitseinstellungen

    Firewall-Regeln mit UFW

7. Python-Skript für IP-Rotation

    Installation der Abhängigkeiten
    Erstellen des Skripts
    Ausführen des Skripts

8. Testen der IP-Rotation

    Testen mit Telnet
    Testen mit dem Python-Skript

9. Fehlerbehebung
10. Zusammenfassung



## Einleitung

Diese Anleitung führt Sie durch die Einrichtung eines Tor-Proxy-Servers auf einem Ubuntu 24 System mit funktionierender IP-Rotation. Dies ermöglicht es Ihnen, Ihre Internetverbindung über das Tor-Netzwerk zu anonymisieren und regelmäßig die öffentliche IP-Adresse zu wechseln.


## Voraussetzungen

    Ubuntu 24 Server mit Root-Zugang oder sudo-Berechtigungen.
    Grundlegende Kenntnisse im Umgang mit der Kommandozeile.
    Python 3 installiert auf dem Client-System für das IP-Rotation-Skript.

## Installation von Tor

    Systempakete aktualisieren:

sudo apt update
sudo apt upgrade -y

Tor installieren:

sudo apt install -y tor

Überprüfen der Installation:

tor --version

Beispielausgabe:

    Tor version 0.4.8.10

## Konfiguration von Tor
### Bearbeiten der torrc-Datei

    Öffnen der Tor-Konfigurationsdatei:

sudo nano /etc/tor/torrc

Anpassen der Einstellungen:

Fügen Sie die folgenden Zeilen hinzu oder bearbeiten Sie bestehende Einträge:

    # SOCKS-Proxy auf allen Schnittstellen (0.0.0.0) und Port 9050
    SocksPort 0.0.0.0:9050

    # Kontrollport auf allen Schnittstellen (0.0.0.0) und Port 9051
    ControlPort 0.0.0.0:9051

    # Deaktivieren der Cookie-Authentifizierung für den ControlPort
    CookieAuthentication 0

    # Setzen des HashedControlPassword (wird in einem späteren Schritt hinzugefügt)
    # HashedControlPassword 16:...

    Wichtige Hinweise:
        Stellen Sie sicher, dass nur eine ControlPort-Direktive aktiv ist.
        Kommentieren Sie alle anderen ControlPort-Zeilen aus, insbesondere Unix-Domain-Sockets, indem Sie ein # vor die Zeile setzen.

    Speichern und Schließen der Datei:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

### Generieren eines Hashed Control Passwords

    Generieren des Hashed Control Passwords:

    Ersetzen Sie "IhrSicheresPasswort" durch ein starkes Passwort Ihrer Wahl.

tor --hash-password "IhrSicheresPasswort"

Beispielausgabe:

16:23A1F5C9D3E6B2A7C4D5E6F7A8B9C0D1E2F3A4B5C6D7E8F9A0B1C2D3E4F5A6B7

Hinzufügen des Hashed Control Passwords zur torrc-Datei:

sudo nano /etc/tor/torrc

Fügen Sie die folgende Zeile hinzu, ersetzen Sie den Beispielhash durch den generierten Hash:

    HashedControlPassword 16:23A1F5C9D3E6B2A7C4D5E6F7A8B9C0D1E2F3A4B5C6D7E8F9A0B1C2D3E4F5A6B7

    Speichern und Schließen der Datei:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

## Starten und Überprüfen des Tor-Dienstes

    Neustarten des Tor-Dienstes:

sudo systemctl restart tor@default.service

Überprüfen des Tor-Dienststatus:

sudo systemctl status tor@default.service

Erwartete Ausgabe:

● tor@default.service - Anonymizing overlay network for TCP
     Loaded: loaded (/usr/lib/systemd/system/tor@default.service; enabled; vendor preset: enabled)
     Active: active (running) since [Datum/Zeit]
     ...

Überprüfen der Listening Ports:

sudo ss -tuln | grep 9050
sudo ss -tuln | grep 9051

Erwartete Ausgabe:

    tcp   LISTEN 0      4096         0.0.0.0:9050      0.0.0.0:*  
    tcp   LISTEN 0      4096         0.0.0.0:9051      0.0.0.0:*  

## Sicherheitseinstellungen
### Firewall-Regeln mit UFW

Obwohl Ihre Firewall (ufw) derzeit deaktiviert ist, ist es ratsam, spezifische Regeln einzurichten, um den Zugriff auf die Ports 9050 (SOCKS) und 9051 (ControlPort) nur auf vertrauenswürdige IP-Adressen zu beschränken.

    Aktivieren von UFW (falls deaktiviert):

sudo ufw enable

Erlauben von Zugriff auf Port 9050 und 9051 nur aus dem internen Netzwerk (z.B., 192.168.1.0/24):

sudo ufw allow from 192.168.1.0/24 to any port 9050 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 9051 proto tcp

Überprüfen der Firewall-Regeln:

sudo ufw status

Beispielausgabe:

    Status: active

    To                         Action      From
    --                         ------      ----
    9050/tcp                   ALLOW       192.168.1.0/24
    9051/tcp                   ALLOW       192.168.1.0/24

## Python-Skript für IP-Rotation
### Installation der Abhängigkeiten

Auf dem Client-System, von dem aus Sie die IP-Rotation steuern möchten:

    Python 3 und Pip installieren (falls noch nicht vorhanden):

sudo apt update
sudo apt install -y python3 python3-pip

Installieren der erforderlichen Python-Pakete:

    pip3 install stem requests

### Erstellen des Skripts

    Erstellen des Skripts rotate_ip.py:

nano rotate_ip.py

Einfügen des folgenden Codes:

    import requests
    import time
    from stem import Signal
    from stem.control import Controller

    # Liste der Tor-Instanzen mit ihren jeweiligen SocksPorts, ControlPorts und Adressen
    TOR_INSTANCES = [
        {"name": "Tor@1", "socks_port": 9050, "control_port": 9051, "address": "192.168.1.121"},
    ]

    # URL zum Abrufen der öffentlichen IP-Adresse
    IP_CHECK_URL = "https://icanhazip.com"

    # Anzahl der Anfragen pro Tor-Instanz
    REQUESTS_PER_INSTANCE = 5

    # Wartezeit zwischen den Anfragen (in Sekunden)
    WAIT_TIME_SECONDS = 15  # Erhöht, um Tor genügend Zeit zum Neubauen der Zirkulation zu geben

    # Passwort für die ControlPort-Authentifizierung
    CONTROL_PASSWORD = "IhrSicheresPasswort"

    def get_public_ip(socks_port, server_ip):
        proxies = {
            "http": f"socks5h://{server_ip}:{socks_port}",
            "https": f"socks5h://{server_ip}:{socks_port}",
        }
        try:
            response = requests.get(IP_CHECK_URL, proxies=proxies, timeout=15)
            response.raise_for_status()
            ip = response.text.strip()
            return ip
        except requests.RequestException as e:
            return f"Fehler: {e}"

    def renew_circuit(address, control_port, password):
        try:
            with Controller.from_port(address=address, port=control_port) as controller:
                controller.authenticate(password=password)
                controller.signal(Signal.NEWNYM)
                # Warten, bis Tor die neue Zirkulation aufgebaut hat
                time.sleep(5)  # Zusätzliche Wartezeit nach dem Signal
                return True
        except Exception as e:
            print(f"  Fehler beim Erneuern der Zirkulation über ControlPort {control_port}: {e}")
            return False

    def test_tor_instance_rotation(instance, requests_count, wait_time):
        name = instance["name"]
        socks_port = instance["socks_port"]
        control_port = instance["control_port"]
        address = instance["address"]
        ip_list = []
        errors = []

        print(f"\nStarte IP-Rotationstest für {name} (SocksPort: {socks_port}, ControlPort: {control_port}, Adresse: {address})")
        for i in range(1, requests_count + 1):
            ip = get_public_ip(socks_port, address)
            if ip.startswith("Fehler"):
                errors.append(ip)
                print(f"  Anfrage {i}: {ip}")
            else:
                ip_list.append(ip)
                print(f"  Anfrage {i}: {ip}")
            
            if i < requests_count:
                # Erneuere die Zirkulation
                success = renew_circuit(address, control_port, CONTROL_PASSWORD)
                if success:
                    print(f"  Anfrage {i}: Zirkulation erneuert.")
                else:
                    print(f"  Anfrage {i}: Konnte Zirkulation nicht erneuern.")
                time.sleep(wait_time)
        
        return {"name": name, "socks_port": socks_port, "control_port": control_port, "address": address, "ips": ip_list, "errors": errors}

    def main():
        print("Starte Tests für alle Tor-Instanzen...\n")
        results = []
        
        for inst in TOR_INSTANCES:
            data = test_tor_instance_rotation(inst, REQUESTS_PER_INSTANCE, WAIT_TIME_SECONDS)
            results.append(data)
        
        # Ausgabe der Ergebnisse
        print("\nErgebnisse des IP-Rotationstests:")
        for res in results:
            print(f"\n{res['name']} (SocksPort: {res['socks_port']}, ControlPort: {res['control_port']}, Adresse: {res['address']})")
            if res["errors"]:
                print("  Fehlerhafte Anfragen:")
                for err in res["errors"]:
                    print(f"    - {err}")
            if res["ips"]:
                print("  Öffentliche IP-Adressen:")
                for idx, ip in enumerate(res["ips"], start=1):
                    print(f"    Anfrage {idx}: {ip}")
                
                # Überprüfung der IP-Rotation
                unique_ips = set(res["ips"])
                if len(unique_ips) == len(res["ips"]):
                    print("  Erfolgreich: Jede Anfrage hat eine einzigartige öffentliche IP-Adresse.")
                elif len(unique_ips) > 1:
                    print("  Teilweise: Es wurden mehrere verschiedene öffentliche IP-Adressen festgestellt.")
                else:
                    print("  Warnung: Alle Anfragen haben dieselbe öffentliche IP-Adresse.")
        
        # Zusammenfassung der gesamten Ergebnisse
        print("\nZusammenfassung:")
        for res in results:
            if res["errors"]:
                print(f" - {res['name']}: Fehler bei einigen Anfragen.")
            elif len(set(res["ips"])) == len(res["ips"]):
                print(f" - {res['name']}: Erfolgreiche IP-Rotation.")
            elif len(set(res["ips"])) > 1:
                print(f" - {res['name']}: Mehrere IP-Adressen festgestellt.")
            else:
                print(f" - {res['name']}: Keine IP-Rotation festgestellt.")
        
        # Gesamtergebnis bewerten
        all_unique = all(len(set(res["ips"])) == len(res["ips"]) for res in results if not res["errors"])
        if all_unique:
            print("\nErfolgreich: Jede Tor-Instanz verwendet eine einzigartige öffentliche IP-Adresse und rotierte diese erfolgreich.")
        else:
            print("\nWarnung: Nicht alle Tor-Instanzen rotieren ihre öffentlichen IP-Adressen wie erwartet.")

    if __name__ == "__main__":
        main()

    Speichern und Schließen des Skripts:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

### Ausführen des Skripts

    Machen Sie das Skript ausführbar:

chmod +x rotate_ip.py

Führen Sie das Skript aus:

python3 rotate_ip.py

Beispielausgabe:

    Starte Tests für alle Tor-Instanzen...


    Starte IP-Rotationstest für Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
      Anfrage 1: 193.189.100.195
      Anfrage 1: Zirkulation erneuert.
      Anfrage 2: 45.141.215.40
      Anfrage 2: Zirkulation erneuert.
      Anfrage 3: 185.220.101.161
      Anfrage 3: Zirkulation erneuert.
      Anfrage 4: 171.25.193.235
      Anfrage 4: Zirkulation erneuert.
      Anfrage 5: 192.42.116.183

    Ergebnisse des IP-Rotationstests:

    Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
      Öffentliche IP-Adressen:
        Anfrage 1: 193.189.100.195
        Anfrage 2: 45.141.215.40
        Anfrage 3: 185.220.101.161
        Anfrage 4: 171.25.193.235
        Anfrage 5: 192.42.116.183
      Erfolgreich: Jede Anfrage hat eine einzigartige öffentliche IP-Adresse.

    Zusammenfassung:
     - Tor@1: Erfolgreiche IP-Rotation.

    Erfolgreich: Jede Tor-Instanz verwendet eine einzigartige öffentliche IP-Adresse und rotierte diese erfolgreich.

## Testen der IP-Rotation
### Testen mit Telnet

    Von einem externen Client aus:

telnet 192.168.1.121 9051

Authentifizieren und Signal senden:

AUTHENTICATE "IhrSicheresPasswort"
SIGNAL NEWNYM
QUIT

Erwartete Antworten:

    250 OK
    250 OK
    250 closing connection
    Connection closed by foreign host.

### Testen mit dem Python-Skript

    Stellen Sie sicher, dass das Skript korrekt konfiguriert ist (siehe Python-Skript für IP-Rotation).

    Führen Sie das Skript aus:

    python3 rotate_ip.py

    Überprüfen Sie die Ausgabe, um sicherzustellen, dass jede Anfrage eine einzigartige IP-Adresse zurückliefert.

## Fehlerbehebung

    ControlPort-Verbindung verweigert:

        Stellen Sie sicher, dass der ControlPort korrekt konfiguriert ist und auf allen Interfaces (0.0.0.0) lauscht:

sudo ss -tuln | grep 9051

Erwartete Ausgabe:

    tcp   LISTEN 0      4096         0.0.0.0:9051      0.0.0.0:*  

    Überprüfen Sie die torrc-Datei auf korrekte Einstellungen.

Authentifizierungsfehler beim Telnet-Test:

    Stellen Sie sicher, dass Sie das Passwort in doppelten Anführungszeichen eingeben:

    AUTHENTICATE "IhrSicheresPasswort"

    Überprüfen Sie den HashedControlPassword in der torrc-Datei auf Richtigkeit.

Python-Skript liefert keine Rotation:

    Erhöhen Sie die Wartezeit zwischen den Zirkulationserneuerungen, um sicherzustellen, dass Tor genügend Zeit hat, eine neue Zirkulation aufzubauen:

WAIT_TIME_SECONDS = 15  # oder höher

Überprüfen Sie die Netzwerkkonnektivität zwischen dem Client und dem Tor-Server.

Überprüfen Sie die Tor-Logs auf Fehler:

sudo journalctl -u tor@default.service -f


Herzlichen Glückwunsch zu Ihrer erfolgreichen Einrichtung des Tor-Proxy-Servers mit funktionierender IP-Rotation! Der nächste Schritt besteht darin, die Konfiguration zu dokumentieren, um sie leicht reproduzierbar und verständlich für Ihr GitHub-Wiki zu machen. Zunächst analysieren wir den aktuellen Output Ihres Python-Skripts, um sicherzustellen, dass alles wie erwartet funktioniert. Anschließend erstellen wir eine umfassende Dokumentation für Ihr GitHub-Wiki.
1. Analyse des aktuellen Outputs
Ausgabe des Python-Skripts:

python.exe .\tor_test4.py
Starte Tests für alle Tor-Instanzen...


Starte IP-Rotationstest für Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
  Anfrage 1: 193.189.100.195
  Anfrage 1: Zirkulation erneuert.
  Anfrage 2: 45.141.215.40
  Anfrage 2: Zirkulation erneuert.
  Anfrage 3: 185.220.101.161
  Anfrage 3: Zirkulation erneuert.
  Anfrage 4: 171.25.193.235
  Anfrage 4: Zirkulation erneuert.
  Anfrage 5: 192.42.116.183

Ergebnisse des IP-Rotationstests:

Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
  Öffentliche IP-Adressen:
    Anfrage 1: 193.189.100.195
    Anfrage 2: 45.141.215.40
    Anfrage 3: 185.220.101.161
    Anfrage 4: 171.25.193.235
    Anfrage 5: 192.42.116.183
  Erfolgreich: Jede Anfrage hat eine einzigartige öffentliche IP-Adresse.

Zusammenfassung:
 - Tor@1: Erfolgreiche IP-Rotation.

Erfolgreich: Jede Tor-Instanz verwendet eine einzigartige öffentliche IP-Adresse und rotierte diese erfolgreich.

Analyse:

    Einzigartige IP-Adressen: Jede Anfrage über den Tor-Proxy (Tor@1) liefert eine unterschiedliche öffentliche IP-Adresse. Dies zeigt, dass die IP-Rotation erfolgreich durchgeführt wurde.

    Zirkulation erneuert: Nach jeder Anfrage wird das Signal NEWNYM gesendet, um Tor anzuweisen, eine neue Zirkulation zu erstellen. Die korrekte Ausgabe "Zirkulation erneuert." bestätigt, dass das Skript die ControlPort-Befehle erfolgreich sendet.

    Zusammenfassung: Die abschließende Zusammenfassung bestätigt, dass die IP-Rotation erfolgreich war, da alle angeforderten IP-Adressen einzigartig sind.

Fazit: Der aktuelle Output entspricht den Erwartungen. Die IP-Rotation funktioniert korrekt sowohl über Telnet als auch über das Python-Skript.
2. Dokumentation für das GitHub-Wiki
Titel: Einrichtung eines Tor-Proxy-Servers mit IP-Rotation auf Ubuntu 24
Inhaltsverzeichnis:

    Einleitung
    Voraussetzungen
    Installation von Tor
    Konfiguration von Tor
        Bearbeiten der torrc-Datei
        Generieren eines Hashed Control Passwords
    Starten und Überprüfen des Tor-Dienstes
    Sicherheitseinstellungen
        Firewall-Regeln mit UFW
    Python-Skript für IP-Rotation
        Installation der Abhängigkeiten
        Erstellen des Skripts
        Ausführen des Skripts
    Testen der IP-Rotation
        Testen mit Telnet
        Testen mit dem Python-Skript
    Fehlerbehebung
    Zusammenfassung

Einleitung

Diese Anleitung führt Sie durch die Einrichtung eines Tor-Proxy-Servers auf einem Ubuntu 24 System mit funktionierender IP-Rotation. Dies ermöglicht es Ihnen, Ihre Internetverbindung über das Tor-Netzwerk zu anonymisieren und regelmäßig die öffentliche IP-Adresse zu wechseln.
Voraussetzungen

    Ubuntu 24 Server mit Root-Zugang oder sudo-Berechtigungen.
    Grundlegende Kenntnisse im Umgang mit der Kommandozeile.
    Python 3 installiert auf dem Client-System für das IP-Rotation-Skript.

Installation von Tor

    Systempakete aktualisieren:

sudo apt update
sudo apt upgrade -y

Tor installieren:

sudo apt install -y tor

Überprüfen der Installation:

tor --version

Beispielausgabe:

    Tor version 0.4.8.10

Konfiguration von Tor
Bearbeiten der torrc-Datei

    Öffnen der Tor-Konfigurationsdatei:

sudo nano /etc/tor/torrc

Anpassen der Einstellungen:

Fügen Sie die folgenden Zeilen hinzu oder bearbeiten Sie bestehende Einträge:

    # SOCKS-Proxy auf allen Schnittstellen (0.0.0.0) und Port 9050
    SocksPort 0.0.0.0:9050

    # Kontrollport auf allen Schnittstellen (0.0.0.0) und Port 9051
    ControlPort 0.0.0.0:9051

    # Deaktivieren der Cookie-Authentifizierung für den ControlPort
    CookieAuthentication 0

    # Setzen des HashedControlPassword (wird in einem späteren Schritt hinzugefügt)
    # HashedControlPassword 16:...

    Wichtige Hinweise:
        Stellen Sie sicher, dass nur eine ControlPort-Direktive aktiv ist.
        Kommentieren Sie alle anderen ControlPort-Zeilen aus, insbesondere Unix-Domain-Sockets, indem Sie ein # vor die Zeile setzen.

    Speichern und Schließen der Datei:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

Generieren eines Hashed Control Passwords

    Generieren des Hashed Control Passwords:

    Ersetzen Sie "IhrSicheresPasswort" durch ein starkes Passwort Ihrer Wahl.

tor --hash-password "IhrSicheresPasswort"

Beispielausgabe:

16:23A1F5C9D3E6B2A7C4D5E6F7A8B9C0D1E2F3A4B5C6D7E8F9A0B1C2D3E4F5A6B7

Hinzufügen des Hashed Control Passwords zur torrc-Datei:

sudo nano /etc/tor/torrc

Fügen Sie die folgende Zeile hinzu, ersetzen Sie den Beispielhash durch den generierten Hash:

    HashedControlPassword 16:23A1F5C9D3E6B2A7C4D5E6F7A8B9C0D1E2F3A4B5C6D7E8F9A0B1C2D3E4F5A6B7

    Speichern und Schließen der Datei:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

Starten und Überprüfen des Tor-Dienstes

    Neustarten des Tor-Dienstes:

sudo systemctl restart tor@default.service

Überprüfen des Tor-Dienststatus:

sudo systemctl status tor@default.service

Erwartete Ausgabe:

● tor@default.service - Anonymizing overlay network for TCP
     Loaded: loaded (/usr/lib/systemd/system/tor@default.service; enabled; vendor preset: enabled)
     Active: active (running) since [Datum/Zeit]
     ...

Überprüfen der Listening Ports:

sudo ss -tuln | grep 9050
sudo ss -tuln | grep 9051

Erwartete Ausgabe:

    tcp   LISTEN 0      4096         0.0.0.0:9050      0.0.0.0:*  
    tcp   LISTEN 0      4096         0.0.0.0:9051      0.0.0.0:*  

Sicherheitseinstellungen
Firewall-Regeln mit UFW

Obwohl Ihre Firewall (ufw) derzeit deaktiviert ist, ist es ratsam, spezifische Regeln einzurichten, um den Zugriff auf die Ports 9050 (SOCKS) und 9051 (ControlPort) nur auf vertrauenswürdige IP-Adressen zu beschränken.

    Aktivieren von UFW (falls deaktiviert):

sudo ufw enable

Erlauben von Zugriff auf Port 9050 und 9051 nur aus dem internen Netzwerk (z.B., 192.168.1.0/24):

sudo ufw allow from 192.168.1.0/24 to any port 9050 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 9051 proto tcp

Überprüfen der Firewall-Regeln:

sudo ufw status

Beispielausgabe:

    Status: active

    To                         Action      From
    --                         ------      ----
    9050/tcp                   ALLOW       192.168.1.0/24
    9051/tcp                   ALLOW       192.168.1.0/24

Python-Skript für IP-Rotation
Installation der Abhängigkeiten

Auf dem Client-System, von dem aus Sie die IP-Rotation steuern möchten:

    Python 3 und Pip installieren (falls noch nicht vorhanden):

sudo apt update
sudo apt install -y python3 python3-pip

Installieren der erforderlichen Python-Pakete:

    pip3 install stem requests

Erstellen des Skripts

    Erstellen des Skripts rotate_ip.py:

nano rotate_ip.py

Einfügen des folgenden Codes:

    import requests
    import time
    from stem import Signal
    from stem.control import Controller

    # Liste der Tor-Instanzen mit ihren jeweiligen SocksPorts, ControlPorts und Adressen
    TOR_INSTANCES = [
        {"name": "Tor@1", "socks_port": 9050, "control_port": 9051, "address": "192.168.1.121"},
    ]

    # URL zum Abrufen der öffentlichen IP-Adresse
    IP_CHECK_URL = "https://icanhazip.com"

    # Anzahl der Anfragen pro Tor-Instanz
    REQUESTS_PER_INSTANCE = 5

    # Wartezeit zwischen den Anfragen (in Sekunden)
    WAIT_TIME_SECONDS = 15  # Erhöht, um Tor genügend Zeit zum Neubauen der Zirkulation zu geben

    # Passwort für die ControlPort-Authentifizierung
    CONTROL_PASSWORD = "IhrSicheresPasswort"

    def get_public_ip(socks_port, server_ip):
        proxies = {
            "http": f"socks5h://{server_ip}:{socks_port}",
            "https": f"socks5h://{server_ip}:{socks_port}",
        }
        try:
            response = requests.get(IP_CHECK_URL, proxies=proxies, timeout=15)
            response.raise_for_status()
            ip = response.text.strip()
            return ip
        except requests.RequestException as e:
            return f"Fehler: {e}"

    def renew_circuit(address, control_port, password):
        try:
            with Controller.from_port(address=address, port=control_port) as controller:
                controller.authenticate(password=password)
                controller.signal(Signal.NEWNYM)
                # Warten, bis Tor die neue Zirkulation aufgebaut hat
                time.sleep(5)  # Zusätzliche Wartezeit nach dem Signal
                return True
        except Exception as e:
            print(f"  Fehler beim Erneuern der Zirkulation über ControlPort {control_port}: {e}")
            return False

    def test_tor_instance_rotation(instance, requests_count, wait_time):
        name = instance["name"]
        socks_port = instance["socks_port"]
        control_port = instance["control_port"]
        address = instance["address"]
        ip_list = []
        errors = []

        print(f"\nStarte IP-Rotationstest für {name} (SocksPort: {socks_port}, ControlPort: {control_port}, Adresse: {address})")
        for i in range(1, requests_count + 1):
            ip = get_public_ip(socks_port, address)
            if ip.startswith("Fehler"):
                errors.append(ip)
                print(f"  Anfrage {i}: {ip}")
            else:
                ip_list.append(ip)
                print(f"  Anfrage {i}: {ip}")
            
            if i < requests_count:
                # Erneuere die Zirkulation
                success = renew_circuit(address, control_port, CONTROL_PASSWORD)
                if success:
                    print(f"  Anfrage {i}: Zirkulation erneuert.")
                else:
                    print(f"  Anfrage {i}: Konnte Zirkulation nicht erneuern.")
                time.sleep(wait_time)
        
        return {"name": name, "socks_port": socks_port, "control_port": control_port, "address": address, "ips": ip_list, "errors": errors}

    def main():
        print("Starte Tests für alle Tor-Instanzen...\n")
        results = []
        
        for inst in TOR_INSTANCES:
            data = test_tor_instance_rotation(inst, REQUESTS_PER_INSTANCE, WAIT_TIME_SECONDS)
            results.append(data)
        
        # Ausgabe der Ergebnisse
        print("\nErgebnisse des IP-Rotationstests:")
        for res in results:
            print(f"\n{res['name']} (SocksPort: {res['socks_port']}, ControlPort: {res['control_port']}, Adresse: {res['address']})")
            if res["errors"]:
                print("  Fehlerhafte Anfragen:")
                for err in res["errors"]:
                    print(f"    - {err}")
            if res["ips"]:
                print("  Öffentliche IP-Adressen:")
                for idx, ip in enumerate(res["ips"], start=1):
                    print(f"    Anfrage {idx}: {ip}")
                
                # Überprüfung der IP-Rotation
                unique_ips = set(res["ips"])
                if len(unique_ips) == len(res["ips"]):
                    print("  Erfolgreich: Jede Anfrage hat eine einzigartige öffentliche IP-Adresse.")
                elif len(unique_ips) > 1:
                    print("  Teilweise: Es wurden mehrere verschiedene öffentliche IP-Adressen festgestellt.")
                else:
                    print("  Warnung: Alle Anfragen haben dieselbe öffentliche IP-Adresse.")
        
        # Zusammenfassung der gesamten Ergebnisse
        print("\nZusammenfassung:")
        for res in results:
            if res["errors"]:
                print(f" - {res['name']}: Fehler bei einigen Anfragen.")
            elif len(set(res["ips"])) == len(res["ips"]):
                print(f" - {res['name']}: Erfolgreiche IP-Rotation.")
            elif len(set(res["ips"])) > 1:
                print(f" - {res['name']}: Mehrere IP-Adressen festgestellt.")
            else:
                print(f" - {res['name']}: Keine IP-Rotation festgestellt.")
        
        # Gesamtergebnis bewerten
        all_unique = all(len(set(res["ips"])) == len(res["ips"]) for res in results if not res["errors"])
        if all_unique:
            print("\nErfolgreich: Jede Tor-Instanz verwendet eine einzigartige öffentliche IP-Adresse und rotierte diese erfolgreich.")
        else:
            print("\nWarnung: Nicht alle Tor-Instanzen rotieren ihre öffentlichen IP-Adressen wie erwartet.")

    if __name__ == "__main__":
        main()

    Speichern und Schließen des Skripts:
        Drücken Sie CTRL + O, dann ENTER, um zu speichern.
        Drücken Sie CTRL + X, um den Editor zu verlassen.

Ausführen des Skripts

    Machen Sie das Skript ausführbar:

chmod +x rotate_ip.py

Führen Sie das Skript aus:

python3 rotate_ip.py

Beispielausgabe:

    Starte Tests für alle Tor-Instanzen...


    Starte IP-Rotationstest für Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
      Anfrage 1: 193.189.100.195
      Anfrage 1: Zirkulation erneuert.
      Anfrage 2: 45.141.215.40
      Anfrage 2: Zirkulation erneuert.
      Anfrage 3: 185.220.101.161
      Anfrage 3: Zirkulation erneuert.
      Anfrage 4: 171.25.193.235
      Anfrage 4: Zirkulation erneuert.
      Anfrage 5: 192.42.116.183

    Ergebnisse des IP-Rotationstests:

    Tor@1 (SocksPort: 9050, ControlPort: 9051, Adresse: 192.168.1.121)
      Öffentliche IP-Adressen:
        Anfrage 1: 193.189.100.195
        Anfrage 2: 45.141.215.40
        Anfrage 3: 185.220.101.161
        Anfrage 4: 171.25.193.235
        Anfrage 5: 192.42.116.183
      Erfolgreich: Jede Anfrage hat eine einzigartige öffentliche IP-Adresse.

    Zusammenfassung:
     - Tor@1: Erfolgreiche IP-Rotation.

    Erfolgreich: Jede Tor-Instanz verwendet eine einzigartige öffentliche IP-Adresse und rotierte diese erfolgreich.

Testen der IP-Rotation
Testen mit Telnet

    Von einem externen Client aus:

telnet 192.168.1.121 9051

Authentifizieren und Signal senden:

AUTHENTICATE "IhrSicheresPasswort"
SIGNAL NEWNYM
QUIT

Erwartete Antworten:

    250 OK
    250 OK
    250 closing connection
    Connection closed by foreign host.

Testen mit dem Python-Skript

    Stellen Sie sicher, dass das Skript korrekt konfiguriert ist (siehe Python-Skript für IP-Rotation).

    Führen Sie das Skript aus:

    python3 rotate_ip.py

    Überprüfen Sie die Ausgabe, um sicherzustellen, dass jede Anfrage eine einzigartige IP-Adresse zurückliefert.

Fehlerbehebung

    ControlPort-Verbindung verweigert:

        Stellen Sie sicher, dass der ControlPort korrekt konfiguriert ist und auf allen Interfaces (0.0.0.0) lauscht:

sudo ss -tuln | grep 9051

Erwartete Ausgabe:

    tcp   LISTEN 0      4096         0.0.0.0:9051      0.0.0.0:*  

    Überprüfen Sie die torrc-Datei auf korrekte Einstellungen.

Authentifizierungsfehler beim Telnet-Test:

    Stellen Sie sicher, dass Sie das Passwort in doppelten Anführungszeichen eingeben:

    AUTHENTICATE "IhrSicheresPasswort"

    Überprüfen Sie den HashedControlPassword in der torrc-Datei auf Richtigkeit.

Python-Skript liefert keine Rotation:

    Erhöhen Sie die Wartezeit zwischen den Zirkulationserneuerungen, um sicherzustellen, dass Tor genügend Zeit hat, eine neue Zirkulation aufzubauen:

WAIT_TIME_SECONDS = 15  # oder höher

Überprüfen Sie die Netzwerkkonnektivität zwischen dem Client und dem Tor-Server.

Überprüfen Sie die Tor-Logs auf Fehler:

        sudo journalctl -u tor@default.service -f

## Zusammenfassung

Diese Anleitung hat Ihnen gezeigt, wie Sie einen Tor-Proxy-Server auf Ubuntu 24 einrichten, den ControlPort sichern und IP-Rotation mittels eines Python-Skripts durchführen können. Durch die korrekte Konfiguration von Tor, die Einrichtung sicherer ControlPort-Zugriffe und die Verwendung eines automatisierten Skripts haben Sie nun eine funktionierende Lösung zur Anonymisierung und IP-Rotation.

Wichtige Sicherheitshinweise:

    Beschränken Sie den Zugriff auf den ControlPort nur auf vertrauenswürdige IP-Adressen mittels Firewall-Regeln.
    Verwenden Sie ein starkes Passwort für den ControlPort.
    Halten Sie Ihr System und Tor auf dem neuesten Stand, um Sicherheitslücken zu vermeiden.
    Überwachen Sie regelmäßig die Tor-Logs, um sicherzustellen, dass alles ordnungsgemäß funktioniert.