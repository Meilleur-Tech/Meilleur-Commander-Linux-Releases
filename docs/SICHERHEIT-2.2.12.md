# Linux 2.2.12 · Sicherheit

Vier native GUI-/Headless-Pakete für x86_64/ARM64 sind mit dem bestehenden
RSA-Release-Schlüssel signiert. Der installierte Client verifiziert beim
Update sein signiertes Manifest, SHA-256, Architektur und die korrekte
Variante. Alle 20 öffentlichen Release-Dateien sind unter
[SHA256SUMS-2.2.12.txt](SHA256SUMS-2.2.12.txt) erfasst.
Zugangstoken werden bei Umleitungen nicht mehr an das neue Ziel
weitergegeben, und der einmalige Einschreibe-Code steht nicht mehr in der
Prozessliste. Vertrauensanker und Updatekanäle bleiben unverändert. Es werden
keine Zugangsdaten oder Antwortinhalte in Fehlermeldungen ausgegeben.
Es wird keine automatische Feldabnahme aller Distributionen behauptet.
