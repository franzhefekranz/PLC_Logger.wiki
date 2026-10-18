# Headless operation (recording only)

Without user interface the logger only records: reading from the controllers, formulas, CSV file, archiving, trigger recording, reports and – if enabled – web server. This saves resources and is suitable for continuous operation, e.g. as autostart program on an industrial PC.

- **Switching on:** option *Headless mode* in the tab *Web server & headless* of the configuration, or command-line parameter `--headless`. With `--gui` the user interface can be opened despite the headless mode being set.
- **Messages** (connection, errors, archiving) are written to the log file `plc_logger.log` in the program or data folder (rotating, several files).
- **Exiting:** `Ctrl+C` in the console window or the signal SIGTERM (stop service, Windows: close the window) exits cleanly: the CSV file is closed and – if the option is set – archived.
- The installed version contains the shortcut *PLC Datenlogger (Headless, nur Aufzeichnung)* in the start menu.

---

← [Web server (charts in the browser)](en-Web-server-charts-in-the-browser) · [Database recording](en-Database-recording) →
