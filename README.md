# Meilleur Fabric Commander · Linux-Client

[![Fabric Commander MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander/badges/score.svg)](https://glama.ai/mcp/connectors/live.meilleur/fabric-commander)

**Offizielle Linux-Downloads für Meilleur Fabric Commander** | Official Linux client distributions.

[**Aktuelle Version herunterladen (Latest)**](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/latest) · [Release-Änderungen 2.3.0](docs/RELEASE-NOTES-2.3.0.md) · [Installation 2.3.0 (DE)](docs/INSTALLATION-2.3.0.md) · [Fehlerbehebung (DE)](docs/FEHLERBEHEBUNG.md) · [Prüfsummen & Sicherheit 2.3.0](docs/SICHERHEIT-2.3.0.md)

**Aktueller Linux-Release 2.3.0**, vollständig signiert und veröffentlicht für zwei CPU-Architekturen und zwei getrennte Clientvarianten. Signierte Updates bleiben an die passende CPU-Architektur und GUI/Headless-Variante gebunden. Der unabhängige Linux-OTA-Kanal verifiziert zusätzliche signierte Kanaldeskriptoren und funktioniert bei einem ausgefallenen Gateway ohne eine Gateway-Freigabe. Das Linux-Release ist unabhängig von Gateway-, Windows- und macOS-Versionen.

Neu in 2.3.0: Nach der Anmeldung im Terminal geht das Gerät online, `fclient status` sagt, wenn noch nichts
freigegeben ist, und zeigt an, wenn das Gerät im Konto deaktiviert wurde. Nach einem Update läuft auch die Web-Verwaltung
mit dem neuen Programm; dort meldest du dich neu an. Das Update geht von 2.2.14 und 2.2.15 aus. Alle Änderungen stehen
in den [Release-Änderungen 2.3.0](docs/RELEASE-NOTES-2.3.0.md).

## Welche Datei brauche ich?

Zuerst im **Linux-Terminal** prüfen:

```bash
uname -m
```

| System | Desktop mit GUI | Server ohne Desktop (Headless) |
|---|---|---|
| `x86_64` (AMD/Intel 64 Bit) | [GUI x86_64 2.3.0](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/download/linux-client-v2.3.0/Meilleur-Commander-Client-Linux-GUI-x86_64-2.3.0.tar.gz) | [Headless x86_64 2.3.0](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/download/linux-client-v2.3.0/Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.0.tar.gz) |
| `aarch64` / `arm64` (ARM 64 Bit) | [GUI ARM64 2.3.0](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/download/linux-client-v2.3.0/Meilleur-Commander-Client-Linux-GUI-arm64-2.3.0.tar.gz) | [Headless ARM64 2.3.0](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/download/linux-client-v2.3.0/Meilleur-Commander-Client-Linux-HEADLESS-arm64-2.3.0.tar.gz) |

**Für die Neuinstallation die `.tar.gz`-Datei laden.** Die vier zusätzlich veröffentlichten `.zip`-Dateien sind die **architektur- und variantenabhängigen signierten Updatepakete**. Sie sind keine zweite Installationsmethode. Für 2.3.0 wird in diesem Release **kein .deb, .rpm, Synology-SPK oder QNAP-QPKG** bereitgestellt.

## In wenigen Minuten installieren

Keine Root-Installation, kein Git-Checkout und keine eigene Python-Umgebung nötig. Das passende Archiv herunterladen, dann im Terminal (hier Beispiel **x86_64 Headless**) ausführen:

```bash
cd ~/Downloads
tar -xzf Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.0.tar.gz
cd Meilleur-Commander-Client-Linux-HEADLESS-x86_64-2.3.0
./install.sh
```

Für die GUI stattdessen das **GUI-Archiv** der passenden CPU entpacken:

```bash
./install.sh --background on --tray on
```

Der Befehl heißt `fclient`; die älteren Namen `commander-client` und `meilleur-client` funktionieren weiter. In bereits offenen Shells einmal `source ~/.bashrc` ausführen oder `~/.local/bin/fclient` verwenden.

```bash
fclient connect
fclient status
fclient update --check
```

Beim Kundenkonto ist nach der Anmeldung noch nichts freigegeben: `fclient permissions approve --level status`
gibt nur den Status frei, `--level full` auch Dateien und Befehle.

**Kundenkonto auf einem Server:** Im Linux-Terminal `fclient connect` starten. Die angezeigte Bestätigungsadresse samt einmaligem Code auf einem anderen Rechner oder Smartphone im Browser öffnen, beim Kundenkonto bestätigen und die Rückmeldung im Terminal abwarten. Auf dem Linux-Server ist dafür kein lokaler Browser nötig. **Eigenes Gateway:** `fclient connect private --gateway https://<adresse>`. Der Headless-Installer bietet zusätzlich eine **HTTPS-Webverwaltung im LAN** mit anfänglichem Administratorzugang und verpflichtendem Passwortwechsel. Zugangsdaten und einmaligen Aktivierungscode nur der lokalen Installationsausgabe entnehmen und nicht auf GitHub posten.

**Bestehende Installation?** Installierte Clients ab 2.2.14 erhalten 2.3.0 als signiertes Update über den unabhängigen Linux-Kanal: `fclient update --check`, danach `fclient update`. Kopplung und lokale Clientdaten bleiben erhalten; Rollback verwendet einen vorhandenen alten Slot. **Anderes Kundenkonto:** `fclient disconnect`, danach `fclient connect`.

## Die wichtigsten Befehle

| Befehl | Funktion |
|---|---|
| `fclient connect` | Mit dem Kundenkonto oder dem gespeicherten eigenen Gateway verbinden |
| `fclient disconnect` | Gerät trennen und im Konto abmelden |
| `fclient permissions approve --level status\|full` | Freigabe erteilen (Kundenkonto) |
| `fclient status` | Gut lesbarer Verbindungsstatus |
| `fclient status --json` | Maschinenlesbare Diagnose |
| `fclient update --check` | Signierte Updates prüfen, als Terminalübersicht |
| `fclient update --check --json` | Maschinenlesbare Updateprüfung |
| `fclient update` | Zugewiesenes, signiertes Update installieren |
| `fclient update --json` | Update mit JSON-Ausgabe, auch im Terminal |
| `fclient rollback` | Vorherige installierte Version wiederherstellen, sofern vorhanden |
| `fclient web status` | Headless-WebUI-Adresse und Status anzeigen |
| `fclient web password reset` | Lokalen Headless-WebUI-Zugang zurücksetzen |
| `fclient logs` | Client-Ereignisse anzeigen |
| `fclient uninstall` | Programm entfernen, lokale Kopplungsdaten behalten |
| `fclient uninstall --purge` | Auch lokale Kopplungs-/Zugangsdaten entfernen |

Die interaktive Linux-CLI zeigt Status, Updateprüfung, Update und Rollback als lesbare Textbox. Umgeleitete Aufrufe behalten die JSON-Ausgabe für Skripte und WebUI. Interne Datenverzeichnisse und systemd-Dienstnamen verwenden **aus Kompatibilitätsgründen weiterhin** `meilleur-client`.

## Support & Sicherheit

- [Installation und x64-Testablauf (DE)](docs/INSTALLATION.md)
- [Häufige Probleme und Lösungen (DE)](docs/FEHLERBEHEBUNG.md)
- [SHA-256-Prüfsummen der Release-Dateien für 2.3.0](docs/SHA256SUMS-2.3.0.txt)
- [Release 2.3.0 mit Änderungsübersicht](https://github.com/Meilleur-Tech/Meilleur-Commander-Linux-Releases/releases/tag/linux-client-v2.3.0)

**Keine pauschale NAS-Freigabe:** Synology DSM und QNAP QTS/QuTS benötigen eigene SPK-/QPKG-, libc-, Dienst- und Geräteprüfungen; ARMv7/32-Bit wird nicht unterstützt. Ein ARM64-Prozessor allein beweist keine NAS-Kompatibilität.

### Release-Vertrauensmodell

Dieses Repository enthält öffentliche **Binärartefakte und Dokumentation**, nicht die privaten Signaturschlüssel. Das GitHub-Label **Latest** zeigt die öffentlich angebotene Version, ist aber **kein Signatur- oder Vertrauensbeweis**. Der Linux-Client 2.3.0 verwendet vier eigenständige öffentliche Kanaldeskriptoren für x86_64/ARM64 und GUI/Headless. Vor einem Update prüft er den signierten Kanaldeskriptor, das signierte Release-Manifest, die SHA-256-Prüfsumme, Architektur, Variante und zulässige Version. Ab 2.2.15 genügt dabei eine gültige Signatur, RSA oder signierender Workflow auf main; mehr Sicherheit gibt es erst, wenn RSA entfällt. **Gateway und Pairing sind für diese öffentliche Updateprüfung keine Voraussetzung.** Ein Owner-/Kundengateway kann getrennt davon für verwaltete Geräte eine bereits veröffentlichte Version freigeben oder zurückstellen; es darf weder den Linux-Client bauen noch als zwingende Paketquelle dienen. Die vier Kanalzeiger müssen bei jeder Latest-Veröffentlichung gemeinsam und geprüft aktiviert sein.

**Hinweis zu Altmetadaten:** `channels/stable.json` beschreibt nur das historische **2.1.0-x86_64-GUI-Einzelformat**. Für 2.3.0 gelten stattdessen die vier separat signierten öffentlichen Linux-Kanäle. Bei Bestandsinstallationen 2.2.2/2.2.3 ist der einmalige signierte Installer-Übergang nötig, da deren alter Updater noch den bisherigen Gateway-Kanal verwendet. Details stehen in der [aktuellen Sicherheitsbeschreibung](docs/SICHERHEIT-2.3.0.md).

Öffentliche Signaturidentität für Releaseprüfungen: RSA-Key-ID `mc-client-caf94007b07dc90b`. Dieses Repository enthält keine privaten Entwicklungsdateien oder Signierschlüssel.

---

**English quick start:** Choose the native `GUI` or `HEADLESS` **.tar.gz** matching `uname -m`; extract, enter the extracted directory and run `./install.sh` as a normal user. Run `fclient connect` to connect your customer account, or `fclient connect private --gateway https://<address>` for your own gateway, and approve the device in a browser. With a customer account nothing is allowed afterwards until you run `fclient permissions approve --level status|full`. Use `fclient status`, `fclient update --check` and `fclient update`. The older names `commander-client` and `meilleur-client` still work. Signed ZIPs are for managed updates, not manual first installation. Synology/QNAP are not certified. See the detailed German installation and troubleshooting guides above.

YouTube channel / YouTube-Kanal: [@meilleur-tech](https://www.youtube.com/@meilleur-tech)
