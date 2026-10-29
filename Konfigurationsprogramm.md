# Konfigurationsprogramm (`plc_config.py`)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_gesamt.png" class="align-center" style="width:90.0%" alt="images/config_gesamt.png" />
<figcaption>Das Konfigurationsprogramm: Reiter oben, Zuordnungsbaum links, Variablentabelle rechts.</figcaption>
</figure>

## Projekt, Steuerungen und Einstellungen

Der obere Fensterbereich ist in mehrere Reiter gegliedert.

**Reiter „Projekt & Steuerungen“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_projekt_steuerungen.png" class="align-center" style="width:80.0%" alt="images/config_projekt_steuerungen.png" />
<figcaption>Reiter „Projekt &amp; Steuerungen“.</figcaption>
</figure>

<table>
<colgroup>
<col style="width: 30%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th>Feld</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Projektname</td>
<td>Frei wählbarer Name des Projekts. Er erscheint in den Fenstertiteln, im Webserver und im Log.</td>
</tr>
<tr class="even">
<td><p>Steuerungen (Tabelle)</p></td>
<td><p>Eine Zeile je Steuerung mit den Spalten:</p>
<ul>
<li><strong>Name</strong> – eindeutig, auch für die Status-LED.</li>
<li><strong>Treiber</strong> – Auswahl aus allen geladenen Treibern (<code>s7</code>, <code>tia</code>, <code>logo</code>, <code>clx</code>, <code>pccc</code>, <code>modbus</code>, <code>opcua</code>, <code>ads</code>, <code>fins</code> … und eigene). Beim Wechsel des Treibers werden die Verbindungsparameter auf dessen Standardwerte gesetzt; die IP-Adresse bleibt erhalten. Die Typlisten der Variablen dieser Steuerung passen sich an.</li>
<li><strong>Verbindung</strong> – Kurzbeschreibung der Verbindung, z. B. <code>192.168.0.1, Rack 0/Slot 1</code> oder <code>192.168.0.10:502, Unit 1</code>.</li>
<li><strong>…</strong> – öffnet den <strong>Einstellungsdialog</strong> der Verbindung (siehe unten). Doppelklick auf <em>Verbindung</em> hat dieselbe Wirkung.</li>
<li><strong>Intervall</strong> – Zeit zwischen zwei Messungen dieser Steuerung, 10 bis 60000 ms.</li>
<li><strong>Aktiv</strong> – abgeschaltete Steuerungen werden nicht gelesen.</li>
</ul>
<p>Mit <strong>+ Steuerung</strong> und <strong>Steuerung entfernen</strong> ändern Sie die Liste; beim Entfernen wandern deren Variablen und Blöcke zur ersten Steuerung.</p>
<p><strong>Netzwerk durchsuchen …</strong> findet erreichbare Steuerungen: Im <em>Bereich</em> (Vorschlag: das eigene Netz, z. B. <code>192.168.0.0/24</code>; auch <code>192.168.0.10-50</code> oder einzelne Adressen, durch Komma getrennt) fragt die Suche per Rundruf nach EtherNet/IP-Geräten und versucht Verbindungen auf die Ports von S7 (102), Modbus (502), EtherNet/IP (44818), OPC UA (4840), ADS (48898), FINS (9600), SLMP (5007) und Keyence (8501). Mit <em>Gerätekennung lesen</em> zeigt sie bei S7-CPUs Baugruppe, Bestellnummer, Station und Steckplatz, bei EtherNet/IP-Geräten Produktname, Hersteller und Seriennummer. Jeder Treffer bekommt einen Treibervorschlag (S7-1200/1500: <code>tia</code>, übrige S7: <code>s7</code> mit dem gefundenen Steckplatz, Logix: <code>clx</code>, OPC UA mit Endpunkt, ADS mit AMS-Net-ID <em>IP</em>.1.1 …); angehakte Treffer übernimmt <strong>Als Steuerung übernehmen</strong> mit ihrer Adresse. Schon konfigurierte Adressen sind gekennzeichnet und nicht vorgewählt. Geräte hinter Routern werden nur gefunden, wenn ihr Bereich angegeben ist; eine Firewall kann Ports sperren.</p></td>
</tr>
</tbody>
</table>

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/netzwerksuche.png" class="align-center" style="width:95.0%" alt="images/netzwerksuche.png" />
<figcaption>Netzwerk durchsuchen: gefundene Steuerungen mit Kennung und Treibervorschlag; die schon konfigurierte Adresse ist nicht vorgewählt.</figcaption>
</figure>

**Einstellungsdialog der Verbindung.** Der Dialog wird aus den Parametern des Treibers aufgebaut (Textfelder, Zahlen, Auswahllisten, Passwortfelder). Selten benötigte Parameter stehen im Bereich *Erweitert*. Unten zeigt der Dialog, ob die benötigte Bibliothek installiert ist (✓ bzw. ✗ mit Fehlermeldung). Beim **OK** prüft der Treiber die Eingaben (z. B. leere IP-Adresse). Die Parameter der eingebauten Treiber sind im Kapitel [Steuerungen und Treiber](Steuerungen-und-Treiber) beschrieben.

Jede Steuerung wird im Logger von einem **eigenen Thread** gelesen. Das Intervall gilt je Steuerung; eine langsame oder ausgefallene Steuerung bremst die anderen nicht. Die Messwerte aller Steuerungen – gleich welchen Treibers – werden in einer gemeinsamen CSV-Datei zusammengeführt (eine Spalte je Variable).

**Menü „Treiber“**

- **Installierte Treiber …** – Übersicht aller geladenen Treiber mit Kürzel, Name, benötigter Bibliothek und deren Zustand; darunter Treiber, die nicht geladen werden konnten (mit Fehlermeldung), und der Ordner für eigene Treiber.
- **Ordner für eigene Treiber öffnen …** – legt den Ordner `treiber` im Datenordner an (falls nötig), kopiert die Vorlage `_vorlage.py` hinein und öffnet ihn im Dateimanager (siehe [Treiber entwickeln](Treiber-entwickeln)).

**Reiter „Aufzeichnung“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_aufzeichnung.png" class="align-center" style="width:80.0%" alt="images/config_aufzeichnung.png" />
<figcaption>Reiter „Aufzeichnung“.</figcaption>
</figure>

