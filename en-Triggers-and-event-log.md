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
- **Show in chart** (button or right-click on a row, only in the logger): the logger switches to offline mode and shows the time range around the event, **ruler 1** on the start (coming), **ruler 2** on the end (going). If the values are no longer in memory, it loads them from the database of the configuration (if one is set; 10 minutes before and after the event), otherwise the matching CSV file from the CSV folder or the archive.
- **Open folder** shows the event file in the file manager.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/ereignis_diagramm.png" class="align-center" style="width:95.0%" alt="images/en/ereignis_diagramm.png" />
<figcaption>After “Show in chart”: time range around the event, ruler 1 on coming, ruler 2 on going.</figcaption>
</figure>

The viewer can also be started **on its own** – e.g. next to a headless logger or on another computer with access to the file (network drive):

``` text
PLCLogger.exe --ereignisse                        (event log of the last used configuration)
PLCLogger.exe --ereignisse plant.json             (event log of this configuration)
PLCLogger.exe --ereignisse D:\logs\log_ereignisse.csv
```

The installed version has the shortcut *PLC Ereignisprotokoll* in the start menu for this. In the configuration program **Show event log …** opens the same viewer.

## Notifications

When an event comes, the logger can pass it on immediately – by **e-mail**, into a **Microsoft Teams** or **Slack** channel, to any **webhook** (JSON), as a **push message to the phone** with the app *ntfy* or via **Telegram**. Set it up in the configuration program, tab *Triggers & events*, **Notifications …**; next to it you see whether and where notifications go.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/benachrichtigungen.png" class="align-center" style="width:60.0%" alt="images/en/benachrichtigungen.png" />
<figcaption>Notifications: at the top when to notify, below one tab per channel.</figcaption>
</figure>

**When to notify:**

- **Notify on events** – main switch.
- **Priority** – from *Info*, *Warning* (default) or only *Alarm*.
- **Only triggers** – empty = all; otherwise the names separated by commas.
- **Also notify when an event goes** – an additional message when the condition is no longer met (only if the coming was notified).
- **Lock time per trigger** (default 300 s) – if the same trigger comes again within this time, no further message is sent; the next message states how many were suppressed. Prevents message floods from a fluttering signal.

The message contains priority, trigger, message text, time, project and computer name.

**Channels** (one tab each, can be enabled individually):

- **E-mail:** SMTP server, port (587 with STARTTLS, 465 with SSL/TLS, 25 unencrypted), user and password (empty = without login), sender and recipients (several separated by commas).
- **Teams / Slack / Webhook:** *Microsoft Teams (Workflows)* – in the Teams channel under *Workflows* create the template "Post to a channel when a webhook request is received" and enter its address; the message appears as a card, alarms in red. *Slack* – address of an *incoming webhook*. *Generic (JSON)* – sends title, text, trigger, priority, type (KOMMT/GEHT), time, project and computer as JSON by POST, e.g. to Node-RED, Home Assistant or your own system.
- **ntfy (push):** install the app *ntfy* on the phone and subscribe to a topic; enter the address with topic here, e.g. `https://ntfy.sh/plant-4711-xyz`. Alarms arrive with the highest urgency. On `ntfy.sh` anybody who knows the name of the topic can read along – choose a name that is hard to guess or run your own ntfy server (then enter an access token if needed).
- **Telegram:** create a bot with *@BotFather* (gives the bot token), send the bot a message and enter the chat ID (e.g. via *@userinfobot*).

**Send test message** sends a test via all enabled channels and shows ✓ or the error for each channel. Sending happens in the background, recording does not wait for it; errors (server not reachable, wrong login) are shown in the status bar or the log file. Notifications also work in headless operation – the computer needs access to the mail server or the internet for this.

<div class="note">

<div class="title">

Note

</div>

Passwords and tokens are stored in plain text in the configuration file. Make the file accessible to authorised persons only and use a separate account for e-mail.

</div>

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
