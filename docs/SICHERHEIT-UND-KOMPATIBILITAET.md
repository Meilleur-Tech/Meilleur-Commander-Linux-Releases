# Meilleur Fabric Commander Linux 2.3.1 · Sicherheit und Kompatibilität

[← README](../README.md) · [Installation](INSTALLATION.md) · [Prüfsummen](SHA256SUMS-2.3.1.txt)

## Signatur und Update

- Die vier Pakete (x86_64 und ARM64, GUI und Headless) sind mit dem bestehenden RSA-Release-Schlüssel
  signiert, Key-ID `mc-client-caf94007b07dc90b`. Die Pakete werden beim Bau gegen feste Prüfsummen geprüft.
- Zusätzlich liegen Sigstore-Signaturen des signierenden Workflows auf main bei. Ab 2.2.15 genügt beim Prüfen eines
  Updates eine gültige Signatur, RSA oder signierender Workflow auf main; mehr Sicherheit gibt es erst, wenn RSA entfällt.
- Vor einem Update prüft der Client signierten Kanal und Manifest, SHA-256, Architektur, Variante und Version.
- Der private Schlüssel liegt nicht in diesem Repository und nicht in den Paketen.
- Ein gekoppeltes Gerät wird nie still auf ein anderes Ziel umgestellt.

## Trennen

„Trennen“ meldet das Gerät im Kundenkonto ab. Ohne Netz geschieht das beim nächsten Verbinden.

## Freigaben

Beim Kundenkonto ist nach der Anmeldung nichts freigegeben, bis du es freigibst. Versucht ein von der KI gestarteter
Befehl, die Freigabe zu erweitern, wird das abgelehnt; Entziehen geht weiter. Das schützt gegen den direkten Weg, nicht
gegen Absicht: Wer Befehle oder Dateien auf dem ganzen Rechner freigibt, gibt die Rechte des Benutzerkontos.

## Lokaler Verlauf

Der Client speichert Befehle und Ausgaben nur auf dem Gerät. Erkannte Passwörter und Schlüssel werden
geschwärzt; die Erkennung arbeitet mit Mustern und kann manches übersehen. `fclient desktop logs off` speichert
keine neuen Befehle und Ausgaben und hält auch nicht mehr fest, welches Werkzeug wann lief. `fclient desktop logs clear` löscht den Verlauf.

## Unterstützte Systeme und Einschränkungen


**Verfügbare native Builds** bedeuten noch keine pauschale Freigabe aller Distributionen. Konkrete Kernel-/glibc-/Display-/User-systemd-Voraussetzungen müssen auf dem Zielsystem vorliegen.

| Umgebung | Status |
|---|---|
| Ubuntu/Debian-artiger Desktop x86_64/ARM64 mit GUI-Abhängigkeiten | Native GUI-Assets verfügbar; Feldtest empfohlen |
| Ubuntu/Debian-artiger Server/VM x86_64/ARM64 mit User-systemd | Native Headless-Assets verfügbar; Feldtest empfohlen |
| Synology DSM / QNAP QTS oder QuTS hero | **Nicht freigegeben**. Separates SPK/QPKG-, ABI- und Service-Testing erforderlich |
| ARMv7/ARMhf, 32-bit x86 | **Nicht unterstützt** durch diese 64-Bit-Artefakte |
| Router, Alpine/musl, Minimal-Container oder andere proprietäre Systeme | **Keine Kompatibilitätszusage** ohne konkrete ELF-/Laufzeitprüfung |

Eine Prüfung aller Linux-Distributionen wird nicht behauptet.

Angaben zu früheren Versionen stehen in den jeweiligen `SICHERHEIT-<Version>.md`.
