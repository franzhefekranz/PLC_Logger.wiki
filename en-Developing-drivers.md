# Developing drivers

A driver is **one Python file**. It is loaded automatically at program start; the program itself needs neither to be changed nor rebuilt – the installed `.exe` or the AppImage also loads own drivers.

## Where drivers are searched

| Location                                          | Note                                                                                                                                                                                                                                                         |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Folder `treiber` in the **data folder**           | Recommended. Windows installed: `%APPDATA%\PLCDatenlogger\treiber`, Linux: `~/PLCDatenlogger/treiber`, portable or Python sources: folder `treiber` next to the program files. Kept during updates. Open it with **Driver › Open folder for own drivers …**. |
| Folders in the environment variable `PLC_TREIBER` | Separate several folders with `;` (Windows) or `:` (Linux) – e.g. for a shared network folder.                                                                                                                                                               |
| Package `plc_treiber` (Python sources only)       | File directly next to `s7.py` etc.; file name **without** underscore (names with `_` are treated as helper modules there, e.g. `s7_browser.py`).                                                                                                             |

Files whose name starts with `_` (e.g. `_vorlage.py`) are **not** loaded. Helper modules of a driver can be placed next to it in the same folder (the folder is added to the search path). If a driver cannot be loaded (syntax error, missing library on import, duplicate ID), all others continue to work; the error message is shown under **Driver › Installed drivers …**.

## Your own driver in five steps

1.  **Driver › Open folder for own drivers …** – the folder then contains the template `_vorlage.py`.
2.  Copy the template, e.g. to `my_plc.py` (without `_` at the beginning). Unchanged, it is already a working driver “Simulation” that supplies sine, ramp, square and random values (addresses `sinus:20`, `rampe:10`, `rechteck:4`, `zufall:50`).
3.  Adapt the ID `id` (unique, stored in the configuration file), `name`, `params` and `types`.
4.  Fill `connect()`, `read()` and `close()` in the reader class with the protocol of the controller.
5.  Restart the configuration program – the driver appears in the *Driver* selection of the controller table.

## Minimal driver

``` python
from plc_treiber.base import NAN, Driver, Param, Reader

class MyReader(Reader):
    def connect(self):
        # Establish the connection; report errors as exception (e.g. ConnectionError)
        self.sock = connect_to(self.plc.params["ip"], self.plc.params["port"])
        return len(self.vars)                 # number of readable variables

    def read(self):
        # ONE measurement cycle: values in the order of self.vars, float, NaN = no value
        out = []
        for v in self.vars:
            try:
                out.append(float(read_value(self.sock, v.address, v.dtype)))
                self.errors.pop(v.address, None)
            except KeyError as e:             # only this variable is missing
                self.errors[v.address] = str(e)
                out.append(NAN)
        return out

    def close(self):
        self.sock.close()

class MyDriver(Driver):
    id = "mine"
    name = "My controller"
    description = "Short description for the settings dialog"
    params = [
        Param("ip", "IP address", "text", "192.168.0.10"),
        Param("port", "Port", "int", 5000, minimum=1, maximum=65535),
    ]
    types = ["BOOL", "INT", "DINT", "REAL"]
    address_hint = "e.g. R100"

    def create_reader(self, plc, variables):
        return MyReader(self, plc, variables)

DRIVER = MyDriver()
```

## Interface

All details are in `src/plc_treiber/base.py`. The most important parts:

