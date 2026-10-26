# CSV-Dateien

## Dateiname und Ort

Für jede Aufzeichnung wird eine neue Datei im CSV-Ordner angelegt: `<CSV-Name>_JJJJMMTT_HHMMSS.csv`, z. B. `log_20261012_080000.csv` (im Demo-Modus `demo_...`).

## Dateigröße begrenzen und archivieren

In der Konfiguration lässt sich die Anzahl der Datensätze je CSV-Datei begrenzen (*Max. Datensätze je Datei*, `0` = unbegrenzt). Wird die Zahl erreicht, geschieht automatisch Folgendes:

1.  Die Datei wird geschlossen und als ZIP gepackt.

2.  Das ZIP wird in der folgenden Verzeichnisstruktur abgelegt:

    ``` text
    <Archiv-Ordner>/<CSV-Name>/<Jahr>/<Monat>/<Tag>/<Dateiname>.zip
    ```

    Beispiel: `archiv/log/2026/10/12/log_20261012_080000.zip`

3.  Die ursprüngliche CSV-Datei wird erst gelöscht, nachdem das Archiv erfolgreich geprüft wurde.

4.  Die Aufzeichnung läuft ohne Unterbrechung in einer neuen CSV-Datei weiter.

Hinweise:

- Für **Jahr, Monat und Tag** gilt das Datum des *ersten Datensatzes* der Datei. Der Ordnername `<CSV-Name>` ist der in der Konfiguration eingestellte Name (im Demo-Modus `demo`).
- Das Packen läuft im Hintergrund und bremst die Aufzeichnung nicht. Das Ergebnis erscheint in der Statuszeile. Schlägt die Archivierung fehl, bleibt die CSV-Datei im CSV-Ordner erhalten.
- Wird die Aufzeichnung mit **■ Stop** beendet, bleibt die aktuelle Datei ungepackt im CSV-Ordner liegen. Nur volle Dateien werden archiviert.
- Archivierte Dateien lassen sich mit **CSV laden** direkt als ZIP öffnen.
- Die Anzeige im Logger arbeitet unabhängig von den Dateien weiter; beim Laden einer Datei wird nur deren Inhalt angezeigt.

Faustformel für die Dateigröße: Datensätze je Datei = Dauer ÷ Abtastintervall. Bei 200 ms Intervall entstehen 5 Datensätze pro Sekunde, also 432 000 pro Tag; ein Limit von 100 000 Datensätzen entspricht dann rund 5,5 Stunden je Datei.

## Alte Aufzeichnungen aufräumen

Damit Platte bzw. Datenbank nicht volllaufen, löscht der Logger alte Aufzeichnungen auf Wunsch selbst – nach **Zeitraum** (*Löschen nach … Tagen*) und/oder nach **Speicherplatz** (*Höchstens belegen … MB*). Beide Grenzen sind voreingestellt aus (*nie* bzw. *unbegrenzt*).

- **CSV und Archiv** (Reiter *Aufzeichnung*): betroffen sind nur die Dateien dieses Loggers – `<CSV-Name>_*.csv` im CSV-Ordner und die ZIP-Dateien unter `<Archiv-Ordner>/<CSV-Name>/`. Maßgeblich ist die letzte Änderung einer Datei (= Ende der Aufzeichnung darin). Die gerade beschriebene CSV-Datei wird nie gelöscht; leer gewordene Archivordner werden entfernt.
- **Datenbank** (Reiter *Datenbank*): Werte älter als *n Tage* werden gelöscht – bei SQLite und MariaDB zeilenweise (in Portionen), bei TimescaleDB ganze Zeitabschnitte (`drop_chunks`), bei QuestDB ganze Tagespartitionen. Die Speicherplatz-Grenze gibt es nur für SQLite: Belegen die Werte mehr als *n MB*, wird jeweils der älteste Tag gelöscht. Die Datei wird dabei nicht kleiner, der frei gewordene Platz wird für neue Werte genutzt (verkleinern: `VACUUM` mit einem SQLite-Werkzeug). InfluxDB 3, VictoriaMetrics und Prometheus verwalten die Aufbewahrungsdauer selbst (Einstellung am Server).

Geprüft wird beim Start der Aufzeichnung und danach stündlich, auch im Headless-Betrieb. Was gelöscht wurde, steht in der Statuszeile bzw. im Log („\[Aufräumen\] …“).

<div class="warning">

<div class="title">

Warning

</div>

Gelöschte Aufzeichnungen lassen sich nicht wiederherstellen. Grenzen so wählen, dass die Daten so lange erhalten bleiben, wie sie gebraucht werden (z. B. Aufbewahrungspflichten).

</div>

## Format

- Trennzeichen: Semikolon (`;`), Dezimaltrennzeichen: Punkt
- Zeichensatz: UTF-8
- Erste Zeile: Spaltenüberschriften

