# Linux 2.2.10 · Sicherheit

Vier native GUI-/Headless-Pakete für x86_64/ARM64 sind mit dem bereits
verwendeten RSA-Release-Schlüssel signiert. Der installierte Client
verifiziert beim Update sein signiertes Manifest, SHA-256, Architektur
und die korrekte Variante. Alle 20 öffentlichen Release-Dateien sind
unter [SHA256SUMS-2.2.10.txt](SHA256SUMS-2.2.10.txt) erfasst.
2.2.10 ändert nur die Produktkennung der Anfragen an den gehosteten Dienst
(`MeilleurCommander-Native/1`); Herkunftsprüfung, Vertrauensanker und
Updatekanäle sind gegenüber 2.2.7 unverändert. Es werden keine
Zugangsdaten oder Antwortinhalte in Fehlermeldungen ausgegeben.
Es wird keine automatische Feldabnahme aller Distributionen behauptet.