| Attribute                                     | Meaning                                                                                                                                                                                                                 |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`                                          | Unique ID (lower case), stored as `"treiber": "…"` in the configuration file. Do not change it once in use.                                                                                                             |
| `name`, `description`                         | Display name (selection list) and description (settings dialog).                                                                                                                                                        |
| `params`                                      | List of `Param` – the settings dialog is built from it; the values are stored in the configuration file and are available in the reader as `self.plc.params`.                                                           |
| `types`, `block_types`, `default_type`        | Readable data types (choice from `BOOL, BYTE, WORD, DWORD, LWORD, SINT, INT, DINT, LINT, USINT, UINT, UDINT, ULINT, REAL, LREAL, TIME, LTIME, S5TIME, CHAR, WCHAR`), formats for blocks (`None` = as `types`), default. |
| `address_label`, `address_hint`, `block_hint` | Label and tooltip texts for addresses and blocks.                                                                                                                                                                       |
| `block_uses_index`                            | `True`: block = array name + first index (elements `Name[i]`); `False`: block = start address (element address via `block_element_address`).                                                                            |
| `browse_label`                                | Text of the browse button; empty = no browse dialog.                                                                                                                                                                    |
| `library`                                     | Name of the required library (for display).                                                                                                                                                                             |

Class `Driver` – attributes

| Method                                   | Task                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `create_reader(plc, variables)`          | Returns the `Reader` for a controller.                                                                                                                                                                                                                                                                                                                                                     |
| `summary(plc)`                           | Short text of the connection for table, LEDs and messages.                                                                                                                                                                                                                                                                                                                                 |
| `check_params(params)`                   | Error text for invalid parameters or `""`.                                                                                                                                                                                                                                                                                                                                                 |
| `check_address(address, dtype)`          | Formal check of an address when saving; error text or `""`.                                                                                                                                                                                                                                                                                                                                |
| `normalize_address(address, dtype)`      | Uniform notation (e.g. upper case).                                                                                                                                                                                                                                                                                                                                                        |
| `block_element_address(block, i)`        | Address of the i-th block element (`block.address`, `block.start`, `block.dtype`).                                                                                                                                                                                                                                                                                                         |
| `check_block(block)`, `type_size(dtype)` | Check of a block; size of a type in bytes (for display).                                                                                                                                                                                                                                                                                                                                   |
| `check_library()`                        | Checks the library (`import …`); exception with a hint if it is missing. Import libraries only here or in `connect()` if possible, so that the driver is also loaded without them.                                                                                                                                                                                                         |
| `read_once(plc, variables)`              | Connection test; default: `connect` + `read` + `close`.                                                                                                                                                                                                                                                                                                                                    |
| `browse(parent, ctx)`                    | Browse dialog (Qt). `ctx`: `BrowseContext` with `plc`, `existing` (existing addresses), `target_labels`, `default_target` and `store` (driver-specific values stored in the configuration). Return value: `BrowseResult` with `variables` = `[(name, address, type)]`, `blocks` = `[(name, address, first index, count, type)]`, `target_index` and changed `store` – or `None` on cancel. |

Class `Driver` – methods (all optional except `create_reader`)

| Part                                   | Meaning                                                                                                                                                                                    |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `self.plc`, `self.vars`, `self.driver` | Controller (`plc.params`, `plc.name`), variables to read (each with `address`, `dtype`, `name`, `block`, `block_idx`), driver.                                                             |
| `connect()`                            | Establish and check the connection; return value: number of readable variables.                                                                                                            |
| `read()`                               | One measurement cycle; list of `float` in the order of `self.vars`, `NAN` for values that cannot be read. Use as few requests as possible (read variables with the same `block` together). |
| `close()`                              | Close the connection (may be called several times).                                                                                                                                        |
| `self.errors`                          | `{address: error text}` of single variables that cannot be read; shown in the status line and test value. The other variables continue to be read.                                         |

Class `Reader`

Rules:

- Report **connection errors** (controller not reachable, socket closed) as exception from `connect()`/`read()`. The reading thread shows the LED red, closes the reader and reconnects after a short wait.
- **Errors of single variables**, on the other hand, are entered in `self.errors` and return `NAN` – no exception.
- Each reader runs in **its own thread**; it does not need to be thread-safe, but must not share global objects with other readers without synchronization.
- `read()` should take clearly less time than the interval of the controller.
- Texts for the user interface can be made translatable with `from plc_i18n import tr` (`tools/extract_tr.py` includes drivers in the package).

For complete examples have a look at `src/plc_treiber/modbus.py` (own protocol via sockets, combining requests, own address notation), `src/plc_treiber/fins.py` (own protocol via UDP/TCP) and `src/plc_treiber/s7.py` (library, blocks, browse dialog).

## Testing without user interface

``` python
import sys; sys.path.insert(0, r"C:\path\to\plc_datenlogger")
from plc_common import Plc, Variable
from plc_treiber import get_driver, load_errors

print(load_errors())                                  # load errors?
d = get_driver("mine")
plc = Plc(name="Test", driver="mine", params=d.default_params())
values, errors = d.read_once(plc, [Variable("A", address="R100", dtype="INT")])
print(values, errors)
```

## Including a driver in the `.exe`

Own drivers in the folder `treiber` need no rebuild. If a driver is to be built in permanently, put the file into `plc_treiber/`, enter its ID in `BUILTIN` in `src/plc_treiber/__init__.py` (optional, only sets the order) and add required libraries to `requirements.txt` and – if PyInstaller does not find them – as `--collect-all` in `build.bat` or `build_appimage.sh`. `build.bat` includes all modules of `plc_treiber` automatically (`--collect-submodules plc_treiber`).

---

← [CSV files](en-CSV-files) · [Creating the setup file (Windows)](en-Creating-the-setup-file-Windows) →
