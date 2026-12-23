# Meilleur Fabric Commander Linux 2.2.14 · Änderungen / Changes

## Deutsch

**Bitte alle Geräte auf 2.2.14 bringen, das nächste Update setzt es voraus.**

### Neu und verbessert

- Passwörter und Schlüssel aus Befehlen werden im lokalen Verlauf besser geschwärzt. Die Schwärzung erkennt Muster und kann manches übersehen.
- Alte Einträge im lokalen Detail-Verlauf (Befehle und Ausgaben) werden beim Update einmal entfernt, weil dort Schlüssel lesbar gewesen sein können. Die Aktivitätsliste bleibt erhalten.
- Die Pakete werden beim Bau gegen feste Prüfsummen geprüft.
- Ein Ergebnis, das nicht zugestellt werden kann, nennt seinen Grund. Die Verlaufszeile nennt die Ursache eines Verbindungsproblems.
- Scheitert die Kopplung an einem Neustart oder Proxy, heißt es nicht mehr, der Code sei ungültig.
- Dateien mit Zugangsdaten sind von Anfang an nur für Ihren Benutzer lesbar.

### Entfernt

`fclient companion`, `meilleur-client companion` und das Statusfeld `companion`. Skripte, die sie verwenden, bitte anpassen.

### Installation und Update

Neuinstallation: passende `.tar.gz` laden und `./install.sh` als normaler Benutzer ausführen. Update: `commander-client update --check`, danach `commander-client update`. Kopplung und Freigaben bleiben erhalten.

### Rollback, Kompatibilität, Sicherheit

Rollback nur auf einen vorhandenen lokalen Stand (`commander-client rollback`); entfernte Verlaufszeilen kommen dabei nicht zurück. Unterstützt: Linux x86_64 und ARM64, mit Oberfläche und Headless. Die Updates sind wie bisher RSA-signiert; Prüfsummen (SHA-256): [SHA256SUMS-2.2.14.txt](SHA256SUMS-2.2.14.txt).

## English

**Please update all devices to 2.2.14; the next update requires it.**

- Passwords and keys in commands are redacted better in the local history. Redaction works on patterns and can miss some.
- Old entries in the local detail history (commands and output) are removed once after the update, because keys may have been readable there. The activity list is kept.
- Packages are checked against fixed checksums when they are built.
- A result that cannot be delivered states why. The history names the cause of a connection problem.
- A restart or proxy error during pairing is no longer reported as an invalid code.
- Files holding credentials are readable only by your user from the start.
- Removed: `fclient companion`, `meilleur-client companion` and the `companion` status field. Please adjust scripts that use them.

Update with `commander-client update --check`, then `commander-client update`. Rollback (`commander-client rollback`) needs a previous local version and does not restore removed history entries. Linux x86_64 and ARM64, GUI and headless. Updates are RSA-signed as before.

## Quellstand / Source

`ccf7125ca55e566e1aad82e6a578cb40f36e8cf8`
