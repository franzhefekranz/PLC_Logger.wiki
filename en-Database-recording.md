# Database recording

The measurements can be written to a database **in addition to or instead of** the CSV file – e.g. for evaluation with SQL or display in Grafana. The settings are in the configuration program in the tab **Database**; the CSV file is switched on or off with the tick **Write CSV file** in the tab *Recording*.

| Field                     | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Database                  | *None*, *SQLite (file)*, *MariaDB / MySQL*, *TimescaleDB / PostgreSQL*, *QuestDB*, *InfluxDB 3 Core*, *VictoriaMetrics* or *Prometheus (remote write)*.                                                                                                                                                                                                                                                                                                    |
| Server / port             | Host name or IP address of the database server; port *default* = 3306 (MariaDB), 5432 (PostgreSQL/TimescaleDB), 9000 (QuestDB), 8181 (InfluxDB 3) or 8428 (VictoriaMetrics) or 9090 (Prometheus). For QuestDB, InfluxDB, VictoriaMetrics and Prometheus a complete URL may also be entered here, e.g. `https://server:8181` (encrypted; the port field then does not apply).                                                                               |
| Database name             | Name of the database on the server. MariaDB/PostgreSQL: it must already exist, the program creates the table itself. InfluxDB 3: created if needed. Not relevant for QuestDB, VictoriaMetrics and Prometheus (one database per server).                                                                                                                                                                                                                    |
| User / password           | Access data. The user needs the rights CREATE (at the first start) and INSERT. The password is stored in plain text in the configuration file. QuestDB, InfluxDB, VictoriaMetrics and Prometheus: user and password are sent with HTTP basic authentication; **without user the password is used as token** (InfluxDB 3: token `apiv3_…`, QuestDB Enterprise, VictoriaMetrics behind *vmauth*, Prometheus behind a proxy); both empty = no authentication. |
| SQLite file               | File name of the SQLite database; a relative path refers to the data folder of the program.                                                                                                                                                                                                                                                                                                                                                                |
| Table                     | Name of the table (default `messwerte`; letters, digits, `_`). VictoriaMetrics and Prometheus: the metric is called *table* + `_wert`, i.e. `messwerte_wert`.                                                                                                                                                                                                                                                                                              |
| Write changes only        | A value is only written if it has changed, but at least every minute. Saves a lot of space for slowly changing values.                                                                                                                                                                                                                                                                                                                                     |
| Delete after, Use at most | Delete old values automatically (see [Cleaning up old recordings](en-CSV-files#cleaning-up-old-recordings)): after *n days* (SQLite, MariaDB, PostgreSQL/TimescaleDB, QuestDB) or when the values take up more than *n MB* (SQLite only).                                                                                                                                                                                                                                              |
| Test database             | Connects, creates the table and reports the result.                                                                                                                                                                                                                                                                                                                                                                                                        |

**Table structure** (one row per value, “narrow” format):

| Column     | Type                                                                                                         | Content                                                                 |
|------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| `zeit`     | SQLite: text, MariaDB: `DATETIME(3)`, PostgreSQL: `TIMESTAMPTZ`, QuestDB: `TIMESTAMP` (designated timestamp) | Time of the measurement in **UTC** with milliseconds                    |
| `projekt`  | Text (QuestDB: `SYMBOL`)                                                                                     | Project name from the configuration (several loggers can share a table) |
| `variable` | Text (QuestDB: `SYMBOL`)                                                                                     | Name of the variable                                                    |
| `wert`     | Floating point number                                                                                        | Measured value (BOOL as 0/1)                                            |

Invalid values (e.g. during a connection failure) are not written. An index on `variable, zeit` speeds up queries of single variables. With **TimescaleDB** the table automatically becomes a *hypertable* (partitioned by time); if the extension is not installed, a normal PostgreSQL table is created and the status line reports this.

**QuestDB** is addressed via its HTTP interface (default port 9000, the same port as the web console): the values are sent in *InfluxDB Line Protocol* to `/write`, read-mode queries to `/exp`. The table is created partitioned by day; from QuestDB 7.3 with deduplication on `zeit, projekt, variable` – a batch sent again after a failure thus does not create duplicate rows (older versions: without deduplication, the status line reports this). An empty project name is stored as `NULL`.

**InfluxDB 3** (Core or Enterprise) is also addressed via HTTP (default port 8181): values in line protocol to `/api/v3/write_lp`, queries with SQL to `/api/v3/query_sql`. The program creates database and table (tags `projekt` and `variable`, field `wert`); in InfluxDB the time column is called `time` instead of `zeit`. The same variable at the same time overwrites itself, so no duplicate rows arise. If authentication is enabled (default in InfluxDB 3), enter the token (`influxdb3 create token --admin`) in the field *Password* and leave *User* empty.

**VictoriaMetrics** stores time series instead of tables: each variable becomes a series of the metric `messwerte_wert` with the labels `projekt` and `variable`. Writing uses line protocol to `/write`, reading the Prometheus interface (read mode: raw data via `/api/v1/export`, averages via `/api/v1/query_range`). VictoriaMetrics stores timestamps with milliseconds and by default keeps data for one month only (command-line parameter `-retentionPeriod`).

**Prometheus** stores time series like VictoriaMetrics (metric `messwerte_wert`, labels `projekt` and `variable`). Writing uses **remote write** (`/api/v1/write`, protobuf with snappy compression, no additional library); Prometheus must be started with `--web.enable-remote-write-receiver` for this, otherwise the status line reports “Remote write is not enabled”. Reading uses the HTTP interface (read mode: raw data hour by hour via `/api/v1/query`, averages via `/api/v1/query_range`; first and last time in the overview are accurate to about 1/2000 of the retention period). Prometheus only accepts values per series in chronological order and at most about one hour old. It rejects older values (e.g. written after a long outage); the logger discards such batches, reports them (“… values rejected”) and counts them in the tooltip of the database LED. Remedy: `storage: tsdb: out_of_order_time_window: 1d` in the Prometheus configuration. The retention period is set with the command-line parameter `--storage.tsdb.retention.time` (default 15 days).

Example queries:

``` sql
-- Trend of a variable in the last hour (PostgreSQL/TimescaleDB)
SELECT zeit, wert FROM messwerte
 WHERE variable = 'Temperatur' AND zeit > now() - interval '1 hour' ORDER BY zeit;

-- Minute averages (TimescaleDB)
SELECT time_bucket('1 minute', zeit) AS minute, avg(wert)
  FROM messwerte WHERE variable = 'Temperatur' GROUP BY minute ORDER BY minute;

-- Latest values of all variables (MariaDB / SQLite)
SELECT variable, MAX(zeit) FROM messwerte GROUP BY variable;

-- Minute averages (QuestDB)
SELECT zeit, avg(wert) FROM messwerte WHERE variable = 'Temperatur' SAMPLE BY 1m;

-- Latest value per variable (QuestDB)
SELECT * FROM messwerte LATEST ON zeit PARTITION BY variable;

-- Minute averages (InfluxDB 3)
SELECT date_bin(INTERVAL '1 minute', time) AS minute, avg(wert) FROM messwerte
 WHERE variable = 'Temperatur' AND time > now() - INTERVAL '1 hour' GROUP BY 1 ORDER BY 1;
```

For VictoriaMetrics and Prometheus (PromQL, e.g. in Grafana):

``` text
messwerte_wert{variable="Temperatur"}                          # trend
avg_over_time(messwerte_wert{variable="Temperatur"}[1m])       # minute average
last_over_time(messwerte_wert{projekt="Anlage 1"}[1h])         # latest value per variable
```

**Operation:**

- Writing is done in a separate thread about once per second in batches; display and reading from the controller are not slowed down by this.
- In the status bar (and in the web server) a separate **LED “Database”** shows the state; the tooltip gives the number of values written.
- If the database cannot be reached, the values stay in memory (up to about 2 million values) and are written after reconnecting. Values not yet written when exiting are reported in the status line.
- **Drivers:** SQLite is included in Python. MariaDB needs `PyMySQL`, TimescaleDB/PostgreSQL `psycopg` (`pip install PyMySQL "psycopg[binary]"`); both are included in the installer. QuestDB, InfluxDB 3, VictoriaMetrics and Prometheus need no library.
- For Grafana: create a data source *MySQL* or *PostgreSQL* (QuestDB: plugin *QuestDB* or *PostgreSQL* on port 8812; InfluxDB 3: *InfluxDB* with query language *SQL*; VictoriaMetrics and Prometheus: *Prometheus*); the time column is `zeit` (InfluxDB: `time`, UTC).
- **Test environment:** in the folder `docker`, `docker compose up -d` starts TimescaleDB, QuestDB, InfluxDB 3 Core, VictoriaMetrics, Prometheus and Grafana with ready-made data sources (access data in `docker/.env`). SQLite files can be read with Grafana's SQLite plugin.

## Read mode: displaying recordings from the database

In the logger, **File › Load from database …** (`Ctrl+D`) loads a freely chosen time range from the database and displays it in **offline mode** – with rulers, value table, screenshots and PID tuning as with a loaded CSV file. It reads from the database of the loaded configuration; the database is only read, a running recording (also of another logger) can continue writing meanwhile.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/datenbank.png" class="align-center" style="width:85.0%" alt="images/en/datenbank.png" />
<figcaption>Dialog “Load from database”: choose variables, time range and resolution.</figcaption>
</figure>

| Area                                    | Meaning                                                                                                                                                                                                                                                                                                                    |
|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Database                                | Shows the source. **Choose SQLite file …** reads any SQLite file instead (e.g. a copy from another computer); **Database of the configuration** returns.                                                                                                                                                                   |
| Project                                 | Project name under which the values were stored (default: project of the configuration). *(all projects)* combines variables of the same name of all projects.                                                                                                                                                             |
| Variables                               | All variables in the database with first and last time and number of values. Initially the variables of the current configuration are ticked. **All**, **None**, **As in configuration** and the filter field help with many variables.                                                                                    |
| Time range                              | **From** / **To** (local time) with calendar, or by button: *Last hour*, *Last 24 h*, *Last 7 days*, *Last 30 days* (each up to the last stored value of the chosen variables), *Today*, *Yesterday*, *All*.                                                                                                               |
| Resolution                              | *Automatic*: raw data as long as there are at most 20,000 points per variable, otherwise averages on a suitable grid (1 s, 2 s, 5 s … 1 day). *Raw data*: every stored value. *Average per 1 s … per day*: fixed grids. The averages are computed by the database itself – so even months of data can be surveyed quickly. |
| Fill missing values with the last value | For recordings with **Write changes only** (preset there): a missing value means “unchanged”, the curve runs continuously. Without tick gaps appear.                                                                                                                                                                       |
| Count values                            | Determines the exact number of values in the time range (above it there is an estimate from the variable list).                                                                                                                                                                                                            |

**Load and display** reads the values in the background; the progress is shown at the bottom of the window, **Cancel** stops reading. Then the logger switches to offline mode. Colours, charts and axes come from the configuration; variables missing there appear in the first chart. The status line gives source, time range and resolution. A running recording is stopped when loading (as when loading a CSV file); **▶ Start** begins a new one.

Notes:

- Timestamps are stored in UTC in the database; they are displayed in local time.
- With averages the timestamp is in the middle of the grid interval (e.g. 10:00:30 for 10:00:00 to 10:00:59). Minimum and maximum within an interval are not visible – choose raw data or a finer grid for short peaks.
- To protect memory, the logger reads at most 20 million values at once; above that a note asks you to choose a shorter time range or averages.
- With MariaDB and PostgreSQL the user only needs the SELECT right.

---

← [Headless operation (recording only)](en-Headless-operation-recording-only) · [Triggers and event log](en-Triggers-and-event-log) →
