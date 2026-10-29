# Configuration program (`plc_config.py`)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_gesamt.png" class="align-center" style="width:90.0%" alt="images/en/config_gesamt.png" />
<figcaption>The configuration program: tabs at the top, assignment tree on the left, variable table on the right.</figcaption>
</figure>

## Project, controllers and settings

The upper part of the window is divided into several tabs.

**Tab “Project & controllers”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_projekt_steuerungen.png" class="align-center" style="width:80.0%" alt="images/en/config_projekt_steuerungen.png" />
<figcaption>Tab “Project &amp; controllers”.</figcaption>
</figure>

<table>
<colgroup>
<col style="width: 30%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th>Field</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Project name</td>
<td>Freely chosen name of the project. It appears in the window titles, in the web server and in the log.</td>
</tr>
<tr class="even">
<td><p>Controllers (table)</p></td>
<td><p>One row per controller with the columns:</p>
<ul>
<li><strong>Name</strong> – unique, also used for the status LED.</li>
<li><strong>Driver</strong> – choice of all loaded drivers (<code>s7</code>, <code>tia</code>, <code>logo</code>, <code>clx</code>, <code>pccc</code>, <code>modbus</code>, <code>opcua</code>, <code>ads</code>, <code>fins</code> … and own ones). When the driver is changed, the connection parameters are set to its defaults; the IP address is kept. The type lists of this controller's variables adapt.</li>
<li><strong>Connection</strong> – short description of the connection, e.g. <code>192.168.0.1, Rack 0/Slot 1</code> or <code>192.168.0.10:502, Unit 1</code>.</li>
<li><strong>…</strong> – opens the connection's <strong>settings dialog</strong> (see below). Double-clicking <em>Connection</em> has the same effect.</li>
<li><strong>Interval</strong> – time between two measurements of this controller, 10 to 60000 ms.</li>
<li><strong>Active</strong> – disabled controllers are not read.</li>
</ul>
<p>Change the list with <strong>+ Controller</strong> and <strong>Remove controller</strong>; when a controller is removed, its variables and blocks move to the first controller.</p>
<p><strong>Scan network …</strong> finds reachable controllers: in the <em>range</em> (suggestion: the own network, e.g. <code>192.168.0.0/24</code>; also <code>192.168.0.10-50</code> or single addresses, separated by commas) the scan asks for EtherNet/IP devices by broadcast and tries connections on the ports of S7 (102), Modbus (502), EtherNet/IP (44818), OPC UA (4840), ADS (48898), FINS (9600), SLMP (5007) and Keyence (8501). With <em>Read device identity</em> it shows module, order number, station and slot of S7 CPUs, and product name, vendor and serial number of EtherNet/IP devices. Each hit gets a driver suggestion (S7-1200/1500: <code>tia</code>, other S7: <code>s7</code> with the slot found, Logix: <code>clx</code>, OPC UA with endpoint, ADS with AMS Net ID <em>IP</em>.1.1 …); <strong>Add as controller</strong> adds the ticked hits with their address. Addresses already configured are marked and not preselected. Devices behind routers are only found if their range is given; a firewall can block ports.</p></td>
</tr>
</tbody>
</table>

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/netzwerksuche.png" class="align-center" style="width:95.0%" alt="images/en/netzwerksuche.png" />
<figcaption>Scan network: controllers found with identity and driver suggestion; the address already configured is not preselected.</figcaption>
</figure>

**Connection settings dialog.** The dialog is built from the driver's parameters (text fields, numbers, choice lists, password fields). Rarely needed parameters are in the *Advanced* section. At the bottom the dialog shows whether the required library is installed (✓ or ✗ with error message). On **OK** the driver checks the input (e.g. an empty IP address). The parameters of the built-in drivers are described in the chapter [Controllers and drivers](en-Controllers-and-drivers).

In the logger, each controller is read by **its own thread**. The interval applies per controller; a slow or failed controller does not slow down the others. The measurements of all controllers – whatever their driver – are merged into one common CSV file (one column per variable).

**Menu “Driver”**

- **Installed drivers …** – overview of all loaded drivers with ID, name, required library and its state; below, drivers that could not be loaded (with error message), and the folder for own drivers.
- **Open folder for own drivers …** – creates the folder `treiber` in the data folder (if necessary), copies the template `_vorlage.py` into it and opens it in the file manager (see [Developing drivers](en-Developing-drivers)).

**Tab “Recording”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_aufzeichnung.png" class="align-center" style="width:80.0%" alt="images/en/config_aufzeichnung.png" />
<figcaption>Tab “Recording”.</figcaption>
</figure>

