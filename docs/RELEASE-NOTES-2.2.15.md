# Meilleur Fabric Commander Linux 2.2.15 · Änderungen / Changes

## Deutsch

**Update:** Von 2.2.13 und 2.2.14 aus aktualisierst du wie gewohnt.

### Neu und verbessert

- Neues Aussehen mit Logo: hell, wenn das System beim Start ein helles Farbschema meldet, sonst dunkel.
- **Nach dem Update den Rechner einmal neu starten**, wenn du die Weboberfläche oder das Fenster benutzt. Sonst läuft
  dort noch die alte Version.
- Trennen meldet das Gerät im Konto ab, ohne Netz beim nächsten Verbinden (dafür braucht es dann Internet). Bleibt die
  Abmeldung offen, hilft der Support. Vor dem Deinstallieren nach diesem Update einmal „Trennen“ wählen.
- Nach abgebrochener Anmeldung kannst du neu verbinden. Ging die Antwort verloren:
  `fclient account cancel --confirm`.
- `fclient connect` fragt nicht mehr nach dem Ziel; Kundenkonto trotz eigenem Ziel: `fclient connect hosted`. Mit
  globalem Befehl danach einmal `sudo ./install-fclient-admin.sh --owner <Dienstkonto>` aus dem neuen Paket ausführen.
- Beendete Aufträge blockieren keine neuen mehr; ihr Status und ihre Ausgabe werden nach 24 Stunden beim nächsten
  Auftrag gelöscht. Große Dateiteile kommen an.
- Web-Verwaltung: Gerät trennen, unklare Anmeldung beenden. Installation und Status sagen, wenn sie im Netzwerk
  erreichbar ist.
- Hinweise im Programm nennen noch `commander-client`; `fclient` macht dasselbe.
- Schließt du das Terminal, endet der darin gestartete Client mit (mit `nohup` läuft er weiter).

### Installation und Update

Neuinstallation: passende `.tar.gz` laden und `./install.sh` als normaler Benutzer ausführen. Update:
`fclient update --check`, danach `fclient update`.

### Rollback, Kompatibilität, Sicherheit

Rollback nur auf einen vorhandenen lokalen Stand (`fclient rollback`). Linux x86_64 und ARM64, mit Oberfläche
und Headless. Ab 2.2.15 genügt beim Prüfen eines Updates eine gültige Signatur, RSA oder signierender Workflow auf
main; mehr Sicherheit gibt es erst, wenn RSA entfällt. Prüfsummen (SHA-256):
[SHA256SUMS-2.2.15.txt](SHA256SUMS-2.2.15.txt).

## English

**Update:** From 2.2.13 and 2.2.14 you update as usual.

- New look with logo: light if the system reports a light colour scheme at start, otherwise dark.
- **Restart the computer once after the update** if you use the web interface or the window. Until then the old
  version keeps running there.
- Disconnect signs the device out of the account, without a network at the next connect (which then needs internet). If
  the sign-out stays pending, support can help. After this update, choose “Disconnect” once before uninstalling.
- After a cancelled sign-in you can connect again. If the answer got lost: `fclient account cancel --confirm`.
- `fclient connect` no longer asks for the target; customer account despite an own target: `fclient connect hosted`.
  With the global command, run `sudo ./install-fclient-admin.sh --owner <service account>` from the new package once.
- Finished jobs no longer block new ones; their status and output are removed after 24 hours when the next job starts.
  Large file parts arrive.
- Web administration: disconnect the device, end an unclear sign-in. Installer and status say when it is reachable on
  your network.
- Hints in the program still name `commander-client`; `fclient` does the same.
- Closing the terminal also ends the client started in it (with `nohup` it keeps running).

New installation: download the matching `.tar.gz` and run `./install.sh` as a normal user. Update with
`fclient update --check`, then `fclient update`. Rollback (`fclient rollback`)
needs a previous local version. Linux x86_64 and ARM64, GUI and headless. From 2.2.15 one valid signature is enough when
checking an update, RSA or the signing workflow on main; there is no additional security until RSA has been removed.
Checksums (SHA-256): [SHA256SUMS-2.2.15.txt](SHA256SUMS-2.2.15.txt).

## Quellstand / Source

`36337ea6d82b38e1832d949c819859e1e3f06701`
