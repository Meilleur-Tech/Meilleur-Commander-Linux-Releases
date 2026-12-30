# Installation und Betrieb · Meilleur Fabric Commander Linux 2.3.1

[← README](../README.md) · [Aktueller Release](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/latest) · [Fehlerbehebung](FEHLERBEHEBUNG.md)

## Voraussetzungen

- Linux mit **x86_64** (Intel/AMD 64 Bit) oder **aarch64/arm64** (ARM 64 Bit).
- Ein normaler Linux-Benutzer mit eigenem Home-Verzeichnis und Schreibrechten in `~/.local`; **nicht** als `root` oder mit `sudo ./install.sh` installieren.
- Für GUI: funktionierende Desktop-/Grafikumgebung (z. B. GNOME/KDE) mit erforderlichen Display-, Grafik-, Font- und D-Bus-Bibliotheken.
- Für Headless: keine Qt- oder Desktop-Bibliotheken nötig; für den dauerhaften Hintergrundbetrieb ist ein **systemd-User-Dienst** vorgesehen. Ein Server ohne passenden systemd-Benutzerdienst ist nicht automatisch freigegeben.
- Für private Gateway-Kopplung: erreichbarer HTTPS-Gateway mit aktivem Geräte-Pairing. Für Hosted CTRL: Kontoanmeldung per `fclient connect` mit Bestätigung auf einem anderen Browsergerät. Native signierte Linux-Updates benötigen keine laufende Gateway-Instanz. Bei einer privaten CA muss deren Fingerabdruck vorher durch den Administrator geprüft und das Systemvertrauen korrekt eingerichtet sein.
- Für die Headless-LAN-WebUI einen privaten IP-Zugang und einen Browser, mit dem das lokale TLS-Zertifikat anhand seines ausgegebenen SHA-256-Fingerabdrucks geprüft werden kann. Beim ersten Einrichten muss das Programm `openssl` installiert sein.

Architektur:

```bash
uname -m
```

`x86_64` → x86_64-Archiv; `aarch64`/`arm64` → arm64-Archiv. Eine Rosetta-VM auf Apple Silicon läuft normalerweise als ARM64-Gast: nicht automatisch das x86_64-Archiv wählen.

## Neue Installation

**Ziel wählen:** `./install.sh` ohne Option richtet den Client für das gehostete Kundenkonto ein; verbinden mit `fclient connect` (Headless: Bestätigungsadresse und Code auf einem anderen Gerät im Browser öffnen) oder im GUI. Für einen eigenen Meilleur Fabric Commander (Unternehmen) `./install.sh --gateway https://<adresse>` oder später `fclient connect private --gateway https://<adresse>`.

### Variante A: x86_64 Headless (Server)

1. Im [Release 2.3.1](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/tag/linux-client-v2.3.1) die Datei `Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.1.tar.gz` herunterladen.
2. SHA-256 gegen die [offizielle Dateiliste](SHA256SUMS-2.3.1.txt) prüfen.
3. Als normaler Benutzer:

```bash
cd ~/Downloads
sha256sum Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.1.tar.gz
tar -xzf Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.1.tar.gz
cd Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.1
./install.sh
```

Der Installer enthält den nativen Core, die Headless-WebUI, die geprüften Client-Vertrauensdaten und ein dauerhaftes Deinstallationsskript. Er braucht keine zusätzliche Python-Paketinstallation.

Anschließend ein **neues Terminal** öffnen (in einer alten Bash-Sitzung alternativ `source ~/.bashrc`) und ausführen:

```bash
fclient connect
fclient status
fclient web status
```

Den angezeigten Freigabelink im Browser öffnen und die Kopplung dort bestätigen. Das Gerät ist erst fertig eingerichtet, wenn `fclient status` die bestätigte Verbindung zeigt. Beim Kundenkonto ist nach der Anmeldung noch nichts freigegeben: `fclient permissions approve --level status`
gibt nur den Status frei, `--level full` auch Dateien und Befehle. Die WebUI gibt ihre LAN-HTTPS-Adresse, den TLS-Zertifikatsfingerabdruck und den initialen Zugang beim lokalen Setup aus. Beim ersten Weblogin den einmaligen Aktivierungscode und danach ein eigenes Passwort verwenden.

**Sicherheitsregel:** WebUI-Zugang, Aktivierungscode und Zertifikatsfingerabdruck niemals in öffentliche Issues oder Screenshots mit Geheimnissen übernehmen.

### Variante B: x86_64 GUI (Desktop)

Die Datei `Meilleur-Commander-Client-Linux-GUI-x86_64-2.3.1.tar.gz` laden und prüfen. Dann:

