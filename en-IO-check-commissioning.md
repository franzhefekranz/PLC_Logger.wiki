# IO check (commissioning)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_fenster.png" style="width:95.0%" alt="images/en/iocheck_fenster.png" />
<figcaption>The IO check window: signal list with live values and status, on the right “What has moved?”.</figcaption>
</figure>

The IO check helps to test all inputs and outputs of a plant during commissioning: every signal of the IO list is shown live and checked off; what has just moved is shown at the top, and swapped signals are noticed immediately. The IO check reads from the controllers of the configuration itself – no recording needs to be running.

Opening:

- as a program of its own, `PLCIOCheck.exe` (start menu *PLC IO-Check*, optionally also on the desktop). The start screen lists the recently used configurations – with test progress (continue) or without (starts a new one with its controllers) – and older test files (`*.iocheck.json`), **Demo** starts with simulated values;
- in the configuration program **File › Start IO check with this configuration**;
- in the logger **Analysis › IO check …**;
- Linux/AppImage or from the source code: `--iocheck` (`plc_logger.py --iocheck`), optionally with a configuration or a test file.

**▶ Start reading** (F5) connects to the controllers; with **Demo** the signals are simulated (to try it out without a controller).

> [!NOTE]
> The IO check only reads. Outputs are switched as before with the engineering tool (watch/force table) or the program and checked off in the IO check.

## Importing the IO list

**Import IO list …** reads a CSV, Excel or ODS table (LibreOffice), e.g. from EPLAN, the TIA Portal tag table (export to Excel) or an own list. If the workbook has several sheets, the one with the recognized columns (address, symbol, comment) is read; the message after the import names it. The columns are recognized by their heading (case does not matter):

| Field | Recognized headings (selection) |
|----|----|
| Address (required) | Address, Adresse, Logical Address / Logische Adresse, Operand, Tag name, NodeId |
| Symbol | Symbol, Name, Variable, Signal |
| Comment | Comment, Kommentar, Description, Function |
| Device tag | BMK, Device tag, Betriebsmittelkennzeichen |
| Group | Group, Cabinet, Station, Module, Gruppe, Schrank |
| Location | Location, Place, Room, Ort, Ortskennzeichen, Einbauort |
| Type | Type, Kind, Signal type (DI/DO/AI/AO, Input/Output …) |
| Data type | Data Type, Datentyp (Bool, Int, Word, Real …) |
| Controller | Controller, PLC, Steuerung – name of the controller in the configuration; empty = first |
| Measuring range | Range / Messbereich (e.g. `0 … 10 bar`, `4-20 mA`) or separate *Eng min/max*, *Unit*; raw values with *Raw min/max* (default 0 … 27648) |

If type and data type are missing, they are derived from the address: `E0.0`/`%I0.0` = digital input, `A4.0`/`%Q4.0` = digital output, `EW256`/`%IW256`/`PEW256` = analog input, `AW`/`%QW` = analog output. For the driver `s7` `%` and `P` are removed, for `ads` the TwinCAT notation (`%IX0.1`) and for `tia` the symbol name (`IArea.<Name>`) is used. Rows without address (intermediate headings) and duplicate addresses are skipped. The message after the import names the recognized columns.

**Allen-Bradley ControlLogix/CompactLogix (driver** `clx`\*\*):\*\* enter the tag name as the address, as shown in Studio 5000:

- **Module tags** of the I/O modules: `Local:1:I.Data.0` (digital input, slot 1, bit 0), `Local:2:O.Data.5` (digital output), newer modules `Local:1:I.Pt05.Data`, analog `Local:3:I.Ch0Data` or `Local:3:I.Ch00.Data`, output `Local:4:O.Ch0Data`; remote I/O with the name of the adapter, e.g. `Rack2:3:I.Data.7`. Type and data type follow from it: `:I` = input, `:O` = output, bit number or `Pt…Data` = digital (BOOL), `Ch…` = analog (REAL). Analog modules in integer mode: column *Data type* `INT`.
- **Controller tags** (alias tags, e.g. `B101_Endlage`, `Program:Main.Ventil[2].Auf`): the signal kind cannot be derived from the name – supply the columns *Type* (DI/DO/AI/AO) and for analog values *Data type* (INT, DINT, REAL); without them a tag counts as a digital input.
- **Tag export from Studio 5000** (*Tools › Export › Tags and Logic Comments*, CSV): can be imported directly as an IO list. Every **alias tag on an I/O channel** becomes a signal: address = channel (`Local:1:I.Data.2` – the terminal is read), symbol = alias name, comment = description of the alias, group = module (`Local:1`); comments directly on channels are taken over as well. Aliases on diagnostics (`.Fault`, `.Status`) and on internal tags are skipped; the list is sorted by module and channel. Analog channels (REAL) show the module's value without conversion – enter measuring range and unit in the field *Analog value* if needed.

