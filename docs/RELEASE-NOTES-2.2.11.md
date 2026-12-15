# Fabric Commander Linux 2.2.11 · Änderungen

[Linux-Downloads](../README.md) · [Installation](INSTALLATION-2.2.11.md) · [Sicherheit](SICHERHEIT-2.2.11.md)

## Neu: gehostetes Kundenkonto als Standard

Ein neu installierter Client verbindet sich standardmäßig mit dem gehosteten
Kundenkonto: `./install.sh` ohne Option, danach `fclient connect hosted` oder
„Hosted-Kundenkonto verbinden“ im GUI. Ein eigener Fabric Commander
(Unternehmen) bleibt bewusst wählbar: `./install.sh --gateway https://<adresse>`
oder später `fclient connect private --gateway https://<adresse>`. Die
Headless-WebUI bietet dieselbe Wahl in ihrer Einrichtung an. Ein bereits
eingerichtetes oder gekoppeltes Gerät wird nie still umgestellt, auch nicht
durch ein Update.

## Behoben

- Zugangstoken werden bei Umleitungen nicht mehr an das neue Ziel weitergegeben.
- Der einmalige Einschreibe-Code steht nicht mehr in der Prozessliste.
- Ein vom Gateway ausgelöstes Update beendet sich nicht mehr selbst.
- Die Kopplung gelingt auch auf Systemen, deren Benutzer eine eigene
  private Gruppe haben (umask 0002, z. B. Standard-Ubuntu).
- Fehler bei der Einrichtung werden einzeln benannt (Rechte, Adresse, DNS,
  TLS, HTTP) statt mit einer Sammelmeldung.
- Eine gescheiterte Kopplung im GUI startet nicht mehr endlos neu.

## Installation und Update

Neuinstallation mit der passenden TAR.GZ-Datei und `./install.sh` als normaler
Linux-Benutzer, ohne Root. Bestehende Installationen erhalten 2.2.11 als
signiertes Update über den unabhängigen Linux-Kanal
(`commander-client update --check`, danach `commander-client update`).
Kopplung, Kontoanmeldung und lokale Berechtigungen bleiben beim Update erhalten.

**Wechsel zu einem anderen Hosted-Konto:** Wer nach dem Trennen ein anderes
Hosted-Konto verbinden will, braucht in dieser Version einen Neuanfang:
`fclient uninstall --purge`, danach den Client neu installieren. Dabei werden
die Kopplung, der Zugang zur WebUI (Benutzer und Passwort) und alle lokalen
Daten des Clients (`~/.local/state/meilleur-client`) gelöscht. Ein eigener
Fabric Commander lässt sich ohne diesen Schritt neu koppeln: `fclient disconnect`,
dann `fclient connect private --gateway https://<adresse>`.

## Rollback

Ein Rollback funktioniert nur zu einem tatsächlich vorhandenen lokalen
Installationsslot (`commander-client rollback`). Ein normales Update löscht
die bestehende Kopplung nicht.

## Kompatibilität

Unterstützt sind Linux x86_64 GUI und Headless sowie Linux ARM64 GUI und
Headless. Installationspfade, Updatekanäle und Vertrauensanker bleiben
unverändert. Geprüft wurden die nativen Builds beider Architekturen, der
Start der Headless-WebUI auf beiden Architekturen und die GUI-Tests mit
echtem Qt unter Ubuntu. Eine Feldabnahme jeder Distribution wird nicht
behauptet.

## Sicherheit

Alle vier Pakete sind mit dem bestehenden RSA-Release-Schlüssel signiert.
Vor jeder Installation prüft der Client signiertes Manifest, SHA-256,
CPU-Architektur und Variante. Die 20 öffentlichen Dateien stehen mit ihren
SHA-256-Werten in [SHA256SUMS-2.2.11.txt](SHA256SUMS-2.2.11.txt).

## Quellstand

Der genau verwendete native Source SHA lautet
`adea9483a7e4753287c484ebafec89daf86ffdaf`.
