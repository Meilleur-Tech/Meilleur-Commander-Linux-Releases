# Linux 2.2.14 installieren

Öffne den [öffentlichen Linux-2.2.14-Release](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/tag/linux-client-v2.2.14).
Prüfe im Terminal `uname -m` und wähle das TAR.GZ-Archiv für deine
CPU (x86_64 oder arm64) sowie GUI oder Headless. Entpacke das Archiv und
starte das enthaltene `./install.sh` als normaler Benutzer. Ohne Option wird
der Client für das gehostete Kundenkonto eingerichtet; verbinden mit
`fclient connect hosted` oder im GUI. Für einen eigenen Meilleur Fabric Commander
`./install.sh --gateway https://<adresse>` oder später
`fclient connect private --gateway https://<adresse>`. Der Gerätecode wird
anschließend ausdrücklich im passenden Konto oder Meilleur Fabric Commander bestätigt.
Bestehende Installationen aktualisieren mit `commander-client update`.
Die 20 öffentlichen Assets haben die dokumentierten
[SHA-256-Prüfsummen](SHA256SUMS-2.2.14.txt).