**Taking over a changed IO list:** if a list already exists, a second import asks:

- **Update list** (default) – the new list applies: changed symbols, comments, device tags, groups and measuring ranges, new and removed signals. **Status, check time, checker, remark and test points** are kept for all signals with the same address (also in a different notation, e.g. `%I0.0` instead of `E0.0`). The message names the number of test entries taken over and the signals that are no longer in the list.
- **Replace** – the new list without the previous test entries.
- **Add** – only add signals with new addresses.

Single changes can be made directly in the table without an import (see below).

**Own column headings:** **Columns …** lists per field the headings it is looked for in the list (several separated by commas; case, spaces and special characters do not matter). If a column is called e.g. “I/O” or “Plain text” in your own lists, enter it here once. **An empty field switches the column off:** it is neither imported nor shown in the signal list (e.g. device tag or controller if they do not exist). The address is required. **Default** restores the built-in names. The setting applies to all test files of this user.

**Showing and hiding columns:** via the arrow on the button **Columns …** (or right-click on a column header › *Show columns*) every column of the signal list is shown or hidden with a tick; *Hide column “…”* in the right-click menu hides the clicked one, *Show all columns* brings all of them back. This is a personal setting and does not change the import – hidden columns are still read and saved.

## Signal list and test status

The table shows per signal the status, live value (digital: LED and 0/1; analog: value in engineering units and raw value), address, symbol, comment, device tag, group, type, check time, checker and remark. A change flashes yellow briefly. Above the table: search field, filters for group, type and status and the progress (“312 of 480 checked – 305 OK, 4 faults, 3 skipped”).

**Sorting and column filters:** a click on a column header sorts (click again: descending). Addresses and texts are sorted naturally (`E0.2` before `E0.10`), the status in check order (open, fault, skipped, OK), values as numbers. **Right-click on the header** opens the filter of this column: text (*contains …*) and/or a selection of the values present (*All*, *None*, tick single ones), then **Filter**; **Clear** removes the filter of the column, **Clear all column filters** all of them. Filtered columns are bold and marked with “▾”; the progress then also shows how many signals are displayed. Column filters, search field and selection lists work together.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_spaltenfilter.png" style="width:70.0%" alt="images/en/iocheck_spaltenfilter.png" />
<figcaption>Column filter: right-click on the header, here the groups.</figcaption>
</figure>

**Read displayed only** (toolbar, saved with the test project): only the signals currently shown by the filters are read – e.g. just one cabinet or group; this relieves controller and network with large lists. When the filter changes, reading restarts with the new selection after a moment; signals not read show “–”.

