# Datenbank (SQLite, MariaDB, TimescaleDB)

Die Messwerte lassen sich **zusätzlich oder statt** der CSV-Datei in eine Datenbank schreiben – etwa zur Auswertung mit SQL oder zur Anzeige in Grafana. Die Einstellungen stehen im Konfigurationsprogramm im Reiter **Datenbank**; die CSV-Datei schaltet der Haken **CSV-Datei schreiben** im Reiter *Aufzeichnung* ein oder aus.

| Feld                     | Bedeutung                                                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Datenbank                | *Keine*, *SQLite (Datei)*, *MariaDB / MySQL* oder *TimescaleDB / PostgreSQL*.                                                                   |
| Server / Port            | Rechnername oder IP-Adresse des Datenbankservers; Port *Standard* = 3306 (MariaDB) bzw. 5432 (PostgreSQL/TimescaleDB).                          |
| Datenbankname            | Name der Datenbank auf dem Server. Sie muss bereits existieren; die Tabelle legt das Programm selbst an.                                        |
| Benutzer / Passwort      | Zugangsdaten. Der Benutzer braucht die Rechte CREATE (beim ersten Start) und INSERT. Das Passwort steht im Klartext in der Konfigurationsdatei. |
| SQLite-Datei             | Dateiname der SQLite-Datenbank; ein relativer Pfad gilt im Datenordner des Programms.                                                           |
| Tabelle                  | Name der Tabelle (Standard `messwerte`; Buchstaben, Ziffern, `_`).                                                                              |
| Nur Änderungen schreiben | Ein Wert wird nur geschrieben, wenn er sich geändert hat, spätestens aber jede Minute. Spart bei langsam veränderlichen Werten viel Platz.      |
| Datenbank testen         | Verbindet sich, legt die Tabelle an und meldet das Ergebnis.                                                                                    |

**Tabellenaufbau** (eine Zeile je Wert, „schmales“ Format):

| Spalte     | Typ                                                             | Inhalt                                                                        |
|------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------|
| `zeit`     | SQLite: Text, MariaDB: `DATETIME(3)`, PostgreSQL: `TIMESTAMPTZ` | Zeitpunkt der Messung in **UTC** mit Millisekunden                            |
| `projekt`  | Text                                                            | Projektname aus der Konfiguration (mehrere Logger können eine Tabelle teilen) |
| `variable` | Text                                                            | Name der Variable                                                             |
| `wert`     | Gleitkommazahl                                                  | Messwert (BOOL als 0/1)                                                       |

Ungültige Werte (z. B. während eines Verbindungsausfalls) werden nicht geschrieben. Ein Index über `variable, zeit` beschleunigt Abfragen einzelner Variablen. Bei **TimescaleDB** wird die Tabelle automatisch zur *Hypertable* (zeitlich partitioniert); ist die Erweiterung nicht installiert, entsteht eine normale PostgreSQL-Tabelle und die Statuszeile meldet das.

Beispielabfragen:

``` sql
-- Verlauf einer Variable der letzten Stunde (PostgreSQL/TimescaleDB)
SELECT zeit, wert FROM messwerte
 WHERE variable = 'Temperatur' AND zeit > now() - interval '1 hour' ORDER BY zeit;

-- Minutenmittel (TimescaleDB)
SELECT time_bucket('1 minute', zeit) AS minute, avg(wert)
  FROM messwerte WHERE variable = 'Temperatur' GROUP BY minute ORDER BY minute;

-- Letzte Werte aller Variablen (MariaDB / SQLite)
SELECT variable, MAX(zeit) FROM messwerte GROUP BY variable;
```

**Betrieb:**

- Geschrieben wird in einem eigenen Thread etwa einmal pro Sekunde in Stapeln; die Anzeige und das Lesen aus der Steuerung werden dadurch nicht gebremst.
- In der Statusleiste (und im Webserver) zeigt eine eigene **LED „Datenbank“** den Zustand; der Tooltip nennt die Zahl der geschriebenen Werte.
- Ist die Datenbank nicht erreichbar, bleiben die Werte im Speicher (bis etwa 2 Millionen Werte) und werden nach dem erneuten Verbinden nachgetragen. Beim Beenden noch nicht geschriebene Werte meldet die Statuszeile.
- **Treiber:** SQLite ist in Python enthalten. MariaDB braucht `PyMySQL`, TimescaleDB/PostgreSQL `psycopg` (`pip install PyMySQL "psycopg[binary]"`); in der Installationsdatei sind beide enthalten.
- Für Grafana: Datenquelle *MySQL* bzw. *PostgreSQL* anlegen; die Zeitspalte ist `zeit` (UTC). SQLite-Dateien lassen sich mit dem SQLite-Plugin von Grafana lesen.

