# PLC Datenlogger – User Manual

## Overview

The PLC Datenlogger (PLC data logger) cyclically reads variables from one or **several** controllers **of different manufacturers at the same time**, stores all measurements in a common CSV file (and/or a database) and displays them as a y-t chart – in the user interface, in the browser (web server) or not at all (headless operation, recording only).

It replaces the former single programs *S7 Datenlogger*, *TIA Datenlogger* and *CLX Datenlogger*. Communication with the controllers is handled by **drivers**; each controller in the configuration gets its own driver. Built in are:

| Driver | Controllers / protocol | Library, addressing |
|----|----|----|
| `s7` | Siemens S7-300/400/1200/1500 via S7 communication (PUT/GET) | python-snap7; absolute addresses such as `DB10.DBD4`, `M5.0`, `EW64` |
| `tia` | Siemens S7-1200/1500 symbolically via S7CommPlus (like TIA Portal/HMI), including optimized blocks, without PUT/GET | s7commplus; symbolic names such as `Anlage_DB.Motor[2].Drehzahl` |
| `clx` | Allen-Bradley ControlLogix, CompactLogix, Micro800 via EtherNet/IP (CIP) | libplctag (+ pycomm3 for the tag list); tag names such as `Program:Main.Druck` |
| `modbus` | Modbus TCP (Wago, Schneider, Beckhoff, Phoenix Contact, drives, energy meters, gateways …) | no additional library; `40001`, `30001`, `00001`, `10001` or `HR0`, `IR0`, `C0`, `DI0` |
| `modbus_rtu` | Modbus RTU via RS-485/RS-232 (several devices on one port) | pymodbus, pyserial; addresses as for `modbus` |
| `opcua` | OPC UA: Beckhoff, B&R, Codesys, Siemens, Omron, Rockwell (gateway), Kepware … – controllers of many manufacturers | asyncua; NodeId such as `ns=4;s=MAIN.fTemperatur`; selection from the server |
| `slmp` | Mitsubishi MELSEC iQ-R, iQ-F, Q, L (SLMP/MC protocol, Ethernet) | no additional library; `D100`, `M10`, `X1F`, `ZR1000` |
| `kvhostlink` | KEYENCE KV-8000/7000/5000/3000/Nano, KV-X (Host Link, Ethernet) | no additional library; `DM100`, `R1000`, `EM0`, `T10` |
| `toyopuc` | JTEKT TOYOPUC PC10G/PC10, PC3J, Nano 10GX (Computer Link, Ethernet) | no additional library; `D0100`, `M0010`, `P1-D0100` (hex) |
| `s5as511` | Siemens S5 via the PG interface (AS511, serial, 20 mA adapter) | pyserial; `DB10.DW4`, `EW0`, `MW10`, `T5` |
| `logo` | Siemens LOGO! 0BA7 and 0BA8 (LOGO! 8, 8.FS4, 8.3, 8.4) | python-snap7; `VW10`, `V2.3`, `I1`, `Q2`, `M5`, `AI1`, `AM3` |
| `pccc` | Allen-Bradley MicroLogix 1100/1400, SLC 5/05 (EtherNet/IP, PCCC) | pycomm3; `N7:0`, `F8:2`, `B3:0/5`, `T4:0.ACC` |
| `ads` | Beckhoff TwinCAT 2/3 via ADS (AMS/TCP) | no additional library; `MAIN.fTemperatur`, `GVL.aWerte[3]`, `%MW10`; selection from the symbol table |
| `fins` | Omron CJ, CS, CP, NJ/NX via FINS/TCP or FINS/UDP | no additional library; `D100`, `W10`, `CIO0.05`, `E0_100` |
| `mqtt` | MQTT broker: sensors, IoT devices, Node-RED, controllers with MQTT | paho-mqtt; topic like `hall1/temperature`, number in JSON `tele/sonoff/SENSOR|AM2301.Temperature`; selection by listening |

Further drivers can be added **without changing the program**: a Python file in the `treiber` folder of the data folder is enough (see [Developing drivers](en-Developing-drivers)).

The program consists of several files. The program files (`plc_*.py` and the package `plc_treiber/`) are in the `src` folder, the manual with its images in the `doc` folder; language files, icon, logo, `plctag.dll` and the build files are in the project folder above. When started from source, the project folder is also the data folder (configuration, recordings, log file).

