# Trigger und Ereignisprotokoll

Ein **Trigger** überwacht eine Bedingung über die Variablen, z. B. `{Temperatur} > 80`. Sobald sie erfüllt ist, schreibt der Logger einen Eintrag mit Zeitstempel in das **Ereignisprotokoll** (eine Textdatei). Die Zahl der noch nicht quittierten Ereignisse steht in der Statusleiste des Loggers; quittiert wird im **Ereignis-Viewer**.

## Trigger anlegen

Konfigurationsprogramm, Reiter **Trigger & Ereignisse** → **Trigger bearbeiten …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/trigger_editor.png" class="align-center" style="width:90.0%" alt="images/trigger_editor.png" />
<figcaption>Der Trigger-Editor: eine Zeile je Trigger, fehlerhafte Zeilen sind rot markiert.</figcaption>
</figure>

| Spalte      | Bedeutung                                                                                                                                                                                                                                                                                                                                                                                      |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Aktiv       | Nur aktive Trigger werden ausgewertet. Ausgeschaltete Trigger dürfen auch fehlerhaft sein (z. B. nach dem Umbenennen einer Variable).                                                                                                                                                                                                                                                          |
| Name        | Name des Triggers (eindeutig, ohne `;`); steht im Ereignisprotokoll.                                                                                                                                                                                                                                                                                                                           |
| Bedingung   | Ausdruck wie bei den [berechneten Variablen](Konfigurationsprogramm#berechnete-variablen-formeln). Ergebnis ungleich 0 = erfüllt. Beispiele: `{Temperatur} > 80`, `{Druck} < 2 and {Pumpe} == 1`, `abs(ddt({Füllstand})) > 5`, `{Störung} == 1`. Variablen ohne Wert (keine Verbindung) gelten als *nicht erfüllt*. **Bedingung bearbeiten …** (oder Doppelklick) öffnet den Formeleditor mit Variablenliste und Testwerten. |
| Meldetext   | Text des Eintrags. `{Name}` wird durch den Wert der Variable zum Zeitpunkt des Ereignisses ersetzt, z. B. `Temperatur zu hoch: {Temperatur} °C`. Leer = die Bedingung selbst.                                                                                                                                                                                                                  |
| Priorität   | *Info*, *Warnung* oder *Alarm* (Farbe im Viewer, Filter).                                                                                                                                                                                                                                                                                                                                      |
| Verzögerung | So viele Sekunden muss die Bedingung **ununterbrochen** erfüllt sein, bevor das Ereignis kommt (unterdrückt kurze Spitzen). 0 = sofort.                                                                                                                                                                                                                                                        |
| Gehen       | Auch das Ende des Ereignisses (Bedingung wieder falsch) eintragen.                                                                                                                                                                                                                                                                                                                             |
| Quittieren  | Das Ereignis muss quittiert werden und zählt bis dahin in der Statusleiste. Ohne Haken wird es nur protokolliert.                                                                                                                                                                                                                                                                              |

Ein Trigger löst **einmal je Flanke** aus: Erst wenn die Bedingung wieder falsch und dann erneut wahr wird, entsteht ein neues Ereignis. Die Trigger werden mit jedem Messzyklus geprüft – also auch im Headless-Betrieb – und gelten ab dem nächsten Start der Aufzeichnung. Im Demo-Modus ohne eigene Trigger gibt es zwei Beispiel-Trigger (*Übertemperatur*, *Druck niedrig*).

## Ereignisdatei

Feld **Ereignisdatei** im selben Reiter; leer = `<CSV-Ordner>/<CSV-Name>_ereignisse.csv`. Die Datei wird nur fortgeschrieben (nie geändert oder archiviert) und lässt sich mit Excel öffnen (Semikolon, UTF-8):

``` text
ID;Zeit;Art;Trigger;Priorität;Text;Benutzer
17;2026-10-15 16:20:01.250;KOMMT;Übertemperatur;Alarm;Temperatur zu hoch: 81.37 °C;
17;2026-10-15 16:22:40.100;GEHT;Übertemperatur;Alarm;;
17;2026-10-15 16:25:12.000;QUITTIERT;Übertemperatur;Alarm;;mmuster
```

*Art* ist `KOMMT`, `GEHT` oder `QUITTIERT`; Zeilen mit derselben *ID* gehören zum selben Ereignis. Bei `QUITTIERT` steht in *Benutzer* der Windows-Benutzername. `-` in der Spalte *Benutzer* einer `KOMMT`-Zeile bedeutet „keine Quittierung nötig“.

## Anzeige in der Statusleiste

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/ereignis_statusleiste.png" class="align-center" alt="images/ereignis_statusleiste.png" />
<figcaption>Rot hinterlegt: drei Ereignisse sind noch nicht quittiert.</figcaption>
</figure>

Rechts in der Statusleiste zeigt der Knopf **🔔** die Zahl der offenen (nicht quittierten) Ereignisse; bei offenen Ereignissen ist er rot. Ein Klick darauf – oder **Datei → Ereignisprotokoll …** (Strg+E) – öffnet den Viewer. Jedes neue Ereignis erscheint außerdem als Meldung in der Statusleiste (`⚠ Alarm: …`). Der Zähler gilt auch ohne laufende Aufzeichnung, z. B. wenn ein Headless-Logger auf demselben Rechner in die Datei schreibt. Im Webserver steht oben „🔔 n offen“ (Tooltip: die offenen Ereignisse); quittiert wird nur im Viewer.

## Ereignis-Viewer und Quittieren

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/ereignis_viewer.png" class="align-center" style="width:90.0%" alt="images/ereignis_viewer.png" />
<figcaption>Der Ereignis-Viewer: offene Ereignisse farbig nach Priorität, erledigte grau.</figcaption>
</figure>

- Die Tabelle zeigt die neuesten Ereignisse oben: Nummer, Kommt, Geht, Priorität, Trigger, Meldung und Quittierung (Zeit und Benutzer bzw. **offen**).
- Filter: **nur offene**, Priorität, Suchfeld (Trigger oder Meldung).
- **Markierte quittieren** (oder Doppelklick auf eine Zeile) quittiert die ausgewählten Ereignisse, **Alle quittieren** alle offenen.
- Die Anzeige aktualisiert sich selbst, sobald neue Ereignisse kommen (F5 = sofort).
- **Ordner öffnen** zeigt die Ereignisdatei im Explorer.

Der Viewer lässt sich auch **allein** starten – etwa neben einem Headless-Logger oder an einem anderen Rechner mit Zugriff auf die Datei (Netzlaufwerk):

``` text
PLCLogger.exe --ereignisse                        (Ereignisprotokoll der zuletzt benutzten Konfiguration)
PLCLogger.exe --ereignisse anlage.json             (Ereignisprotokoll dieser Konfiguration)
PLCLogger.exe --ereignisse D:\logs\log_ereignisse.csv
```

Die installierte Version hat dafür im Startmenü die Verknüpfung *PLC Ereignisprotokoll*. Im Konfigurationsprogramm öffnet **Ereignisprotokoll anzeigen …** denselben Viewer.

## Notizen (eigene Einträge)

Neben den Triggern lassen sich **Notizen von Hand** ins Ereignisprotokoll schreiben, z. B. „Ventil V12 getauscht“ oder „Sollwert auf 65 °C geändert“ – so steht später in derselben Datei, warum sich ein Verlauf geändert hat.

- Im Logger: **Datei → Notiz ins Ereignisprotokoll …** (Strg+M). Im Offline-Modus ist die Zeit von **Lineal 1** vorgegeben – so lässt sich eine Stelle im Verlauf nachträglich kommentieren.
- Im Ereignis-Viewer: **Notiz hinzufügen …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/notiz.png" class="align-center" alt="images/notiz.png" />
<figcaption>Zeit, Text und Verfasser einer Notiz.</figcaption>
</figure>

Zeit (Standard: jetzt), Text (auch mehrzeilig) und Verfasser (Standard: Windows- bzw. Linux-Benutzername) sind frei wählbar. Notizen stehen als Art `NOTIZ` in der Datei, erscheinen im Viewer grün hinterlegt mit 📝 und müssen nicht quittiert werden. Der Filter **nur Notizen** zeigt nur sie.

``` text
18;2026-10-16 09:12:00.000;NOTIZ;Notiz;Notiz;Ventil V12 getauscht;mmuster
```

---

← [Datenbank-Aufzeichnung](Datenbank-Aufzeichnung) · [Aufzeichnung per Trigger (Vor- und Nachlauf)](Aufzeichnung-per-Trigger-Vor--und-Nachlauf) →
