# PLC Datenlogger – Bedienungsanleitung

## Überblick

Der PLC Datenlogger liest zyklisch Variablen aus einer oder **mehreren** Steuerungen **unterschiedlicher Hersteller gleichzeitig**, speichert alle Messwerte in einer gemeinsamen CSV-Datei (und/oder Datenbank) und zeigt sie als y-t-Diagramm an – in der Oberfläche, im Browser (Webserver) oder gar nicht (Headless-Betrieb, nur Aufzeichnung).

Er ersetzt die früheren Einzelprogramme *S7 Datenlogger*, *TIA Datenlogger* und *CLX Datenlogger*. Die Kommunikation mit den Steuerungen übernehmen **Treiber**; jede Steuerung der Konfiguration bekommt ihren eigenen Treiber. Eingebaut sind:

| Treiber | Steuerungen / Protokoll | Bibliothek, Adressierung |
|----|----|----|
| `s7` | Siemens S7-300/400/1200/1500 über S7-Kommunikation (PUT/GET) | python-snap7; absolute Adressen wie `DB10.DBD4`, `M5.0`, `EW64` |
| `tia` | Siemens S7-1200/1500 symbolisch über S7CommPlus (wie TIA Portal/HMI), auch optimierte Bausteine, ohne PUT/GET | s7commplus; symbolische Namen wie `Anlage_DB.Motor[2].Drehzahl` |
| `clx` | Allen-Bradley ControlLogix, CompactLogix, Micro800 über EtherNet/IP (CIP) | libplctag (+ pycomm3 für die Tag-Liste); Tag-Namen wie `Program:Main.Druck` |
| `modbus` | Modbus TCP (Wago, Schneider, Beckhoff, Phoenix Contact, Umrichter, Energiezähler, Gateways …) | keine Zusatzbibliothek; `40001`, `30001`, `00001`, `10001` bzw. `HR0`, `IR0`, `C0`, `DI0` |
| `modbus_rtu` | Modbus RTU über RS-485/RS-232 (mehrere Geräte an einer Schnittstelle) | pymodbus, pyserial; Adressen wie `modbus` |
| `opcua` | OPC UA: Beckhoff, B&R, Codesys, Siemens, Omron, Rockwell (Gateway), Kepware … – Steuerungen vieler Hersteller | asyncua; NodeId wie `ns=4;s=MAIN.fTemperatur`; Auswahl aus dem Server |
| `slmp` | Mitsubishi MELSEC iQ-R, iQ-F, Q, L (SLMP/MC-Protokoll, Ethernet) | keine Zusatzbibliothek; `D100`, `M10`, `X1F`, `ZR1000` |
| `kvhostlink` | KEYENCE KV-8000/7000/5000/3000/Nano, KV-X (Host Link, Ethernet) | keine Zusatzbibliothek; `DM100`, `R1000`, `EM0`, `T10` |
| `toyopuc` | JTEKT TOYOPUC PC10G/PC10, PC3J, Nano 10GX (Computer Link, Ethernet) | keine Zusatzbibliothek; `D0100`, `M0010`, `P1-D0100` (hex) |
| `s5as511` | Siemens S5 über die PG-Schnittstelle (AS511, seriell, 20-mA-Adapter) | pyserial; `DB10.DW4`, `EW0`, `MW10`, `T5` |
| `logo` | Siemens LOGO! 0BA7 und 0BA8 (LOGO! 8, 8.FS4, 8.3, 8.4) | python-snap7; `VW10`, `V2.3`, `I1`, `Q2`, `M5`, `AI1`, `AM3` |
| `pccc` | Allen-Bradley MicroLogix 1100/1400, SLC 5/05 (EtherNet/IP, PCCC) | pycomm3; `N7:0`, `F8:2`, `B3:0/5`, `T4:0.ACC` |
| `ads` | Beckhoff TwinCAT 2/3 über ADS (AMS/TCP) | keine Zusatzbibliothek; `MAIN.fTemperatur`, `GVL.aWerte[3]`, `%MW10`; Auswahl aus der Symboltabelle |
| `fins` | Omron CJ, CS, CP, NJ/NX über FINS/TCP oder FINS/UDP | keine Zusatzbibliothek; `D100`, `W10`, `CIO0.05`, `E0_100` |
| `mqtt` | MQTT-Broker: Sensoren, IoT-Geräte, Node-RED, Steuerungen mit MQTT | paho-mqtt; Topic wie `halle1/temperatur`, Zahl in JSON `tele/sonoff/SENSOR|AM2301.Temperature`; Auswahl durch Mithören |

Weitere Treiber lassen sich **ohne Änderung des Programms** ergänzen: Eine Python-Datei im Ordner `treiber` des Datenordners genügt (siehe [Treiber entwickeln](Treiber-entwickeln)).

