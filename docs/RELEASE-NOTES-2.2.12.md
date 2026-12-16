# Fabric Commander Linux 2.2.12 · Änderungen

[Linux-Downloads](../README.md) · [Installation](INSTALLATION-2.2.12.md) · [Sicherheit](SICHERHEIT-2.2.12.md)

## Neu: Freigaben nach dem Koppeln

Nach dem Koppeln mit einem Meilleur-Konto zeigt der Client, dass noch keine
lokale Freigabe besteht, und nennt den Befehl für eine erste, kleine Freigabe
(nur Systemstatus lesen, keine Shell):

```bash
fclient permissions approve --host --capability system-status
```

Ohne Freigabe sind auf dem Gerät keine Werkzeuge sichtbar. `fclient status`
zeigt den Stand der Freigabe, auch wenn eine Änderung noch auf Bestätigung
wartet oder eine Freigabe zurückgenommen wurde. Bei einem eigenen Fabric
Commander gibt es diese lokale Freigabe nicht, und `status` zeigt sie nicht.

## Neu: alle Freigaben auf einen Blick

`fclient permissions` ohne weitere Angabe (oder mit `--help`) listet alle
Freigaben, die es gibt, mit einer kurzen Erklärung und einem Beispielbefehl,
bei Admin-Rechten mit Warnhinweis. Ein `approve` oder `change` legt die ganze
Freigabe fest: Fähigkeiten, die fehlen, fallen weg. Ordner lassen sich mit
`--folder ORDNER` freigeben (gleichbedeutend mit `--project`).

## Behoben und verbessert

- Ein Gateway-Name in Unicode und in seiner Punycode-Schreibweise gilt als
  dieselbe Adresse. Schreibweisen, die ein Browser zu einer anderen Adresse
  auflösen kann, werden abgelehnt, ebenso Hostnamen mit Leer-, Steuer- oder
  Sonderzeichen. Serverangaben mit Abfrage, Fragment oder Benutzerdaten werden
  nicht übernommen.
- Beim Einlösen der Kopplung hat jeder Schritt (Namensauflösung,
  Verbindungsaufbau, TLS, Senden und Lesen) eine eigene Frist. Ein Server, der
  nicht oder nur tröpfchenweise antwortet, hält die Kopplung nicht mehr
  beliebig lange auf.

**Bekannte Einschränkung:** Ein Fabric Commander, dessen Hostname Zeichen
enthält, die bei der Umwandlung in die ASCII-Form zu anderen Zeichen werden
(etwa „ß“), lässt sich mit dieser Version nicht koppeln. Dann eine Adresse
ohne diese Zeichen verwenden.

## Installation und Update

Neuinstallation mit der passenden TAR.GZ-Datei und `./install.sh` als normaler
Linux-Benutzer, ohne Root. Bestehende Installationen erhalten 2.2.12 als
signiertes Update über den unabhängigen Linux-Kanal
(`commander-client update --check`, danach `commander-client update`).
Kopplung, Kontoanmeldung, Verbindungsziel und lokale Freigaben bleiben beim
Update erhalten.

**Wechsel zu einem anderen Hosted-Konto:** Wer nach dem Trennen ein anderes
Hosted-Konto verbinden will, braucht in dieser Version einen Neuanfang:
`fclient uninstall --purge`, danach den Client neu installieren. Dabei werden
die Kopplung, der Zugang zur WebUI (Benutzer und Passwort) und alle lokalen
Daten des Clients (`~/.local/state/meilleur-client`, bei gesetztem
`XDG_STATE_HOME` dort) gelöscht. Ein eigener Fabric Commander lässt sich ohne
diesen Schritt neu koppeln: `fclient disconnect`, dann
`fclient connect private --gateway https://<adresse>`.

## Rollback

Ein Rollback funktioniert nur zu einem tatsächlich vorhandenen lokalen
Installationsslot (`commander-client rollback`). Ein normales Update löscht
die bestehende Kopplung nicht.

## Kompatibilität

Unterstützt sind Linux x86_64 GUI und Headless sowie Linux ARM64 GUI und
Headless. Installationspfade, Updatekanäle und Vertrauensanker bleiben
unverändert, die Paketdateien sind dieselben wie in der Vorversion. Geprüft
wurden die nativen Builds beider Architekturen, der Start der Headless-WebUI
auf beiden Architekturen und auf einem ARM64-Gerät mit Ubuntu der Ablauf
Freigeben, Abfragen und Entziehen. Eine Feldabnahme jeder Distribution wird
nicht behauptet.

## Sicherheit

Alle vier Pakete sind mit dem bestehenden RSA-Release-Schlüssel signiert.
Vor jeder Installation prüft der Client signiertes Manifest, SHA-256,
CPU-Architektur und Variante. Die 20 öffentlichen Dateien stehen mit ihren
SHA-256-Werten in [SHA256SUMS-2.2.12.txt](SHA256SUMS-2.2.12.txt).

## Quellstand

Der genau verwendete native Source SHA lautet
`ba9cbb347ee3eb73375447a4a59fad0edef4229d`.
