# Headless operation (recording only)

Without user interface the logger only records: reading from the controllers, formulas, CSV file, archiving, trigger recording, reports and – if enabled – web server. This saves resources and is suitable for continuous operation, e.g. as autostart program on an industrial PC.

- **Switching on:** option *Headless mode* in the tab *Web server & headless* of the configuration, or command-line parameter `--headless`. With `--gui` the user interface can be opened despite the headless mode being set. On Linux without a graphical session (systemd service, SSH) the logger always starts headless, even if the option is off.
- **Messages** (connection, errors, archiving) are written to the log file `plc_logger.log` in the program or data folder (rotating, several files).
- **Exiting:** `Ctrl+C` in the console window or the signal SIGTERM (stop service, Windows: close the window) exits cleanly: the CSV file is closed and – if the option is set – archived.
- **Stopping from the configuration program:** **File › Show/stop headless loggers …** or **Running loggers …** in the tab *Web server & headless* lists the running headless loggers (project, configuration, start time, computer, process ID, web server). **Stop logger** ends the selected one as cleanly as SIGTERM, within about one second – also on Windows and when the logger was started without a console. For this, every headless logger registers in the folder `laufend` of the data folder; so the loggers shown are those running with the same data folder (same user or same portable folder). A logger running as a service under another user does not appear here; if a service restarts the logger automatically, stop the service itself (e.g. `sudo systemctl stop <service>`).
- The installed version contains the shortcut *PLC Datenlogger (Headless, nur Aufzeichnung)* in the start menu.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/headless_beenden.png" style="width:95.0%" alt="images/en/headless_beenden.png" />
<figcaption>Running headless loggers in the configuration program.</figcaption>
</figure>

---

← [OPC UA server](en-OPC-UA-server) · [Database recording](en-Database-recording) →
