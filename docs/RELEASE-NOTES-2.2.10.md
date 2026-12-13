# Fabric Commander Linux 2.2.10 · Änderungen

[Linux-Downloads](../README.md) · [Installation](INSTALLATION-2.2.10.md) · [Sicherheit](SICHERHEIT-2.2.10.md)

## Behoben: Einrichtung beim gehosteten Dienst wurde abgelehnt

Linux 2.2.10 ist ein Wartungsrelease auf Basis von 2.2.7. Bisher sendeten
einzelne Anfragen an den gehosteten Dienst keine eigene Produktkennung,
vor allem die Geräte-Einrichtung (Enrollment). Der vorgeschaltete Schutz
lehnte sie dann mit „403 / error code 1010“ ab. Jetzt senden alle Anfragen
an den gehosteten Dienst die feste Kennung `MeilleurCommander-Native/1`:
Einrichtung, Kontoanmeldung und Freigabe, Abgleich der lokalen
Berechtigungen, Bridge-Verbindung, Diagnose und signierte Update-Downloads.
Eine Ablehnung bei der Einrichtung wird sofort und verständlich gemeldet.
Der Befehl `connection` steht jetzt auch in der Befehlsübersicht.

## Installation und Update

Neuinstallation wie bisher mit der passenden TAR.GZ-Datei und `./install.sh`
als normaler Linux-Benutzer, ohne Root. Bestehende Installationen ab 2.2.4
erhalten 2.2.10 als signiertes Update über ihren bisherigen Kanal
(`commander-client update --check`, danach `commander-client update`).
Kopplung, Kontoanmeldung und lokale Berechtigungen bleiben beim Update erhalten.

## Rollback

Ein Rollback funktioniert wie bisher nur zu einem tatsächlich vorhandenen
lokalen Installationsslot (`commander-client rollback`). Ein normales Update
löscht die bestehende Kopplung nicht.

## Kompatibilität

Unterstützt sind Linux x86_64 GUI und Headless sowie Linux ARM64 GUI und
Headless. Gegenüber 2.2.7 ändern sich weder Installationspfade noch
Updatekanäle, Vertrauensanker oder Herkunftsprüfung. Geprüft wurden die
nativen Builds beider Architekturen und eine Installation der signierten
x86_64-Headless-Datei mit echter Anfrage an den gehosteten Dienst.
Eine Feldabnahme jeder Distribution wird nicht behauptet.

## Sicherheit

Alle vier Pakete sind mit dem bestehenden RSA-Release-Schlüssel signiert.
Vor jeder Installation prüft der Client signiertes Manifest, SHA-256,
CPU-Architektur und Variante. Die 20 öffentlichen Dateien stehen mit ihren
SHA-256-Werten in [SHA256SUMS-2.2.10.txt](SHA256SUMS-2.2.10.txt).

## Quellstand

Der genau verwendete native Source SHA lautet
`abac3ca86c4f42dcdab69b1994f56b3956f62080`.
