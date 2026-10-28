# Installation and start

## Requirements

- Python 3.9 or newer (64 bit)

- Install the libraries (all at once):

  ``` console
  pip install -r requirements.txt
  ```

  or individually:

  ``` console
  pip install PySide6-Essentials pyqtgraph numpy Flask    # user interface, web server
  pip install python-snap7                                # drivers s7 and logo
  pip install s7commplus                                  # driver tia
  pip install pycomm3                                     # driver clx (tag list), driver pccc
  pip install pymodbus pyserial                           # driver modbus_rtu
  pip install asyncua                                     # driver opcua
  pip install pyserial                                    # driver s5as511
  pip install cryptography                                # web server with HTTPS
  ```

  Only the libraries of the drivers you actually use are needed. If one is missing, the driver is still listed; the controller's settings dialog and **Driver › Installed drivers …** then show “✗ library missing”. The drivers `modbus`, `slmp`, `kvhostlink`, `toyopuc`, `fins` and `ads` need no library. Headless operation needs neither PySide6 nor pyqtgraph.

- **libplctag** (only driver `clx`) is not a pip package. `plctag.dll` (Windows, 64 bit) is required; it is supplied with the program. Otherwise download the package `libplctag_<version>_windows_x64.zip` from <https://github.com/libplctag/libplctag/releases> and put `plctag.dll` **next to the program files**, or specify its path in the environment variable `CLX_PLCTAG_LIB`. On Linux `libplctag.so` is used. libplctag is licensed under MPL 2.0 or LGPL 2; observe the license notes when redistributing.

## Starting the programs

``` console
python src/plc_config.py [file.json]     # configuration
python src/plc_logger.py [file.json]     # logger (user interface or headless)
```

Without a file name, the **last used** configuration file is opened (default: `plc_config.json`). The file name is arbitrary. Further logger parameters:

| Parameter                           | Effect                                                                               |
|-------------------------------------|--------------------------------------------------------------------------------------|
| `file.json` or `--config file.json` | Configuration file to use (and to open again at the next start without a file name). |
| `--headless`                        | Start without user interface, record only (overrides the configuration).             |
| `--gui`                             | Open the user interface even if the configuration asks for *headless*.               |
| `--demo`                            | Simulated values instead of a PLC connection (see [Demo mode](en-Demo-mode)).         |
| `--iocheck`                         | Open only the [IO check](en-IO-check-commissioning) (commissioning: check the signal list).          |

The logger can open the configuration program itself (**Config editor** in the toolbar), and the configuration program can start the logger or the IO check (**File › Start logger with this configuration**, **File › Start IO check with this configuration**). The IO check also has a start program of its own: `python src/plc_iocheck_start.py` (installed: `PLCIOCheck.exe`).

Every program has an icon of its own: the “Ti” of the logo with a coloured badge. This way logger, configuration, IO check, event log and headless operation can be told apart in the taskbar, start menu and dock. A custom icon entered in the configuration (tab *Display*) applies to the logger and the event log.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/programm_icons.png" class="align-center" style="width:90.0%" alt="images/en/programm_icons.png" />
<figcaption>Icons of the programs (large and in taskbar sizes).</figcaption>
</figure>

## Preparing the controllers

The logger only reads; it never writes to the controllers. What has to be set up in the controllers depends on the driver and is described for each driver in the chapter [Controllers and drivers](en-Controllers-and-drivers). In short:

- `s7`: on S7-1200/1500 *permit access with PUT/GET communication from remote partner* and read only **non-optimized** data blocks. TCP port 102.
- `tia`: nothing to set up; possibly the access-level password and TLS. TCP port 102.
- `clx`: *External Access* of the tags *Read/Write* or *Read Only*. TCP port 44818.
- `modbus`: Modbus TCP enabled in the device, registers as per device manual. TCP port 502.
- `modbus_rtu`: device address, baud rate and parity as per device; bus terminated (120 Ω at both ends).
- `opcua`: OPC UA server of the controller enabled, variables released; with security, trust the client certificate in the server. Usually TCP port 4840.
- `ads`: route to this computer in TwinCAT. TCP port 48898.
- `slmp`: in GX Works create an SLMP/MC protocol connection (binary) with a port.
- `fins`: FINS enabled on the Ethernet unit. Port 9600.
- `logo`: server connection (S7) / HMI access in LOGO!Soft. TCP port 102.
- `pccc`: nothing to set up. TCP port 44818.
- `kvhostlink`: nothing to set up. TCP port 8501.
- `toyopuc`: set up a Computer Link port in PCwin.
- `s5as511`: PG adapter (20 mA) on the PG interface; do not connect STEP 5 at the same time.

The PC firewall must allow the connections on the ports mentioned.

## Start screen

When the logger and the configuration program start, the **start screen** appears:

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/startbild.png" class="align-center" style="width:80.0%" alt="images/en/startbild.png" />
<figcaption>Start screen of the configuration program: choose or create a configuration.</figcaption>
</figure>

- **Recently used**: the configurations opened last, with folder and modification date. Double-click or **Open** (Enter key) starts with the selected file.
- **Browse …**: choose any configuration file.
- **New configuration …**: in the logger you are asked for a file name, an empty configuration is created and the configuration program is opened as well; in the configuration program a new, not yet saved configuration begins.
- **Demo** (logger only): start with simulated values.
- **Do not show at startup**: in future start immediately with the last used file. To switch it on again: in the logger **File → Show start screen at program start**.

After the choice, the start screen shows the loading progress until the main window is ready. If a configuration file is passed on the command line (e.g. `PLCLogger.exe plant.json`), there is no choice. The window can be moved with the mouse; **Esc** or ✕ quits.

---

← [Overview](en-Home) · [Quick start](en-Quick-start) →