## Lesemodus: Aufzeichnungen aus der Datenbank anzeigen

Im Logger lädt **Datei › Aus Datenbank laden …** (`Strg+D`) einen frei wählbaren Zeitraum aus der Datenbank und zeigt ihn im **Offline-Modus** an – mit Linealen, Wertetabelle, Screenshots und PID-Optimierung wie bei einer geladenen CSV-Datei. Gelesen wird aus der Datenbank der geladenen Konfiguration; die Datenbank wird nur gelesen, eine laufende Aufzeichnung (auch eines anderen Loggers) kann dabei weiterschreiben.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/datenbank.png" class="align-center" style="width:85.0%" alt="images/datenbank.png" />
<figcaption>Dialog „Aus Datenbank laden“: Variablen, Zeitraum und Auflösung wählen.</figcaption>
</figure>

| Bereich                                    | Bedeutung                                                                                                                                                                                                                                                                                                                                     |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Datenbank                                  | Zeigt die Quelle. **SQLite-Datei wählen …** liest stattdessen eine beliebige SQLite-Datei (z. B. eine Kopie von einem anderen Rechner); **Datenbank der Konfiguration** kehrt zurück.                                                                                                                                                         |
| Projekt                                    | Projektname, unter dem die Werte gespeichert wurden (Vorgabe: Projekt der Konfiguration). *(alle Projekte)* fasst gleichnamige Variablen aller Projekte zusammen.                                                                                                                                                                             |
| Variablen                                  | Alle Variablen in der Datenbank mit erstem und letztem Zeitpunkt und Anzahl der Werte. Angehakt sind zunächst die Variablen der aktuellen Konfiguration. **Alle**, **Keine**, **Wie Konfiguration** und das Filterfeld helfen bei vielen Variablen.                                                                                           |
| Zeitraum                                   | **Von** / **Bis** (Ortszeit) mit Kalender, oder per Knopf: *Letzte Stunde*, *Letzte 24 h*, *Letzte 7 Tage*, *Letzte 30 Tage* (jeweils bis zum letzten gespeicherten Wert der gewählten Variablen), *Heute*, *Gestern*, *Alles*.                                                                                                               |
| Auflösung                                  | *Automatisch*: Rohdaten, solange es höchstens 20 000 Punkte je Variable sind, sonst Mittelwerte in einem passenden Raster (1 s, 2 s, 5 s … 1 Tag). *Rohdaten*: jeder gespeicherte Wert. *Mittelwert je 1 s … je Tag*: feste Raster. Die Mittelwerte berechnet die Datenbank selbst – auch Monate an Daten lassen sich so schnell überblicken. |
| Fehlende Werte mit dem letzten Wert füllen | Für Aufzeichnungen mit **Nur Änderungen schreiben** (dort voreingestellt): Ein fehlender Wert bedeutet „unverändert“, die Kurve läuft durchgehend. Ohne Haken erscheinen Lücken.                                                                                                                                                              |
| Werte zählen                               | Ermittelt die genaue Zahl der Werte im Zeitraum (darüber steht eine Schätzung aus der Variablenliste).                                                                                                                                                                                                                                        |

**Laden und anzeigen** liest die Werte im Hintergrund; der Fortschritt steht unten im Fenster, **Abbrechen** beendet das Lesen. Danach wechselt der Logger in den Offline-Modus. Farben, Diagramme und Achsen kommen aus der Konfiguration; Variablen, die dort fehlen, erscheinen im ersten Diagramm. Die Statuszeile nennt Quelle, Zeitraum und Auflösung. Eine laufende Aufzeichnung wird beim Laden beendet (wie beim Laden einer CSV-Datei); mit **▶ Start** beginnt eine neue.

Hinweise:

- Zeitstempel stehen in der Datenbank in UTC; angezeigt wird in Ortszeit.
- Beim Mittelwert liegt der Zeitstempel in der Mitte des Rasters (z. B. 10:00:30 für 10:00:00 bis 10:00:59). Minimum und Maximum innerhalb eines Rasters sind nicht zu sehen – für kurze Spitzen Rohdaten oder ein feineres Raster wählen.
- Zum Schutz des Speichers liest der Logger höchstens 20 Millionen Werte auf einmal; darüber erscheint ein Hinweis, einen kürzeren Zeitraum oder Mittelwerte zu wählen.
- Bei MariaDB und PostgreSQL braucht der Benutzer nur das Recht SELECT.

---

← [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung) · [Trigger und Ereignisprotokoll](Trigger-und-Ereignisprotokoll) →
