# Meilleur Fabric Commander Linux 2.2.14 · Fehlerbehebung

## `fclient companion` wird nicht mehr erkannt

Die Befehle `fclient companion` und `meilleur-client companion` und das Statusfeld `companion` sind seit
2.2.14 entfernt. Skripte bitte anpassen.

## Alte Befehle und Ausgaben fehlen im Verlauf

2.2.14 entfernt ältere Einträge des Detail-Verlaufs einmal, weil dort Schlüssel lesbar gewesen sein
können. Sie kommen auch durch ein Rollback nicht zurück. Die Aktivitätsliste bleibt erhalten.

## `fclient copy` bricht ab

| Exit | Bedeutung | Was tun |
|---|---|---|
| 2 | Angaben unvollständig oder Anfrage zu lang | Aufruf prüfen, kürzere Pfade |
| 3, 4 | abgelehnt oder fehlgeschlagen | Meldung lesen; Freigaben auf beiden Geräten prüfen |
| 5 | Ausgang offen | zuerst auf dem Ziel nachsehen oder mit `--request-id` nachfragen |
| 6, 7 | geschrieben, aber nicht bestätigt, oder Prüfsumme abweichend | Datei auf dem Ziel prüfen |
| 10 | keine brauchbare Kopplung, Adresse oder CA-Datei | neu koppeln |
| 11 | vor dem Senden nicht erreichbar oder abgebrochen | Netz und Adresse prüfen |
| 12, 13 | Anmeldung oder Freigabe fehlt | Kopplung und Freigaben prüfen |
| 14 | Dienst nicht verfügbar | später erneut |
| 15 | unerwartete Ablehnung | Meldung an den Support |

## Befehl als fehlgeschlagen gemeldet, obwohl er lief

Bei sehr großer Ausgabe möglich. Vor einer Wiederholung auf dem Gerät prüfen,
ob der Befehl bereits gewirkt hat, und die Ausgabe einschränken.

## Weiter gültig

**Nach dem Trennen lässt sich kein anderes Hosted-Konto verbinden?** Eine
frühere Einrichtung besteht noch. In dieser Version ist der einzige Weg ein
Neuanfang: `fclient uninstall --purge`, danach den Client neu installieren.
Dabei werden die Kopplung, der Zugang zur WebUI (Benutzer und Passwort) und
alle lokalen Daten des Clients (`~/.local/state/meilleur-client`) gelöscht.
Ein eigener Meilleur Fabric Commander lässt sich ohne diesen Schritt neu koppeln:
`fclient disconnect`, dann `fclient connect private --gateway https://<adresse>`.

**Noch nicht eingerichtet?** Mit dem aktuellen Installer neu installieren;
ohne Option richtet er den Client für das gehostete Kundenkonto ein.

**Einrichtung scheitert?** Die Meldung nennt die Ursache (Rechte, Adresse,
DNS, TLS oder HTTP). `fclient status` und `fclient connection status` zeigen
Ziel und Kopplungsstatus.

## `commander-client: command not found`

Der Installer installiert den Launcher unter `~/.local/bin/commander-client`. Ein bereits geöffnetes Terminal kennt den beim Installieren ergänzten PATH noch nicht.

```bash
source ~/.bashrc
command -v commander-client
~/.local/bin/commander-client status
```

Nach einem **In-Place-Update von 2.2.1 auf 2.2.5** kann der neue Name erst beim regulären Dienststart/Status ergänzt werden. Dann ggf. einmal `meilleur-client status` verwenden und `command -v commander-client` erneut prüfen. Nicht die systemd-Dienste oder State-Verzeichnisse manuell umbenennen.

## Updatequelle nicht erreichbar

Updates kommen aus dem öffentlichen Katalog dieses Repositorys bei GitHub. Netz, Proxy und Uhrzeit prüfen,
danach `commander-client update --check`. Keine Signaturprüfung umgehen, kein `--force`.

## `client is running without a managed lifecycle` / `systemctl --user` fehlgeschlagen

Der Client soll die laufende Bridge bei einem In-Place-Update geordnet über ihren **Benutzer-Dienst** verwalten. Aus einer fremden Root-/VM-Verwaltungssitzung fehlen ggf. `XDG_RUNTIME_DIR` und der D-Bus-User-Bus, obwohl der Dienst korrekt läuft.

**Lösung:** als der normale installierende Linux-Benutzer anmelden, `systemctl --user status meilleur-client.service` und `commander-client status` prüfen. Nicht blind Prozesse beenden, nicht `sudo commander-client update` verwenden und keine Sicherheitsprüfung abschalten.

## Falsche Architektur, `Exec format error` oder fehlende Bibliotheken

