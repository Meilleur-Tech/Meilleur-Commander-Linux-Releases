# Linux 2.3.0 installieren

Öffne den [öffentlichen Linux-2.3.0-Release](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/tag/linux-client-v2.3.0).
Prüfe im Terminal `uname -m` und wähle das TAR.GZ-Archiv für deine CPU (x86_64 oder arm64) sowie GUI oder Headless.
Entpacke es und starte das enthaltene `./install.sh` als normaler Benutzer. Ohne Option wird der Client für das
Kundenkonto eingerichtet; verbinden mit `fclient connect` oder im Fenster. Für einen eigenen Meilleur Fabric Commander
`./install.sh --gateway https://<adresse>` oder später `fclient connect private --gateway https://<adresse>`.

Bestehende Installationen (2.2.14 und 2.2.15) aktualisieren mit `fclient update`. Die Web-Verwaltung läuft danach mit dem
neuen Programm, dort meldest du dich neu an; ein noch offenes Fenster einmal neu starten.

Beim Kundenkonto ist nach der Anmeldung noch nichts freigegeben: `fclient permissions approve --level status`
gibt nur den Status frei, `--level full` auch Dateien und Befehle.

Die öffentlichen Dateien haben die dokumentierten [SHA-256-Prüfsummen](SHA256SUMS-2.3.0.txt).
