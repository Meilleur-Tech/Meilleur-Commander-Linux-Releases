# Linux 2.2.15 installieren

Öffne den [öffentlichen Linux-2.2.15-Release](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/tag/linux-client-v2.2.15).
Prüfe im Terminal `uname -m` und wähle das TAR.GZ-Archiv für deine CPU (x86_64 oder arm64) sowie GUI oder Headless.
Entpacke es und starte das enthaltene `./install.sh` als normaler Benutzer. Ohne Option wird der Client für das
Kundenkonto eingerichtet; verbinden mit `fclient connect` oder im Fenster. Für einen eigenen Meilleur Fabric Commander
`./install.sh --gateway https://<adresse>` oder später `fclient connect private --gateway https://<adresse>`.

Bestehende Installationen (2.2.13 und 2.2.14) aktualisieren mit `fclient update`. Danach den Rechner einmal neu starten,
wenn du die Weboberfläche oder das Fenster benutzt.

Die öffentlichen Dateien haben die dokumentierten [SHA-256-Prüfsummen](SHA256SUMS-2.2.15.txt).
