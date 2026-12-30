# Meilleur Fabric Commander Linux 2.3.1 · Änderungen / Changes

## Deutsch

**Update:** `fclient update`, von 2.3.0; ältere Versionen neu installieren. Dieses Update nicht als Befehl über die Verbindung starten.

### Neu und verbessert
- Ein abgewiesenes Gerät startet nicht mehr alle paar Sekunden neu. Wurde es im Kundenkonto deaktiviert, sagt `status`, dass es gesperrt ist; sonst meldet es die Ablehnung und was zu tun ist.
- `status` zeigt nicht mehr „Verbunden“, wenn der Dienst nicht läuft, und nennt den Startbefehl.
- Stoppen endet in der Regel sofort.
- `uninstall` fragt bei einem Gerät mit Konto, ob es abgemeldet werden soll; vorgewählt ist Nein. „Ja“ löscht auch die Daten. Gelingt das Abmelden nicht, etwa ohne Netz, wird trotzdem entfernt; ein Hinweis sagt, dass das Gerät im Konto noch einen Platz belegt und im Portal deaktiviert werden kann.
- Ab 2.3.1 legt `restart` über die Verbindung den Client nicht mehr still; `disconnect` und `uninstall` werden dort abgelehnt.
- Den Aktivitätsverlauf in Fenster und Web schalten und löschen.
- Ab dem nächsten Update (geprüft auf x86_64): Nach einem Stromausfall dabei startet eine heile Version, die bisherige oder die neue. Schalte das Gerät bei diesem Update nicht aus.
- Bei ausgeschaltetem Verlauf wird nicht mehr festgehalten, welches Werkzeug wann lief.
- Heimatordner mit Leerzeichen funktionieren.
- Fenster und Web nennen beim Update ein nicht prüfbares Zertifikat als Ursache.
- Über Datenschutz und AGB steht, von wann der gezeigte Text ist und wo die aktuelle Fassung steht.

### Installation, Rollback
Neuinstallation: passende `.tar.gz` laden und `./install.sh` als normaler Benutzer ausführen. `fclient rollback` braucht einen vorhandenen lokalen Stand.

### Kompatibilität und Sicherheit
Linux x86_64 und ARM64, mit Oberfläche und headless. Updates sind signiert; Prüfsummen (SHA-256):
[SHA256SUMS-2.3.1.txt](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/blob/main/docs/SHA256SUMS-2.3.1.txt).

## English

**Update:** `fclient update`, from 2.3.0; reinstall older versions. Do not start this update as a command over the connection.

- A refused device no longer restarts every few seconds. If it was disabled in the customer account, `status` says it is blocked; otherwise it reports the refusal and the next step.
- `status` no longer shows “Connected” while the service is not running, and names the start command.
- Stopping usually ends at once.
- `uninstall` asks a device with an account whether to sign it out; the default is No. “Yes” also deletes the data. If signing out fails, for example without a network, the client is removed anyway; a note says that the device may still take up a place in your account and can be disabled in the portal.
- From 2.3.1, `restart` over the connection no longer takes the client offline; `disconnect` and `uninstall` are refused there.
- Switch and delete the activity history in the window and the web page.
- From the next update on (tested on x86_64): after a power cut during it, an intact version starts, the previous or the new one. Do not switch the device off during this update.
- With the history off, it is no longer recorded which tool ran when.
- Home folders with spaces work.
- On update, window and web page name an unverifiable certificate as the cause.
- Above the privacy policy and terms you see the date of the shown text and where the current version is.

Install: run `./install.sh` from the `.tar.gz` as a normal user. Rollback: `fclient rollback`. Linux x86_64 and ARM64, GUI and headless. Updates are signed.

## Quellstand / Source

`50587c4d718a5c38903d0e6737b1ab762fa09855`