| Field                           | Meaning                                                                                                                                                                                                                                                                                                        |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Write CSV file                  | Switches the CSV file on or off (e.g. off if recording only to a database; see [Database recording](en-Database-recording)).                                                                                                                                                                                              |
| CSV folder                      | Target folder for the log files. A relative path refers to the program folder.                                                                                                                                                                                                                                 |
| CSV name                        | Name of the recording. It is the prefix of the file names and the name of the archive subfolder (default: `log`). The characters `\ / : * ? " < > |` are not allowed.                                                                                                                                          |
| Max. records per file           | Upper limit for the number of records (rows) per CSV file. `0` = unlimited. When the number is reached, the file is zipped and archived (see [Limiting the file size and archiving](en-CSV-files#limiting-the-file-size-and-archiving)).                                                                                                             |
| Archive folder                  | Base folder of the archive (default: `archiv`). A relative path refers to the program folder.                                                                                                                                                                                                                  |
| Archive when closing            | If ticked (default), the current, not yet full CSV file is also zipped and archived when the logger is closed.                                                                                                                                                                                                 |
| Delete after, Use at most       | Clean-up of old recordings of this logger (CSV files and archive ZIPs): files whose last change is more than *n days* ago are deleted; if all together take up more than *n MB*, the oldest are deleted until the limit is met. *never*/ *unlimited* (0) = off. See [Cleaning up old recordings](en-CSV-files#cleaning-up-old-recordings). |
| Recording                       | *Continuous* (default) or *By trigger with pre- and post-trigger time*: then data is only saved while the start condition is met (see [Recording by trigger (pre- and post-trigger)](en-Recording-by-trigger-pre--and-post-trigger)).                                                                                                  |
| Start condition                 | Condition as for triggers, e.g. `{Druck} > 5 or {Störung} == 1`; **…** opens the formula editor.                                                                                                                                                                                                               |
| Pre-trigger, post-trigger, max. | Seconds before the trigger (ring buffer), after the end of the condition, and the maximum duration of a capture (*unlimited* = 0).                                                                                                                                                                             |

**Tab “Display”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_anzeige.png" class="align-center" style="width:80.0%" alt="images/en/config_anzeige.png" />
<figcaption>Tab “Display”.</figcaption>
</figure>

| Field                        | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Display window (online)      | Width of the visible time window in online mode, in seconds.                                                                                                                                                                                                                                                                                                                                                           |
| Default page layout          | Layout at start: *Stacked*, *Side by side* or *Tabs*.                                                                                                                                                                                                                                                                                                                                                                  |
| Charts on one page           | *Automatic* (like the default layout), *Stacked*, *Side by side* or *Grid*.                                                                                                                                                                                                                                                                                                                                            |
| Grid columns                 | Number of columns for *Grid*; *automatic* derives it from the number of charts.                                                                                                                                                                                                                                                                                                                                        |
| Show bars for current values | Switches the narrow bars next to the charts on by default.                                                                                                                                                                                                                                                                                                                                                             |
| Bar width                    | Width of a bar in pixels (4 … 40, default 14).                                                                                                                                                                                                                                                                                                                                                                         |
| Logo                         | Image file, e.g. the company logo. It appears in the logger at the top right of the menu bar (28 pixels high), on the web pages (charts, process view, login) and in the header of PDF reports and IO check protocols. PNG and JPG work everywhere, SVG only in the logger and on the web pages. A relative path refers to the program folder. **Empty = supplied manufacturer logo** (`logo.png`), **“-” = no logo.** |
| Customer logo                | Second logo (e.g. of the customer or plant), shown in the same places to the left of the logo, in the PDF at the top left. Empty = no customer logo.                                                                                                                                                                                                                                                                   |
| Program icon                 | Icon for windows and taskbar of the logger and the event log (PNG, ICO or SVG). Without an entry the program's own icon is used (folder `icons`, otherwise `app.ico`). The configuration program and the IO check keep their own icons.                                                                                                                                                                                |

**Tab “Database”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_datenbank.png" class="align-center" style="width:80.0%" alt="images/en/config_datenbank.png" />
<figcaption>Tab “Database”.</figcaption>
</figure>

Choice and access data of a database that is recorded to in addition to or instead of the CSV file (SQLite, MariaDB/MySQL, TimescaleDB/PostgreSQL, QuestDB, InfluxDB 3, VictoriaMetrics, Prometheus), with the button **Test database**. Details in the chapter [Database recording](en-Database-recording).

**Tab “Triggers & events”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_trigger_ereignis.png" class="align-center" style="width:80.0%" alt="images/en/config_trigger_ereignis.png" />
<figcaption>Tab “Triggers &amp; events”.</figcaption>
</figure>

Shows the number of triggers defined. **Edit triggers …** opens the trigger editor, **Show event log …** the event viewer, and *Event file* sets where the event log is stored (empty = next to the CSV file). Details in the chapter [Triggers and event log](en-Triggers-and-event-log).

**Tab “Reports (PDF)”**

| Field                           | Meaning                                                                                                                       |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Create PDF report automatically | At the end of each period the logger writes a report (also in headless operation); a partial report is created when stopping. |
| Period                          | *Shift*, *Day*, *Week* (from Monday) or *Month*.                                                                              |
| Shift starts                    | Times separated by commas, e.g. `06:00,14:00,22:00`.                                                                          |
| Day start                       | Time at which day, week and month begin (e.g. `06:00` for a production day).                                                  |
| Folder                          | Target folder (default `berichte` in the data folder).                                                                        |

Details in the chapter [PDF reports](en-PDF-reports).

**Tab “Web server & headless”**

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_web_headless.png" class="align-center" style="width:80.0%" alt="images/en/config_web_headless.png" />
<figcaption>Tab “Web server &amp; headless”.</figcaption>
</figure>

| Field                   | Meaning                                                                                                                                     |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Start web server        | Starts a web server together with the logger (see [Web server (charts in the browser)](en-Web-server-charts-in-the-browser)).                                        |
| Address (host) / port   | `0.0.0.0` makes the server reachable in the whole network, `127.0.0.1` only on the computer itself. Default port: 8080.                     |
| Access code             | Optional. If a code is set, it must be given when opening the page with `?token=CODE`.                                                      |
| Browser refresh         | How often the browser page fetches new data (200 to 60000 ms).                                                                              |
| Headless mode           | The logger starts without user interface and only records (see [Headless operation (recording only)](en-Headless-operation-recording-only)).                           |
| Headless loggers        | **Running loggers …** shows the running headless loggers and stops them cleanly on request; next to it is the number of running loggers.    |
| HTTPS (encrypted)       | Encrypted connection. Without a certificate of your own, the program creates a self-signed one once (folder `web_tls`).                     |
| Certificate / key (PEM) | Optionally your own certificate and key (e.g. from the company CA).                                                                         |
| Login                   | **Users …** creates users with password (only a hash is stored). Without users no login is needed. See [HTTPS and login](en-Web-server-charts-in-the-browser#https-and-login). |

## Structure: charts, Y axes and variables

The display is structured hierarchically:

``` text
Chart
├── Y axis 1 (left)
│   ├── Variable A
│   └── Variable B
└── Y axis 2 (right)
    └── Variable C
```

- Each **chart** appears in the logger as its own movable window.
- Each chart has at least one **Y axis**. The first axis is on the left, all others on the right. Each axis scales independently.
- Each **variable** belongs to exactly one Y axis of one chart.

The tree on the left shows this structure. Below it are the buttons:

| Button       | Effect                                                                                                                                                                       |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **+ Chart**  | Creates a new chart with one Y axis.                                                                                                                                         |
| **+ Y axis** | Adds another Y axis to the selected chart (or the chart of the selection).                                                                                                   |
| **Remove**   | Removes the selected chart, Y axis or variable. Affected variables move to the first axis or the first chart. The last chart and the last axis of a chart cannot be removed. |

## Properties of chart and Y axis

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_eigenschaften.png" class="align-center" style="width:90.0%" alt="images/en/config_eigenschaften.png" />
<figcaption>Properties of the selected chart or Y axis.</figcaption>
</figure>

Select a chart or a Y axis in the tree. In the *Properties* area below you can change:

| Field         | Meaning                                                                                                                                                                                                                         |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name          | Name of the chart or Y axis (shown as title or axis label).                                                                                                                                                                     |
| Page (tab)    | *Charts only.* Charts with the same page name are shown together on one page (tab or dock), e.g. `Process` or `Alarms`. Empty = default page (see [Pages, charts and layout](en-Logger#pages-charts-and-layout)).                                         |
| Controller    | *Charts only.* Tick **PID controller tuning** and **Settings …**: define setpoint, process value and controller output for calculating the controller parameters in the logger (see [PID controller tuning](en-PID-controller-tuning)). |
| Auto scaling  | *Y axes only.* Active: the axis adapts automatically to the visible data. Inactive: the fixed limits *Y min* and *Y max* apply.                                                                                                 |
| Y min / Y max | Fixed axis limits. *Y max* must be greater than *Y min*.                                                                                                                                                                        |

## Creating variables

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_variablen.png" class="align-center" style="width:90.0%" alt="images/en/config_variablen.png" />
<figcaption>The variable table with controller, address, type, colour and formula.</figcaption>
</figure>

Each row of the variable table describes one value of a controller:

| Column         | Meaning                                                                                                                                                                                                                                                                                        |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name           | Unique name (also used as CSV column header). The character `;` is not allowed.                                                                                                                                                                                                                |
| Controller     | Controller the variable is read from (choice from the controller table). It determines the driver and thus the address notation and the possible types.                                                                                                                                        |
| Chart › Y axis | Assignment of the variable (choice list or drag & drop, see below).                                                                                                                                                                                                                            |
| Address        | Address in the driver's notation, e.g. `DB10.DBD4` (`s7`), `Anlage_DB.Motor[2].Drehzahl` (`tia`), `Program:Main.Druck` (`clx`) or `40001` (`modbus`). The cell's tooltip shows examples for the driver of the selected controller. Details in the chapter [Controllers and drivers](en-Controllers-and-drivers). |
| Type           | Data type, choice of the types the driver can read (e.g. `BOOL`, `INT`, `DINT`, `REAL`, `LREAL` …). If the controller of a variable is changed and the new driver does not know the type, it stays visible and is reported as an error when saving.                                            |
| Colour         | Line colour; a click opens the colour picker.                                                                                                                                                                                                                                                  |
| Value display  | Active: the variable appears in the logger's value/ruler table.                                                                                                                                                                                                                                |
| Bars           | Active: a narrow bar is shown for the variable next to the chart.                                                                                                                                                                                                                              |
| Test value     | Result of **Test connection**.                                                                                                                                                                                                                                                                 |
| Formula        | Calculated variables only: the formula (double-click opens the editor).                                                                                                                                                                                                                        |

## Searching and filtering variables

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_variablen_filter.png" class="align-center" style="width:90.0%" alt="images/en/config_variablen_filter.png" />
<figcaption>Search field and filters above the variable table.</figcaption>
</figure>

Above the variable table there are a **search field** and two choice lists (`Ctrl+F` jumps to the search field):

- **Search text** – searches name, address, formula, assignment (chart › Y axis), type and controller; case does not matter. Several words must all match (`temp db10`), `*` and `?` are wildcards (`DB?.DBD*`), a word with a leading `-` excludes (`temp -setpoint`).
- **Controller** – only variables of one controller (calculated variables stay visible).
- **Kind** – *read only*, *computed only* or *without address* (incomplete rows).

On the right you see how many variables are currently shown (*12 of 340*); the search field has a yellow background while a filter is active. Hidden variables stay in the configuration and are saved as well. **Remove** deletes only selected, visible rows. A newly created variable that does not match the filter resets the filter.

## Assignment by drag & drop

Variables can be moved in the tree with the mouse:

- **Drop onto a Y axis:** the variable then belongs to this axis.
- **Drop onto another variable:** the variable takes over the Y axis (and thus the chart) of the target variable.
- **Drop onto a chart:** the variable is assigned to the first Y axis of this chart.

The choice list *Chart › Y axis* in the table and the tree are always in sync.

## Calculated variables (formulas)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/formeleditor.png" class="align-center" style="width:90.0%" alt="images/en/formeleditor.png" />
<figcaption>The editor for calculated variables.</figcaption>
</figure>

Besides the variables read from the PLC you can create **calculated variables** whose values the logger computes from other variables at every measurement. They appear like normal variables in charts, bars, legend, value table and in the CSV file.

**Calculated variable…** opens the editor:

- **Name** of the new variable.
- **Formula** in the text field. Variables are written in curly braces, e.g. `({Temp_Vorlauf} + {Temp_Ruecklauf}) / 2`. A double-click in the variable list inserts the name, a double-click in the function list the function.
- **Check / calculate:** the editor checks the formula (syntax, known variables) and calculates it with freely entered **test values**. The result appears directly below.

The new variable is assigned to the selected chart or Y axis (changeable like any variable). Double-clicking the *Formula* column opens the editor again.

Allowed are:

| Element              | Example / meaning                                                                                                                            |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Arithmetic operators | `+  -  *  /  //  %  **`                                                                                                                      |
| Comparisons, logic   | `<  >  <=  >=  ==  !=`, `and`, `or`, `not`                                                                                                   |
| Condition            | `100 if {Druck} > 5 else 0`                                                                                                                  |
| Constants            | `pi`, `e`, `tau`                                                                                                                             |
| Mathematics          | `abs, min, max, sqrt, sin, cos, tan, asin, acos, atan, atan2, exp, ln, log10, log, floor, ceil, round, hypot, radians, degrees, sign, clamp` |
| Time functions       | `ddt(x)` derivative per second, `integ(x)` integral (x · s), `avg(x, n)` moving average over *n* measurements                                |

Examples:

``` text
{Prozess.Temperatur} * 1.8 + 32               conversion °C to °F
{Druck_Ein} - {Druck_Aus}                     differential pressure
avg({Durchfluss}, 20)                         smoothed flow
integ({Durchfluss}) / 3600                    total quantity (flow in 1/h)
clamp({Fuellstand}, 0, 100)                   limited to 0 … 100
```

Notes:

- If a value cannot be computed (division by 0, missing measurement, invalid range such as `sqrt` of a negative number), the result is *no value* (empty CSV field, gap in the curve).
- A calculated variable may only use variables that are **further up** in the table (real variables always, calculated ones only if defined earlier). This is checked when saving.
- If a variable is renamed, formulas using it must be adapted. The name in the formula must match exactly.
- For security reasons no arbitrary program code is executed, only the elements listed above.
- `ddt`, `integ` and `avg` keep their state during the recording and start anew with every **▶ Start**.
- Calculated variables are not read from the PLC and are missing in **Test connection**.

## Block read mode

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/blockeditor.png" class="align-center" style="width:90.0%" alt="images/en/blockeditor.png" />
<figcaption>The block editor with block table and element tree (name and target per element).</figcaption>
</figure>

Many values of the same kind that lie one after another in the controller are read by the **block read mode** with as few as **one request**; the values are then assigned individually. What a block is depends on the driver:

| Driver                                          | Block                                                                                                                                                                                                                                                       |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `s7`                                            | **Start address** (e.g. `DB10.DBD0`, `MW100`) + count; the elements follow without gaps (`DB10.DBD0`, `DB10.DBD4`, `DB10.DBD8` …; bitwise for `BOOL`). Read with one request.                                                                               |
| `tia`                                           | **Array without index** (e.g. `Mess_DB.Werte`) + **first index** (as in TIA, e.g. 1 for `Array[1..100]`) + count.                                                                                                                                           |
| `clx`                                           | **Array tag without index** (e.g. `Messwerte`, `Program:Main.Temp`) + **first index** + count. BOOL arrays are bit-packed and cannot be read as a block.                                                                                                    |
| `modbus`                                        | **Start address** (e.g. `40001` or `HR0`) + count; the elements follow without gaps (2 registers each for `REAL`: `40001`, `40003` …). The driver merges neighbouring addresses anyway; here a block is mainly a convenient way of creating many variables. |
| `modbus_rtu`                                    | like `modbus`.                                                                                                                                                                                                                                              |
| `opcua`, `ads`                                  | **Array node / array name** (without index) + **first index** + count; read in one request.                                                                                                                                                                 |
| `slmp`, `kvhostlink`, `toyopuc`, `fins`, `logo` | **Start device / address** (e.g. `D100`, `DM100`, `D0100`, `VW100`) + count; elements without gaps (2 words each for `REAL`), consecutive bits for `BOOL`.                                                                                                  |
| `pccc`                                          | **First element** of an N, F, L or B file (e.g. `N7:0`) + count.                                                                                                                                                                                            |
| `s5as511`                                       | **Start address** (e.g. `DB10.DW0`, `MB0`, `E0.0`) + count; elements without gaps.                                                                                                                                                                          |

**Blocks (block read mode)…** opens the editor. Each row is a block with the following data:

| Field                 | Meaning                                                                                                                        |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Name                  | Name of the block. Each element becomes the variable `Name[0]`, `Name[1]`, …, `Name[n-1]`. Not allowed: `; { } [ ]`.           |
| Controller            | Controller the block is read from (determines the driver).                                                                     |
| Start address / array | See the table above; the tooltip shows the driver's notation.                                                                  |
| First index           | Only for drivers with arrays (`tia`, `clx`, `opcua`, `ads`); otherwise disabled.                                               |
| Format                | Data type of the elements (choice of the driver).                                                                              |
| Count                 | Number of values (1 to 1000).                                                                                                  |
| Ring buffer           | Number of records of a ring buffer (see [Ring buffer](#ring-buffer-cycle-synchronous-recording)); *off* = normal block. Drivers `s7`, `tia` and `clx` only. |
| Chart › Y axis        | Assignment of all elements of the block (single elements can be assigned differently in the tree, see below).                  |
| Colour                | The first element gets this colour, the others differ in hue.                                                                  |
| Value display / bars  | Apply to all elements of the block (bars are off by default).                                                                  |
| Range                 | Computed display, e.g. `DB10.DBD0 … DB10.DBD76 (80 Bytes)` or `Messwerte[0] … Messwerte[19]`.                                  |

Example (`clx`): array tag `Messwerte` (`REAL[100]`), first index 10, count 20 reads `Messwerte[10]` to `Messwerte[29]` with one request and creates the variables `Block[0]` to `Block[19]`. Example (`s7`): start address `DB5.DBD0`, format `REAL`, count 20 reads bytes 0 to 79 of DB 5.

With `tia`, `clx`, `opcua`, `ads` and `s7` (from the DB source), arrays can also be taken over as a block directly in the selection dialog (select the array, **Selected array as block…** or **Array as block …**, or double-click).

**Test selected block** reads the block once from the controller and shows the first values and the read time.

Notes:

- The block elements are normal variables: they appear in charts, legend, value table, bars and CSV file and can be used in **formulas**, e.g. `{Messwerte[3]} - {Messwerte[4]}`.
- **Renaming elements:** In the lower part of the block editor a **tree** shows all blocks with their elements. Double-click the *Name* column to give an element a name of its own, e.g. `Supply pressure` instead of `Messwerte[1]`. An empty name restores the default name. The names must be unique and must not contain `; { }`. In the configuration file they are stored under `elementnamen` of the block.
- **Elements in different charts:** In the tree of the block editor every element has a choice list *Chart › Y axis* in the last column. *(like block)* uses the target of the block, every other entry shows this element in another chart or on another Y axis. **Set for all elements of the selected block** applies the chosen target to all elements. In the configuration file different targets are stored under `elementziele` (index: \[chart, axis\]).
- In the variable tree of the configuration each block appears as one row (`▦ Block …`) under its Y axis. **Remove** deletes the selected block.
- The range must exist completely in the controller (array large enough, DB long enough, registers present), otherwise reading the block fails; the other variables are still read.
- Many elements mean many curves: split large blocks over several charts or Y axes or switch off *value display*.

## Ring buffer (cycle-synchronous recording)

Normally the logger polls the controller at the configured read interval. How long a request takes varies with the network and the load of the controller; cycles in between are missing, and the time stamp is the time on the PC. For **cycle-synchronous, gap-free** recording – e.g. every 10 or 50 ms – the controller collects the values itself: a small block writes one **record** (number, time, values) per cycle or cyclic interrupt into a **ring buffer**. The logger fetches the new records at the read interval (e.g. every 250 ms) and turns each record into a row of its own with the **time stamp of the controller**. The sampling rate thus depends only on the controller, not on the network.

Possible with the drivers `s7` (S7-300/400, S7-1200/1500 with PUT/GET), `tia` (S7-1200/1500 without PUT/GET) and `clx` (ControlLogix, CompactLogix).

**1. Load the block into the controller.** The button **PLC templates …** in the block editor opens the folder `vorlagen` with ready-made blocks:

| File                             | Controller                                                                                                                                                                                                                                                  | Driver        |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| `Ringpuffer_S7-300_400.scl`      | S7-300/400 (SCL source for STEP 7 V5.x)                                                                                                                                                                                                                     | `s7`          |
| `Ringpuffer_S7-300_400_FB.scl`   | S7-300/400 as function block with 20 inputs: the buffer is in the instance DB (several instances = several ring buffers). Start address `DBX80.0`, because the inputs occupy bytes 0 to 79.                                                                 | `s7`          |
| `Ringpuffer_S7-1200_1500.scl`    | S7-1200/1500 (SCL source for TIA Portal: *External source files*)                                                                                                                                                                                           | `tia` or `s7` |
| `Ringpuffer_S7-1200_1500_FB.scl` | S7-1200/1500 as function block with 20 inputs: the buffer is in the instance DB `Cycl_Rec_DB` (several instances = several ring buffers). `tia`: start address `Cycl_Rec_DB` (the FB may be optimized); absolute `DBX80.0` (FB not optimized, as supplied). | `tia` or `s7` |
| `Ringpuffer_ControlLogix.st`     | ControlLogix/CompactLogix (Structured Text, data types described)                                                                                                                                                                                           | `clx`         |

The templates write 10 values of type REAL into a buffer with 100 records; both numbers can be adjusted (notes at the top of each file). Call the block where the values arise regularly: in a cyclic interrupt (S7-300/400: OB35, S7-1200/1500: *Cyclic interrupt* OB30, Logix: periodic task) with e.g. 10 ms or 50 ms.

**2. Create the ring buffer in the block editor.** A block becomes a ring buffer as soon as the column **Ring buffer** contains the number of records (*off* = normal block):

| Field         | Ring buffer                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Start address | `s7`: address of the counter at the start of the buffer in a **non-optimized** data block, e.g. `DB100.DBX0.0`. `tia`: **name of the buffer** – the DB or the structure with `Zaehler` and `Daten`, e.g. `PLC_Ringpuffer`, `Cycl_Rec_DB` or `Anlage_DB.Puffer`; the block may be **optimized**. Alternatively, as with `s7`, the absolute address (non-optimized only, faster for large buffers). `clx`: tag of the buffer, e.g. `Puffer` or `Program:Main.Puffer`. |
| Format        | Data type of the values: `INT`, `DINT`, `REAL` (`s7`/`tia` additionally `WORD`, `UINT`, `DWORD`, `UDINT`, `LREAL`; `clx` additionally `UINT`, `UDINT`, `LREAL`). Store binary signals as `INT` 0/1.                                                                                                                                                                                                                                                                 |
| Count         | Values per record (as in the controller).                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Ring buffer   | Records in the buffer (as in the controller).                                                                                                                                                                                                                                                                                                                                                                                                                       |

As with blocks, the elements are called `Name[0]`, `Name[1]` … and can be renamed and assigned to other charts in the tree. **Test selected block** fetches the buffer once and shows the counter, the number of records, their mean interval and the latest values.

**3. Read interval and buffer size.** The **Interval** of the controller (table of controllers) is the read interval here: it only determines how often the buffer is fetched. The buffer must hold the records of at least three read intervals: *records ≥ 3 × read interval ÷ cycle time*. Example: 10 ms cyclic interrupt and 250 ms read interval → at least 75 records (the templates have 100); 50 ms and 500 ms → at least 30.

**Buffer layout** (S7 with absolute address: non-optimized DB, even start address; `tia` with a name and Logix: exactly these names; with `tia` the arrays may also start at 1):

``` text
Zaehler          DINT     number of records written so far (1, 2, 3 …)
Daten[0..N-1]             N records; record number n is stored in Daten[n MOD N]
  Seq            DINT     number of the record (= Zaehler when written)
  Zeit           DINT     time in ms (see below)
  Werte[0..M-1]           M values in the chosen format
```

The controller writes in this order: values, time, Seq, finally the counter. The logger reads the counter, then the new records and the counter once more; a record only counts if *Seq* has the expected number and it could not have been overwritten during reading.

**Time:** S7-300/400 `TIME_TCK` (ms since the CPU restart), S7-1200/1500 and Logix ms since midnight from the controller's clock. The logger removes overflows (midnight, 2³¹) and attaches the time to the PC clock: the latest record of the first fetch gets the current time, all others their distance to it according to the controller. The intervals between rows are thus exactly those of the controller; the absolute time is as accurate as the PC clock (a deviating controller clock is followed slowly).

Notes:

- Lost records (buffer too small, connection interrupted for a long time) are reported in the status line: “Ring buffer …: n records lost”. After a short interruption the records are fetched from the buffer as long as it still contains them.
- A restart of the controller resets the counter; the logger detects this and starts again.
- Because the records only arrive when they are fetched, charts and value table show all values delayed by about two read intervals when ring buffers are used (the rows are sorted by their time). CSV file and database contain every record with its time.
- Normal variables of the same or other controllers are read as usual; in the rows of a ring buffer they keep their last value.
- Formulas, triggers, reports and triggered recording see every record – a trigger thus also fires on a pulse of just one cycle.
- In demo mode, ring buffer elements deliver simulated values like normal variables.

## Selecting variables from the controller

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/symbolbaum.png" class="align-center" style="width:90.0%" alt="images/en/symbolbaum.png" />
<figcaption>Example: tag list of a ControlLogix (driver <code>clx</code>); tags already created are ticked.</figcaption>
</figure>

The button above the variable table has a different name depending on the driver of the selected controller and opens its selection dialog (with several controllers you are asked first which one):

| Driver        | Button                     | Source of the variables                                                                                                                          |
|---------------|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `tia`         | Select from variable list… | Variable list directly from the CPU (all data blocks, memory, inputs and outputs with structure and type, including optimized blocks).           |
| `clx`         | Select from tag list…      | Tag list directly from the controller (pycomm3): controller and program tags, UDTs, arrays.                                                      |
| `s7`          | Select from DB source…     | Exported DB sources from TIA Portal/STEP 7 (the PLC delivers no names via PUT/GET); comparison of the DB sizes with the PLC, arrays as block.    |
| `opcua`       | Select from OPC UA server… | Address space of the server (folders, variables with data type, arrays as block).                                                                |
| `ads`         | Choose from TwinCAT…       | Symbol table of the TwinCAT controller (tree by name parts, type, comment, arrays as block).                                                     |
| other drivers | –                          | Modbus, MELSEC, Omron, KEYENCE, TOYOPUC, LOGO!, MicroLogix and S5 deliver no names; enter the addresses by hand as per program or device manual. |

General procedure:

1.  **Load.** When opened for the first time, the list is loaded from the controller (`tia`, `clx`) or the DB sources are imported (`s7`, **Import DB source…**). Loaded lists are cached per controller in the folder `taglisten` of the data folder and are shown immediately the next time, even without a connection. The paths of the S7 DB sources are stored in the configuration.
2.  **Search.** Structures and arrays can be expanded; the **filter** field searches by name.
3.  **Select.** Tick readable values. Variables already created are ticked and greyed out. Types that cannot be recorded (e.g. `STRING`) are shown in grey.
4.  **Arrays as block** (`tia`, `clx`, `opcua`, `ads`, `s7`): select the array, **Selected array as block…** (`s7`: **Array as block …**) or double-click, set first index and count. With `s7` this applies to one-dimensional arrays of numbers or BOOL; the start address is calculated from the DB source.
5.  **Take over.** Under *Create new variables in* choose the chart or Y axis and press **Take over selection**. Address and type come from the controller or source.
6.  **Check.** Check the values read with **Test connection**.

Details about the dialogs are given for each driver in the chapter [Controllers and drivers](en-Controllers-and-drivers).

## Testing the connection

**Test connection** connects to each controller in turn (via its driver), reads its variables once and enters the result in the *Test value* column. Errors of single variables are shown there in plain text (e.g. address does not exist, wrong type, access denied, Modbus exception “illegal address”); if a controller cannot be reached, a message box reports it with name and connection.

When saving, the driver of each controller checks the addresses formally (notation, suitable type, e.g. `BOOL` for coils). Whether an address actually exists in the controller is only shown by the connection test.

## Saving and loading

The **File** menu of the configuration program contains:

- **New** – empty configuration with one controller; the file name is asked for when saving for the first time.
- **Open…** (`Ctrl+O`) – loads a configuration file (JSON) with **any name**, including configurations of the S7, TIA and CLX data loggers (see [Importing configurations of the single programs](en-Importing-configurations-of-the-single-programs)).
- **Save** (`Ctrl+S`) and **Save as…** (`Ctrl+Shift+S`) – write to the current or a new file (the extension is always `.json`). Before saving it is checked that controller and variable names are unique and not empty, the connection parameters and addresses are valid for the respective driver, the formulas are correct and, for fixed Y axes, *Y max* is greater than *Y min*.
- **Convert INI file …** – convert older INI configurations once to JSON (see [Converting older INI files](#converting-older-ini-files)).
- **Start logger with this configuration** (`Ctrl+R`) – saves and starts the logger with this file.
- **Start IO check with this configuration** – saves and starts the [IO check](en-IO-check-commissioning) with the controllers of this file (separate program).
- **Show/stop headless loggers …** – show running headless loggers and stop them cleanly (see [Headless operation (recording only)](en-Headless-operation-recording-only)).

The window title shows project name and file name. The last used file is remembered (file `plc_last.txt`); the logger and the configuration program open it again at the next start without parameters.

<div class="note">

<div class="title">

Note

</div>

The logger reads the configuration at every **start**. Changes therefore only take effect after pressing **▶ Start** again.

</div>

## Importing and exporting variables

The **Import/Export** button below the variable table exchanges the variable list with an **Excel** (`.xlsx`) or **CSV file** – useful for editing long lists in Excel or for taking over an address list of the controller. **ODS files** (LibreOffice/OpenOffice Calc, `.ods`) can be read as well.

- **Export variables (CSV/Excel) …** writes all variables of the table (without block elements, see [Block read mode](#block-read-mode)) with the columns `Name`, `Steuerung`, `Diagramm`, `Y-Achse`, `Adresse`, `Typ`, `Farbe`, `Werteanzeige`, `Balken` and `Formel`. The column names are always German, so files can be exchanged between languages.
- **Import variables (CSV/Excel/ODS) …** reads such a file. The first row contains the column names; only `Name` is mandatory, order and case do not matter. CSV files may use semicolon, comma or tab as separator.

When importing:

- If variables already exist, the program asks whether they should be **replaced** or the new ones **appended**. When appending, variables with an existing name are skipped.
- `Steuerung` is the name of a controller from the controller table; empty or unknown = first controller (unknown names are reported).
- `Diagramm` and `Y-Achse` are names; missing charts and axes are created, empty = first chart or first axis.
- `Typ` empty = default type of the driver; `Farbe` as `#rrggbb`, empty = colour from the palette.
- `Werteanzeige` and `Balken`: `ja`/`nein` (also `yes`/`no`, `1`/`0`, `x`); empty = yes.
- If `Formel` is filled, a calculated variable is created (`Adresse` and `Typ` are then ignored).

As with manual input, addresses and formulas are only checked when **saving**.

## Structure of the configuration file (JSON)

The configuration is saved as a **JSON file** (UTF-8, indented) and can also be edited by hand if required – with any text editor, preferably one that checks JSON (e.g. Notepad++, Visual Studio Code). The keys are German. Example:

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

Structure:

| Key                 | Content                                                                                                                                                                                    |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `format`, `version` | File identifier and version of the structure (currently 1).                                                                                                                                |
| `einstellungen`     | Settings: project, recording (CSV, archive, database, trigger recording, reports), display, web server, headless.                                                                          |
| `steuerungen`       | List of controllers (order = number referred to by `steuerung`).                                                                                                                           |
| `diagramme`         | List of charts, per chart the list `achsen` (Y axes) and possibly the PID settings (`pid_…`).                                                                                              |
| `variablen`         | Normal and calculated variables (`formel` not empty).                                                                                                                                      |
| `bloecke`           | Blocks of the block read mode; `elementnamen` = own names of single elements (`{"1": "Supply pressure"}`), `elementziele` = different chart and axis of single elements (`{"3": [2, 1]}`). |
| `trigger`           | Triggers of the event log.                                                                                                                                                                 |

Numbers and booleans are stored with their type (`200`, `1.5`, `true`/`false`). Missing keys get their default value when loading, unknown ones are ignored. If the file is not valid JSON (e.g. a forgotten comma), the program reports the line of the error.

Explanations:

- `treiber` is the ID of the driver; the other keys of an entry in `steuerungen` (except `name`, `intervall_ms`, `aktiv`) are its connection parameters (see [Controllers and drivers](en-Controllers-and-drivers)). Unknown keys are ignored, missing ones get the driver's default value.
- `adresse` is the address in the notation of the controller's driver. For blocks, `adresse` is the start address or the array name and `start` the first index (drivers with arrays only).
- `treiberdaten` contains driver-specific data as an object (e.g. the paths of the S7 DB sources).
- `diagramm`, `achse` and `steuerung` are numbers starting at 1.
- `seite_anordnung` is empty (automatic), `untereinander` (stacked), `nebeneinander` (side by side) or `raster` (grid); `raster_spalten: 0` chooses the number of columns automatically.
- The variables of a block (`Messwerte[0]` …) are created when loading and are not listed under `variablen` in the file.
- The TIA password is stored in **plain text** in the file.

## Converting older INI files

Earlier versions stored the configuration as an INI file. These files are **no longer opened directly** but converted once into a JSON file; the INI file itself remains unchanged:

- **Configuration program › File › Convert INI file …** – choose one or more INI files; a `.json` file with the same name is created next to each. For a single file the result is opened immediately.

- If an INI file is chosen in the configuration program (Open, start screen), it offers the conversion directly.

- For many files at once (Python sources):

  ``` console
  python tools/ini2json.py plant1.ini plant2.ini        # -> plant1.json, plant2.json
  python tools/ini2json.py old.ini -o new.json -f       # other name, overwrite
  ```

When started with an INI file, the logger reports that it has to be converted. If an INI file was opened last and the converted `.json` file already exists next to it, that file is used automatically. All contents – including triggers, PID settings and blocks – are taken over.

---

← [Quick start](en-Quick-start) · [Controllers and drivers](en-Controllers-and-drivers) →