Das Programm besteht aus mehreren Dateien. Die Programmdateien (`plc_*.py` und das Paket `plc_treiber/`) liegen im Ordner `src`, die Anleitung mit ihren Bildern im Ordner `doc`; Sprachdateien, Icon, Logo, `plctag.dll` und die Build-Dateien liegen im Projektordner darüber. Beim Start aus dem Quelltext ist der Projektordner auch der Datenordner (Konfiguration, Aufzeichnungen, Logdatei).

| Datei | Aufgabe |
|----|----|
| `plc_config.py` | Konfigurationsprogramm: Projekt, Steuerungen und Treiber, Diagramme, Y-Achsen und Variablen festlegen. Speichert in eine JSON-Datei mit beliebigem Namen (Standard `plc_config.json`). |
| `plc_logger.py` | Startprogramm des Loggers: wählt anhand der Konfiguration bzw. der Parameter die Betriebsart (Oberfläche oder Headless). |
| `plc_gui.py` | Oberfläche des Loggers: Diagramme, Online-/Offline-Modus, Lineale, Status-LEDs. Wird von `plc_logger.py` geladen. |
| `plc_headless.py` | Betrieb ohne Oberfläche (nur Aufzeichnung, benötigt kein Qt). |
| `plc_recorder.py` | Aufzeichnungskern ohne Oberfläche: je Steuerung ein Lese-Thread (mit dem Leser ihres Treibers), ein Sammler-Thread für Zusammenführung, Formeln, Datenpuffer, CSV und Archiv. |
| `plc_treiber/` | Die Treiber: `base.py` (Schnittstelle), `__init__.py` (Verzeichnis, lädt eingebaute und eigene Treiber), `ui.py` (Einstellungsdialog der Verbindung), `s7.py`/`s7_symbols.py`/`s7_browser.py`, `tia.py`/`tia_io.py`/`tia_taglist.py`/`tia_browser.py`, `clx.py`/`plc_io.py`/`plc_taglist.py`/`plc_browser.py`, `modbus.py`, `modbus_rtu.py`, `opcua.py`/`opcua_browser.py`, `slmp.py`, `kvhostlink.py`, `toyopuc.py`, `fins.py` (gemeinsame Grundlage `word_common.py`), `s5as511.py`, `logo.py`, `pccc.py`, `ads.py`/`ads_browser.py`, `ringbuffer.py` (Ringpuffer für die zyklussynchrone Aufzeichnung) und `_vorlage.py` (Vorlage für eigene Treiber). |
| `plc_web.py`, `plc_webauth.py`, `plc_web_dialog.py` | Webserver (Flask) mit Chart.js-Seite zum Ansehen der Diagramme im Browser; HTTPS, Benutzer und Passwörter, Benutzerverwaltung im Konfigurationsprogramm. |
| `plc_report.py` | PDF-Berichte (Kennwerte, Verlauf, Ereignisse) je Schicht/Tag/Woche/Monat oder von Hand. |
| `plc_analysis.py`, `plc_analysis_dialog.py` | XY-Diagramm und Frequenzanalyse (FFT) im Logger. |
| `plc_csvjoin.py` | Aufzeichnungen (CSV/ZIP) lesen und aneinanderhängen. |
| `plc_svg.py` | SVG-Export eines Diagramms (unabhängig von Qt). |
| `plc_util.py` | Kleine Hilfsfunktionen (Formatierung, Achsenteilung, Datenreduktion). |
| `plc_db.py` | Aufzeichnung in SQLite, MariaDB, TimescaleDB/PostgreSQL, QuestDB, InfluxDB 3, VictoriaMetrics oder Prometheus (eigener Schreib-Thread). |
| `plc_db_dialog.py` | Lesemodus: Zeitraum aus der Datenbank wählen und im Logger anzeigen. |
| `plc_cleanup.py` | Aufräumen alter Aufzeichnungen (CSV/Archiv) nach Zeitraum oder Speicherplatz. |
| `plc_netscan.py`, `plc_netscan_dialog.py` | Netzwerk nach erreichbaren Steuerungen durchsuchen (Konfigurationsprogramm). |
| `plc_iocheck_start.py` | Startprogramm des IO-Checks als eigenes Programm (`PLCIOCheck.exe`). |
| `plc_events.py` | Trigger und Ereignisprotokoll (Auswertung, Datei, Quittierung). |
| `plc_event_viewer.py` | Ereignis-Viewer (Anzeigen und Quittieren); auch allein startbar. |
| `plc_trigger_dialog.py` | Trigger-Editor des Konfigurationsprogramms. |
| `plc_pid.py` | PID-Regler-Optimierung: Streckenmodell, Einstellregeln, Simulation (ohne Oberfläche). |
| `plc_pid_dialog.py` | Fenster der PID-Optimierung (Logger) und Einstellungen dazu (Konfigurationsprogramm). |
| `plc_i18n.py`, `sprachen/` | Sprachumschaltung und Sprachdateien (`de.txt` = Vorlage, `en.txt` = Englisch). |
| `plc_splash.py` | Startbild (Auswahl der Konfiguration, Lade-Anzeige). |
| `build_appimage.sh`, `build_macos.sh`, `tools/extract_tr.py` | Linux-AppImage und .deb-Paket bzw. macOS-App bauen; Sprachdateien nach Programmänderungen aktualisieren. |
| `plc_common.py` | Datenmodell und Konfigurationsdatei (JSON) (inkl. Übernahme der Konfigurationen der Einzelprogramme). Wird nicht direkt gestartet. |
| `build.bat`, `installer.iss`, `tools/make_icon.py`, `requirements.txt` | Erzeugung der Windows-Installationsdatei (siehe [Installationsdatei erstellen (Windows)](Installationsdatei-erstellen-Windows)). |
| `app.ico`, `logo.png` | Programm-Icon (Vorgabe, wenn in der Konfiguration nichts eingetragen ist; fließt auch in die `.exe`-Dateien und den Installer ein) und Herstellerlogo (Startbild, „Über …“). |
| `icons/`, `tools/make_program_icons.py` | Icons der einzelnen Programme (Logger, Konfiguration, IO-Check, Ereignisprotokoll, Headless) als `.ico` und `.png`; das Skript zeichnet sie neu (braucht Pillow). |
| `doc/` | Bedienungsanleitung (diese Datei) und ihre Bilder (`doc/images/`). |
| `plctag.dll` | libplctag für Windows (64 Bit), vom Treiber `clx` benötigt. |
| `plc_block_dialog.py` | Editor für Blöcke (Blocklesemodus), vom Konfigurationsprogramm geöffnet. |
| `plc_formula.py` | Auswertung der Formeln berechneter Variablen. Wird nicht direkt gestartet. |
| `plc_formula_dialog.py` | Editor für berechnete Variablen (vom Konfigurationsprogramm geöffnet). |
| `plc_branding.py` | Programm-Icon und Logo. Wird nicht direkt gestartet. |

