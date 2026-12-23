# Linux 2.2.14 · Sicherheit

Vier native GUI-/Headless-Pakete für x86_64/ARM64 sind mit dem bestehenden
RSA-Release-Schlüssel signiert. Der installierte Client verifiziert beim
Update sein signiertes Manifest, SHA-256, Architektur und die korrekte
Variante. Die öffentlichen Release-Dateien sind unter
[SHA256SUMS-2.2.14.txt](SHA256SUMS-2.2.14.txt) erfasst.
`fclient copy` schickt das Zugangstoken nur im Authorization-Header, folgt
keiner Umleitung und gibt das Token weder aus noch schreibt es es in Meldungen.
Die Desktop-Oberfläche öffnet den Freigabelink nur für den eingestellten
Meilleur Fabric Commander. Vertrauensanker und Updatekanäle bleiben unverändert.
Es wird keine automatische Feldabnahme aller Distributionen behauptet.
