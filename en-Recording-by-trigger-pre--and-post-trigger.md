# Recording by trigger (pre- and post-trigger)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_aufzeichnung_trigger.png" class="align-center" style="width:90.0%" alt="images/en/config_aufzeichnung_trigger.png" />
<figcaption>Tab Recording: recording by trigger with start condition, pre- and post-trigger time.</figcaption>
</figure>

Instead of recording continuously, the logger can write to the CSV file and database only when something happens – with the values **before** the event (pre-trigger) and **after** it (post-trigger). Typical applications: fault analysis, test cycles, batches.

**Settings** (configuration program, tab *Recording*):

- **Recording:** *By trigger with pre- and post-trigger time*.
- **Start condition:** a condition as for triggers, e.g. `{Druck} > 5`, `{Störung} == 1` or `abs(ddt({Kraft})) > 100`; **…** opens the formula editor with variable list and check. All variables including the calculated ones can be used.
- **Pre-trigger:** this many seconds before the trigger are saved as well. For this the logger keeps the latest measurements in a **ring buffer**.
- **Post-trigger:** saving continues this long after the condition has ended. If the condition becomes true again during this time, the capture is extended.
- **max.:** maximum duration of a capture (*unlimited* = 0). After that the capture ends even if the condition is still met; the next one only starts after the condition has been false once.

**Sequence:** After the start the status bar shows *⏸ waiting for trigger*. When the condition becomes true, a capture begins (*⏺ Capturing*): a **new CSV file** (`<CSV name>_<date>_<time>.csv`) with the pre-trigger values and all following values up to the end of the post-trigger time. Each capture gets its own file; it stays in the CSV folder. With a database, the same rows are written to the database. Start and end are logged as event *Aufnahme* (capture; priority *Info*, no acknowledgement required) in the event log and appear as a green [trigger mark](en-Logger#trigger-marks-on-the-time-axis) in the chart.

The **display** in the logger (and in the web server) always continues, also between the captures. If the start condition is faulty (e.g. unknown variable), the logger reports it and records continuously to be on the safe side.

<div class="tip">

<div class="title">

Tip

</div>

Several captures can be joined into one file again with **File › Join CSV files and save …** (see [Joining several CSV files](en-CSV-files#joining-several-csv-files)).

</div>

---

← [Triggers and event log](en-Triggers-and-event-log) · [PID controller tuning](en-PID-controller-tuning) →
