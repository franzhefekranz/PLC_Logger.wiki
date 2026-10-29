# Logger (`plc_logger.py`)

## Controls

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/logger_hauptfenster.png" class="align-center" style="width:90.0%" alt="images/en/logger_hauptfenster.png" />
<figcaption>The main window of the logger with toolbar, charts, value table and status bar.</figcaption>
</figure>

Toolbar (top):

| Element              | Function                                                                                                                                                 |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **▶ Start / ■ Stop** | Starts or ends recording and CSV logging.                                                                                                                |
| **Online / Offline** | Switches between continuous display and review.                                                                                                          |
| **Load CSV**         | Opens saved CSV files for viewing (offline mode).                                                                                                        |
| **Config editor**    | Starts the configuration program.                                                                                                                        |
| **Value display**    | Shows or hides the value table (right).                                                                                                                  |
| **Bars**             | Shows or hides the narrow bars next to the charts.                                                                                                       |
| **Y auto**           | Active: all Y axes are scaled automatically and override fixed ranges. Inactive: the settings of the configuration apply.                                |
| **Bool in chart**    | Additionally draws BOOL variables as a filled step line in the chart (depending on the Y axis). Default: off, BOOLs appear only as strips in the legend. |
| **Reset rulers**     | Sets the two rulers (offline) to one third and two thirds of the visible time range.                                                                     |
| **Demo**             | Simulated values instead of a PLC (see [Demo mode](en-Demo-mode)).                                                                                        |
| **Zoom rectangle**   | Active: drag a region with the left mouse button; time and values of this chart are enlarged to it (see [Zooming and time axes](#zoomen)).               |
| **Align time axes**  | All charts show the time range of the chart used last again.                                                                                             |
| **Reset zoom**       | Scale the Y axes as configured again and align the time axes.                                                                                            |
| **Screenshot**       | Opens a list of the charts; the chosen chart is saved as PNG or SVG (see [Screenshots of charts](#screenshots-of-charts)).                                         |
| **Window \[s\]**     | Width of the visible time window in seconds (1 to 604800).                                                                                               |

At the bottom of the window is the **time scroll bar** (active only in offline mode). The status line shows connection messages and the path of the saved CSV file.

The **View** menu contains the layout of the charts, a list for showing and hiding single charts and the switches for value display, values at the mouse pointer, trigger marks and bars. The **Analysis** menu contains XY chart, frequency analysis, PDF report and PID tuning.

## Starting and stopping the recording

1.  Press **▶ Start**. The logger reloads the configuration, builds the charts and connects to the controllers.
2.  Each controller is read at its own interval. The measurements are merged into rows and written to the CSV file.
3.  **■ Stop** ends the recording and closes the file. When the program is closed, it stops automatically and – if the option is set – archives the current CSV file (see [Limiting the file size and archiving](en-CSV-files#limiting-the-file-size-and-archiving)).

If the connection is lost, the logger tries to restore it by itself and reports this in the status line. During the interruption there are gaps in the data – only for the variables of the affected controller; the others continue.

Reading, calculating the formulas and writing the CSV file run in separate threads, independent of the user interface. The display fetches a section of the data only about ten times per second and does not redraw invisible curves; this keeps operation smooth even with many variables.

**File** menu of the logger: **Load config …** (`Ctrl+O`, file dialog for a configuration file with any name), **Reload configuration** (`F5`), **Config editor**, **Load CSV**, **Join CSV files and save …**, **Load from database …**, **Export values (CSV/Excel) …**, **Web server address …**, **Event log …**, **Note to the event log …** and **Exit**. The window title shows the project name and the configuration file.

## Status LEDs of the connections

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/status_leds.png" class="align-center" style="width:70.0%" alt="images/en/status_leds.png" />
<figcaption>Status LEDs in the status bar: green, yellow, red, grey.</figcaption>
</figure>

In the status bar an **LED** with the controller's name shows the connection state of each controller:

| Colour | Meaning                                                |
|--------|--------------------------------------------------------|
| grey   | Controller not active (disabled or recording stopped). |
| yellow | Connection is being established.                       |
| green  | Connected, reading.                                    |
| red    | Connection or read error; the logger tries again.      |

The LED's tooltip shows the status message (for errors the error text) and the cycle time of the last read request. The web server shows the same LEDs.

## Online mode

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/logger_online.png" class="align-center" style="width:90.0%" alt="images/en/logger_online.png" />
<figcaption>Online mode: continuous display of the last seconds.</figcaption>
</figure>

In online mode the time axis follows the newest data. The last *N* seconds are always shown (setting **Window \[s\]**). The value table shows the latest measurement in the column *Current*. The recording continues independently of the display.

**Values at the mouse pointer:** When the mouse is over a chart, a dashed vertical line appears at the nearest measurement. A box next to it shows its time and the values of all visible variables of this chart (including BOOL variables); dots mark the values on the curves. If the mouse stays still, line and values move along with the new measurements. When the mouse leaves the chart, the display disappears. To switch off: **View › Values at mouse pointer (online)** (the setting is remembered). In offline mode the rulers take over this task.

**Zooming with the mouse:** In online mode, too, the time axis of a chart can be zoomed with the **mouse wheel** (or by dragging with the right mouse button); the new width applies to this chart only, the right end keeps following the newest values. More under [Zooming and time axes](#zoomen).

<div id="zoomen">

**Zooming and time axes** (online and offline):

</div>

- The **mouse wheel**, dragging with the mouse and the zoom rectangle only affect the **chart under the mouse pointer**. So each chart can show a different time range, e.g. one hour at the top and a few seconds below.
- **Zoom rectangle** (toolbar, toggle): drag a region with the left mouse button – the time axis and all Y axes of the chart are enlarged to it. When it is off, the left mouse button moves the time axis.
- **Align time axes:** all charts take over the range of the chart used last. A new entry in **Window \[s\]** aligns them as well.
- **Reset zoom:** Y axes as configured again (or *Y auto*) and time axes aligned.
- **Window \[s\]** and the scroll bar show the range of the chart used last. The scroll bar moves all charts together; each keeps its width.

## Offline mode

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/logger_offline.png" class="align-center" style="width:90.0%" alt="images/en/logger_offline.png" />
<figcaption>Offline mode: review with scroll bar.</figcaption>
</figure>

In offline mode the display is frozen and you can go back in time:

- **Time scroll bar** at the bottom: scroll through the recorded data.
- **Mouse:** drag in the chart with the mouse button pressed to move the time axis, and zoom with the mouse wheel – each only in this chart (see [Zooming and time axes](#zoomen)). Scroll bar and *Window \[s\]* follow automatically.
- **Window \[s\]:** width of the visible time range.

<div class="note">

<div class="title">

Note

</div>

When switching to offline mode, a snapshot of all data measured so far is taken. If the recording continues, newer data only appears when you switch from *Online* to *Offline* again.

</div>

The memory in the program is limited to about 300,000 data points; older points are then removed from the display. The CSV file always contains all data.

## Rulers (offline)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/logger_lineale.png" class="align-center" style="width:90.0%" alt="images/en/logger_lineale.png" />
<figcaption>Two rulers with time and difference display.</figcaption>
</figure>

In offline mode two vertical rulers appear in all charts: **L1** (yellow) and **L2** (cyan). Both can be moved with the mouse and are synchronized across all charts.

The value table then shows:

| Column                            | Content                                                |
|-----------------------------------|--------------------------------------------------------|
| Ruler 1                           | Value of each variable at the time of L1.              |
| Ruler 2                           | Value of each variable at the time of L2.              |
| Δ (L2 − L1)                       | Difference of the two values.                          |
| Minimum, Maximum, Mean, Std. dev. | Statistics of all measurements between the two rulers. |

Above the table the times of L1 and L2 and the time difference **Δt** in seconds are shown. The nearest measurement in time is used (no interpolation).

## Trigger marks on the time axis

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/trigger_marken.png" class="align-center" style="width:90.0%" alt="images/en/trigger_marken.png" />
<figcaption>Trigger marks: alarm (red), warning (orange), recording by trigger (green), note (grey).</figcaption>
</figure>

Events from the event log appear in all charts as a **vertical dashed line** with a short text at the bottom of the time axis (▲ name of the trigger): red = *Alarm*, orange = *Warning*, blue = *Info*, green = start of a [recording by trigger](en-Recording-by-trigger-pre--and-post-trigger), grey = note. The tooltip shows time, text and the times of going and acknowledgement. The marks are shown online and offline, also when displaying a loaded CSV file or a database time range (from the event log of the configuration). With very many events in the visible range at most 150 are shown. To switch off: **View › Trigger marks on the time axis**.

## Pages, charts and layout

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/anordnung_raster.png" class="align-center" style="width:90.0%" alt="images/en/anordnung_raster.png" />
<figcaption>Charts of one page arranged as a grid.</figcaption>
</figure>

The charts are placed on **pages**. A page is a dock window or a tab and can contain **several charts**:

- Without page entries in the configuration, all charts are on one common page *Charts*. In *Tabs* mode each chart then gets its own tab.
- With the field **Page (tab)** in the configuration you decide yourself which charts share a page (same page name = same page). This way you can create e.g. the tabs *Process* and *Alarms* with several charts each.

**Minimum height and scroll bar:** Each chart has a minimum height. If not all charts of a page fit into the window, a scroll bar appears on the page. In *Side by side* mode a minimum width with a horizontal scroll bar applies accordingly.

**Layout of the pages** (menu **View › Layout**):

| Mode         | Effect                                                              |
|--------------|---------------------------------------------------------------------|
| Stacked      | Pages lie one above the other; the charts of a page are stacked.    |
| Side by side | Pages lie side by side; the charts of a page are also side by side. |
| Tabs         | Each page is a tab; the charts of a page are stacked.               |

**Layout of the charts on a page** (menu **View › Charts on the page**): *Automatic* follows the layout of the pages; *Stacked* and *Side by side* force one column or one row; **Grid** arranges the charts in rows and columns. The number of columns is set with **View › Grid columns** (*Automatic* chooses about the square root of the number of charts, i.e. three columns for six charts). A last single chart fills the remaining row. The default is set in the configuration (tab *Display*).

The layout can be adjusted further by **drag & drop**:

- **Pages:** grab the title bar of a page and drag it to the edge of another page (next to or above it) or onto its centre (as tab). Double-clicking the title bar detaches the page as a floating window.
- **Charts within a page:** grab the title line of a chart (bold, above the chart) and drag it onto the title line of another chart on the same page. The chart is inserted at that position.

Pages can be hidden and shown again via **View › Pages / charts**. The page layout adjusted by drag & drop is kept when starting again within the same program session, as long as the page names and the mode stay the same. After restarting the program the default layout applies again.

All charts share the same time axis.

## Legend with live values

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/legende.png" class="align-center" style="width:90.0%" alt="images/en/legende.png" />
<figcaption>Legend with live values; one curve is highlighted, one hidden.</figcaption>
</figure>

The legend in each chart shows the **current value** after the name of each variable, in the variable's colour, e.g. `Temperature: 51.234`. Online this is the latest measurement, offline the value at ruler 1.

**Highlighting a curve:** a **left click** on the name (or sample) of a curve in the legend highlights it: the curve is drawn thicker and in the foreground, the name appears in **bold**, all other curves of the chart are dimmed. Clicking the same name again removes the highlighting; clicking another name moves it.

**Hiding and showing a curve:** right-clicking the name of a curve in the legend opens a menu with *Hide curve* or *Show curve* and *Show all curves of this chart*. Hidden curves appear grey in the legend with the addition *(off)*. The tick in the value table stays in sync. The choice is kept when the layout changes.

## Screenshots of charts

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/screenshot_menue.png" class="align-center" style="width:70.0%" alt="images/en/screenshot_menue.png" />
<figcaption>Menu “Screenshot” with choice of chart and light background.</figcaption>
</figure>

Single charts can be saved as an image:

1.  Click **Screenshot** in the toolbar (or in the **Screenshot** menu) and choose the chart.
2.  In the save dialog choose file name and format: **PNG** (bitmap) or **SVG** (vector graphic). The format results from the file extension or the chosen file type.

The screenshot contains the chart exactly as displayed: curves, all Y axes, legend, bars and, in offline mode, the rulers. PNG files are created with double resolution. The **SVG file** is drawn from the measurement data itself (axes with ticks, grid, time axis, curves, BOOL traces, rulers with labels and legend with values) and can be scaled without loss and edited further, e.g. in Inkscape or office programs. If the chart is in a hidden tab, it is brought to the front automatically.

For reports and printouts, the option **Light background (for reports/printing)** can be switched on in the **Screenshot** menu. The screenshot is then saved with a white background and dark text; rulers are drawn in darker colours. The screen display itself stays unchanged. The setting applies to the current program session.

## Value table (value display)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/wertetabelle.png" class="align-center" style="width:90.0%" alt="images/en/wertetabelle.png" />
<figcaption>Value table with current values (online) or ruler values (offline).</figcaption>
</figure>

The table on the right lists all variables for which *value display* is enabled in the configuration.

- The name is shown in the variable's colour. Hovering over the name shows the address (for calculated variables the formula).
- With the **tick** in front of the name you hide or show the variable's curve in the chart (alternatively by right-clicking in the legend).
- The columns change with the mode (*Current* online, *Ruler 1 / Ruler 2 / Δ* offline).
- Offline the table also shows the **statistics between the rulers**: *Minimum*, *Maximum*, *Mean* and *Std. dev.* (sample standard deviation, like `STDEV` in Excel). All data points from the one at ruler 1 to the one at ruler 2 (inclusive) are taken into account; missing values are skipped. For BOOL variables the mean is the share of time the signal was on (0.25 = 25 %). The values follow every movement of the rulers.

## Y axes and scaling

- Each Y axis is labelled in the colour of its first variable.
- Axes with **auto scaling** adapt to the data visible in the time window. Axes with fixed limits keep their range.
- The **Y auto** switch in the toolbar temporarily overrides all fixed ranges. When it is switched off again, the settings of the configuration apply.

## Bars for current values

Next to each chart a narrow bar per variable shows the current value (width adjustable: configuration › Display › *Bar width*). The scaling corresponds to the variable's Y axis. In offline mode the bars show the values at ruler 1. Move the mouse over the bars to see names and values as tooltip.

## BOOL variables

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/bool_signale.png" class="align-center" style="width:90.0%" alt="images/en/bool_signale.png" />
<figcaption>BOOL signals: line at 0, upward strip at 1, next to the legend rows.</figcaption>
</figure>

Boolean variables are displayed independently of the Y axes:

- **In the legend** name and value are listed one below the other like the analogue curves. Next to each BOOL entry, at the height of its legend row, a **line** on the base line (value 0) or an **upward strip** (value 1) in the variable's colour runs across the **width of the chart**, like a digital signal. Like a curve it covers the displayed time range (online the last *N* seconds, offline the visible section). This way several BOOL variables can be compared at a glance without covering the chart.
- **As a curve** BOOLs are not drawn by default (they would otherwise depend on a Y axis). With **Bool in chart** in the toolbar they additionally appear as a transparently filled step line.
- **In the value table** the cell is **filled** in the variable's colour for value 1 and empty for value 0.

Hidden BOOLs (right click in the legend) and highlighted BOOLs (left click) are dimmed or drawn with a thicker strip. The SVG export and the web server (where the name is shown in the row of the strip) show the BOOL signals in the same way.

---

← [Importing configurations of the single programs](en-Importing-configurations-of-the-single-programs) · [Demo mode](en-Demo-mode) →