```bash
uname -m
```

`x86_64` braucht die x86_64-Datei, `aarch64`/`arm64` die ARM64-Datei. Bei Desktop-Fehlern die normalen Grafik-/Font-/D-Bus-/Qt-Systembibliotheken der Distribution prüfen. Für reine Server **Headless** verwenden, nicht versuchen, eine Desktop-GUI als „Headless“ zu starten. Synology und QNAP werden nicht allein aufgrund des CPU-Typs unterstützt.

## Erstmaliger Headless-WebUI-Zugang / Passwort vergessen

```bash
commander-client web status
commander-client web password reset
```

Die HTTPS-Adresse und den TLS-Zertifikatsfingerabdruck der lokalen Ausgabe entnehmen und vergleichen. Der erstmalige LAN-Zugang erfordert die vom Client angezeigten Zugangsdaten/den einmaligen Aktivierungscode und einen anschließenden Passwortwechsel. Nach erfolgreichem Passwortwechsel bleibt die neue Sitzung angemeldet. Das Webpasswort ist **nicht** für `commander-client update`, `status` oder die CLI-Kopplung erforderlich. Das Gerät niemals allein zur Reparatur des WebUI-Passworts unpairen.

Bei `Forbidden`, `Origin mismatch` oder einem Browser, der keine Aktion zeigt: wirklich die angezeigte HTTPS-Adresse, den konfigurierten Port und Host verwenden. Kein `http://` und keine unkontrollierte Proxy-Host-Weiterleitung. Zertifikat nur nach Fingerabdruckprüfung akzeptieren.

## GUI-Fenster startet, aber kein Tray-Icon

Prüfen, ob die Desktop-Sitzung AppIndicator/KStatusNotifier unterstützt; bei Ubuntu GNOME/Wayland ggf. `ubuntu-appindicators@ubuntu.com` aktivieren und eine neue Sitzung starten. Ohne Host kann die GUI als normales Fenster laufen. Der reine Bridge-Dienst ist unabhängig davon.

## Update erfolgreich, aber Version unverändert / GUI zeigt veraltete Shell

```bash
commander-client status
commander-client status --json
```

Den registrierten Client-Core prüfen, nicht einen noch offenen alten GUI-Prozess. Im Desktop kann ein Fenster-Neustart notwendig sein, damit die Qt-Shell zum neuen Core passt. Ein manuell gestarteter alter Downloadordner ist nicht die installierte Anwendung. Bei Fehlern zuerst den signierten Update-/Rollbackstatus ermitteln.

## Rollback nicht verfügbar

`rollback` setzt einen zuvor installierten, kompatiblen lokalen Slot voraus. Bei frischer Installation oder nach Entfernung des alten Slots ist kein Rollback möglich. Ein Downgrade durch Kopieren eines alten Archivs ersetzt **keinen** signierten Rollback.

## Verbindung oder Pairing fehlgeschlagen

- `commander-client status` zeigt Gateway und Verbindungsstatus. Gateway muss über **HTTPS** erreichbar sein.
- Nur den vom Gateway angezeigten Gerätecode und den zugehörigen Browser-Freigabelink verwenden. Niemals Token oder private Zertifikate in einem Issue posten.
- Bei privater Root-CA muss der Administrator den geprüften Zertifikatsfingerabdruck und CA-Import bereitstellen. Kein `curl -k` als dauerhafter Fix, keine pauschale TLS-Abschaltung.
- `commander-client setup` wiederholen. Nicht zuerst `uninstall --purge` oder `unpair` ausführen: Das würde die Kopplung verändern.

## Diagnose für den Support

Bitte nur **bereinigte** Angaben: Distribution, `uname -m`, GUI/Headless, Clientversion, Gatewayversion soweit öffentlich, exakter reproduzierbarer Fehler und ob es beim Neuinstallieren oder signierten Update auftritt. `commander-client status --json` kann IDs und Umgebungsinformationen enthalten; vor dem Teilen personenbezogene Werte und Gerätemetadaten entfernen. **Nie** Kennwörter, Tokens, Einmalcodes, private CA-Schlüssel oder kompletter State.



## Einrichtung wird mit „403“ oder „error code 1010“ abgelehnt

Clients vor 2.2.10 senden bei der Einrichtung keine eigene Produktkennung,
der gehostete Dienst lehnt sie dann ab. Auf 2.2.10 aktualisieren
(`commander-client update --check`, danach `commander-client update`) oder
2.2.10 neu installieren und die Einrichtung wiederholen. Meldet der Client
„enrollment rejected by gateway“, ist der Gerätecode ungültig, abgelaufen
oder schon benutzt: einen neuen Code im Konto bzw. Gateway erzeugen.
