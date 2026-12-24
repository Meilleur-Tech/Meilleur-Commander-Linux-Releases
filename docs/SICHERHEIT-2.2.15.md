# Linux 2.2.15 · Sicherheit

Vier native GUI-/Headless-Pakete für x86_64/ARM64 sind mit dem bestehenden RSA-Release-Schlüssel signiert. Dazu kommen
Sigstore-Signaturen des signierenden Workflows auf main. Ab 2.2.15 genügt beim Prüfen eines Updates eine gültige Signatur,
RSA oder signierender Workflow auf main; mehr Sicherheit gibt es erst, wenn RSA entfällt.
Der installierte Client prüft außerdem Prüfsumme, Architektur und Variante. Die öffentlichen Release-Dateien stehen in
[SHA256SUMS-2.2.15.txt](SHA256SUMS-2.2.15.txt).
„Trennen“ meldet das Gerät im Kundenkonto ab. Es wird keine automatische Feldabnahme aller Distributionen behauptet.