**Monitor hardware** (toolbar, default: on, saved with the test project): with an **S7-300/400** (driver `s7`) the IO check queries the status of the modules and of the stations on PROFIBUS/PROFINET every 15 s while reading, via an own connection (as with [Hardware …](en-Configuration-program#hardware-busteilnehmer)). Each I/O signal is assigned to its module via its address; the tooltip names the location (e.g. *PN 100, station 2, slot 3*). If a signal lies on a **failed or deactivated station** or a **faulty module**, the value column shows ⛔ with the reason instead of the value (e.g. *Station 2 (PN 100) failed*) – the frozen value in the process image then does not hide the failure; the status line gives the number of signals affected. The CPU only gives the start address of a module; it extends to the next start address (at most 64 bytes). Modules with packed addresses (ET 200S) cannot be assigned this way. S7-1200/1500 are not asked again after the first attempt.

- **✓ OK** (Ctrl+1), **✗ Fault …** (Ctrl+2, asks for a remark), **– Skipped** (Ctrl+3), **↻ Repeat** (Ctrl+4), **Reset** (Ctrl+0) – for the selected rows (also via right-click in the list). Time and checker are entered. **Repeat** marks a signal that has to be checked again (e.g. after the wiring was repaired): it does not count as checked, is highlighted orange, listed with the open signals in the protocol and, like an open signal, checked off automatically or reported under “What has moved?”; time and checker show who ordered the repetition, the **remark is kept**. **Reset** deletes status, time, checker and **remark** (photos are kept).
- **Column No.:** row number in the order of the IO list; a click on the header sorts back into this order. **Select all:** Ctrl+A or right-click › *Select all* – e.g. select everything for a new round of checks and **Reset** (with confirmation). With a filter, Ctrl+A selects only the signals displayed.
- **＋ Signal …** (right below the list, also via right-click) adds a signal by hand: address, symbol, comment, device tag, group, type (default: derived from the address), for analog values the measuring range (e.g. `0..10 bar`) and with several controllers the controller. The signal goes into the IO list of the test project. If the address already exists, it is selected; if it comes from a scan range, it is added to the list with the texts entered.
- **Right-click in the list:** set the status, add a signal, **Add to the IO list** (add signals from scan ranges permanently, see below) and **Remove from the IO list …** (with confirmation; a check entry is lost).
- **Checked by: …** in the toolbar sets who is entered when signals are checked off on the PC: full name (e.g. “John Smith”) or initials (“JS”). The default is the Windows or Linux user logged in; an empty field restores it. The setting applies to all test progress files of this user; on smartphone and tablet the login name in the web server is used.
- **Address, symbol, comment, device tag, group** and **remark** can be changed directly in the table by double-click (or F2), e.g. when a device tag has changed; the test entry is kept. A **new address** must not exist yet; if the area changes (e.g. `E` → `A`), type and data type are derived again. If the signal has already been checked, the IO check asks whether the test entry is reset (*Yes*: check again; *No*: keep it, e.g. for a typo in the list). Addresses from scan ranges result from the range. Edited signals from scan ranges are also saved with the test progress file.
- **Photos …** (or double-click in the *Photos* column) shows the photos of the selected signal: **Add …** (JPEG, PNG and other image formats; images larger than 1920 pixels are scaled down), **Open**, **Remove** (deletes the file). The *Photos* column shows the number. The images are kept in the folder **\<configuration\>\_fotos** next to the configuration file (`Plant.json` → `Plant_fotos`), so the test progress must have been saved; *Save as* copies them to the new folder. On the phone the camera can be used directly (see below).
- **Check off signals automatically** (optional, off): a signal with status *open* becomes OK as soon as a digital signal has changed 0→1→0 (sensor actuated and released) or an analog input has passed the wire break test (see below). Only signals in the IO list or a scan range are checked off; the list therefore determines which signals are to be tested.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_signal_neu.png" style="width:55.0%" alt="images/en/iocheck_signal_neu.png" />
<figcaption>Adding a signal by hand; type and data type follow from the address.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_fotos.png" style="width:65.0%" alt="images/en/iocheck_fotos.png" />
<figcaption>Photos of a signal (added on the PC or taken with the smartphone).</figcaption>
</figure>

## Setting outputs

Digital and analog outputs can be set from the IO check to test actuators (contactors, valves, positioners) – with the drivers `s7` (snap7) and `tia` (S7-1200/1500; written via the symbol `QArea.<symbol>`, without a symbol absolutely), `clx` (Allen-Bradley Logix) and `ads` (Beckhoff TwinCAT). With `clx` the address is the tag of the output, e.g. `Local:2:O.Data.3`; a bit is written with *read-modify-write*, the other bits stay untouched. Written directly, a Logix output holds as long as the program does not write the tag itself; in program mode the output modules take the state configured for it (usually off), so written values have no effect – not even via the override. Forcing as in Studio 5000 is not possible (the services for it are not published); with the program running the override helps (see below). Likewise `ads` (Beckhoff TwinCAT; the address is the symbol of the output, e.g. `GVL_IO.bMotor`, or `%QX0.1`): written directly, the output holds as long as the program does not write the variable itself; when the PLC is stopped, the task does not update the outputs, so written values do not arrive.

- **Write outputs** (toolbar, always off when opened) enables writing; when on it is shown in red. Writing uses the reading connection, so first **Start reading**.
- **Right-click in the list** on selected outputs: **✋ Set output: 1** or **: 0** (all selected digital outputs) and **✋ Write analog value …** (exactly one analog output): the value is entered in the **process unit** (e.g. *25 bar*) and converted to the PLC value using the measuring range of the signal (0 … 100 bar → 0 … 27648, i.e. 6912). Before every write a confirmation shows addresses, values and method (default *No*).
- Digital outputs can also be set by **right-clicking in the matrix** (below the status entries).
- An output that has been set shows ✋ in the value column and in the matrix, the tooltip shows the value written. Every write is recorded with the tester in the **event log**.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_ausgaenge.png" style="width:85.0%" alt="images/en/iocheck_ausgaenge.png" />
<figcaption>Right-click on selected outputs; outputs that have been set are marked with ✋.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_ausgang_rueckfrage.png" style="width:60.0%" alt="images/en/iocheck_ausgang_rueckfrage.png" />
<figcaption>Confirmation before writing with addresses, values and method.</figcaption>
</figure>

A **running PLC program** rewrites the process image of the outputs in every cycle – an output written directly then only holds until the next cycle. Therefore the method is chosen under **Outputs …** (saved with the test project):

- **Directly into the process image:** for a CPU without a program or with an empty one, or outputs that the program does not write. Setting outputs also works with a program loaded when the **CPU is in STOP** – the program then does not write the outputs.
- **Via override DB:** the IO check writes value and enable into a data block; a small block, called **at the end of OB1**, overwrites the enabled outputs after the user program. **Release override** (right-click) or **Release all overrides** (menu *Outputs …*) resets the enable; this also happens when *Write outputs* is switched off and when the IO check is closed.

**Generate override block …** (menu *Outputs …*) creates a source from the outputs of the IO list: controller, format (**SCL source for TIA Portal**, **SCL** or **STL source for Step 7**), DB number (default 100) and FC number (Step 7). The DB contains `…_EN` (enable) and `…_VAL` (value, comment with address and symbol) per output, the block `IF …_EN THEN output := …_VAL` per output. The mnemonics (`A`/`Q`) follow the IO list. Compile the source, add the call at the end of OB1 and download both. With the driver `s7` the DB in TIA Portal must **not be optimized** and must have the number from the dialog (*Properties › General*); also *permit PUT/GET communication*. With the driver `tia` (and *SCL source for TIA Portal*) the IO check writes symbolically into `IO_Override_DB` – the DB stays optimized, any number will do, PUT/GET is not needed.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_override.png" style="width:60.0%" alt="images/en/iocheck_override.png" />
<figcaption>Generate override block: controller, source format, DB and FC number.</figcaption>
</figure>

> [!NOTE]
> The override only works if the outputs are output via the process image of OB1: the complete process image of the outputs is written at the end of the OB1 cycle (process image partition "OB1-PI" or "Automatic update") and there are **no process image partitions** (PIP) that are updated in other OBs (e.g. cyclic interrupt OB35/OB30 …). Outputs in a process image partition or direct peripheral accesses (`PQW`, `:P`) are not reliably overwritten by the block at the end of OB1.

**Logix (driver clx):** for a Logix controller the dialog offers **L5X routine for Studio 5000** and **Structured Text for Studio 5000** (text to paste). It creates the controller tags `IO_Override_EN` and `IO_Override_DO` (DINT arrays, one bit per output for enable and digital value) and `IO_Override_AV` (REAL array, analog values) as well as the routine `IO_Override` with `IF IO_Override_EN[..].b THEN <output> := …; END_IF;` per output. In Studio 5000: right-click the program of the main task › *Import Routine …*, let it create the tags, and call the routine **last** with a JSR from the MainRoutine. Analog values are converted when assigned to INT/DINT outputs.

**TwinCAT (driver ads):** for a TwinCAT controller the dialog offers **TwinCAT 3: GVL and program (TcGVL/TcPOU)** and **Structured Text for TwinCAT** (text to paste, also for TwinCAT 2). It creates the global variable list `GVL_IoOverride` with `aEn`, `aDO` (`ARRAY OF BOOL`: enable, digital value) and `aAV` (`ARRAY OF LREAL`, analog value) as well as the program `P_IoOverride` with `IF GVL_IoOverride.aEn[k] THEN <output> := …; END_IF` per output; analog values are converted to the type of the output with `LREAL_TO_INT` etc. Both files are placed in the chosen folder. In TwinCAT 3: right-click the folder in the PLC project › *Add › Existing Item …*, select both files, and call `P_IoOverride();` in **the same task after MAIN** (e.g. as the last line of MAIN). The IO check then writes symbolically into `GVL_IoOverride`.

The layout of the DB (order of the outputs, DB number) is saved with the test project when the block is generated; the IO check writes exactly there. If new outputs are added to the IO list, it reports them as *not in the override DB* – then generate and download the block again.

> [!WARNING]
> The override disables the logic of the user program for the enabled outputs (including interlocks). Use it for commissioning only, remove the block afterwards and secure the plant.

## What has moved? (swapped signals)

On the right the latest changes are listed, the newest in large print at the top (time, signal, e.g. `0 → 1` or `4.98 → 7.51 bar`). This way a signal can be found without knowing its address: trigger it in the field and read which one arrived. Double-click on an entry selects the signal.

The **selected signal** in the list or matrix is regarded as *expected*. If another digital input changes instead (and the expected one does not), a red warning “Swapped? Expected B12, got B13” appears with a beep; the entry is marked red.

**Open signals only** (at the top of the side panel, on by default, saved with the test project): changes of signals with status *OK*, *error* or *skipped* are not reported – finished signals no longer get in the way, e.g. an analog input with a coded signal whose value jumps constantly: simply set it to *skipped* (or *OK* after the check). The selected signal is always reported; to check it again, reset its status to *open*.

**Beep** (side panel, default *off*; personal setting) for the selected digital signal:

- **on correct change:** when the signal has changed 0→1→0 or 1→0→1 (sensor actuated and released), a short two-tone sound plays.
- **continuous tone at 1 (like a continuity tester):** a tone sounds as long as the signal is 1 – e.g. when disconnecting or testing a wire.

On Windows via the sound output, on Linux via `paplay`/`pw-play`/`aplay`, on macOS via `afplay`. The same tones are available on the smartphone (see below).

The button **What has moved?** in the toolbar hides and shows the side panel (more room for the signal list; the choice is remembered). The swap warning then appears in the status bar.

## Checking analog values

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_analog.png" style="width:90.0%" alt="images/en/iocheck_analog.png" />
<figcaption>Analog value with wire break test and optional test points.</figcaption>
</figure>

If an analog signal is selected, the **Analog value** box shows the scaled value, the raw value and fault values. The measuring range (raw value at 0 and 100 %, engineering range, unit) can be adjusted there.

The **raw value** is shown there decimal, hexadecimal and binary side by side, e.g. `27648 · 16#6C00 · 2#0110_1100_0000_0000` – useful when the analog value contains diagnostic bits. Width according to the data type (INT/WORD 16 bit, DINT/DWORD 32 bit), negative values in two's complement; REAL values decimal only. **Raw value in the list** sets how the raw value appears in the column *Value* of the signal list (decimal, hexadecimal or binary; personal setting).

- **Wire break test** (analog inputs, the usual way): open the wiring of the signal (loosen the terminal) – the module reports a fault value, step 1 is checked – and close it again – the value is valid again, step 2 is checked. Then confirm the signal with **✓ OK** or automatically with *Check off signals automatically*. If a different analog input than the selected one is interrupted, the swap warning appears. An interruption is a fault value (Siemens: above 32511, e.g. 32767; below −4864 with 4 … 20 mA, e.g. at 0 mA; −32768) or, with other raw ranges, a value more than 17.6 % outside. With 0 … 10 V and 0 … 20 mA an interruption cannot be distinguished from the value 0 – then check off by hand or use the test points.
- **Test points 0/50/100 %** (optional, e.g. with a calibrator): if the value stays within the **tolerance** (toolbar, default 1 % of the measuring range) of a test point for 1 s, it is taken over – e.g. feed 4, 12 and 20 mA with a calibrator. **Take over** takes the current value by hand. When all three points are within tolerance, the signal becomes OK.
- **Fault values** (Siemens raw values): 32767 = overflow or wire break, −32768 = underflow, 27649 … 32511 = overrange, below −4864 = underflow (wire break with 4 … 20 mA). With other raw ranges: value outside the measuring range.

## Matrix and scanning ranges

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_matrix.png" style="width:90.0%" alt="images/en/iocheck_matrix.png" />
<figcaption>Matrix: inputs/outputs as LEDs, checked ones green with tick.</figcaption>
</figure>

The **Matrix** tab shows all binary signals as **LEDs**: Siemens bit addresses by byte (row) and bit (column 0 … 7), separated into inputs, outputs and memory; other addresses in sequence.

- LED green = input 1, orange = output 1, grey = 0, red = not readable.
- Background green with ✓ = checked, red with ✗ = fault, grey with – = skipped, orange with ↻ = repeat. A blue dot means: 0→1 seen, but not yet 1→0 again. A yellow frame marks a change that has just happened, a blue frame the selected signal.
- Click selects the signal (also in the list), double-click switches OK on/off, right-click opens the status selection; the tooltip shows symbol, comment, device tag and status.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_scan.png" style="width:60.0%" alt="images/en/iocheck_scan.png" />
<figcaption>Scanning ranges without an IO list.</figcaption>
</figure>

**Scan ranges …** reads contiguous bits also without an IO list, e.g. start address `E0.0` (I0.0) and 256 bits (= E0.0 … E31.7) or `A0.0` (Q0.0) and 64 bits – useful if there is no list yet. Addresses in the notation of the driver of the selected controller; signals that are in the IO list keep their symbol and status. For `s7` neighbouring addresses are read with one request per range.

Scanned signals appear in the signal list at once and can be checked, labelled and saved like all others. To **add them to the IO list** permanently: select them in the signal list (e.g. filter on the column *Controller* or the addresses), right-click › **Add to the IO list**. Added signals stay even when the scan range is removed, and their address can be changed.

## Saving and result

**Save** stores the test progress (signals, status, remarks, test points, scan ranges, options) in the **configuration file**, in the section `iocheck` – controllers and test progress are in one file that can be copied and passed on as a whole. The configuration program and the logger leave the section unchanged when saving, even while the IO check is open. **Save as …** creates a copy of the configuration with the test progress (without a configuration, e.g. in demo mode: a new one with the current controllers); if an existing configuration is chosen, the test progress goes into it and its controllers apply. An older test file (`*.iocheck.json`, up to version 3.25) can still be opened; the IO check offers to take it over into its configuration (the old file stays unchanged, the photos are copied along). With **Save automatically** (arrow on the *Save* button, default: on) every change is saved immediately – you can stop at any time and continue the next day with **Open …**. When switched off, a `*` in the window title shows unsaved changes; on closing the IO check asks. The choice is remembered; when switching it on without a file name, it offers to save the test progress file right away. **Export result …** writes the list with status, check time, checker, remark and test points as Excel or CSV file; in Excel with the colours of the signal list (rows green/red/grey per status, status bold in colour).

## Checking on a smartphone or tablet

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_mobil.png" style="width:45.0%" alt="images/en/iocheck_mobil.png" />
<figcaption>IO check on a smartphone: signal selected, status buttons at the bottom.</figcaption>
</figure>

The technician at the machine sees live what arrives and checks off right there; several devices can test at the same time. **📱 Mobile …** in the toolbar shows the address (e.g. `https://192.168.0.20:8080/io`) with a **QR code** for scanning and copies it to the clipboard. If the web server is already running in the logger, it is used (link *IO-Check* at the top of the chart page); otherwise the IO check starts its own one with the settings of the configuration (tab *Web server & headless*: port, HTTPS, users, access code; if the port is in use, the next free one).

- Tabs **List** (search, filter by group and status), **Matrix** (LEDs as on the PC) and **Moved** (latest changes). Tapping selects a signal; at the bottom the value, **✓ OK**, **✗ Fault** (with remark), **Skipped**, **Repeat**, **Back**, the remark field and for analog inputs the wire break test and the test points appear (automatic take-over as on the PC while the signal is selected on the device).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_mobil_matrix.png" style="width:45.0%" alt="images/en/iocheck_mobil_matrix.png" />
<figcaption>Matrix and swap warning on the smartphone.</figcaption>
</figure>

- The selected signal is *expected* on this device: if another digital input changes, the warning “Swapped?” appears and the device vibrates.
- **🔕/🔔/🔊** at the top right switches the **beep** for the selected digital signal: 🔔 = short two-tone sound after 0→1→0 or 1→0→1, 🔊 = continuous tone as long as the signal is 1 (like a continuity tester) – the fitter hears that the signal arrives correctly without looking at the display. The browser remembers the choice.
- The **checker** is the **login name** in the web server (create users in the configuration program, see [HTTPS and login](en-Web-server-charts-in-the-browser#https-and-login)); it appears in the list, the result and the protocol. Without login “Web (Zugriffscode)” or “Web (IP address)” is entered – then anybody in the network can change the status, so create users. Users with the right **read** see list, matrix, values, photos and the protocol but cannot change anything (no status buttons, remarks, test points or photos).
- **📷 Photo** takes a photo of the selected signal with the camera, **🖼 Choose image** takes one from the gallery. The image is scaled down on the device to at most 1600 pixels (saves data volume) and saved in the photo folder of the test progress file on the PC; the thumbnails appear below the remark field (tap: large, **×**: remove). The test progress file must have been saved on the PC.
- **✋ Set output** (red frame, below the value of a digital or analog output): only appears with write permission and when **Write outputs** is switched on at the PC (see [Setting outputs](#setting-outputs)). Digital output: **1** / **0**; analog output: value in the process unit (e.g. *25* bar) and **Write**; with the override also **Release**. The device asks before writing; writing is done by the PC using the method chosen there (direct or via override), recorded in the event log with the login name. Outputs that have been set show ✋ before the value.
- **PDF** at the top right opens the acceptance protocol on the device.
- The IO check window on the PC takes over and saves the changes; it must stay open for this.

## Acceptance protocol (PDF)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/iocheck_protokoll.png" style="width:70.0%" alt="images/en/iocheck_protokoll.png" />
<figcaption>First page of an acceptance protocol.</figcaption>
</figure>

**Protocol (PDF) …** creates the acceptance protocol and opens it. The arrow on the button offers **Landscape** (A4 landscape, more room for symbol, comment and remark) and **Attach photos** (switch off or on, default: on); both settings are remembered and also apply to **PDF** on the mobile page.

- Header: project, test progress file, controllers, test period and result (checked in %, OK, faults, skipped, open); above it the customer logo and logo of the configuration.
- **Summary** per signal type, per group and per location, **checkers** with the number of checked signals (PC user or login name in the web server).
- **Faults and open signals** – the remaining items.
- **All signals** per group with address, symbol, comment, device tag, type, status, check date (without time), checker and remark or test points of the analog values. Comment and remark are printed on several lines, other long entries are shortened (“…”).
- **Confirmation:** signature fields for the checker and the acceptance (customer).
- **Appendix: photos** (if switched on): all photos numbered consecutively, two side by side (landscape: three), below them signal, device tag, status and remark; the remark column contains the reference (“Photo 3”).

**Short report (PDF) …** (arrow on the button *Protocol (PDF) …*) contains only the summary on one page – for the commissioning status in between: header (project, test file, controllers, test period) and **progress bars** in total, per signal type, per group and per location. Each bar shows the shares OK (green), fault (red), skipped (grey), repeat (orange) and open (light), on the right “checked/total (%)”. Sections without entries (e.g. no locations in the list) are omitted.

From scan ranges only edited signals appear. The protocol is created without additional programs (like the PDF reports); characters outside the Western European character set appear as “?”. The texts in the protocol follow the language of the program.

---

← [PDF reports](en-PDF-reports) · [Control table (writing values)](en-Control-table-writing-values) →