<table>
<colgroup>
<col style="width: 20%" />
<col style="width: 80%" />
</colgroup>
<thead>
<tr class="header">
<th>Spalte</th>
<th>Inhalt</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>Zeit</code></td>
<td>Zeitstempel mit Millisekunden, z. B. <code>2026-10-11 10:59:30.927</code></td>
</tr>
<tr class="even">
<td><code>Epoch</code></td>
<td>Unix-Zeit in Sekunden mit drei Nachkommastellen (Millisekunden),
<ol start="26" type="a">
<li><ol start="2" type="A">
<li><code>1791716370.927</code></li>
</ol></li>
</ol></td>
</tr>
<tr class="odd">
<td>Variablen</td>
<td>Eine Spalte je Variable, benannt nach dem Variablennamen. Ein leeres Feld bedeutet: kein gültiger Wert.</td>
</tr>
</tbody>
</table>

Beispiel:

``` text
Zeit;Epoch;Temperatur;Pumpe
2026-10-11 10:59:30.927;1791716370.927;51.234;1
2026-10-11 10:59:31.127;1791716371.127;51.301;1
```

<div class="note">

<div class="title">

Note

</div>

Wird die Datei in Excel geöffnet, zeigt Excel Millisekunden nur an, wenn die Spalte entsprechend formatiert ist (benutzerdefiniertes Zahlenformat `TT.MM.JJJJ hh:mm:ss,000`). Die Werte in der Datei selbst enthalten die Millisekunden immer.

</div>

## CSV-Datei laden

**CSV laden** öffnet eine oder mehrere CSV- oder ZIP-Dateien (bei ZIP-Archiven die erste CSV im Archiv) und zeigt sie im Offline-Modus an; mehrere Dateien werden dabei nach der Zeit aneinandergehängt (siehe unten). Eine laufende Aufzeichnung wird dabei beendet. Zur Darstellung wird die Spalte `Epoch` verwendet. Variablen, deren Name in der aktuellen Konfiguration vorhanden ist, übernehmen Farbe und Zuordnung zu Diagramm und Y-Achse; unbekannte Variablen erscheinen auf der ersten Y-Achse des ersten Diagramms.

## Mehrere CSV-Dateien aneinanderhängen

**Datei › CSV-Dateien aneinanderhängen und speichern …** wählt mehrere Aufzeichnungen (CSV oder archivierte ZIP-Dateien, auch aus verschiedenen Archiv-Ordnern) und fügt sie zu einer zusammen; das Ergebnis wird als **neue CSV-Datei** gespeichert (Vorschlag: `<CSV-Name>_<Beginn>-<Ende>.csv`) und offline angezeigt. Die gewählten Dateien bleiben unverändert.

- Die Reihenfolge der Auswahl spielt keine Rolle: alle Zeilen werden nach der Zeit sortiert.
- Spalten werden über den Variablennamen zugeordnet. Fehlt eine Variable in einer Datei (z. B. später hinzugefügt), bleibt sie dort leer.
- Doppelte Zeitpunkte (überlappende Dateien) werden nur einmal übernommen.
- An Lücken zwischen den Dateien (z. B. zwischen zwei Aufnahmen per Trigger) wird eine leere Zeile eingefügt, damit die Kurven dort unterbrochen sind.

Wer die Dateien nur ansehen will, wählt sie einfach zusammen in **CSV laden** – dann ohne Speichern.

## Werte exportieren (CSV/Excel)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/export_dialog.png" class="align-center" style="width:55.0%" alt="images/export_dialog.png" />
<figcaption>Dialog „Werte exportieren“.</figcaption>
</figure>

**Datei › Werte exportieren (CSV/Excel) …** (`Strg+Umschalt+E`) speichert Messwerte als CSV- oder Excel-Datei (`.xlsx`). Grundlage ist die gesamte Aufzeichnung im Speicher bzw. die geladene CSV-Datei oder der Datenbank-Zeitraum.

- **Zeitbereich:** *Zwischen Lineal 1 und Lineal 2* (nur offline; dieselben Messpunkte wie die Kennwerte der Wertetabelle), *Sichtbarer Ausschnitt* oder *Alle Daten*.
- **Nur eingeblendete Variablen:** ausgeblendete Kurven werden weggelassen.
- **Downsampling:** verdichtet die Werte auf ein festes Zeitraster (z. B. 1 s oder 60 s), etwa um lange Aufzeichnungen für Excel oder einen Bericht zu verkleinern. Verfahren je Intervall: *Mittelwert*, *Minimum*, *Maximum*, *Erster Wert* oder *Letzter Wert*. Der Zeitstempel einer Zeile ist der Beginn ihres Intervalls; Intervalle ohne Messpunkt entfallen. BOOL-Variablen bleiben 0/1 (beim Mittelwert gilt 1, wenn das Signal im Intervall an war). Der Dialog zeigt, wie viele Zeilen höchstens entstehen.

Das Format folgt der Dateiendung bzw. dem gewählten Dateityp:

- **CSV:** gleicher Aufbau wie die Aufzeichnung (`Zeit;Epoch;Variablen …`, Semikolon, Dezimalpunkt) – die Datei lässt sich mit **CSV laden** wieder öffnen.
- **Excel:** Spalte A Datum und Uhrzeit (mit Millisekunden), Spalte B `Epoch`, danach je Variable eine Spalte; fehlende Werte bleiben leer. Ein Tabellenblatt fasst höchstens 1 048 575 Zeilen – bei mehr Messpunkten Downsampling verwenden oder als CSV speichern.

---

← [Sprache umschalten und übersetzen](Sprache-umschalten-und-übersetzen) · [Treiber entwickeln](Treiber-entwickeln) →
