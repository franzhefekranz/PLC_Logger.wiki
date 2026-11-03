# Web server (charts in the browser)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_tablet.png" style="width:90.0%" alt="images/en/web_tablet.png" />
<figcaption>The charts in the browser of a tablet.</figcaption>
</figure>

With the option **Start web server** (tab *Web server & headless*) the logger provides the charts as a web page. It can be opened with any browser in the network, e.g. on a tablet or smartphone – also in headless operation.

- **Address:** `http://<IP address of the computer>:<port>/` (default port 8080). The logger shows the address under **File › Web server address …** – together with a **QR code**: scan it with the smartphone camera instead of typing (with the access code if no login is set up). It is also written to the log at startup. The firewall may have to allow the port.
- **Access code:** If a code is entered in the tab, the page is opened with `http://…:8080/?token=CODE`. Without code and without login anybody in the network can watch. There are no control functions; with write access events can be acknowledged, notes entered and the process view edited (see [HTTPS and login](##REF##https-anmeldung)).
- **HTTPS and login:** see below.
- **Process view:** tiles with values, gauges and lamps under `/prozess`, see [Process view](#process-view).
- **Logos:** customer logo and logo of the configuration (tab *Display*) appear in the header of the pages (charts, process view, login); empty fields = no logo.
- **Language:** the pages (charts, login, process view, IO check) appear in the language set in the program (menu *Language*), e.g. English.
- **Display:** The page shows the charts per page (tab) with Chart.js, with several Y axes, BOOL signals as step lines and status LEDs of the controllers. The display adapts to the screen size.
- **Operation:** *Live* shows the latest time window; **◀ ▶** pages back in time (history), **Pause** stops the display. Tapping a legend entry highlights a curve, a long press or double-click hides it. Zoom, rulers, history from the database, export and events: see [Analysing in the browser](#analysing-in-the-browser).
- **Full screen:** The button at the top right of a chart (or a double-click into the chart) enlarges it to the whole window; the header with time window, **◀ ▶**, *Live* and *Pause* stays visible and usable. Where the browser allows it, it also switches to real full screen (without address bar). Back to the normal display: the same button, double-click, `Esc` or the browser's back button or gesture. In full screen more points are loaded (to match the width).
- **Chart.js:** The library is served from `web_static/chart.umd.js` (the installer contains it). If the file is missing, the browser loads it from the internet instead (jsdelivr); in a closed network put the file `chart.umd.js` (Chart.js 4) into the folder `web_static` manually.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/webserver_qr.png" style="width:70.0%" alt="images/en/webserver_qr.png" />
<figcaption>File › Web server address …: address with QR code for scanning.</figcaption>
</figure>

The server transfers only the visible data, reduced to the screen width (minimum and maximum per section are kept), and compresses it.

## Analysing in the browser

The web page offers the most important analyses of the logger – on PC, tablet or smartphone, without installation. One logger records (e.g. headless on a Raspberry Pi), any number of browsers show the same data.

- **Zoom:** The **mouse wheel** over a chart (or **two fingers** on a tablet) stretches or compresses the time axis of this chart, two fingers also move it. **Dragging a range** with the mouse zooms to the chosen section – dragging vertically as well zooms the Y axes too. The chart then has an **own time axis** (note above the chart) and no longer follows *Live*. **⇔ Align** applies the time range of the selected chart (blue frame) to all, **⟲ Zoom** resets all charts (live, Y axes as configured).
- **Rulers:** **┆ Rulers** shows two vertical rulers and pauses the display. Dragging a ruler or clicking/tapping into the chart sets the nearer ruler. The legend shows the values at ruler 1 and 2 and the difference per variable, the line below the buttons both points in time and the distance.
- **History from the database:** The logger keeps the latest values in memory (up to 300,000 rows). If a database is configured, the server fetches older periods from there – with **◀**, the time window up to **7 days** or the **date/time** field (jumps to this point in time). The header then shows *Database*. Long periods are read as averages; the browser needs no access to the database. Gaps (logger stopped) stay open in the chart.
- **Export:** **⇩ Export** saves the values of the displayed time range, between the rulers or of a free period as an **Excel** or **CSV** file (raw data, also from the database), optionally only the displayed curves. **PDF report** creates the report for the same period as in the logger (statistics, charts, events).
- **Events:** **🔔 Events** (or a click on the red *open* badge) lists events and notes of the last day up to year, optionally only open ones. **⌖** jumps to the point in the chart (ruler 1 at that time). With write access: **✓ Acknowledge** (single or all) and **✎ Note …** (at the time of ruler 1, otherwise now); the acknowledgement records the logged-in user. Events and notes appear as dashed marks in the charts.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_lineale.png" style="width:95.0%" alt="images/en/web_lineale.png" />
<figcaption>Rulers: values at both points in time and difference in the legend, event marks (dashed).</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_ereignisse.png" style="width:80.0%" alt="images/en/web_ereignisse.png" />
<figcaption>Events and notes: ⌖ jumps into the chart, acknowledging with write access.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_export.png" style="width:80.0%" alt="images/en/web_export.png" />
<figcaption>Export of the time range as Excel/CSV or PDF report.</figcaption>
</figure>

## HTTPS and login

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_anmeldung.png" style="width:45.0%" alt="images/en/web_anmeldung.png" />
<figcaption>Login page of the web server (smartphone).</figcaption>
</figure>

**HTTPS** (tab *Web server & headless*, *HTTPS (encrypted)*): the page is then reachable at `https://<IP>:<port>/`. Without a certificate of your own, the logger creates a **self-signed** one at the first start (RSA 2048, valid for ten years, for computer name, IP address and `localhost`; folder `web_tls` in the data folder). The browser warns on the first visit because it does not know the issuer: compare the fingerprint and confirm the exception. The **SHA-256 fingerprint** is shown under **File › Web server address …** (in headless operation it is in the log file). With a certificate of the company CA (enter PEM files for certificate and key) there is no warning. Requires the package `cryptography` (included in the installation).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_benutzer.png" style="width:60.0%" alt="images/en/web_benutzer.png" />
<figcaption>Creating web server users (configuration program, tab Web server &amp; headless).</figcaption>
</figure>

**Login:** Create users with **Users …** (name and password, at least 8 characters); only a hash of the password (PBKDF2-SHA256) is stored, not the password itself. If at least one user is configured, the browser first shows a login page; the login is valid for 12 hours or until **⎋ Log out** (top right of the page). After five failed attempts the address is blocked for one minute. An additionally configured access code still allows access without login (`?token=CODE`, e.g. for a permanently installed display).

**Write access:** The tick in front of the user name grants write access – acknowledge events, enter notes, edit the process view. Without the tick the user may only view and export. New users initially have no write access; users from older configurations keep it. Once users are set up, the access code alone only grants read access; without users, anybody with access may write. Next to **Users …**, ✎ marks the users with write access.

> [!NOTE]
> Without HTTPS, passwords and measurements are transmitted unencrypted. Therefore use login together with HTTPS. For access from the internet, the server should also be behind a VPN or a reverse proxy.

## Process view

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/prozessbild.png" style="width:95.0%" alt="images/en/prozessbild.png" />
<figcaption>Process view: text, gauges, numeric values (pressure above the warning limit), status lamp, bars and short trend.</figcaption>
</figure>

Besides the charts the web server offers a **process view** – an overview with large, easily readable tiles, e.g. for a monitor in the control room or a tablet at the machine. Open it with `http://<IP>:<port>/prozess`, the link **Prozessbild** at the top of the chart page or in the logger with **File › Process view in the browser** (opens the default browser of this computer). The web pages are in German.

Tile types:

- **Zahlenwert** (numeric value) – large value with unit.
- **Zeigerinstrument** (gauge) – arc from minimum to maximum, warning and alarm ranges in colour.
- **Balken** (bar) – horizontal or (for a tall, narrow tile) vertical, e.g. a level.
- **Zustand (Lampe)** (status lamp) – for BOOL signals: lamp with texts and colours for ON and OFF (optionally inverted).
- **Kurzverlauf** (short trend) – line of the last seconds to hours (*Zeitraum*) with the current value.
- **Text / Überschrift** (text / heading) – e.g. a plant section or a note.

For value, gauge, bar and trend, **upper and lower warning and alarm limits** can be entered: if one is exceeded, the tile turns yellow or red. Without a measurement (connection lost) **—** is shown. Several **pages** appear as tabs at the top. On a smartphone the tiles are stacked (two per row or a full row).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/prozessbild_bearbeiten.png" style="width:95.0%" alt="images/en/prozessbild_bearbeiten.png" />
<figcaption>Editing: tile selected (blue), its properties on the right.</figcaption>
</figure>

**Editing:** button **✎ Bearbeiten** (on a PC or tablet). Dragging a tile with the mouse moves it on the grid (12 columns), the bottom right corner changes its size; the arrow keys move the selected tile, with `Shift` they change its size, `Del` deletes it. The properties of the selected tile are on the right (type, variable, title, unit, decimals, minimum/maximum, limits, colours, texts). **+ Kachel** (add tile), **Kopie** (copy), **Löschen** (delete), pages are added, deleted and renamed with **+**/\*\*−\*\*; **Vorschlag** (suggestion) fills the page with one tile per variable. **Speichern** (save) stores the layout, **Abbrechen** (cancel) discards the changes.

- The layout is stored in the file `<configuration>.prozessbild.json` next to the configuration file (e.g. `plant.prozessbild.json`); the configuration program does not change it. Tiles refer to the **name** of a variable – if a variable is renamed, the tile shows "Variable fehlt" (variable missing) and has to be assigned again.
- Without a saved layout the page shows a suggestion (BOOL as lamp, otherwise value).
- **Who may edit:** if users are set up ([HTTPS and login](##REF##https-anmeldung)), only logged-in users with write access – whoever opens the page with the access code only can view it but not change it (good for a permanently installed display). Without login anybody with access to the page may edit.

## Logger as client

A logger can display the recording of **another** logger – for example a Raspberry Pi recording headless at the plant while a second logger in the office only displays and analyses. The client needs **no configuration of its own** and no connection to the PLC: charts, variables, page layout, window width and the names of the PLCs come from the recording logger, as do the values. On the server only the web server has to be enabled ([Web server (charts in the browser)](#web-server-charts-in-the-browser)).

**Connecting**

- in the start window *Connect to logger …*,
- in the logger *File › Connect to logger (client) …* (Ctrl+K) or
- from the command line `plc_logger.py --client https://logger-kessel:8080/ --benutzer chef` (without an address only the dialog appears).

The dialog asks for the **address** (`http://` or `https://`, host name or IP address and port of the web server), **user** and **password** – or, without users set up, the **access code**. Address and user are remembered for next time, the password never. If the server uses a self-signed certificate, the client shows its **SHA-256 fingerprint**; compare it with *File › Web server address …* on the server (headless: log file). Once confirmed, the client remembers the certificate; if it changes later, the client refuses to connect.

**In the client**

- The display runs live (the client fetches the new rows at the refresh rate of the web server); on connecting, the last 30,000 rows come from the server's memory. Offline view, rulers, zoom, value table, analysis (XY, FFT, PID), report, screenshots and *Export values* work as when recording yourself.
- *Load from database …* and *Show in chart* (events) fetch older periods from the server – from its memory, before that from its database (long periods as averages). Back to the live display with *Online*.
- The status LEDs show the state of the PLCs **on the server**; if the server cannot be reached they turn red and the client keeps trying.
- **Events:** counter, event log and marks come from the server. Acknowledging and notes go to the server – only for users with write access ([HTTPS and login](##REF##https-anmeldung)).
- If the server starts a new recording (e.g. with a changed configuration), the client reconnects on its own and rebuilds the display.
- *▶ Connect* / *■ Disconnect* replace start/stop. Not available are demo, configuration editor, IO check, web server and process view of the client – they belong to the recording logger. *File › Disconnect (own configuration)* or *Load config …* return to your own configuration.
- The client writes no CSV files and nothing to the database; so there is only one recording and one data basis.

---

← [Demo mode](en-Demo-mode) · [OPC UA server](en-OPC-UA-server) →