| Feld                            | Bedeutung                                                                                                                                                                                                                                                                                                                                          |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CSV-Datei schreiben             | Schaltet die CSV-Datei ein oder aus (z. B. aus, wenn nur in eine Datenbank aufgezeichnet werden soll; siehe [Datenbank-Aufzeichnung](Datenbank-Aufzeichnung)).                                                                                                                                                                                                 |
| CSV-Ordner                      | Zielordner für die Protokolldateien. Ein relativer Pfad bezieht sich auf den Programmordner.                                                                                                                                                                                                                                                       |
| CSV-Name                        | Name der Aufzeichnung. Er ist Präfix der Dateinamen und Name des Archiv-Unterordners (Standard: `log`). Die Zeichen `\ / : * ? " < > |` sind nicht erlaubt.                                                                                                                                                                                        |
| Max. Datensätze je Datei        | Obergrenze für die Anzahl der Datensätze (Zeilen) je CSV-Datei. `0` = unbegrenzt. Ist die Zahl erreicht, wird die Datei gepackt und archiviert (siehe [Dateigröße begrenzen und archivieren](CSV-Dateien#dateigröße-begrenzen-und-archivieren)).                                                                                                                                        |
| Archiv-Ordner                   | Basisordner des Archivs (Standard: `archiv`). Ein relativer Pfad bezieht sich auf den Programmordner.                                                                                                                                                                                                                                              |
| Beim Beenden archivieren        | Ist das Häkchen gesetzt (Standard), wird beim Beenden des Loggers auch die aktuelle, noch nicht volle CSV-Datei gepackt und archiviert.                                                                                                                                                                                                            |
| Löschen nach, Höchstens belegen | Aufräumen alter Aufzeichnungen dieses Loggers (CSV-Dateien und Archiv-ZIPs): Dateien, deren letzte Änderung mehr als *n Tage* zurückliegt, werden gelöscht; belegen alle zusammen mehr als *n MB*, werden die ältesten gelöscht, bis die Grenze eingehalten ist. *nie*/*unbegrenzt* (0) = aus. Siehe [Alte Aufzeichnungen aufräumen](CSV-Dateien#alte-aufzeichnungen-aufräumen). |
| Aufzeichnung                    | *Dauernd* (Standard) oder *Per Trigger mit Vor- und Nachlauf*: dann wird nur gespeichert, wenn die Startbedingung erfüllt ist (siehe [Aufzeichnung per Trigger (Vor- und Nachlauf)](Aufzeichnung-per-Trigger-Vor--und-Nachlauf)).                                                                                                                                       |
| Startbedingung                  | Bedingung wie bei Triggern, z. B. `{Druck} > 5 or {Störung} == 1`; **…** öffnet den Formeleditor.                                                                                                                                                                                                                                                  |
| Vorlauf, Nachlauf, max.         | Sekunden vor dem Trigger (Ringspeicher), nach dem Ende der Bedingung, und die Höchstdauer einer Aufnahme (*unbegrenzt* = 0).                                                                                                                                                                                                                       |

**Reiter „Anzeige“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_anzeige.png" class="align-center" style="width:80.0%" alt="images/config_anzeige.png" />
<figcaption>Reiter „Anzeige“.</figcaption>
</figure>

| Feld                            | Bedeutung                                                                                                                                                                                                                                                                                                                                                                                                                   |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Anzeigefenster (online)         | Breite des sichtbaren Zeitfensters im Online-Modus in Sekunden.                                                                                                                                                                                                                                                                                                                                                             |
| Standard-Anordnung der Seiten   | Anordnung beim Start: *Untereinander*, *Nebeneinander* oder *Tabs*.                                                                                                                                                                                                                                                                                                                                                         |
| Diagramme auf einer Seite       | *Automatisch* (wie die Standard-Anordnung), *Untereinander*, *Nebeneinander* oder *Raster (Grid)*.                                                                                                                                                                                                                                                                                                                          |
| Raster-Spalten                  | Spaltenzahl bei *Raster*; *automatisch* wählt sie aus der Diagrammzahl.                                                                                                                                                                                                                                                                                                                                                     |
| Balken für Aktualwerte anzeigen | Schaltet die schmalen Balken neben den Diagrammen standardmäßig ein.                                                                                                                                                                                                                                                                                                                                                        |
| Balkenbreite                    | Breite eines Balkens in Pixeln (4 … 40, Vorgabe 14).                                                                                                                                                                                                                                                                                                                                                                        |
| Logo                            | Bilddatei, z. B. das Firmenlogo. Sie erscheint im Logger rechts oben in der Menüleiste (28 Pixel hoch), auf den Webseiten (Diagramme, Prozessbild, Anmeldung) und im Kopf der PDF-Berichte und IO-Check-Protokolle. PNG und JPG gehen überall, SVG nur im Logger und auf den Webseiten. Ein relativer Pfad bezieht sich auf den Programmordner. **Leer = mitgeliefertes Herstellerlogo** (`logo.png`), **„-“ = kein Logo.** |
| Kundenlogo                      | Zweites Logo (z. B. des Kunden bzw. der Anlage), erscheint an denselben Stellen links neben dem Logo bzw. im PDF links oben. Leer = kein Kundenlogo.                                                                                                                                                                                                                                                                        |
| Programm-Icon                   | Icon für Fenster und Taskleiste des Loggers und des Ereignisprotokolls (PNG, ICO oder SVG). Ohne Angabe gilt das Icon des Programms (Ordner `icons`, sonst `app.ico`). Das Konfigurationsprogramm und der IO-Check behalten ihr eigenes Icon.                                                                                                                                                                               |

**Reiter „Datenbank“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_datenbank.png" class="align-center" style="width:80.0%" alt="images/config_datenbank.png" />
<figcaption>Reiter „Datenbank“.</figcaption>
</figure>

Auswahl und Zugangsdaten einer Datenbank, in die zusätzlich oder statt der CSV-Datei aufgezeichnet wird (SQLite, MariaDB/MySQL, TimescaleDB/PostgreSQL, QuestDB, InfluxDB 3, VictoriaMetrics, Prometheus), mit dem Knopf **Datenbank testen**. Einzelheiten im Kapitel [Datenbank-Aufzeichnung](Datenbank-Aufzeichnung).

**Reiter „Trigger & Ereignisse“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_trigger_ereignis.png" class="align-center" style="width:80.0%" alt="images/config_trigger_ereignis.png" />
<figcaption>Reiter „Trigger &amp; Ereignisse“.</figcaption>
</figure>

Zeigt die Zahl der angelegten Trigger. **Trigger bearbeiten …** öffnet den Trigger-Editor, **Ereignisprotokoll anzeigen …** den Ereignis-Viewer, und unter *Ereignisdatei* lässt sich der Speicherort des Ereignisprotokolls wählen (leer = neben der CSV-Datei). Einzelheiten im Kapitel [Trigger und Ereignisprotokoll](Trigger-und-Ereignisprotokoll).

**Reiter „Berichte (PDF)“**

| Feld                              | Bedeutung                                                                                                                    |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| PDF-Bericht automatisch erstellen | Am Ende jedes Zeitraums schreibt der Logger einen Bericht (auch im Headless-Betrieb); beim Stoppen entsteht ein Teilbericht. |
| Zeitraum                          | *Schicht*, *Tag*, *Woche* (ab Montag) oder *Monat*.                                                                          |
| Schichtbeginne                    | Uhrzeiten, durch Komma getrennt, z. B. `06:00,14:00,22:00`.                                                                  |
| Tagesbeginn                       | Uhrzeit, zu der Tag, Woche und Monat beginnen (z. B. `06:00` für einen Produktionstag).                                      |
| Ordner                            | Zielordner (Standard `berichte` im Datenordner).                                                                             |

Einzelheiten im Kapitel [PDF-Berichte](PDF-Berichte).

**Reiter „Webserver & Headless“**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_web_headless.png" class="align-center" style="width:80.0%" alt="images/config_web_headless.png" />
<figcaption>Reiter „Webserver &amp; Headless“.</figcaption>
</figure>

| Feld                         | Bedeutung                                                                                                                                                             |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Webserver starten            | Startet mit dem Logger einen Webserver (siehe [Webserver (Diagramme im Browser)](Webserver-Diagramme-im-Browser)).                                                                        |
| Adresse (Host) / Port        | `0.0.0.0` macht den Server im ganzen Netzwerk erreichbar, `127.0.0.1` nur auf dem eigenen Rechner. Standard-Port: 8080.                                               |
| Zugriffscode                 | Optional. Ist ein Code gesetzt, muss er beim Aufruf mit `?token=CODE` angegeben werden.                                                                               |
| Aktualisierung im Browser    | Wie oft die Browserseite neue Daten abholt (200 bis 60000 ms).                                                                                                        |
| Headless-Modus               | Der Logger startet ohne Oberfläche und zeichnet nur auf (siehe [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung)).                                                     |
| Headless-Logger              | **Laufende Logger …** zeigt die laufenden Headless-Logger an und beendet sie auf Wunsch sauber; daneben steht, wie viele laufen.                                      |
| HTTPS (verschlüsselt)        | Verschlüsselte Verbindung. Ohne eigenes Zertifikat erzeugt das Programm einmalig ein selbstsigniertes (Ordner `web_tls`).                                             |
| Zertifikat / Schlüssel (PEM) | Optional eigenes Zertifikat und Schlüssel (z. B. von der Firmen-CA).                                                                                                  |
| Anmeldung                    | **Benutzer …** legt Benutzer mit Passwort an (gespeichert wird nur ein Hash). Ohne Benutzer ist keine Anmeldung nötig. Siehe [HTTPS und Anmeldung](Webserver-Diagramme-im-Browser#https-und-anmeldung). |

## Aufbau: Diagramme, Y-Achsen und Variablen

Die Anzeige ist hierarchisch aufgebaut:

``` text
Diagramm
├── Y-Achse 1 (links)
│   ├── Variable A
│   └── Variable B
└── Y-Achse 2 (rechts)
    └── Variable C
```

- Jedes **Diagramm** erscheint im Logger als eigenes, verschiebbares Fenster.
- Jedes Diagramm hat mindestens eine **Y-Achse**. Die erste Achse liegt links, alle weiteren liegen rechts. Jede Achse skaliert unabhängig.
- Jede **Variable** gehört zu genau einer Y-Achse eines Diagramms.

Der Baum auf der linken Seite zeigt diese Struktur. Darunter befinden sich die Schaltflächen:

| Schaltfläche   | Wirkung                                                                                                                                                                                                                                                          |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **+ Diagramm** | Legt ein neues Diagramm mit einer Y-Achse an.                                                                                                                                                                                                                    |
| **+ Y-Achse**  | Fügt dem ausgewählten Diagramm (bzw. dem Diagramm der Auswahl) eine weitere Y-Achse hinzu.                                                                                                                                                                       |
| **Entfernen**  | Entfernt das ausgewählte Diagramm, die ausgewählte Y-Achse oder die ausgewählte Variable. Betroffene Variablen wandern dabei auf die erste Achse bzw. das erste Diagramm. Das letzte Diagramm und die letzte Achse eines Diagramms können nicht entfernt werden. |

## Eigenschaften von Diagramm und Y-Achse

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_eigenschaften.png" class="align-center" style="width:90.0%" alt="images/config_eigenschaften.png" />
<figcaption>Eigenschaften des gewählten Diagramms bzw. der gewählten Y-Achse.</figcaption>
</figure>

Wählen Sie im Baum ein Diagramm oder eine Y-Achse aus. Im Bereich *Eigenschaften* darunter können Sie ändern:

| Feld            | Bedeutung                                                                                                                                                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name            | Bezeichnung des Diagramms bzw. der Y-Achse (wird als Titel bzw. Achsenbeschriftung angezeigt).                                                                                                                               |
| Seite (Tab)     | *Nur bei Diagrammen.* Diagramme mit gleichem Seitennamen werden gemeinsam auf einer Seite (Tab bzw. Dock) angezeigt, z. B. `Prozess` oder `Alarme`. Leer = Standardseite (siehe [Seiten, Diagramme und Anordnung](Logger#seiten-diagramme-und-anordnung)). |
| Regler          | *Nur bei Diagrammen.* Haken **PID-Regler-Optimierung** und **Einstellen …**: Soll-, Ist- und Stellwert für die Berechnung der Reglerparameter im Logger festlegen (siehe [PID-Regler-Optimierung](PID-Regler-Optimierung)).        |
| Auto-Skalierung | *Nur bei Y-Achsen.* Aktiv: Die Achse passt sich automatisch an die sichtbaren Daten an. Inaktiv: Es gelten die festen Grenzen *Y min* und *Y max*.                                                                           |
| Y min / Y max   | Feste Achsengrenzen. *Y max* muss größer als *Y min* sein.                                                                                                                                                                   |

## Variablen anlegen

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_variablen.png" class="align-center" style="width:90.0%" alt="images/config_variablen.png" />
<figcaption>Die Variablentabelle mit Steuerung, Adresse, Typ, Farbe und Formel.</figcaption>
</figure>

Jede Zeile der Variablentabelle beschreibt einen Wert einer Steuerung:

| Spalte             | Bedeutung                                                                                                                                                                                                                                                                                                    |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name               | Eindeutiger Name (wird auch als CSV-Spaltenüberschrift verwendet). Das Zeichen `;` ist nicht erlaubt.                                                                                                                                                                                                        |
| Steuerung          | Steuerung, aus der die Variable gelesen wird (Auswahl aus der Tabelle der Steuerungen). Sie bestimmt den Treiber und damit Schreibweise der Adresse und mögliche Typen.                                                                                                                                      |
| Diagramm › Y-Achse | Zuordnung der Variablen (Auswahlliste oder Drag & Drop, siehe unten).                                                                                                                                                                                                                                        |
| Adresse            | Adresse in der Schreibweise des Treibers, z. B. `DB10.DBD4` (`s7`), `Anlage_DB.Motor[2].Drehzahl` (`tia`), `Program:Main.Druck` (`clx`) oder `40001` (`modbus`). Der Tooltip der Zelle zeigt Beispiele für den Treiber der gewählten Steuerung. Einzelheiten im Kapitel [Steuerungen und Treiber](Steuerungen-und-Treiber). |
| Typ                | Datentyp, Auswahl aus den Typen, die der Treiber lesen kann (z. B. `BOOL`, `INT`, `DINT`, `REAL`, `LREAL` …). Wird die Steuerung einer Variable geändert und kennt der neue Treiber den Typ nicht, bleibt er sichtbar stehen und wird beim Speichern als Fehler gemeldet.                                    |
| Farbe              | Linienfarbe; Klick öffnet die Farbauswahl.                                                                                                                                                                                                                                                                   |
| Werteanzeige       | Aktiv: Die Variable erscheint in der Werte-/Lineal-Tabelle des Loggers.                                                                                                                                                                                                                                      |
| Balken             | Aktiv: Für die Variable wird ein schmaler Balken neben dem Diagramm angezeigt.                                                                                                                                                                                                                               |
| Testwert           | Ergebnis von **Verbindung testen**.                                                                                                                                                                                                                                                                          |
| Formel             | Nur bei berechneten Variablen: die Formel (Doppelklick öffnet den Editor).                                                                                                                                                                                                                                   |

## Variablen suchen und filtern

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_variablen_filter.png" class="align-center" style="width:90.0%" alt="images/config_variablen_filter.png" />
<figcaption>Suchfeld und Filter über der Variablentabelle.</figcaption>
</figure>

Über der Variablentabelle stehen ein **Suchfeld** und zwei Auswahllisten (`Strg+F` springt ins Suchfeld):

- **Suchtext** – durchsucht Name, Adresse, Formel, Zuordnung (Diagramm › Y-Achse), Typ und Steuerung; Groß-/Kleinschreibung egal. Mehrere Wörter müssen alle vorkommen (`temp db10`), `*` und `?` sind Platzhalter (`DB?.DBD*`), ein Wort mit vorangestelltem `-` schließt aus (`temp -soll`).
- **Steuerung** – nur Variablen einer Steuerung (berechnete Variablen bleiben sichtbar).
- **Art** – *nur gelesene*, *nur berechnete* oder *ohne Adresse* (noch unvollständige Zeilen).

Rechts steht, wie viele Variablen gerade zu sehen sind (*12 von 340*); das Suchfeld ist gelb hinterlegt, solange ein Filter wirkt. Ausgeblendete Variablen bleiben in der Konfiguration und werden mitgespeichert. **Entfernen** löscht nur markierte, sichtbare Zeilen. Eine neu angelegte Variable, die nicht zum Filter passt, setzt den Filter zurück.

## Zuordnung per Drag & Drop

Variablen können im Baum mit der Maus verschoben werden:

- **Auf eine Y-Achse ziehen:** Die Variable gehört danach zu dieser Achse.
- **Auf eine andere Variable ziehen:** Die Variable übernimmt die Y-Achse (und damit das Diagramm) der Zielvariable.
- **Auf ein Diagramm ziehen:** Die Variable wird der ersten Y-Achse dieses Diagramms zugeordnet.

Die Auswahlliste *Diagramm › Y-Achse* in der Tabelle und der Baum sind immer synchron.

## Berechnete Variablen (Formeln)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/formeleditor.png" class="align-center" style="width:90.0%" alt="images/formeleditor.png" />
<figcaption>Der Editor für berechnete Variablen.</figcaption>
</figure>

Neben den aus der SPS gelesenen Variablen können Sie **berechnete Variablen** anlegen, deren Werte der Logger bei jeder Messung aus anderen Variablen berechnet. Sie erscheinen wie normale Variablen in Diagrammen, Balken, Legende, Wertetabelle und in der CSV-Datei.

Mit **Berechnete Variable…** öffnet sich der Editor:

- **Name** der neuen Variable.
- **Formel** im Textfeld. Variablen werden in geschweiften Klammern angegeben, z. B. `({Temp_Vorlauf} + {Temp_Ruecklauf}) / 2`. Ein Doppelklick in der Variablenliste fügt den Namen ein, ein Doppelklick in der Funktionsliste die Funktion.
- **Prüfen / Berechnen:** Der Editor prüft die Formel (Syntax, bekannte Variablen) und berechnet sie mit frei eingebbaren **Testwerten**. Das Ergebnis erscheint direkt darunter.

Die neue Variable wird dem ausgewählten Diagramm bzw. der ausgewählten Y-Achse zugeordnet (änderbar wie bei jeder Variable). Ein Doppelklick auf die Spalte *Formel* öffnet den Editor erneut.

Erlaubt sind:

| Element           | Beispiel / Bedeutung                                                                                                                         |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Rechenoperatoren  | `+  -  *  /  //  %  **`                                                                                                                      |
| Vergleiche, Logik | `<  >  <=  >=  ==  !=`, `and`, `or`, `not`                                                                                                   |
| Bedingung         | `100 if {Druck} > 5 else 0`                                                                                                                  |
| Konstanten        | `pi`, `e`, `tau`                                                                                                                             |
| Mathematik        | `abs, min, max, sqrt, sin, cos, tan, asin, acos, atan, atan2, exp, ln, log10, log, floor, ceil, round, hypot, radians, degrees, sign, clamp` |
| Zeitfunktionen    | `ddt(x)` Ableitung pro Sekunde, `integ(x)` Integral (x · s), `avg(x, n)` gleitender Mittelwert über *n* Messwerte                            |

Beispiele:

``` text
{Prozess.Temperatur} * 1.8 + 32               Umrechnung °C in °F
{Druck_Ein} - {Druck_Aus}                     Differenzdruck
avg({Durchfluss}, 20)                         geglätteter Durchfluss
integ({Durchfluss}) / 3600                    Summenmenge (bei Durchfluss in 1/h)
clamp({Fuellstand}, 0, 100)                   auf 0 bis 100 begrenzt
```

Hinweise:

- Ist ein Wert nicht berechenbar (Division durch 0, fehlende Messung, ungültiger Bereich wie `sqrt` einer negativen Zahl), ist das Ergebnis *kein Wert* (leeres CSV-Feld, Lücke in der Kurve).
- Eine berechnete Variable darf nur Variablen verwenden, die **weiter oben** in der Tabelle stehen (echte Variablen immer, berechnete nur wenn früher definiert). Das wird beim Speichern geprüft.
- Wird eine Variable umbenannt, müssen Formeln, die sie verwenden, angepasst werden. Der Name in der Formel muss exakt übereinstimmen.
- Aus Sicherheitsgründen wird kein beliebiger Programmcode ausgeführt, nur die oben aufgeführten Elemente.
- `ddt`, `integ` und `avg` merken sich ihren Zustand während der Aufzeichnung und beginnen bei jedem **▶ Start** neu.
- Berechnete Variablen werden nicht aus der SPS gelesen und fehlen beim **Verbindung testen**.

## Blocklesemodus

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/blockeditor.png" class="align-center" style="width:90.0%" alt="images/blockeditor.png" />
<figcaption>Der Blockeditor mit Blocktabelle und Elementbaum (Namen und Ziel je Element).</figcaption>
</figure>

Viele gleichartige Werte, die in der Steuerung hintereinander liegen, liest der **Blocklesemodus** mit möglichst **einer Anfrage**; die Werte werden danach einzeln zugewiesen. Was ein Block ist, hängt vom Treiber ab:

| Treiber                                         | Block                                                                                                                                                                                                                                                                  |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `s7`                                            | **Startadresse** (z. B. `DB10.DBD0`, `MW100`) + Anzahl; die Elemente folgen lückenlos (`DB10.DBD0`, `DB10.DBD4`, `DB10.DBD8` …; bei `BOOL` bitweise). Gelesen mit einer Anfrage.                                                                                       |
| `tia`                                           | **Array ohne Index** (z. B. `Mess_DB.Werte`) + **erster Index** (wie in TIA, z. B. 1 bei `Array[1..100]`) + Anzahl.                                                                                                                                                    |
| `clx`                                           | **Array-Tag ohne Index** (z. B. `Messwerte`, `Program:Main.Temp`) + **erster Index** + Anzahl. BOOL-Arrays sind bitweise gepackt und nicht als Block lesbar.                                                                                                           |
| `modbus`                                        | **Startadresse** (z. B. `40001` oder `HR0`) + Anzahl; die Elemente folgen lückenlos (bei `REAL` je 2 Register: `40001`, `40003` …). Der Treiber fasst ohnehin benachbarte Adressen zusammen; ein Block ist hier vor allem eine bequeme Art, viele Variablen anzulegen. |
| `modbus_rtu`                                    | wie `modbus`.                                                                                                                                                                                                                                                          |
| `opcua`, `ads`                                  | **Array-Knoten bzw. Array-Name** (ohne Index) + **erster Index** + Anzahl; gelesen in einer Anfrage.                                                                                                                                                                   |
| `slmp`, `kvhostlink`, `toyopuc`, `fins`, `logo` | **Startgerät bzw. Startadresse** (z. B. `D100`, `DM100`, `D0100`, `VW100`) + Anzahl; Elemente lückenlos (bei `REAL` je 2 Wörter), bei `BOOL` fortlaufende Bits.                                                                                                        |
| `pccc`                                          | **Erstes Element** einer N-, F-, L- oder B-Datei (z. B. `N7:0`) + Anzahl.                                                                                                                                                                                              |
| `s5as511`                                       | **Startadresse** (z. B. `DB10.DW0`, `MB0`, `E0.0`) + Anzahl; Elemente lückenlos.                                                                                                                                                                                       |

Mit **Blöcke (Blocklesemodus)…** öffnet sich der Editor. Jede Zeile ist ein Block mit folgenden Angaben:

| Feld                  | Bedeutung                                                                                                                                  |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Name                  | Name des Blocks. Jedes Element wird zur Variable `Name[0]`, `Name[1]`, …, `Name[n-1]`. Nicht erlaubt: `; { } [ ]`.                         |
| Steuerung             | Steuerung, aus der der Block gelesen wird (bestimmt den Treiber).                                                                          |
| Startadresse / Array  | Siehe Tabelle oben; der Tooltip zeigt die Schreibweise des Treibers.                                                                       |
| Erster Index          | Nur bei Treibern mit Arrays (`tia`, `clx`, `opcua`, `ads`); sonst gesperrt.                                                                |
| Format                | Datentyp der Elemente (Auswahl des Treibers).                                                                                              |
| Anzahl                | Anzahl der Werte (1 bis 1000).                                                                                                             |
| Ringpuffer            | Anzahl Datensätze eines Ringpuffers (siehe [Ringpuffer](#ringpuffer-zyklussynchrone-aufzeichnung)); *aus* = normaler Block. Nur bei den Treibern `s7`, `tia` und `clx`. |
| Diagramm › Y-Achse    | Zuordnung aller Elemente des Blocks (einzelne Elemente lassen sich im Baum abweichend zuordnen, siehe unten).                              |
| Farbe                 | Das erste Element erhält diese Farbe, die weiteren unterscheiden sich im Farbton.                                                          |
| Werteanzeige / Balken | Gilt für alle Elemente des Blocks (Balken sind standardmäßig aus).                                                                         |
| Bereich               | Berechnete Anzeige, z. B. `DB10.DBD0 … DB10.DBD76 (80 Bytes)` oder `Messwerte[0] … Messwerte[19]`.                                         |

Beispiel (`clx`): Array-Tag `Messwerte` (`REAL[100]`), erster Index 10, Anzahl 20 liest `Messwerte[10]` bis `Messwerte[29]` mit einer Anfrage und erzeugt die Variablen `Block[0]` bis `Block[19]`. Beispiel (`s7`): Startadresse `DB5.DBD0`, Format `REAL`, Anzahl 20 liest die Bytes 0 bis 79 des DB 5.

Arrays lassen sich bei `tia`, `clx`, `opcua`, `ads` und `s7` (aus der DB-Quelle) auch direkt im Auswahldialog als Block übernehmen (Array markieren, **Markiertes Array als Block…** bzw. **Array als Block …** oder Doppelklick).

**Markierten Block testen** liest den Block einmal aus der Steuerung und zeigt die ersten Werte sowie die Lesezeit an.

Hinweise:

- Die Block-Elemente sind normale Variablen: Sie erscheinen in Diagrammen, Legende, Wertetabelle, Balken und CSV-Datei und können in **Formeln** verwendet werden, z. B. `{Messwerte[3]} - {Messwerte[4]}`.
- **Elementnamen ändern:** Im unteren Teil des Blockeditors zeigt ein **Baum** alle Blöcke mit ihren Elementen. Per Doppelklick auf die Spalte *Name* erhält ein Element einen eigenen Namen, z. B. `Druck Vorlauf` statt `Messwerte[1]`. Ein leerer Name stellt den Standardnamen wieder her. Die Namen müssen eindeutig sein und dürfen `; { }` nicht enthalten. In der Konfigurationsdatei stehen sie unter `elementnamen` des Blocks.
- **Elemente in verschiedenen Diagrammen:** Im Baum des Blockeditors hat jedes Element in der letzten Spalte *Diagramm › Y-Achse* eine Auswahlliste. *(wie Block)* verwendet das Ziel des Blocks, jeder andere Eintrag stellt dieses Element in einem anderen Diagramm bzw. an einer anderen Y-Achse dar. Mit **Für alle Elemente des markierten Blocks setzen** wird das gewählte Ziel für alle Elemente übernommen. In der Konfigurationsdatei stehen abweichende Ziele unter `elementziele` (Index: \[Diagramm, Achse\]).
- Im Variablenbaum der Konfiguration erscheint jeder Block als eine Zeile (`▦ Block …`) unter seiner Y-Achse. Mit **Entfernen** wird der markierte Block gelöscht.
- Der Bereich muss vollständig in der Steuerung vorhanden sein (Array groß genug, DB lang genug, Register vorhanden), sonst schlägt das Lesen des Blocks fehl; die übrigen Variablen werden weiter gelesen.
- Viele Elemente bedeuten viele Kurven: Teilen Sie große Blöcke auf mehrere Diagramme bzw. Y-Achsen auf oder schalten Sie *Werteanzeige* ab.

## Ringpuffer (zyklussynchrone Aufzeichnung)

Normalerweise fragt der Logger die Steuerung im eingestellten Leseintervall ab. Wie lange eine Anfrage dauert, schwankt mit dem Netzwerk und der Auslastung der Steuerung; Zyklen dazwischen fehlen, und der Zeitstempel ist der Zeitpunkt am PC. Für eine **zyklussynchrone, lückenlose** Aufzeichnung – z. B. alle 10 oder 50 ms – sammelt die Steuerung die Werte selbst: Ein kleiner Baustein schreibt in jedem Zyklus bzw. Weckalarm einen **Datensatz** (Nummer, Zeit, Werte) in einen **Ringpuffer**. Der Logger holt die neuen Datensätze im Leseintervall ab (z. B. alle 250 ms) und macht aus jedem Datensatz eine eigene Zeile mit dem **Zeitpunkt aus der Steuerung**. Die Abtastrate hängt so nur von der Steuerung ab, nicht vom Netzwerk.

Möglich mit den Treibern `s7` (S7-300/400, S7-1200/1500 mit PUT/GET), `tia` (S7-1200/1500 ohne PUT/GET) und `clx` (ControlLogix, CompactLogix).

**1. Baustein in die Steuerung laden.** Der Knopf **SPS-Vorlagen …** im Blockeditor öffnet den Ordner `vorlagen` mit fertigen Bausteinen:

| Datei                            | Steuerung                                                                                                                                                                                                                                                      | Treiber         |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| `Ringpuffer_S7-300_400.scl`      | S7-300/400 (SCL-Quelle für STEP 7 V5.x)                                                                                                                                                                                                                        | `s7`            |
| `Ringpuffer_S7-300_400_FB.scl`   | S7-300/400 als Funktionsbaustein mit 20 Eingängen: der Puffer liegt im Instanz-DB (mehrere Instanzen = mehrere Ringpuffer). Startadresse `DBX80.0`, weil die Eingänge die Bytes 0 bis 79 belegen.                                                              | `s7`            |
| `Ringpuffer_S7-1200_1500.scl`    | S7-1200/1500 (SCL-Quelle für TIA Portal: *Externe Quellen*)                                                                                                                                                                                                    | `tia` oder `s7` |
| `Ringpuffer_S7-1200_1500_FB.scl` | S7-1200/1500 als Funktionsbaustein mit 20 Eingängen: der Puffer liegt im Instanz-DB `Cycl_Rec_DB` (mehrere Instanzen = mehrere Ringpuffer). `tia`: Startadresse `Cycl_Rec_DB` (FB darf optimiert sein); absolut `DBX80.0` (FB nicht optimiert, wie geliefert). | `tia` oder `s7` |
| `Ringpuffer_ControlLogix.st`     | ControlLogix/CompactLogix (Structured Text, Datentypen beschrieben)                                                                                                                                                                                            | `clx`           |

Die Vorlagen schreiben 10 Werte vom Typ REAL in einen Puffer mit 100 Datensätzen; beide Zahlen lassen sich anpassen (Hinweise am Anfang jeder Datei). Aufgerufen wird der Baustein dort, wo die Werte gleichmäßig anfallen: im Weckalarm (S7-300/400: OB35, S7-1200/1500: *Cyclic interrupt* OB30, Logix: periodische Task) mit z. B. 10 ms oder 50 ms.

**2. Ringpuffer im Blockeditor anlegen.** Ein Block wird zum Ringpuffer, sobald in der Spalte **Ringpuffer** die Anzahl der Datensätze steht (*aus* = normaler Block):

| Feld         | Ringpuffer                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Startadresse | `s7`: Adresse des Zählers am Anfang des Puffers in einem **nicht optimierten** Datenbaustein, z. B. `DB100.DBX0.0`. `tia`: **Name des Puffers** – des DB bzw. der Struktur mit `Zaehler` und `Daten`, z. B. `PLC_Ringpuffer`, `Cycl_Rec_DB` oder `Anlage_DB.Puffer`; der Baustein darf **optimiert** sein. Alternativ wie bei `s7` die absolute Adresse (nur nicht optimiert, bei großen Puffern schneller). `clx`: Tag des Puffers, z. B. `Puffer` oder `Program:Main.Puffer`. |
| Format       | Datentyp der Werte: `INT`, `DINT`, `REAL` (`s7`/`tia` zusätzlich `WORD`, `UINT`, `DWORD`, `UDINT`, `LREAL`; `clx` zusätzlich `UINT`, `UDINT`, `LREAL`). Binärsignale als `INT` 0/1 ablegen.                                                                                                                                                                                                                                                                                     |
| Anzahl       | Werte je Datensatz (wie in der Steuerung).                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Ringpuffer   | Datensätze im Puffer (wie in der Steuerung).                                                                                                                                                                                                                                                                                                                                                                                                                                    |

Die Elemente heißen wie bei Blöcken `Name[0]`, `Name[1]` … und lassen sich im Baum umbenennen und anderen Diagrammen zuordnen. **Markierten Block testen** holt den Puffer einmal ab und zeigt Zählerstand, Anzahl der Datensätze, ihren mittleren Abstand und die jüngsten Werte.

**3. Leseintervall und Puffergröße.** Das **Intervall** der Steuerung (Tabelle der Steuerungen) ist hier das Leseintervall: Es bestimmt nur, wie oft abgeholt wird. Der Puffer muss die Datensätze von mindestens drei Leseintervallen fassen: *Datensätze ≥ 3 × Leseintervall ÷ Zykluszeit*. Beispiel: 10-ms-Weckalarm und 250 ms Leseintervall → mindestens 75 Datensätze (die Vorlagen haben 100); 50 ms und 500 ms → mindestens 30.

**Aufbau des Puffers** (S7 mit absoluter Adresse: nicht optimierter DB, Startadresse gerade; `tia` mit Namen und Logix: genau diesen Namen; die Arrays dürfen bei `tia` auch bei 1 beginnen):

``` text
Zaehler          DINT     Anzahl der bisher geschriebenen Datensätze (1, 2, 3 …)
Daten[0..N-1]             N Datensätze; Datensatz Nummer n steht in Daten[n MOD N]
  Seq            DINT     Nummer des Datensatzes (= Zaehler beim Schreiben)
  Zeit           DINT     Zeit in ms (siehe unten)
  Werte[0..M-1]           M Werte im gewählten Format
```

Die Steuerung schreibt in dieser Reihenfolge: Werte, Zeit, Seq, zuletzt den Zähler. Der Logger liest den Zähler, dann die neuen Datensätze und noch einmal den Zähler; ein Datensatz zählt nur, wenn *Seq* die erwartete Nummer hat und er während des Lesens nicht überschrieben werden konnte.

**Zeit:** S7-300/400 `TIME_TCK` (ms seit dem Neustart der CPU), S7-1200/1500 und Logix ms seit Mitternacht aus der Uhr der Steuerung. Der Logger rechnet Überläufe (Mitternacht, 2³¹) heraus und hängt die Zeit an die PC-Uhr: Der jüngste Datensatz der ersten Abholung erhält die aktuelle Zeit, alle anderen ihren Abstand dazu laut Steuerung. Die Abstände der Zeilen sind damit genau die der Steuerung; die absolute Zeit ist so genau wie die PC-Uhr (eine abweichende Uhr der Steuerung wird langsam nachgeführt).

Hinweise:

- Verlorene Datensätze (Puffer zu klein, Verbindung lange unterbrochen) meldet die Statuszeile: „Ringpuffer …: n Datensätze verloren“. Nach einer kurzen Unterbrechung werden die Datensätze aus dem Puffer nachgeholt, solange er sie noch enthält.
- Ein Neustart der Steuerung setzt den Zähler zurück; der Logger erkennt das und beginnt von vorn.
- Weil die Datensätze erst beim Abholen eintreffen, zeigen Diagramme und Wertetabelle mit Ringpuffern alle Werte um etwa zwei Leseintervalle verzögert (die Zeilen werden nach ihrer Zeit sortiert). CSV-Datei und Datenbank enthalten jeden Datensatz mit seiner Zeit.
- Normale Variablen derselben oder anderer Steuerungen werden wie gewohnt gelesen; in den Zeilen eines Ringpuffers behalten sie ihren letzten Wert.
- Formeln, Trigger, Berichte und die Aufzeichnung per Trigger sehen jeden Datensatz – ein Trigger löst also auch auf einen Impuls von nur einem Zyklus aus.
- Im Demo-Modus liefern Ringpuffer-Elemente simulierte Werte wie normale Variablen.

## Variablen aus der Steuerung wählen

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/symbolbaum.png" class="align-center" style="width:90.0%" alt="images/symbolbaum.png" />
<figcaption>Beispiel: Tag-Liste einer ControlLogix (Treiber <code>clx</code>), bereits angelegte Tags sind angehakt.</figcaption>
</figure>

Der Knopf über der Variablentabelle heißt je nach Treiber der gewählten Steuerung unterschiedlich und öffnet dessen Auswahldialog (bei mehreren Steuerungen wird zuerst gefragt, welche):

| Treiber        | Knopf                      | Herkunft der Variablen                                                                                                                                |
|----------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `tia`          | Aus Variablenliste wählen… | Variablenliste direkt aus der CPU (alle Datenbausteine, Merker, Ein- und Ausgänge mit Struktur und Typ, auch optimierte Bausteine).                   |
| `clx`          | Aus Tag-Liste wählen…      | Tag-Liste direkt aus der Steuerung (pycomm3): Controller- und Programm-Tags, UDTs, Arrays.                                                            |
| `s7`           | Aus DB-Quelle wählen…      | Exportierte DB-Quellen aus TIA Portal/STEP 7 (die SPS liefert über PUT/GET keine Namen); Abgleich der DB-Größen mit der SPS, Arrays als Block.        |
| `opcua`        | Aus OPC-UA-Server wählen…  | Adressraum des Servers (Ordner, Variablen mit Datentyp, Arrays als Block).                                                                            |
| `ads`          | Aus TwinCAT wählen…        | Symboltabelle der TwinCAT-Steuerung (Baum nach Namensteilen, Typ, Kommentar, Arrays als Block).                                                       |
| übrige Treiber | –                          | Modbus, MELSEC, Omron, KEYENCE, TOYOPUC, LOGO!, MicroLogix und S5 liefern keine Namen; Adressen laut Programm bzw. Gerätehandbuch von Hand eintragen. |

Allgemeines Vorgehen:

1.  **Laden.** Beim ersten Öffnen wird die Liste aus der Steuerung geladen (`tia`, `clx`) bzw. werden die DB-Quellen importiert (`s7`, **DB-Quelle importieren…**). Geladene Listen werden je Steuerung im Ordner `taglisten` des Datenordners zwischengespeichert und beim nächsten Öffnen sofort angezeigt, auch ohne Verbindung. Die Pfade der S7-DB-Quellen werden in der Konfiguration gespeichert.
2.  **Suchen.** Strukturen und Arrays lassen sich aufklappen; das **Filter**-Feld sucht nach Namen.
3.  **Auswählen.** Lesbare Werte anhaken. Bereits angelegte Variablen sind angehakt und ausgegraut. Nicht aufzeichenbare Typen (z. B. `STRING`) sind grau dargestellt.
4.  **Arrays als Block** (`tia`, `clx`, `opcua`, `ads`, `s7`): Array markieren, **Markiertes Array als Block…** (`s7`: **Array als Block …**) oder Doppelklick, ersten Index und Anzahl festlegen. Bei `s7` gilt das für eindimensionale Arrays aus Zahlen oder BOOL; die Startadresse wird aus der DB-Quelle berechnet.
5.  **Übernehmen.** Unter *Neue Variablen anlegen in* das Diagramm bzw. die Y-Achse wählen und **Auswahl übernehmen** drücken. Adresse und Typ kommen aus der Steuerung bzw. Quelle.
6.  **Prüfen.** Mit **Verbindung testen** die gelesenen Werte kontrollieren.

Einzelheiten zu den Dialogen stehen beim jeweiligen Treiber im Kapitel [Steuerungen und Treiber](Steuerungen-und-Treiber).

## Verbindung testen

**Verbindung testen** verbindet sich nacheinander mit jeder Steuerung (über ihren Treiber), liest deren Variablen einmal und trägt das Ergebnis in die Spalte *Testwert* ein. Fehler einzelner Variablen werden dort im Klartext angezeigt (z. B. Adresse nicht vorhanden, falscher Typ, Zugriff verweigert, Modbus-Ausnahme „ungültige Adresse“); kann eine Steuerung nicht erreicht werden, meldet das ein Hinweisfenster mit Name und Verbindung.

Beim Speichern prüft der Treiber jeder Steuerung die Adressen formal (Schreibweise, passender Typ, z. B. `BOOL` bei Coils). Ob es eine Adresse in der Steuerung tatsächlich gibt, zeigt erst der Verbindungstest.

## Speichern und Laden

Das Menü **Datei** des Konfigurationsprogramms enthält:

- **Neu** – leere Konfiguration mit einer Steuerung; der Dateiname wird beim ersten Speichern abgefragt.
- **Öffnen…** (`Strg+O`) – lädt eine Konfigurationsdatei (JSON) mit **beliebigem Namen**, auch Konfigurationen des S7-, TIA- und CLX-Datenloggers (siehe [Übernahme von Konfigurationen der Einzelprogramme](Übernahme-von-Konfigurationen-der-Einzelprogramme)).
- **Speichern** (`Strg+S`) und **Speichern unter…** (`Strg+Umschalt+S`) – schreiben in die aktuelle bzw. eine neue Datei (die Endung ist immer `.json`). Vor dem Speichern wird geprüft, dass Steuerungs- und Variablennamen eindeutig und nicht leer sind, die Verbindungsparameter und Adressen für den jeweiligen Treiber gültig sind, die Formeln stimmen und bei festen Y-Achsen *Y max* größer als *Y min* ist.
- **INI-Datei umwandeln …** – ältere INI-Konfigurationen einmalig in JSON umwandeln (siehe [Ältere INI-Dateien umwandeln](#ältere-ini-dateien-umwandeln)).
- **Logger mit dieser Konfiguration starten** (`Strg+R`) – speichert und startet den Logger mit dieser Datei.
- **IO-Check mit dieser Konfiguration starten** – speichert und startet den [IO-Check](IO-Check-Inbetriebnahme) mit den Steuerungen dieser Datei (eigenes Programm).
- **Headless-Logger anzeigen/beenden …** – laufende Headless-Logger anzeigen und sauber beenden (siehe [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung)).

Der Titel des Fensters zeigt Projektname und Dateiname. Die zuletzt benutzte Datei wird gemerkt (Datei `plc_last.txt`); Logger und Konfigurationsprogramm öffnen sie beim nächsten Start ohne Parameter wieder.

<div class="note">

<div class="title">

Note

</div>

Der Logger liest die Konfiguration bei jedem **Start**. Änderungen wirken daher erst nach erneutem Drücken von **▶ Start**.

</div>

## Variablen importieren und exportieren

Der Knopf **Import/Export** unter der Variablentabelle tauscht die Variablenliste mit einer **Excel-** (`.xlsx`) oder **CSV-Datei** aus – praktisch, um lange Listen in Excel zu bearbeiten oder aus einer Adressliste der Steuerung zu übernehmen. Eingelesen werden zusätzlich **ODS-Dateien** (LibreOffice/OpenOffice Calc, `.ods`).

- **Variablen exportieren (CSV/Excel) …** schreibt alle Variablen der Tabelle (ohne Block-Elemente, siehe [Blocklesemodus](#blocklesemodus)) mit den Spalten `Name`, `Steuerung`, `Diagramm`, `Y-Achse`, `Adresse`, `Typ`, `Farbe`, `Werteanzeige`, `Balken` und `Formel`.
- **Variablen importieren (CSV/Excel/ODS) …** liest eine solche Datei. Die erste Zeile enthält die Spaltennamen; Pflicht ist nur `Name`, Reihenfolge und Groß-/Kleinschreibung sind egal. CSV-Dateien dürfen Semikolon, Komma oder Tabulator als Trennzeichen haben.

Beim Import gilt:

- Sind schon Variablen vorhanden, fragt das Programm, ob sie **ersetzt** oder die neuen **angehängt** werden sollen. Beim Anhängen werden Variablen mit bereits vorhandenem Namen übersprungen.
- `Steuerung` ist der Name einer Steuerung aus der Steuerungstabelle; leer oder unbekannt = erste Steuerung (unbekannte Namen werden gemeldet).
- `Diagramm` und `Y-Achse` sind Namen; fehlende Diagramme und Achsen werden angelegt, leer = erstes Diagramm bzw. erste Achse.
- `Typ` leer = Standardtyp des Treibers; `Farbe` als `#rrggbb`, leer = Farbe aus der Palette.
- `Werteanzeige` und `Balken`: `ja`/`nein` (auch `1`/`0`, `x`); leer = ja.
- Ist `Formel` gefüllt, entsteht eine berechnete Variable (`Adresse` und `Typ` werden dann ignoriert).

Adressen und Formeln werden wie bei der Eingabe von Hand erst beim **Speichern** geprüft.

## Aufbau der Konfigurationsdatei (JSON)

Die Konfiguration wird als **JSON-Datei** gespeichert (UTF-8, eingerückt) und kann bei Bedarf auch von Hand bearbeitet werden – mit jedem Texteditor, besser mit einem, der JSON prüft (z. B. Notepad++, Visual Studio Code). Beispiel:

``` json
{
  "format": "PLC Datenlogger Konfiguration",
  "version": 1,
  "einstellungen": {
    "projekt": "Prüfstand 3",
    "csv_ordner": "logs",
    "csv_name": "log",
    "max_records": 100000,
    "archiv_ordner": "archiv",
    "fenster_s": 60,
    "anordnung": "untereinander",
    "balken": true,
    "archiv_beenden": true,
    "seite_anordnung": "raster",
    "raster_spalten": 2,
    "web_aktiv": true,
    "web_host": "0.0.0.0",
    "web_port": 8080,
    "web_intervall_ms": 1000,
    "headless": false,
    "treiberdaten": {
      "s7": {
        "symbolquellen": "C:/Projekt/Mess_DB.db"
      }
    }
  },
  "steuerungen": [
    {
      "name": "Presse",
      "treiber": "tia",
      "intervall_ms": 100,
      "aktiv": true,
      "ip": "192.168.0.1",
      "port": 102,
      "tls": "auto",
      "passwort": "",
      "rolle": "hmi",
      "tags_je_anfrage": 50
    },
    {
      "name": "Altanlage",
      "treiber": "s7",
      "intervall_ms": 500,
      "aktiv": true,
      "ip": "192.168.0.20",
      "rack": 0,
      "slot": 2
    },
    {
      "name": "Kessel",
      "treiber": "clx",
      "intervall_ms": 200,
      "aktiv": true,
      "ip": "192.168.1.10",
      "pfad": "1,0",
      "cpu": "controllogix",
      "timeout_ms": 2000
    },
    {
      "name": "Zaehler",
      "treiber": "modbus",
      "intervall_ms": 1000,
      "aktiv": true,
      "ip": "192.168.0.50",
      "port": 502,
      "unit": 1,
      "wortfolge": "CDAB",
      "max_register": 120,
      "luecke": 8,
      "timeout_ms": 2000
    }
  ],
  "diagramme": [
    {
      "name": "Prozess",
      "seite": "Prozess",
      "achsen": [
        {
          "name": "Temperatur",
          "auto": true,
          "y_min": 0.0,
          "y_max": 100.0
        },
        {
          "name": "Leistung",
          "auto": false,
          "y_min": 0.0,
          "y_max": 50.0
        }
      ]
    }
  ],
  "variablen": [
    {
      "name": "Kraft",
      "adresse": "Presse_DB.Kraft",
      "typ": "REAL",
      "farbe": "#d62728",
      "wert_anzeigen": true,
      "diagramm": 1,
      "achse": 1,
      "balken": true,
      "formel": "",
      "steuerung": 1
    },
    {
      "name": "Temp_Alt",
      "adresse": "DB10.DBD4",
      "typ": "REAL",
      "steuerung": 2
    },
    {
      "name": "Temperatur_Kessel",
      "adresse": "Program:Kessel.Temperatur",
      "typ": "REAL",
      "steuerung": 3
    },
    {
      "name": "Wirkleistung",
      "adresse": "30013",
      "typ": "REAL",
      "steuerung": 4
    }
  ],
  "bloecke": [
    {
      "name": "Messwerte",
      "adresse": "Messwerte",
      "start": 0,
      "typ": "REAL",
      "anzahl": 20,
      "diagramm": 1,
      "achse": 1,
      "farbe": "#1f77b4",
      "wert_anzeigen": true,
      "balken": false,
      "steuerung": 3,
      "elementziele": {
        "3": [
          1,
          2
        ]
      }
    }
  ]
}
```

Aufbau:

| Schlüssel           | Inhalt                                                                                                                                                                                         |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `format`, `version` | Kennung der Datei und Version des Aufbaus (derzeit 1).                                                                                                                                         |
| `einstellungen`     | Projekt, Aufzeichnung (CSV, Archiv, Datenbank), Anzeige, Webserver, Headless.                                                                                                                  |
| `steuerungen`       | Liste der Steuerungen (Reihenfolge = Nummer, auf die `steuerung` verweist).                                                                                                                    |
| `diagramme`         | Liste der Diagramme, je Diagramm die Liste `achsen` (Y-Achsen) und ggf. die PID-Einstellungen (`pid_…`).                                                                                       |
| `variablen`         | Normale und berechnete Variablen (`formel` nicht leer).                                                                                                                                        |
| `bloecke`           | Blöcke des Blocklesemodus; `elementnamen` = eigene Namen einzelner Elemente (`{"1": "Druck Vorlauf"}`), `elementziele` = abweichendes Diagramm und Achse einzelner Elemente (`{"3": [2, 1]}`). |
| `trigger`           | Trigger des Ereignisprotokolls.                                                                                                                                                                |

Zahlen und Wahrheitswerte stehen mit ihrem Typ in der Datei (`200`, `1.5`, `true`/`false`). Fehlende Schlüssel erhalten beim Laden ihren Standardwert, unbekannte werden ignoriert. Ist die Datei kein gültiges JSON (z. B. ein vergessenes Komma), meldet das Programm die Zeile der Fehlerstelle.

Erläuterungen:

- `treiber` ist das Kürzel des Treibers; die übrigen Schlüssel eines Eintrags in `steuerungen` (außer `name`, `intervall_ms`, `aktiv`) sind dessen Verbindungsparameter (siehe [Steuerungen und Treiber](Steuerungen-und-Treiber)). Unbekannte Schlüssel werden ignoriert, fehlende erhalten den Standardwert des Treibers.
- `adresse` ist die Adresse in der Schreibweise des Treibers der Steuerung. Bei Blöcken ist `adresse` die Startadresse bzw. der Array-Name und `start` der erste Index (nur `tia`/`clx`).
- `treiberdaten` enthält treibereigene Angaben als Objekt (z. B. die Pfade der S7-DB-Quellen).
- `diagramm`, `achse` und `steuerung` sind Nummern ab 1.
- `seite_anordnung` ist leer (automatisch), `untereinander`, `nebeneinander` oder `raster`; `raster_spalten: 0` wählt die Spaltenzahl automatisch.
- Die Variablen eines Blocks (`Messwerte[0]` …) werden beim Laden erzeugt und stehen nicht unter `variablen` in der Datei.
- Das TIA-Passwort steht im **Klartext** in der Datei.

## Ältere INI-Dateien umwandeln

Frühere Versionen speicherten die Konfiguration als INI-Datei. Diese werden **nicht mehr direkt geöffnet**, sondern einmalig in eine JSON-Datei umgewandelt; die INI-Datei selbst bleibt dabei unverändert:

- **Konfigurationsprogramm › Datei › INI-Datei umwandeln …** – eine oder mehrere INI-Dateien wählen; neben jeder entsteht eine gleichnamige `.json`-Datei. Bei einer einzelnen Datei wird das Ergebnis gleich geöffnet.

- Wird im Konfigurationsprogramm (Öffnen, Startbild) eine INI-Datei gewählt, bietet es die Umwandlung direkt an.

- Für viele Dateien auf einmal (Python-Quellen):

  ``` console
  python tools/ini2json.py anlage1.ini anlage2.ini        # -> anlage1.json, anlage2.json
  python tools/ini2json.py alt.ini -o neu.json -f        # anderer Name, überschreiben
  ```

Der Logger meldet beim Start mit einer INI-Datei, dass sie umgewandelt werden muss. War zuletzt eine INI-Datei geöffnet und gibt es daneben bereits die umgewandelte `.json`-Datei, wird diese automatisch verwendet. Alle Inhalte – auch Trigger, PID-Einstellungen und Blöcke – werden übernommen.

---

← [Schnellstart](Schnellstart) · [Steuerungen und Treiber](Steuerungen-und-Treiber) →
