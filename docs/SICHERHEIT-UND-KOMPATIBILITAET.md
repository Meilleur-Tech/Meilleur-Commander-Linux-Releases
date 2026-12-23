# Meilleur Fabric Commander Linux 2.2.14 · Sicherheit und Kompatibilität

[← README](../README.md) · [Installation](INSTALLATION.md) · [Prüfsummen](SHA256SUMS-2.2.14.txt)

## Signatur und Update

- Die vier Pakete (x86_64 und ARM64, GUI und Headless) sind mit dem bestehenden RSA-Release-Schlüssel
  signiert, Key-ID `mc-client-caf94007b07dc90b`. Die Pakete werden beim Bau gegen feste Prüfsummen geprüft.
- Vor einem Update prüft der Client signierten Kanal und Manifest, SHA-256, Architektur, Variante und Version.
- Der private Schlüssel liegt nicht in diesem Repository und nicht in den Paketen.
- Ein gekoppeltes Gerät wird nie still auf ein anderes Ziel umgestellt.

## Lokaler Verlauf

Der Client speichert Befehle und Ausgaben nur auf dem Gerät. Erkannte Passwörter und Schlüssel werden
geschwärzt; die Erkennung arbeitet mit Mustern und kann manches übersehen. `fclient desktop logs off` speichert
keine neuen Befehle und Ausgaben, `fclient desktop logs clear` löscht den Verlauf.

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
