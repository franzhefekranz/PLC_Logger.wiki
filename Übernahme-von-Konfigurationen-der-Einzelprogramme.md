# Übernahme von Konfigurationen der Einzelprogramme

Konfigurationsdateien des **S7 Datenloggers**, **TIA Datenloggers** und **CLX Datenloggers** werden übernommen – als JSON-Datei direkt mit **Datei › Öffnen…**, als ältere INI-Datei nach der einmaligen Umwandlung (**Datei › INI-Datei umwandeln …**, siehe [Ältere INI-Dateien umwandeln](Konfigurationsprogramm#ältere-ini-dateien-umwandeln)). Dabei gilt:

- Der Treiber jeder Steuerung wird aus ihren Einträgen erkannt: `rack`/`slot` → `s7`, `pfad`/`cpu` → `clx`, `tls`/`rolle`/`port` → `tia`.
- S7-Variablen (`bereich`, `db`, `byte`, `bit`) werden in Adressen umgerechnet, z. B. `DB10.DBD4` oder `M5.0`; S7-Blöcke erhalten ihre Startadresse. Tag-Namen von TIA und CLX werden unverändert übernommen.
- Die Pfade der S7-DB-Quellen (`symbolquellen`) wandern nach `treiberdaten`.
- Diagramme, Achsen, Formeln, Blöcke, Trigger, PID-Einstellungen, Datenbank, Webserver und Anzeige werden unverändert übernommen.

Gespeichert wird im Format des PLC Datenloggers (Schlüssel `treiber` und `adresse`). Die Einzelprogramme können diese Datei danach **nicht** mehr lesen – speichern Sie deshalb mit **Speichern unter…** unter neuem Namen, wenn die Datei auch im Einzelprogramm weiter benutzt werden soll.

Konfigurationen mehrerer Einzelprogramme lassen sich zusammenführen, indem die Steuerungen und Variablen im Konfigurationsprogramm neu angelegt oder die Einträge der Listen `steuerungen` und `variablen` in der JSON-Datei von Hand kopiert werden (`steuerung` der Variablen anpassen).

---

← [Steuerungen und Treiber](Steuerungen-und-Treiber) · [Logger (`plc_logger.py`)](Logger) →