Funktionsumfang:

- **Steuerungen verschiedener Hersteller in einer Aufzeichnung**, z. B. eine S7-1500 (symbolisch), eine S7-300 (PUT/GET), eine ControlLogix und einen Modbus-Energiezähler – mit gemeinsamer Zeitachse, gemeinsamen Diagrammen und Formeln über Steuerungsgrenzen hinweg
- **Erweiterbar** um eigene Treiber (Python-Datei in einen Ordner legen, fertig)
- Je Steuerung ein eigener Lese-Thread mit eigenem Abtastintervall; eine langsame oder ausgefallene Steuerung bremst die anderen nicht
- **Status-LEDs** für jede Verbindung (grau, gelb, grün, rot)
- Variablenauswahl direkt aus der Steuerung (TIA: Variablenliste der CPU, CLX: Tag-Liste) bzw. aus exportierten DB-Quellen (S7)
- Blocklesemodus: viele Werte mit einer Anfrage lesen (Array-Ausschnitte, zusammenhängende Adressbereiche)
- Konfigurationen der Einzelprogramme (S7, TIA, CLX) werden übernommen; ältere INI-Dateien einmalig umgewandelt
- Projektname und Konfigurationsdateien mit beliebigem Namen (Öffnen-Dialog)
- **Webserver** zum Ansehen der Diagramme im Browser (Tablet, Smartphone)
- **Headless-Betrieb** (ohne Diagramme, nur Aufzeichnung)
- CSV-Protokoll mit Zeitstempel in Millisekunden, Begrenzung der Dateigröße mit automatischer ZIP-Archivierung (Name/Jahr/Monat/Tag), Datenbank-Aufzeichnung mit Lesemodus (Zeitraum aus der Datenbank wählen und anzeigen)
- Berechnete Variablen aus Formeln (z. B. Mittelwert, Differenz, Integral)
- Trigger und Ereignisprotokoll mit Quittierung und eigenen Notizen; Trigger-Marken an der Zeitachse der Diagramme
- **Aufzeichnung per Trigger** mit Ringspeicher: Vor- und Nachlauf einstellbar, jede Aufnahme in einer eigenen CSV-Datei
- PID-Regler-Optimierung aus aufgezeichneten Sprungantworten
- **XY-Diagramm** und **Frequenzanalyse (FFT)**
- **PDF-Berichte** je Schicht, Tag, Woche oder Monat (automatisch) bzw. für einen Zeitbereich
- CSV-Dateien aneinanderhängen und als neue Datei speichern
- Webserver wahlweise mit **HTTPS und Anmeldung**
- Mehrere Diagramme, je Diagramm mehrere Y-Achsen; Seiten/Tabs, Raster-Anordnung
- Legende mit Livewerten, Online-/Offline-Modus mit Linealen, Balken für Aktualwerte
- Screenshots einzelner Diagramme als PNG oder SVG
- Sprachumschaltung (Deutsch, Englisch, eigene Sprachdateien)
- Demo-Modus mit simulierten Werten (ohne SPS)

---

[Installation und Start](Installation-und-Start) →
