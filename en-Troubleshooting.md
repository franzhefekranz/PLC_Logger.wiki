# Troubleshooting

| Problem | Possible cause and remedy |
|----|----|
| “Connection failed” / LED red | Check the connection parameters (**…** in the controller table) and the network of the controller concerned, firewall (`s7`/`tia`/`logo` TCP 102, `clx`/`pccc` TCP 44818, `modbus` TCP 502, `fins` UDP/TCP 9600, `ads` TCP 48898). The other controllers continue independently. |
| “Library missing” in the settings dialog or under *Installed drivers* | Install the library of the driver: `pip install python-snap7` (`s7`, `logo`), `pip install s7commplus` (`tia`), `pip install pycomm3` (`pccc`; `clx` additionally `plctag.dll`). `fins` and `ads` need no library. |
| Driver missing in the selection / “(driver missing)” | Own driver not loaded: **Driver › Installed drivers …** shows the error message. The file name must not start with `_`; is the file in the right folder? Controllers with a missing driver stay in the configuration but are not read. |
| `s7`: “Address out of range” / wrong values | DB too short or **optimized** block (offsets do not match) – create the block without “Optimized block access” or use the driver `tia`. Allow PUT/GET on S7-1200/1500. |
| `tia`: connection refused | TLS setting (try *On* or *Off*), password of the access level, number of free HMI connections of the CPU. |
| `tia` with TLS and password: program aborts with “OPENSSL_Uplink: no OPENSSL_Applink” (Windows) | Self-built program with Python 3.14 (e.g. WinPython 3.14, OpenSSL 3.5): use the release files or build with Python 3.12 (delete `.venv`, set `BUILD_PYTHON` to its `python.exe`); `build.bat` points this out. Without a password the error does not occur. |
| `logo`: no connection | In LOGO!Soft Comfort set up a connection as **server** with the matching TSAP (default remote TSAP `02.00`, local `01.00`) and load the program into the LOGO!. Only a limited number of connections is possible at the same time. |
| `clx`: “libplctag was not found” | Put `plctag.dll` (64 bit) next to the program files or give the path in `CLX_PLCTAG_LIB`. 32-bit Python cannot load the 64-bit DLL. |
| `clx`: “PLCTAG_ERR_NOT_FOUND” or “…BAD_PARAM” | The tag does not exist (spelling, prefix `Program:Name.`) or *External Access* is *None*. Only this tag stays without value. |
| `pccc`: file not found / no value | Data file does not exist in the controller or is too short (e.g. `N7:120` with only 100 elements). Check the data table of the project. |
| `modbus`: “invalid address” (exception 2) | Register not present in the device. Check the counting (`40001` = `HR0`; “register 100” in the manual is often `HR100`). Single gaps in a combined range: set *Merge gaps up to* to `0`. |
| `modbus_rtu`: “Device … does not respond” | Check device address, baud rate, parity, stop bits; A/B line swapped? Bus termination present? Increase the timeout. |
| `opcua`: “BadSecurityChecksFailed”, “BadCertificate…” or rejection | Trust the client certificate in the server; choose the security as offered by the server. |
| `opcua`: “BadNodeIdUnknown” | NodeId misspelled (namespace `ns=`, quotation marks for S7-1500) – preferably take it over from the browse dialog. |
| `ads`: no connection / timeout | A **route** for the logger computer (AMS Net ID and IP address) must be entered in the TwinCAT controller; check the AMS Net ID and port (TwinCAT 3: 851, TwinCAT 2: 801) of the target. |
| `fins`: “FINS error …” or no response | Check node numbers (network/node/unit) and UDP/TCP; with UDP the local node number must not be used by another device. |
| `slmp`: “SLMP error 0xC059” or no connection | Set up the connection in GX Works as **binary**; check series (Q/L or iQ-R), port and TCP/UDP. |
| `kvhostlink`: “KV error E0” | Device number outside the range of the CPU. |
| `toyopuc`: “TOYOPUC error 0x40/0x42” | Address out of range; address upper number ranges with `P1-…`. |
| `s5as511`: “No response from the S5” | Check adapter, interface, parity (even) and cabling; STEP 5 must not be connected at the same time. |
| `modbus`: values absurdly large/small | Wrong byte/word order (usually `CDAB` instead of `ABCD`) or wrong type (`REAL` instead of `DINT`). Try the settings with **Test connection**. |
| Browse dialog cannot be loaded | Library of the driver missing (see above), check the connection. `clx`: switch off *Program tags* for very large projects. `s7`: DB sources must be at the stored path. |
| LED “Database” red | Check server, port, database name and access data with **Test database**. The database must exist (`CREATE DATABASE datenlogger;`), the user needs CREATE and INSERT rights. “Driver missing”: `pip install PyMySQL` or `pip install "psycopg[binary]"`. The values are buffered until the connection is established. |
| Web page not reachable | Web server switched on in the configuration? Port open in the firewall? Host `0.0.0.0` (not `127.0.0.1`) for access from other devices. With access code: append `/?token=CODE`. With HTTPS enabled use `https://`. |
| Browser warns about the certificate | Normal for the self-signed certificate: compare the fingerprint (**File › Web server address …**) and confirm the exception, or use a certificate of the company CA. |
| Logger starts without window | *Headless mode* is active in the configuration. Start with `--gui` or switch off the option. |
| Values are obviously wrong | The set type does not match the variable (e.g. `INT` instead of `REAL`). Cross-check with **Test connection** or take over the variable from the browse dialog (the type then comes from the controller). |
| “No variables” at start | First create and save variables in the configuration program, or use demo mode. |
| No CSV file is written | With *Recording: By trigger with pre- and post-trigger time* files are only created while the start condition is met (status bar *⏸ waiting for trigger*). |
| Changes to the configuration have no effect | The logger loads the configuration at start. Press **■ Stop** and **▶ Start** again. |
| Chart is empty | Recording not running, or the variable is hidden via the tick in the value table. Check in the menu *View › Pages / charts* whether the chart is shown. |
| Curve of a Y axis is not visible | Fixed axis limits are outside the values. Activate **Y auto** or adjust the limits in the configuration. |
| “⚠ Archiving … failed” | Archive folder not writable or disk full. The CSV file stays in the CSV folder. |
| Block cannot be read | The range (start + count) does not completely exist in the controller, or the format does not match. Check size, index and format. |
| Calculated variable shows no values | Check the formula (editor: **Check / calculate**). Values that cannot be calculated result in gaps. At start the logger reports formula errors. |
| Logo or icon does not appear | Check the path in the configuration (relative paths refer to the program folder). Use PNG instead of SVG as an alternative (PDFs only support PNG and JPG). An empty logo field shows the manufacturer logo, “-” means “no logo”. |
| Installed version does not find the configuration | The data is stored under `%APPDATA%\\PLCDatenlogger` (not in the program folder). With `portable.txt` next to the `.exe` the program folder is used. |
| Single program can no longer read the file | After saving in PLC Datenlogger the file has the new format (see [Importing configurations of the single programs](en-Importing-configurations-of-the-single-programs)). Back up the old file beforehand with **Save as…**. |
| No milliseconds in Excel | Adjust the cell format (see note in the section *CSV files*). |

---

← [Help and context help (F1)](en-Help-and-context-help-F1) · [Known limitations](en-Known-limitations) →