| File | Purpose |
|----|----|
| `plc_config.py` | Configuration program: define project, controllers and drivers, charts, Y axes and variables. Saves to a JSON file with any name (default `plc_config.json`). |
| `plc_logger.py` | Start program of the logger: chooses the operating mode (user interface or headless) from the configuration or the command-line parameters. |
| `plc_gui.py` | User interface of the logger: charts, online/offline mode, rulers, status LEDs. Loaded by `plc_logger.py`. |
| `plc_headless.py` | Operation without user interface (recording only, no Qt needed). |
| `plc_recorder.py` | Recording core without user interface: one read thread per controller (with the reader of its driver), one collector thread for merging, formulas, data buffer, CSV and archive. |
| `plc_treiber/` | The drivers: `base.py` (interface), `__init__.py` (directory, loads built-in and own drivers), `ui.py` (connection settings dialog), `s7.py`/`s7_symbols.py`/`s7_browser.py`, `tia.py`/`tia_io.py`/`tia_taglist.py`/`tia_browser.py`, `clx.py`/`plc_io.py`/`plc_taglist.py`/`plc_browser.py`, `modbus.py`, `modbus_rtu.py`, `opcua.py`/`opcua_browser.py`, `slmp.py`, `kvhostlink.py`, `toyopuc.py`, `fins.py` (common basis `word_common.py`), `s5as511.py`, `logo.py`, `pccc.py`, `ads.py`/`ads_browser.py`, `ringbuffer.py` (ring buffers for cycle-synchronous recording) and `_vorlage.py` (template for own drivers). |
| `plc_web.py`, `plc_webauth.py`, `plc_web_dialog.py` | Web server (Flask) with a Chart.js page for viewing the charts in the browser; HTTPS, users and passwords, user management in the configuration program. |
| `plc_report.py` | PDF reports (statistics, trend, events) per shift/day/week/month or manually. |
| `plc_analysis.py`, `plc_analysis_dialog.py` | XY chart and frequency analysis (FFT) in the logger. |
| `plc_csvjoin.py` | Reading and joining recordings (CSV/ZIP). |
| `plc_svg.py` | SVG export of a chart (independent of Qt). |
| `plc_util.py` | Small helper functions (formatting, axis ticks, data reduction). |
| `plc_db.py` | Recording to SQLite, MariaDB, TimescaleDB/PostgreSQL, QuestDB, InfluxDB 3, VictoriaMetrics or Prometheus (own writer thread). |
| `plc_db_dialog.py` | Read mode: choose a time range from the database and show it in the logger. |
| `plc_cleanup.py` | Clean-up of old recordings (CSV/archive) by period or storage space. |
| `plc_netscan.py`, `plc_netscan_dialog.py` | Scanning the network for reachable controllers (configuration program). |
| `plc_iocheck_start.py` | Start program of the IO check as a program of its own (`PLCIOCheck.exe`). |
| `plc_events.py` | Triggers and event log (evaluation, file, acknowledgement). |
| `plc_event_viewer.py` | Event viewer (display and acknowledge); can also be started on its own. |
| `plc_trigger_dialog.py` | Trigger editor of the configuration program. |
| `plc_pid.py` | PID controller tuning: process model, tuning rules, simulation (without user interface). |
| `plc_pid_dialog.py` | PID tuning window (logger) and its settings (configuration program). |
| `plc_i18n.py`, `sprachen/` | Language switching and language files (`de.txt` = template, `en.txt` = English). |
| `plc_splash.py` | Start screen (choice of configuration, loading indicator). |
| `build_appimage.sh`, `build_macos.sh`, `tools/extract_tr.py` | Build the Linux AppImage and .deb package or the macOS app; update the language files after program changes. |
| `plc_common.py` | Data model and configuration file (JSON) (including import of the configurations of the single programs). Not started directly. |
| `build.bat`, `installer.iss`, `tools/make_icon.py`, `requirements.txt` | Building the Windows installer (see [Building the installer (Windows)](en-Creating-the-setup-file-Windows)). |
| `app.ico`, `logo.png` | Program icon (default if nothing is entered in the configuration; also used for the `.exe` files and the installer) and manufacturer logo (start screen, “About …”). |
| `icons/`, `tools/make_program_icons.py` | Icons of the individual programs (logger, configuration, IO check, event log, headless) as `.ico` and `.png`; the script redraws them (needs Pillow). |
| `doc/` | User manual (German `bedienungsanleitung.rst`, English `user_manual.rst`) and its images (`doc/images/`). |
| `plctag.dll` | libplctag for Windows (64 bit), required by the `clx` driver. |
| `plc_block_dialog.py` | Editor for blocks (block read mode), opened by the configuration program. |
| `plc_formula.py` | Evaluation of the formulas of calculated variables. Not started directly. |
| `plc_formula_dialog.py` | Editor for calculated variables (opened by the configuration program). |
| `plc_branding.py` | Program icon and logo. Not started directly. |

Features:

- **Controllers of different manufacturers in one recording**, e.g. an S7-1500 (symbolic), an S7-300 (PUT/GET), a ControlLogix and a Modbus energy meter – with a common time axis, common charts and formulas across controllers
- **Extensible** with own drivers (put a Python file into a folder, done)
- One read thread per controller with its own sampling interval; a slow or failed controller does not slow down the others
- **Status LEDs** for every connection (grey, yellow, green, red)
- Selection of variables directly from the controller (TIA: variable list of the CPU, CLX: tag list) or from exported DB sources (S7)
- Block read mode: read many values with one request (array sections, contiguous address ranges)
- Configurations of the single programs (S7, TIA, CLX) are imported; older INI files are converted once
- Project name and configuration files with any name (open dialog)
- **Web server** for viewing the charts in the browser (tablet, smartphone)
- **Headless operation** (without charts, recording only)
- CSV log with millisecond timestamps, file size limit with automatic ZIP archiving (name/year/month/day), database recording with read mode (choose a time range from the database and display it)
- Calculated variables from formulas (e.g. mean, difference, integral)
- Triggers and event log with acknowledgement and own notes; trigger marks on the time axis of the charts
- **Recording by trigger** with ring buffer: adjustable pre- and post-trigger time, each capture in its own CSV file
- PID controller tuning from recorded step responses
- **XY chart** and **frequency analysis (FFT)**
- **PDF reports** per shift, day, week or month (automatic) or for a time range
- Join CSV files and save them as a new file
- Web server optionally with **HTTPS and login**
- Several charts, several Y axes per chart; pages/tabs, grid layout
- Legend with live values, online/offline mode with rulers, bars for current values
- Screenshots of single charts as PNG or SVG
- Language switching (German, English, own language files)
- Demo mode with simulated values (without a PLC)

---

[Installation and start](en-Installation-and-start) →
