# Fabric Commander Linux 2.2.13 · Änderungen

[Linux-Downloads](../README.md) · [Installation](INSTALLATION-2.2.13.md) · [Sicherheit](SICHERHEIT-2.2.13.md)

## Neu: eine Textdatei auf ein anderes Gerät kopieren

```bash
fclient copy <Datei> --to <Geräte-ID> --dir <Ordner auf dem Ziel>
```

UTF-8-Textdateien bis 256 KiB; größere, binäre oder anders kodierte Dateien
werden nicht übertragen. Die Kopie läuft über den Fabric Commander und landet in
einem neuen Ordner `mc-transfer-…`; vorhandene Dateien bleiben unberührt.
Voraussetzung ist ein Fabric Commander, der die Übertragung anbietet, und auf
beiden Geräten die nötige Freigabe. Geräte, die noch auf einem alten festen Platz
gekoppelt sind, können erst nach einer Neukopplung unter eigenem Namen Dateien
von sich aus kopieren. Geht die Antwort verloren, nennt der Befehl eine
`request_id`; mit `--request-id` lässt sich derselbe Auftrag ohne zweite Kopie
nachfragen (höchstens eine Stunde und nur, solange der Fabric Commander nicht
neu startet).

## Behoben und verbessert

- Ein unerwarteter Fehler bei der Zwischenmeldung eines laufenden Auftrags
  (Heartbeat) oder beim Schreiben von Status und Protokoll nach dem Abholen
  führt nicht mehr zum Verlust von Auftrag und Ergebnis.
- Ein Ergebnis, das zu groß für eine Antwort ist, wird als Fehler abgeschlossen,
  statt immer wieder gesendet zu werden.
- Läuft ein Befehl in die Zeitgrenze, endet seine ganze Prozessgruppe.
- Nach `uninstall` ohne `--purge` und einer Neuinstallation findet eine
  vorhandene Kopplung ihre Adresse wieder.
- Die Desktop-Oberfläche öffnet den Freigabelink nur für den eingestellten
  Fabric Commander.

## Vor dem Wiederholen prüfen

**Ein Befehl mit sehr großer Ausgabe kann als fehlgeschlagen gemeldet werden,
obwohl er lief.** Vor einer Wiederholung auf dem Gerät prüfen, ob er bereits
gewirkt hat.

## Dateien, die nicht in UTF-8 vorliegen

Beim Bearbeiten solcher Dateien (zum Beispiel Latin-1 oder Binärdaten) über
einen Fabric Commander können Zeichen verloren gehen, je nach dessen Version.
Der Schutz dagegen gehört in den Fabric Commander; dieses Client-Update ändert
daran nichts. Die direkten Datei-Werkzeuge können beim Lesen Ersatzzeichen
zeigen. Wird dieser Text zurückgeschrieben, gehen die ursprünglichen Bytes
verloren.

## Bekannte Einschränkungen

- Ein Fabric Commander, dessen Hostname Zeichen enthält, die bei der Umwandlung
  in die ASCII-Form zu anderen Zeichen werden (etwa „ß“), lässt sich nicht
  koppeln. Dann eine Adresse ohne diese Zeichen verwenden.
- Wer nach dem Trennen ein anderes Hosted-Konto verbinden will, braucht einen
  Neuanfang: `fclient uninstall --purge`, danach neu installieren. Dabei werden
  Kopplung, WebUI-Zugang und alle lokalen Daten des Clients gelöscht.

## Installation und Update

Neuinstallation mit der passenden TAR.GZ-Datei und `./install.sh` als normaler
Linux-Benutzer, ohne Root. Bestehende Installationen erhalten 2.2.13 als
signiertes Update (`commander-client update --check`, danach
`commander-client update`). Kopplung, Kontoanmeldung, Verbindungsziel und lokale
Freigaben bleiben beim Update erhalten.

## Rollback

Ein Rollback funktioniert nur zu einem tatsächlich vorhandenen lokalen
Installationsslot (`commander-client rollback`).

## Kompatibilität

Unterstützt sind Linux x86_64 und ARM64, jeweils GUI und Headless.
Installationspfade, Updatekanäle und Vertrauensanker bleiben unverändert. Eine
Feldabnahme jeder Distribution wird nicht behauptet.

## Sicherheit

Die Pakete sind mit dem bestehenden RSA-Release-Schlüssel signiert. Vor jeder
Installation prüft der Client signiertes Manifest, SHA-256, CPU-Architektur und
Variante. Die SHA-256-Werte der öffentlichen Dateien stehen in
[SHA256SUMS-2.2.13.txt](SHA256SUMS-2.2.13.txt).

## Quellstand

Der genau verwendete native Source SHA lautet
`ff23275e25772ee00e109523652ac15b5b21011f`.
