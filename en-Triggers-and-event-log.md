# Triggers and event log

A **trigger** monitors a condition on the variables, e.g. `{Temperatur} > 80`. As soon as it is met, the logger writes an entry with timestamp to the **event log** (a text file). The number of events not yet acknowledged is shown in the logger's status bar; acknowledgement is done in the **event viewer**.

## Creating triggers

Configuration program, tab **Triggers & events** → **Edit triggers …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/trigger_editor.png" class="align-center" style="width:90.0%" alt="images/en/trigger_editor.png" />
<figcaption>The trigger editor: one row per trigger, faulty rows are marked red.</figcaption>
</figure>

| Column       | Meaning                                                                                                                                                                                                                                                                                                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Active       | Only active triggers are evaluated. Disabled triggers may also be faulty (e.g. after renaming a variable).                                                                                                                                                                                                                                                                  |
| Name         | Name of the trigger (unique, without `;`); written to the event log.                                                                                                                                                                                                                                                                                                        |
| Condition    | Expression as for [calculated variables](en-Configuration-program#calculated-variables-formulas). Result not equal to 0 = met. Examples: `{Temperatur} > 80`, `{Druck} < 2 and {Pumpe} == 1`, `abs(ddt({Füllstand})) > 5`, `{Störung} == 1`. Variables without value (no connection) count as *not met*. **Edit condition …** (or double-click) opens the formula editor with variable list and test values. |
| Message text | Text of the entry. `{Name}` is replaced by the value of the variable at the time of the event, e.g. `Temperature too high: {Temperatur} °C`. Empty = the condition itself.                                                                                                                                                                                                  |
| Priority     | *Info*, *Warning* or *Alarm* (colour in the viewer, filter).                                                                                                                                                                                                                                                                                                                |
| Delay        | The condition must be met **continuously** for this many seconds before the event is raised (suppresses short peaks). 0 = immediately.                                                                                                                                                                                                                                      |
| Clear        | Also log the end of the event (condition false again).                                                                                                                                                                                                                                                                                                                      |
| Acknowledge  | The event must be acknowledged and is counted in the status bar until then. Without tick it is only logged.                                                                                                                                                                                                                                                                 |

A trigger fires **once per edge**: only when the condition becomes false and then true again is a new event created. The triggers are checked with every measurement cycle – also in headless operation – and apply from the next start of the recording. In demo mode without own triggers there are two example triggers (*Übertemperatur*, *Druck niedrig*).

## Event file

Field **Event file** in the same tab; empty = `<CSV folder>/<CSV name>_ereignisse.csv`. The file is only appended to (never changed or archived) and can be opened with Excel (semicolon, UTF-8):

``` text
ID;Zeit;Art;Trigger;Priorität;Text;Benutzer
17;2026-10-15 16:20:01.250;KOMMT;Übertemperatur;Alarm;Temperatur zu hoch: 81.37 °C;
17;2026-10-15 16:22:40.100;GEHT;Übertemperatur;Alarm;;
17;2026-10-15 16:25:12.000;QUITTIERT;Übertemperatur;Alarm;;mmuster
```

*Art* (kind) is `KOMMT` (raised), `GEHT` (cleared) or `QUITTIERT` (acknowledged); rows with the same *ID* belong to the same event. For `QUITTIERT` the column *Benutzer* (user) contains the Windows user name. `-` in the column *Benutzer* of a `KOMMT` row means “no acknowledgement required”. The file format is the same in all languages.

## Display in the status bar

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/ereignis_statusleiste.png" class="align-center" alt="images/en/ereignis_statusleiste.png" />
<figcaption>Red background: three events are not yet acknowledged.</figcaption>
</figure>

On the right of the status bar the button **🔔** shows the number of open (not acknowledged) events; with open events it is red. A click on it – or **File → Event log …** (Ctrl+E) – opens the viewer. Each new event also appears as a message in the status bar (`⚠ Alarm: …`). The counter also works without a running recording, e.g. if a headless logger on the same computer writes to the file. In the web server “🔔 n open” is shown at the top (tooltip: the open events); acknowledgement is only possible in the viewer.

## Event viewer and acknowledgement

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/ereignis_viewer.png" class="align-center" style="width:90.0%" alt="images/en/ereignis_viewer.png" />
<figcaption>The event viewer: open events coloured by priority, completed ones grey.</figcaption>
</figure>

- The table shows the newest events at the top: number, raised, cleared, priority, trigger, message and acknowledgement (time and user or **open**).
- Filters: **open only**, priority, search field (trigger or message).
- **Acknowledge selected** (or double-click a row) acknowledges the selected events, **Acknowledge all** all open ones.
- The display updates itself as soon as new events arrive (F5 = immediately).
- **Open folder** shows the event file in the file manager.

The viewer can also be started **on its own** – e.g. next to a headless logger or on another computer with access to the file (network drive):

``` text
PLCLogger.exe --ereignisse                        (event log of the last used configuration)
PLCLogger.exe --ereignisse plant.json             (event log of this configuration)
PLCLogger.exe --ereignisse D:\logs\log_ereignisse.csv
```

The installed version has the shortcut *PLC Ereignisprotokoll* in the start menu for this. In the configuration program **Show event log …** opens the same viewer.

## Notes (own entries)

Besides the triggers, **notes can be written by hand** to the event log, e.g. “Valve V12 replaced” or “Setpoint changed to 65 °C” – so the same file later tells why a trend changed.

- In the logger: **File → Note to the event log …** (Ctrl+M). In offline mode the time of **ruler 1** is preset – so a point in the trend can be commented afterwards.
- In the event viewer: **Add note …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/notiz.png" class="align-center" alt="images/en/notiz.png" />
<figcaption>Time, text and author of a note.</figcaption>
</figure>

Time (default: now), text (also multi-line) and author (default: Windows or Linux user name) can be chosen freely. Notes are stored as kind `NOTIZ` in the file, appear in the viewer with a green background and 📝 and need no acknowledgement. The filter **notes only** shows only them.

``` text
18;2026-10-16 09:12:00.000;NOTIZ;Notiz;Notiz;Valve V12 replaced;mmuster
```

---

← [Database recording](en-Database-recording) · [Recording by trigger (pre- and post-trigger)](en-Recording-by-trigger-pre--and-post-trigger) →