```bash
cd ~/Downloads
tar -xzf Meilleur-Commander-Client-Linux-GUI-x86_64-2.3.1.tar.gz
cd Meilleur-Commander-Client-Linux-GUI-x86_64-2.3.1
./install.sh --background on --tray on
fclient status
~/.local/bin/meilleur-commander-client
```

Der grafische Launcher heißt weiterhin `meilleur-commander-client`; **der Befehl im Terminal heißt `fclient`**. Fehlt ein kompatibler GNOME-AppIndicator/KStatusNotifier, startet die Anwendung sichtbar statt unsichtbar im Tray zu verschwinden. Für GNOME/Wayland ggf. die AppIndicator-Erweiterung einschalten und neu anmelden. GUI und Headless nicht unter derselben lokalen Client-Identität parallel gegen unterschiedliche Gateways betreiben; bei getrennten Testzielen unterschiedliche Linux-Benutzer verwenden.

### ARM64

Genau dieselben Schritte, aber jeweils `arm64` im Archivnamen verwenden und die CPU vorher mit `uname -m` bestätigen. Die nativen ARM64- und x86_64-Ausgaben sind **unterschiedliche** Binaries; keine Dateien umbenennen oder über Rosetta „passend“ machen.

## Bestehenden Client aktualisieren

Keine neue Installation nötig. Der Client holt das signierte Update über den öffentlichen Linux-Kanal. Dieses Update nicht als Befehl über die Verbindung starten.

```bash
fclient update --check
fclient update
fclient status
```

Geräte-ID, Kopplung und Freigaben bleiben erhalten. Das Update geht von 2.3.0 aus; ältere Versionen neu installieren. Die Web-Verwaltung läuft
danach mit dem neuen Programm, dort meldest du dich neu an; ein noch offenes Fenster einmal neu starten.

Wird `fclient` auf dem Server über einen gemeinsamen Befehl für Administratoren benutzt, danach einmal aus dem neuen
Paket ausführen: `sudo ./install-fclient-admin.sh --owner <Dienstkonto>`.

### Rollback

Falls die zuvor installierte Version noch vorhanden ist:

```bash
fclient rollback
fclient status
```

### JSON für Skripte

```bash
fclient status --json
fclient update --check --json
fclient update --json
```

Interaktive Terminals zeigen eine lesbare Statusbox; umgeleitete Standardausgaben sind weiterhin maschinenlesbar. Beim Verarbeiten in Automationen dennoch Fehlercode und Felder prüfen.

## Hintergrunddienst und WebUI

```bash
fclient web status
fclient web on
fclient web off
fclient web port set 8999
fclient web bind set lan
fclient web bind set local
fclient web password reset
```

Die WebUI läuft über **HTTPS im lokalen Netz**. Keine pauschale Internet-Portweiterleitung aktivieren. Bei Zertifikatswarnungen zuerst die Fingerabdruck-Identität aus der lokalen Installations-/Statusausgabe prüfen. Die Bridge und der Headless-Webserver können unabhängig verwaltet werden. Der Installer richtet passende Dienste im **Benutzerkontext** ein; die systemd-Units behalten aus Kompatibilitätsgründen den Präfix `meilleur-client`.

Wenn `systemctl --user` aus einer administrativen Fremdsitzung keine User-Bus-Verbindung findet, ist das **kein** Grund, den Client als root neu zu installieren. Stattdessen eine reguläre Login-Sitzung des Client-Benutzers verwenden und dessen User-Dienst überprüfen.

## Deinstallation

`fclient uninstall` im Terminal fragt bei einem Gerät mit Konto, ob es auch aus dem Konto abgemeldet werden soll;
vorgewählt ist Nein. „Ja“ löscht auch die Daten des Clients auf dem Gerät. Ohne Terminal wird nicht gefragt und nicht
abgemeldet. Gelingt das Abmelden nicht, etwa ohne Netz, wird trotzdem entfernt; ein Hinweis sagt, dass das Gerät im Konto noch einen Platz belegt und im Portal deaktiviert werden kann.

Für diese `.tar.gz`-Installation:

```bash
fclient uninstall
# Nur wenn wirklich auch Kopplung, Konfiguration und geheime Clientdaten gelöscht werden sollen:
fclient uninstall --purge
```

Ohne „Ja“ und ohne `--purge` bleiben die lokalen Benutzer-/Kopplungsdaten erhalten. Nach einer `--purge`-Entfernung ist eine erneute Gerätefreigabe erforderlich. Nicht mit älteren separaten `.deb`-Preview-Installationen verwechseln: Die hier beschriebenen **2.3.1-Assets sind TAR.GZ und signierte Update-ZIPs, keine .deb-Dateien**.

## Hosted-Konto ohne lokalen Browser

Auf einem Headless-Server `fclient connect` starten, die angezeigte Adresse auf einem
anderen Gerät im Browser öffnen und den einmaligen Code bestätigen.
