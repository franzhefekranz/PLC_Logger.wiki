# CSV files

## File name and location

For each recording a new file is created in the CSV folder: `<CSV name>_YYYYMMDD_HHMMSS.csv`, e.g. `log_20261012_080000.csv` (in demo mode `demo_...`).

## Limiting the file size and archiving

In the configuration the number of records per CSV file can be limited (*Max. records per file*, `0` = unlimited). When the number is reached, the following happens automatically:

1.  The file is closed and zipped.

2.  The ZIP is stored in the following folder structure:

    ``` text
    <archive folder>/<CSV name>/<year>/<month>/<day>/<file name>.zip
    ```

    Example: `archiv/log/2026/10/12/log_20261012_080000.zip`

3.  The original CSV file is only deleted after the archive has been checked successfully.

4.  The recording continues without interruption in a new CSV file.

Notes:

- **Year, month and day** are taken from the date of the *first record* of the file. The folder name `<CSV name>` is the name set in the configuration (in demo mode `demo`).
- Zipping runs in the background and does not slow down the recording. The result appears in the status line. If archiving fails, the CSV file stays in the CSV folder.
- If the recording is ended with **■ Stop**, the current file stays unzipped in the CSV folder. Only full files are archived.
- Archived files can be opened directly as ZIP with **Load CSV**.
- The display in the logger works independently of the files; when a file is loaded, only its content is shown.

Rule of thumb for the file size: records per file = duration ÷ sampling interval. At an interval of 200 ms there are 5 records per second, i.e. 432,000 per day; a limit of 100,000 records then corresponds to about 5.5 hours per file.

## Cleaning up old recordings

So that the disk or the database does not fill up, the logger can delete old recordings itself – by **period** (*Delete after … days*) and/or by **storage space** (*Use at most … MB*). Both limits are switched off by default (*never* or *unlimited*).

- **CSV and archive** (tab *Recording*): only the files of this logger are affected – `<CSV name>_*.csv` in the CSV folder and the ZIP files under `<archive folder>/<CSV name>/`. The decisive time is the last change of a file (= end of the recording in it). The CSV file currently being written is never deleted; archive folders that became empty are removed.
- **Database** (tab *Database*): values older than *n days* are deleted – row by row (in portions) for SQLite and MariaDB, whole chunks for TimescaleDB (`drop_chunks`), whole daily partitions for QuestDB. The storage limit exists for SQLite only: if the values take up more than *n MB*, the oldest day is deleted at a time. The file does not get smaller, the freed space is reused for new values (to shrink it: `VACUUM` with a SQLite tool). InfluxDB 3, VictoriaMetrics and Prometheus manage the retention period themselves (setting on the server).

The check runs when recording starts and then every hour, also in headless operation. What was deleted is shown in the status bar or the log (“\[Clean-up\] …”).

<div class="warning">

<div class="title">

Warning

</div>

Deleted recordings cannot be restored. Choose the limits so that the data is kept as long as it is needed (e.g. retention obligations).

</div>

## Format

- Separator: semicolon (`;`), decimal separator: point
- Character set: UTF-8
- First row: column headers

| Column    | Content                                                                                  |
|-----------|------------------------------------------------------------------------------------------|
| `Zeit`    | Timestamp with milliseconds, e.g. `2026-10-11 10:59:30.927`                              |
| `Epoch`   | Unix time in seconds with three decimals (milliseconds), e.g. `1791716370.927`           |
| Variables | One column per variable, named after the variable. An empty field means: no valid value. |

Example:

``` text
Zeit;Epoch;Temperatur;Pumpe
2026-10-11 10:59:30.927;1791716370.927;51.234;1
2026-10-11 10:59:31.127;1791716371.127;51.301;1
```

<div class="note">

<div class="title">

Note

</div>

When the file is opened in Excel, Excel shows milliseconds only if the column is formatted accordingly (custom number format `yyyy-mm-dd hh:mm:ss.000`). The values in the file itself always contain the milliseconds.

</div>

## Loading a CSV file

**Load CSV** opens one or more CSV or ZIP files (for ZIP archives the first CSV in the archive) and shows them in offline mode; several files are joined by time (see below). A running recording is stopped. The column `Epoch` is used for the display. Variables whose name exists in the current configuration take over colour and assignment to chart and Y axis; unknown variables appear on the first Y axis of the first chart.

## Joining several CSV files

**File › Join CSV files and save …** chooses several recordings (CSV or archived ZIP files, also from different archive folders) and joins them into one; the result is saved as a **new CSV file** (suggestion: `<CSV name>_<start>-<end>.csv`) and shown offline. The chosen files stay unchanged.

- The order of the selection does not matter: all rows are sorted by time.
- Columns are matched by variable name. If a variable is missing in a file (e.g. added later), it stays empty there.
- Duplicate times (overlapping files) are taken over only once.
- At gaps between the files (e.g. between two captures by trigger) an empty row is inserted so that the curves are interrupted there.

If you only want to view the files, simply choose them together in **Load CSV** – then without saving.

## Exporting values (CSV/Excel)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/export_dialog.png" class="align-center" style="width:55.0%" alt="images/en/export_dialog.png" />
<figcaption>Dialog “Export values”.</figcaption>
</figure>

**File › Export values (CSV/Excel) …** (`Ctrl+Shift+E`) saves measurements as CSV or Excel file (`.xlsx`). The basis is the whole recording in memory or the loaded CSV file or database time range.

- **Time range:** *Between ruler 1 and ruler 2* (offline only; the same data points as the statistics of the value table), *Visible section* or *All data*.
- **Only visible variables:** hidden curves are left out.
- **Downsampling:** reduces the values to a fixed time grid (e.g. 1 s or 60 s), e.g. to make long recordings smaller for Excel or a report. Method per interval: *Mean*, *Minimum*, *Maximum*, *First value* or *Last value*. The timestamp of a row is the start of its interval; intervals without data points are omitted. BOOL variables stay 0/1 (with the mean, 1 applies if the signal was on in the interval). The dialog shows how many rows will be created at most.

The format follows the file extension or the chosen file type:

- **CSV:** same structure as the recording (`Zeit;Epoch;variables …`, semicolon, decimal point) – the file can be opened again with **Load CSV**.
- **Excel:** column A date and time (with milliseconds), column B `Epoch`, then one column per variable; missing values stay empty. A worksheet holds at most 1,048,575 rows – use downsampling or save as CSV for more data points.

---

← [Switching and translating the language](en-Switching-and-translating-the-language) · [Developing drivers](en-Developing-drivers) →
