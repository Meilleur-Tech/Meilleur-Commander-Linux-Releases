# Meilleur Fabric Commander Linux 2.3.0 · Änderungen / Changes

## Deutsch

**Update:** von 2.2.14 und 2.2.15 wie gewohnt.

### Neu und verbessert

- **Kundenkonto:** Nach der Anmeldung im Terminal geht das Gerät online. `fclient status` sagt, wenn noch nichts
  freigegeben ist, und nennt den Befehl; `fclient permissions approve --level status|full` gibt stufenweise frei.
- Wurde das Gerät im Konto deaktiviert, zeigt `fclient status` „Gesperrt“ und den nächsten Schritt.
- Nach einem Update läuft auch die Web-Verwaltung mit dem neuen Programm; dort meldest du dich neu an.
- Nach einem Neustart kann es etwa eine Minute dauern, bis das Gerät wieder verbunden ist.
- Meldungen nennen Befehle, die so funktionieren (als Administrator `sudo fclient`). Mit globalem Befehl einmal
  `sudo ./install-fclient-admin.sh --owner <Dienstkonto>` aus dem neuen Paket ausführen.
- **Neue Installation mit `--web off`:** Der Hintergrunddienst läuft, ohne Oberfläche (headless) auch ohne angemeldeten
  Benutzer (Linger). Abschalten: `systemctl --user disable --now meilleur-client.service`.
- Ein von der KI gestarteter Befehl kann die Freigabe nicht erweitern, nur entziehen. Das schützt gegen den direkten
  Weg, nicht gegen Absicht.
- Wer Befehle oder Dateien auf dem ganzen Rechner freigibt, gibt die Rechte des Benutzerkontos.

### Gut zu wissen

Die Freigaben gelten für Geräte mit Kundenkonto, nicht für ein Gerät am eigenen Gateway. Entfernen ohne `--purge`
behält Kopplung und Freigaben. `--purge` meldet ein Konto-Gerät ab; ein Gerät am eigenen Gateway
entfernst du dort. Wurde auf 2.2.14 oder älter installiert, vor dem Entfernen „Trennen“ wählen.

### Bekannte Grenzen

- Update und Rollback in Terminal, Weboberfläche oder Gateway starten, nicht über einen Befehl der KI: Dabei beendet sich
  der Dienst und kommt nicht von selbst zurück.
- 2.3.0 von Hand über einen laufenden Client installiert: danach einmal `fclient restart`.
- Nach Entfernen ohne `--purge` und `./install.sh --non-interactive` bleibt der Dienst aus, obwohl `status`
  „Verbunden“ sagt: `systemctl --user enable --now meilleur-client.service`.

### Installation, Update, Rollback

Neuinstallation: passende `.tar.gz` laden und `./install.sh` als normaler Benutzer ausführen. Update:
`fclient update --check`, dann `fclient update`.
`fclient rollback` braucht einen vorhandenen lokalen Stand.

### Kompatibilität und Sicherheit

Linux x86_64 und ARM64, mit Oberfläche und headless. Updates sind signiert; Prüfsummen (SHA-256):
[SHA256SUMS-2.3.0.txt](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/blob/main/docs/SHA256SUMS-2.3.0.txt).

## English

**Update:** from 2.2.14 and 2.2.15 as usual.

- **Customer account:** after signing in from the terminal the device goes online. `fclient status` says that nothing is
  allowed yet and names the command. A device deactivated in the account is shown as locked.
- After an update the web administration runs the new program too; sign in there again.
- With the global command, run `sudo ./install-fclient-admin.sh --owner <service account>` from the new package once.
- **New installation with `--web off`:** the background service runs, on headless also without a logged-in user
  (linger). Turn off: `systemctl --user disable --now meilleur-client.service`.
- A command started by the AI is refused when it tries to widen the permissions. This guards the direct way, not intent.
- Uninstall without `--purge` keeps pairing and permissions.
- **Known limits:** start updates and rollbacks yourself, not through an AI command (the service stops and stays off).
  After installing by hand over a running client, run `fclient restart`. After `--non-interactive` over kept data, run
  `systemctl --user enable --now meilleur-client.service`.

Install: run `./install.sh` from the `.tar.gz` as a normal user. Update: `fclient update`. Rollback:
`fclient rollback`. Updates are signed.

## Quellstand / Source

`8704988bfb28e5459efbb2fbfde27417b224e17a`
