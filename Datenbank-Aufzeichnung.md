# Datenbank-Aufzeichnung

Die Messwerte lassen sich **zusätzlich oder statt** der CSV-Datei in eine Datenbank schreiben – etwa zur Auswertung mit SQL oder zur Anzeige in Grafana. Die Einstellungen stehen im Konfigurationsprogramm im Reiter **Datenbank**; die CSV-Datei schaltet der Haken **CSV-Datei schreiben** im Reiter *Aufzeichnung* ein oder aus.

| Feld                            | Bedeutung                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Datenbank                       | *Keine*, *SQLite (Datei)*, *MariaDB / MySQL*, *TimescaleDB / PostgreSQL*, *QuestDB*, *InfluxDB 3 Core*, *VictoriaMetrics* oder *Prometheus (Remote Write)*.                                                                                                                                                                                                                                                                                                       |
| Server / Port                   | Rechnername oder IP-Adresse des Datenbankservers; Port *Standard* = 3306 (MariaDB), 5432 (PostgreSQL/TimescaleDB), 9000 (QuestDB), 8181 (InfluxDB 3) 8428 (VictoriaMetrics) bzw. 9090 (Prometheus). Bei QuestDB, InfluxDB, VictoriaMetrics und Prometheus darf hier auch eine vollständige URL stehen, z. B. `https://server:8181` (verschlüsselt; der Port im Feld gilt dann nicht).                                                                             |
| Datenbankname                   | Name der Datenbank auf dem Server. MariaDB/PostgreSQL: sie muss bereits existieren, die Tabelle legt das Programm selbst an. InfluxDB 3: wird bei Bedarf angelegt. Bei QuestDB, VictoriaMetrics und Prometheus ohne Bedeutung (eine Datenbank je Server).                                                                                                                                                                                                         |
| Benutzer / Passwort             | Zugangsdaten. Der Benutzer braucht die Rechte CREATE (beim ersten Start) und INSERT. Das Passwort steht im Klartext in der Konfigurationsdatei. QuestDB, InfluxDB, VictoriaMetrics und Prometheus: Benutzer und Passwort werden per HTTP-Basic-Anmeldung gesendet; **ohne Benutzer gilt das Passwort als Token** (InfluxDB 3: Token `apiv3_…`, QuestDB Enterprise, VictoriaMetrics hinter *vmauth*, Prometheus hinter einem Proxy); beides leer = ohne Anmeldung. |
| SQLite-Datei                    | Dateiname der SQLite-Datenbank; ein relativer Pfad gilt im Datenordner des Programms.                                                                                                                                                                                                                                                                                                                                                                             |
| Tabelle                         | Name der Tabelle (Standard `messwerte`; Buchstaben, Ziffern, `_`). VictoriaMetrics und Prometheus: die Metrik heißt *Tabelle* + `_wert`, also `messwerte_wert`.                                                                                                                                                                                                                                                                                                   |
| Nur Änderungen schreiben        | Ein Wert wird nur geschrieben, wenn er sich geändert hat, spätestens aber jede Minute. Spart bei langsam veränderlichen Werten viel Platz.                                                                                                                                                                                                                                                                                                                        |
| Löschen nach, Höchstens belegen | Alte Werte automatisch löschen (siehe [Alte Aufzeichnungen aufräumen](CSV-Dateien#alte-aufzeichnungen-aufräumen)): nach *n Tagen* (SQLite, MariaDB, PostgreSQL/TimescaleDB, QuestDB) bzw. wenn die Werte mehr als *n MB* belegen (nur SQLite).                                                                                                                                                                                                                                                  |
| Datenbank testen                | Verbindet sich, legt die Tabelle an und meldet das Ergebnis.                                                                                                                                                                                                                                                                                                                                                                                                      |

**Tabellenaufbau** (eine Zeile je Wert, „schmales“ Format):

| Spalte     | Typ                                                                                                           | Inhalt                                                                        |
|------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| `zeit`     | SQLite: Text, MariaDB: `DATETIME(3)`, PostgreSQL: `TIMESTAMPTZ`, QuestDB: `TIMESTAMP` (Zeitachse der Tabelle) | Zeitpunkt der Messung in **UTC** mit Millisekunden                            |
| `projekt`  | Text (QuestDB: `SYMBOL`)                                                                                      | Projektname aus der Konfiguration (mehrere Logger können eine Tabelle teilen) |
| `variable` | Text (QuestDB: `SYMBOL`)                                                                                      | Name der Variable                                                             |
| `wert`     | Gleitkommazahl                                                                                                | Messwert (BOOL als 0/1)                                                       |

Ungültige Werte (z. B. während eines Verbindungsausfalls) werden nicht geschrieben. Ein Index über `variable, zeit` beschleunigt Abfragen einzelner Variablen. Bei **TimescaleDB** wird die Tabelle automatisch zur *Hypertable* (zeitlich partitioniert); ist die Erweiterung nicht installiert, entsteht eine normale PostgreSQL-Tabelle und die Statuszeile meldet das.

**QuestDB** wird über die HTTP-Schnittstelle angesprochen (Standardport 9000, derselbe Port wie die Web-Konsole): die Werte gehen im *InfluxDB Line Protocol* an `/write`, Abfragen im Lesemodus an `/exp`. Die Tabelle wird nach Tagen partitioniert angelegt; ab QuestDB 7.3 mit Deduplizierung über `zeit, projekt, variable` – ein nach einer Störung erneut gesendeter Stapel ergibt so keine doppelten Zeilen (ältere Versionen: ohne Deduplizierung, die Statuszeile meldet das). Ein leerer Projektname wird als `NULL` gespeichert.

**InfluxDB 3** (Core oder Enterprise) wird ebenfalls über HTTP angesprochen (Standardport 8181): Werte im Line Protocol an `/api/v3/write_lp`, Abfragen mit SQL an `/api/v3/query_sql`. Datenbank und Tabelle legt das Programm an (Tags `projekt` und `variable`, Feld `wert`); die Zeitspalte heißt in InfluxDB `time` statt `zeit`. Gleiche Variable und gleicher Zeitpunkt überschreiben sich, doppelte Zeilen entstehen also nicht. Ist die Anmeldung eingeschaltet (Standard bei InfluxDB 3), den Token (`influxdb3 create token --admin`) ins Feld *Passwort* eintragen und *Benutzer* leer lassen.

**VictoriaMetrics** speichert keine Tabellen, sondern Zeitreihen: Jede Variable wird eine Serie der Metrik `messwerte_wert` mit den Labels `projekt` und `variable`. Geschrieben wird im Line Protocol an `/write`, gelesen über die Prometheus-Schnittstelle (Lesemodus: Rohdaten über `/api/v1/export`, Mittelwerte über `/api/v1/query_range`). VictoriaMetrics speichert Zeitstempel mit Millisekunden und behält Daten standardmäßig nur einen Monat (Startparameter `-retentionPeriod`).

**Prometheus** speichert wie VictoriaMetrics Zeitreihen (Metrik `messwerte_wert`, Labels `projekt` und `variable`). Geschrieben wird per **Remote Write** (`/api/v1/write`, Protobuf mit Snappy-Kompression, ohne Zusatzbibliothek); Prometheus muss dafür mit `--web.enable-remote-write-receiver` gestartet sein, sonst meldet die Statuszeile „Remote Write ist nicht eingeschaltet“. Gelesen wird über die HTTP-Schnittstelle (Lesemodus: Rohdaten stundenweise über `/api/v1/query`, Mittelwerte über `/api/v1/query_range`; erster und letzter Zeitpunkt in der Übersicht sind auf etwa 1/2000 des Aufbewahrungszeitraums genau). Prometheus nimmt Werte je Serie nur in zeitlicher Reihenfolge und höchstens etwa eine Stunde alt an. Ältere Werte (z. B. nach einem langen Ausfall nachgetragen) lehnt es ab; der Logger verwirft solche Stapel, meldet sie („… Werte abgelehnt“) und zählt sie im Tooltip der Datenbank-LED. Abhilfe: in der Prometheus-Konfiguration `storage: tsdb: out_of_order_time_window: 1d`. Die Aufbewahrungsdauer stellt der Startparameter `--storage.tsdb.retention.time` ein (Standard 15 Tage).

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

-- Minutenmittel (QuestDB)
SELECT zeit, avg(wert) FROM messwerte WHERE variable = 'Temperatur' SAMPLE BY 1m;

-- Letzter Wert je Variable (QuestDB)
SELECT * FROM messwerte LATEST ON zeit PARTITION BY variable;

-- Minutenmittel (InfluxDB 3)
SELECT date_bin(INTERVAL '1 minute', time) AS minute, avg(wert) FROM messwerte
 WHERE variable = 'Temperatur' AND time > now() - INTERVAL '1 hour' GROUP BY 1 ORDER BY 1;
```

Für VictoriaMetrics und Prometheus (PromQL, z. B. in Grafana):

``` text
messwerte_wert{variable="Temperatur"}                          # Verlauf
avg_over_time(messwerte_wert{variable="Temperatur"}[1m])       # Minutenmittel
last_over_time(messwerte_wert{projekt="Anlage 1"}[1h])         # letzter Wert je Variable
```

**Betrieb:**

- Geschrieben wird in einem eigenen Thread etwa einmal pro Sekunde in Stapeln; die Anzeige und das Lesen aus der Steuerung werden dadurch nicht gebremst.
- In der Statusleiste (und im Webserver) zeigt eine eigene **LED „Datenbank“** den Zustand; der Tooltip nennt die Zahl der geschriebenen Werte.
- Ist die Datenbank nicht erreichbar, bleiben die Werte im Speicher (bis etwa 2 Millionen Werte) und werden nach dem erneuten Verbinden nachgetragen. Beim Beenden noch nicht geschriebene Werte meldet die Statuszeile.
- **Treiber:** SQLite ist in Python enthalten. MariaDB braucht `PyMySQL`, TimescaleDB/PostgreSQL `psycopg` (`pip install PyMySQL "psycopg[binary]"`); in der Installationsdatei sind beide enthalten. QuestDB, InfluxDB 3, VictoriaMetrics und Prometheus brauchen keine Bibliothek.
- Für Grafana: Datenquelle *MySQL* bzw. *PostgreSQL* anlegen (QuestDB: Plugin *QuestDB* oder *PostgreSQL* auf Port 8812; InfluxDB 3: *InfluxDB* mit Abfragesprache *SQL*; VictoriaMetrics und Prometheus: *Prometheus*); die Zeitspalte ist `zeit` (InfluxDB: `time`, UTC).
- **Testumgebung:** Im Ordner `docker` startet `docker compose up -d` TimescaleDB, QuestDB, InfluxDB 3 Core, VictoriaMetrics, Prometheus und Grafana mit fertig eingerichteten Datenquellen (Zugangsdaten in `docker/.env`). SQLite-Dateien lassen sich mit dem SQLite-Plugin von Grafana lesen.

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
