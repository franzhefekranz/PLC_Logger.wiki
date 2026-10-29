# Controllers and drivers

Each controller of the configuration has exactly one driver. It defines which connection parameters exist, how variables are addressed, which data types can be read, what blocks look like and whether there is a selection dialog. Any drivers can be mixed in one configuration.

**How well is each driver tested?** Automatic tests run on every upload; where a third-party, widely used counterpart exists, they test the driver against its simulator. So far `s7` and `clx` have been tried with real controllers, `tia` with the simulated CPU of S7-PLCSIM Advanced:

| Driver                                                                                  | Tested                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `s7`                                                                                    | **With a controller** (S7-300/400, also ring buffer; Windows and Raspberry Pi with Ubuntu 24.04); automatically against the S7 server of python-snap7 (single values, bits, blocks, ring buffer).                                                                                                                                                                                                                                                                   |
| `clx`                                                                                   | **With a controller** (normal reading and blocks; Windows and Raspberry Pi with Ubuntu 24.04); the ring buffer only against a simulated libplctag.                                                                                                                                                                                                                                                                                                                  |
| `tia`                                                                                   | **With S7-PLCSIM Advanced** (simulated S7-1500) tried successfully: without PUT/GET, with TLS, variable list from the CPU, reading from two optimized DBs, ring buffer by its name, different access levels of the CPU without password (reading or message). Not yet tried: login with password, real CPU. Automatically: ring buffer with absolute address against the S7CommPlus emulator of s7commplus, with a name (optimized) against a simulated controller. |
| `modbus`                                                                                | Automatically against the Modbus TCP server of pymodbus (all four tables, bits, REAL/DINT, word order).                                                                                                                                                                                                                                                                                                                                                             |
| `opcua`                                                                                 | Automatically against an OPC UA server of asyncua (numbers, BOOL, array as block).                                                                                                                                                                                                                                                                                                                                                                                  |
| `logo`, `pccc`, `modbus_rtu`, `ads`, `slmp`, `fins`, `kvhostlink`, `toyopuc`, `s5as511` | Not yet tried with a controller or a simulator. Experience reports and error reports (e.g. via GitHub) are welcome.                                                                                                                                                                                                                                                                                                                                                 |

## Driver `s7` – Siemens S7 (PUT/GET, snap7)

For S7-300/400 and S7-1200/1500 via classic S7 communication with **absolute addresses**. Library: `python-snap7`.

| Parameter  | Meaning                                                                                       |
|------------|-----------------------------------------------------------------------------------------------|
| IP address | Address of the CPU or CP.                                                                     |
| Rack       | Rack, almost always `0`.                                                                      |
| Slot       | Slot of the CPU: S7-300 `2`, S7-1200/1500 `1` (or `0`), S7-400 as per hardware configuration. |

Connection parameters

**Preparation:** On S7-1200/1500 enable *“Permit access with PUT/GET communication from remote partner”* in the CPU properties in TIA Portal. Only data blocks **without** “Optimized block access” are read (use the `tia` driver for optimized blocks). TCP port 102.

**Addresses** (German or English mnemonics; the type comes from the *Type* column, the size letter X/B/W/D in the address is only a writing aid):

| Address                                              | Meaning                              |
|------------------------------------------------------|--------------------------------------|
| `DB10.DBX4.2`, `DB10.DBB4`, `DB10.DBW4`, `DB10.DBD4` | Data block 10, byte 4 (bit 2)        |
| `DB10.4`, `DB10.4.2`                                 | Short form: DB number, byte\[, bit\] |
| `M5.0`, `MB5`, `MW10`, `MD20`                        | Memory (flags)                       |
| `E0.1`, `EB0`, `EW64` or `I0.1`, `IB0`, `IW64`       | Inputs (process image)               |
| `A1.0`, `AB1`, `AW2` or `Q1.0`, `QB1`, `QW2`         | Outputs (process image)              |

When saving, the address is written uniformly to match the type (e.g. `DB10.4` with type `REAL` → `DB10.DBD4`).

**Types:** `BOOL`, `BYTE`, `USINT`, `SINT`, `CHAR`, `WORD`, `UINT`, `INT`, `DWORD`, `UDINT`, `DINT`, `REAL`, `TIME` (ms), `LWORD`, `ULINT`, `LINT`, `LREAL`.

**Blocks:** start address + count, elements without gaps; a block is read with **one** request. Single variables are read individually – with many variables in one DB a block is considerably faster.

**Selection dialog “Select from DB source…”:** Via S7 communication the PLC delivers **no names and structures**. The tree of data blocks (DB › structure › variable) is therefore built from **DB sources**:

1.  In TIA Portal select the DB (and the UDTs needed), right-click *Generate source from blocks*; in STEP 7 save the DB as source (`.db`/`.awl`).
2.  In the dialog choose **Import DB source…** (several files possible). If the DB number is missing in the source (TIA), it is asked for.
3.  Optionally **Compare with PLC**: compares the computed size of each DB with the size in the PLC (✓ or ⚠ – a difference indicates an optimized block or an outdated source).
4.  Tick variables (a tick on a structure/array/DB selects everything in it) and take them over. The name of the variable is the symbol path.

The paths of the sources are stored in the configuration (`treiberdaten`) and read again the next time.

## Driver `tia` – Siemens S7-1200/1500 symbolic (S7CommPlus)

Symbolic access like TIA Portal and Siemens HMIs – also to **optimized** data blocks, **without** PUT/GET. Library: `s7commplus`.

| Parameter                        | Meaning                                                                                                                                                                    |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP address                       | Address of the CPU.                                                                                                                                                        |
| Port                             | ISO-on-TCP port, default `102`.                                                                                                                                            |
| TLS                              | *Automatic* (TLS if the CPU offers it), *Off*, *On (force TLS)*. Newer firmware (S7-1500 from V3.1, S7-1200 from V4.7, projects from TIA V19) communicates only encrypted. |
| Password                         | Password of the access level if the CPU protects read access (stored in plain text in the configuration file).                                                             |
| Role (Advanced)                  | *HMI* (default), *Engineering*, *PG*.                                                                                                                                      |
| Variables per request (Advanced) | Maximum number of variables per read request (default 50); larger quantities are split.                                                                                    |

Connection parameters

**Preparation:** usually none. Variables must be “Accessible from HMI/OPC UA/Web API” (default). Each CPU allows only a limited number of HMI connections; the logger uses one per controller. TCP port 102.

**Addresses:** symbolic names as in TIA Portal:

``` text
Mess_DB.Temp                     variable in a data block
Anlage_DB.Motor[2].Drehzahl      structure member in an array
MArea.Start_Merker               memory (PLC tag)
IArea.Taster_1                   input
QArea.Lampe                      output
```

**Types:** `BOOL`, `BYTE`, `WORD`, `DWORD`, `LWORD`, `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT`, `REAL`, `LREAL`, `TIME`, `LTIME`, `S5TIME`, `CHAR`, `WCHAR`.

**Blocks:** array without index + first index (as in TIA, e.g. `1` for `Array[1..100]`) + count.

**Selection dialog “Select from variable list…”:** loads the variable list directly from the CPU (data blocks, memory, inputs/outputs with structure and type) and caches it in the folder `taglisten`.

<div class="warning">

<div class="title">

Warning

</div>

`s7commplus` is an **unofficial** implementation, not from Siemens. Test new configurations on a plant that is not safety-relevant first.

</div>

## Driver `logo` – Siemens LOGO! (0BA7/0BA8)

For LOGO! 7 (0BA7) and LOGO! 8 (0BA8, 8.FS4, 8.3, 8.4) via S7 communication; library `python-snap7` (as for the `s7` driver).

**Set up in the LOGO!:** In LOGO!Soft Comfort under *Tools › Ethernet Connections* (LOGO! 8: *Online Settings › Access control*) enable HMI access or create a **server connection (S7)**. The TSAP values of this connection must match the parameters here: *Local TSAP* of the LOGO! = **TSAP of the LOGO!**, *Remote TSAP* = **TSAP of the logger**. LOGO! 8 with HMI access enabled: `02.00` and `01.00` (default).

| Parameter                              | Meaning                                                                                                |
|----------------------------------------|--------------------------------------------------------------------------------------------------------|
| IP address                             | Address of the LOGO!.                                                                                  |
| Device                                 | *LOGO! 8* or *LOGO! 7* – determines where I, Q, M, AI, AQ, AM are located in the variable memory (VM). |
| TSAP of the LOGO! / TSAP of the logger | As `hh.hh` (e.g. `02.00`, `20.00`) or number (`0x0200`).                                               |

Connection parameters

**Addresses:** variable memory directly (`V10` or `VB10` = byte, `VW12` = word, `VD20` = double word, `V10.3` = bit) or the LOGO! operands `I1` … `I24`, `Q1` … `Q20`, `M1` … `M64`, `NI`, `NQ` (BOOL) and `AI1` … `AI8`, `AQ`, `AM1` … `AM64`, `NAI`, `NAQ` (INT). Values in the VM are “big endian” as with S7. Neighbouring addresses are merged into one request; blocks: start address in the VM (e.g. `VW100`), the elements follow without gaps.

## Driver `clx` – Allen-Bradley Logix (EtherNet/IP)

For ControlLogix, CompactLogix and Micro800. Reading is done with **libplctag** (`plctag.dll` / `libplctag.so`); all tags of a controller are triggered at the same time in each cycle and combined into common CIP requests. The tag list is provided by **pycomm3**.

| Parameter          | Meaning                                                                                                                                             |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| IP address         | Address of the Ethernet module (e.g. 1756-EN2T) or of the CPU with built-in Ethernet.                                                               |
| CIP path           | Route to the CPU, `port,address`; backplane = port 1. ControlLogix with CPU in slot 0: `1,0` (slot 3: `1,3`), CompactLogix: `1,0`, Micro800: empty. |
| Controller type    | ControlLogix, CompactLogix or Micro800.                                                                                                             |
| Timeout (Advanced) | Waiting time per read cycle (default 2000 ms).                                                                                                      |

Connection parameters

**Preparation:** *External Access* of the tags *Read/Write* or *Read Only*. TCP port 44818.

**Addresses:** tag names as in Studio 5000 or Connected Components Workbench: `Temp_Kessel` (controller tag), `Program:Main.Druck` (program tag), `Anlage.Motor[2].Drehzahl`, `Status.3` (bit 3 of an integer, type `BOOL`).

**Types:** `BOOL`, `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT`, `REAL`, `LREAL` (read bit strings `DWORD`/`WORD` as `UDINT`/`UINT`).

**Blocks:** array tag without index + first index + count; libplctag splits large ranges itself. BOOL arrays not as block.

**Selection dialog “Select from tag list…”:** controller tags and (tick *Program tags*) the tags of all programs, with UDTs, arrays (at most 500 elements individually) and filter; cached in the folder `taglisten`.

## Driver `pccc` – Allen-Bradley MicroLogix / SLC 500 (PCCC)

For the older Allen-Bradley controllers with file addresses (RSLogix 500): MicroLogix 1100/1400, SLC 5/05 and SLC 5/03/04 via an Ethernet bridge module. Library `pycomm3` (SLCDriver, EtherNet/IP with PCCC commands). ControlLogix, CompactLogix and Micro800 use the `clx` driver.

| Parameter           | Meaning                                                    |
|---------------------|------------------------------------------------------------|
| IP address          | Address of the controller or Ethernet module.              |
| CIP path (Advanced) | Only behind a bridge module, e.g. `bp/1`; otherwise empty. |

Connection parameters

**Addresses** in RSLogix 500 notation: `N7:0` (INT), `F8:2` (REAL), `L9:0` (DINT, MicroLogix 1100/1400), `B3:2` (word) or `B3:0/5` and `N7:10/3` (bits, type BOOL), `T4:0.ACC`/`T4:0.PRE`/`C5:1.ACC` (accumulated/preset values), `T4:0.DN` (status bit), `I:0/1`, `O:0/2`, `S:1/5`. Elements of the same N, F, L or B file that are close together are read with **one** request; blocks: first element, e.g. `N7:0`.

## Driver `modbus` – Modbus TCP

For all devices with Modbus TCP (also Modbus RTU devices behind a TCP gateway). No additional library. Neighbouring addresses are automatically combined into as few requests as possible (functions 1 to 4).

| Parameter                        | Meaning                                                                                                                                                                                                                    |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP address, port                 | Address of the device or gateway, default port `502`.                                                                                                                                                                      |
| Device address (unit ID)         | Slave/unit ID (default 1); for gateways the address on the serial bus.                                                                                                                                                     |
| Byte/word order                  | Order for values spanning several registers (`DINT`, `REAL` …) as per device manual: `ABCD` big endian (default), `CDAB` words swapped (common, e.g. with many energy meters), `BADC` bytes swapped, `DCBA` little endian. |
| Registers per request (Advanced) | Maximum number of registers in one request (1 to 125, default 120).                                                                                                                                                        |
| Merge gaps up to (Advanced)      | Addresses with a smaller distance are read in the same request (default 8 registers; 0 = only without gaps).                                                                                                               |
| Timeout (Advanced)               | Time to wait for a response (default 2000 ms).                                                                                                                                                                             |

Connection parameters

**Addresses** – Modicon notation (counted from 1) or table + offset (from 0):

| Modicon                       | from 0  | Area, function                              |
|-------------------------------|---------|---------------------------------------------|
| `40001` … (6 digits `400001`) | `HR0` … | Holding registers, FC 3                     |
| `30001` … (`300001`)          | `IR0` … | Input registers, FC 4                       |
| `00001` … or `1` …            | `C0` …  | Coils, FC 1 (type `BOOL`)                   |
| `10001` … (`100001`)          | `DI0` … | Discrete inputs, FC 2 (type `BOOL`)         |
| `40001.3`                     | `HR0.3` | Bit 3 of a register (type `BOOL`, bit 0–15) |

`40001` and `HR0` denote the same register. If the device manual says “register 100” without anything else, it usually means `HR100` (= `40101`) – if in doubt, check both with **Test connection**. `%MW0` (Schneider) is understood as `HR0`.

**Types:** `BOOL`, `INT`, `UINT`, `WORD` (1 register), `DINT`, `UDINT`, `DWORD`, `REAL` (2 registers), `LINT`, `ULINT`, `LWORD`, `LREAL` (4 registers).

**Blocks:** start address + count, elements without gaps (for `REAL` at a distance of 2 registers).

**Errors:** If the device responds with a Modbus exception (e.g. *illegal address*), only the affected request remains without value; the message appears in the status line or as test value.

## Driver `modbus_rtu` – Modbus RTU (serial)

For devices with Modbus RTU on RS-485 or RS-232 (frequency converters, energy meters, temperature controllers, compact controllers …), connected via a built-in interface or a USB adapter. Libraries: `pymodbus` (3.x or 4.x) and `pyserial`.

Addresses, data types, byte/word order, blocks and merging of neighbouring addresses are **the same as for the** `modbus` **driver** (`40001`/`HR0`, `30001`/`IR0`, `00001`/`C0`, `10001`/`DI0`, `40001.3`).

| Parameter                                                          | Meaning                                                                                           |
|--------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Port                                                               | Windows `COM3` …, Linux `/dev/ttyUSB0`, `/dev/ttyAMA0` …                                          |
| Device address                                                     | Modbus slave address 1–247.                                                                       |
| Baud rate, parity, stop bits                                       | As per device; usually 19200 baud, even parity, 1 stop bit (or 9600 8N2).                         |
| Byte/word order                                                    | As for the `modbus` driver.                                                                       |
| Data bits, registers per request, gap, timeout, retries (Advanced) | Registers per request default 60 (smaller values relieve slow devices), timeout 1000 ms, 1 retry. |

Connection parameters

**Several devices on one bus:** create one controller per device with the **same port** and its own device address. The controllers share the port automatically; the telegrams go onto the bus one after the other. Baud rate, parity, stop bits and data bits must be the same (otherwise the second controller reports an error). The sampling intervals of all devices together must match the bus speed – at 9600 baud a request with 10 registers takes about 30 ms.

If a device does not respond, only its controller is reported as faulty (LED red); the other devices on the bus are still read.

## Driver `opcua` – OPC UA

For all controllers and servers with OPC UA – e.g. Beckhoff TwinCAT, B&R, Codesys controllers (Wago, Festo, Schneider, Eaton …), Siemens S7-1500 and WinCC, Omron NX/NJ, Rockwell via FactoryTalk Linx Gateway, Mitsubishi iQ-R with OPC UA module, Kepware/KEPServerEX. Library: `asyncua`.

| Parameter                                                            | Meaning                                                                                                                                                              |
|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Endpoint                                                             | e.g. `opc.tcp://192.168.0.10:4840` (Codesys, TwinCAT, S7-1500: port 4840; Kepware: 49320). A path after the port belongs to it if the server requires one.           |
| Operating mode                                                       | *Read cyclically (Read)* (default) or *Subscription* – the server reports only changes (see below).                                                                  |
| Publishing interval, sampling interval (Advanced, subscription only) | How often the server sends collected changes or checks the values; `0` = interval of the controller.                                                                 |
| Security                                                             | *None*, or *Basic256Sha256*, *Aes128Sha256RsaOaep*, *Aes256Sha256RsaPss* each with *Sign* or *Sign and encrypt* – whatever the server offers.                        |
| User, password                                                       | Empty = anonymous. The password is stored in plain text in the configuration file.                                                                                   |
| Client certificate, private key (Advanced)                           | Only with security. Empty = the driver creates a self-signed certificate when connecting for the first time (folder `opcua` in the data folder, valid for one year). |
| Timeout, nodes per request (Advanced)                                | Default 4 s and 500 nodes per read request (some servers allow fewer; then set e.g. 100).                                                                            |

Connection parameters

**Trusting the certificate:** With security, the server usually has to accept the client certificate as trusted first (TwinCAT, Codesys, S7-1500: choose “Trust” in the server's certificate store). The first connection attempt is rejected; after trusting it works.

**Addresses:** the NodeId of the node as shown by the server and the engineering tool:

``` text
ns=4;s=|var|CODESYS Control.Application.GVL.Temperatur     Codesys
ns=4;s=MAIN.fTemperatur                                     TwinCAT
ns=3;s="DB_Prozess"."Temperatur"                            S7-1500
ns=2;s=Kanal1.Geraet1.Temperatur                            Kepware
ns=2;i=1001                                                 numeric identifier
```

The server delivers each value with its own OPC UA data type; the *Type* column is for display only. Timestamps (DateTime) are recorded as Unix time, texts cannot be recorded.

**Blocks:** array node (NodeId without index) + first index + count. The section is read with an index range in **one** request. An array as single variable reports “Array – please read as block”.

**Selection dialog “Select from OPC UA server…”:** connects to the server and shows the address space starting at *Objects*; folders are loaded when expanded. Tick readable variables (numbers, BOOL), take over arrays by double-click or **Selected array as block …**. The filter field searches the nodes already loaded. The name of the new variable is the path of display names.

All nodes of a controller are read in each cycle with as few read requests as possible. An invalid node (e.g. *BadNodeIdUnknown*) affects only its own variable.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/opcua_subscription.png" class="align-center" style="width:75.0%" alt="images/en/opcua_subscription.png" />
<figcaption>Connection settings of the opcua driver with mode Subscription.</figcaption>
</figure>

**Subscription:** Instead of reading all nodes in every cycle, the driver sets up a subscription when connecting; the server then reports only changed values. The logger still records at the interval of the controller (with the last reported value). With many rarely changing values this saves network load and server performance. The initial values are read once; the driver checks the connection every few seconds with a small read request and reconnects if necessary. Arrays (blocks) are subscribed with an index range.

## Driver `ads` – Beckhoff TwinCAT (ADS)

For TwinCAT 2 and 3 via the Beckhoff protocol ADS (AMS/TCP, port 48898) – without an additional library and without TwinCAT on the logger computer. (Alternatively TwinCAT also works via the `opcua` driver if the TF6100 server is licensed.)

**Adding a route:** The controller answers ADS requests only from computers for which a **route** is configured: in the TwinCAT System Manager or XAE under *SYSTEM › Routes* (or via the TwinCAT icon on the controller) add a static route with the **AMS Net ID of this computer** (parameter *Own AMS Net ID*, default: IP address + `.1.1`) and its IP address. Without a route the driver reports “ADS error 0x7: target machine not found”.

| Parameter                               | Meaning                                                                      |
|-----------------------------------------|------------------------------------------------------------------------------|
| IP address                              | Address of the controller.                                                   |
| AMS Net ID of the controller            | e.g. `5.12.34.56.1.1` (TwinCAT shows it in the router); empty = IP + `.1.1`. |
| AMS port                                | `851` = first PLC runtime of TwinCAT 3 (`852` … further), `801` = TwinCAT 2. |
| Own AMS Net ID, own AMS port (Advanced) | Must match the route; empty = own IP address + `.1.1`.                       |
| Variables per request (Advanced)        | Maximum number of parts of a sum request (TwinCAT: 500).                     |

Connection parameters

**Addresses:** symbolic as in the PLC project – `MAIN.fTemperatur`, `GVL.aWerte[3]`, `MAIN.stMotor.nDrehzahl`, TwinCAT 2 global `.gWert` – or memory/I/O `%MW10`, `%MD4`, `%MX2.3`, `%IW0`, `%QX0.1` or index group:offset (`0x4020:16`). Symbol names are resolved once when connecting; afterwards all variables are read with sum requests (up to 500 per request). After a download to the controller the driver reconnects and resolves the names again.

**Blocks:** array name without index (`MAIN.aWerte`) + first index + count – the section is read in one piece.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/ads_auswahl.png" class="align-center" style="width:90.0%" alt="images/en/ads_auswahl.png" />
<figcaption>Connection settings of the ads driver (AMS Net ID, ports, advanced).</figcaption>
</figure>

**Selection dialog “Choose from TwinCAT…”:** reads the symbol table of the controller and shows it as a tree (`MAIN` › `Pumpe` › `fDruck`) with type and comment; filter field, tick variables, take over arrays of numbers as block by double-click.

## Driver `slmp` – Mitsubishi MELSEC (SLMP / MC protocol)

For MELSEC iQ-R, iQ-F (FX5), Q (QnU, QnUDE …) and L with built-in Ethernet or Ethernet module. Protocol SLMP (MC protocol) with 3E frame, binary, via TCP or UDP. No additional library.

**Preparation (GX Works):** In the Ethernet settings create a connection “SLMP” (iQ-R/iQ-F) or “MC protocol” (Q/L), **binary**, TCP or UDP, with a port and download it to the controller. The logger only reads.

| Parameter                                      | Meaning                                                                                                        |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| IP address, port, protocol                     | As set in GX Works (e.g. port 5007, TCP).                                                                      |
| Series                                         | *Q/L/iQ-F* (standard format) or *iQ-R* (extended format with 4-byte device numbers). An iQ-R understands both. |
| Network no., station, target module (Advanced) | For the own station `0`, `255`, `03FF`. In multi-CPU systems target module `03E0` … `03E3` for CPU 1 … 4.      |
| Words per request, gap, timeout (Advanced)     | Default 960 words (protocol maximum), 16 words, 2000 ms.                                                       |

Connection parameters

**Addresses** in MELSEC notation. `X`, `Y`, `B`, `W`, `SB`, `SW`, `DX`, `DY` are **hexadecimal**, all others decimal:

| Address                                                      | Meaning                                                         |
|--------------------------------------------------------------|-----------------------------------------------------------------|
| `D100`, `W1A`, `R200`, `ZR1000`, `SD10`, `Z0`                | Word devices (data registers, link registers, file registers …) |
| `TN5`, `CN3`, `SN0`                                          | Current values of timers, counters, retentive timers            |
| `M10`, `X1F`, `Y20`, `B3`, `L5`, `F0`, `SM400`, `TS5`, `CS3` | Bit devices (type `BOOL`)                                       |
| `D100.3`                                                     | Bit 3 of a word (bit `0` … `F`)                                 |
| `M16` with type `UINT`                                       | 16 bits of a bit device as a word (only from a multiple of 16)  |

**Types:** `BOOL`, `INT`, `UINT`, `WORD`, `DINT`, `UDINT`, `DWORD`, `REAL`, `LINT`, `ULINT`, `LWORD`, `LREAL`. Values spanning several words occupy consecutive registers, low word first (as in GX Works).

**Blocks:** start device + count (e.g. `D100`, `REAL`, 10 → `D100`, `D102` … `D118`). Independently of this the driver combines neighbouring addresses into as few requests as possible; bit devices are read word by word (16 bits per word).

Error responses of the controller appear with their code, e.g. *SLMP error 0xC056: address out of range*; only the respective request is affected.

## Driver `fins` – Omron (FINS)

For Omron CJ1/CJ2, CS1, CP1L/CP1H (Ethernet), CP2E and NJ/NX (with FINS enabled) via FINS/TCP or FINS/UDP, port 9600 – without an additional library.

| Parameter                                                      | Meaning                                                                                                                                                                                                                  |
|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP address, port                                               | Address of the controller or Ethernet unit; port 9600.                                                                                                                                                                   |
| Protocol                                                       | *FINS/TCP* (recommended; the controller assigns the node numbers) or *FINS/UDP*.                                                                                                                                         |
| Destination/source node, destination/source network (Advanced) | FINS addresses. `0` = automatic: with TCP from the controller, with UDP the last byte of the IP address (controller or own computer). With UDP the node table of the controller must match the address of this computer. |
| Words per request (Advanced)                                   | At most 999 (older CPUs via UDP possibly fewer).                                                                                                                                                                         |

Connection parameters

**Addresses** in Omron notation (decimal): `D100`/`DM100`, `W10`, `H20`, `A300`, `CIO100` (or just `100`), extended data memory `E0_100` (bank 0 … 24), timer/counter present values `T5`, `C3`; bits with a dot and bit number 00 … 15: `D100.05`, `CIO0.01`, `W3.15` (type BOOL). DINT/REAL/LREAL occupy 2 or 4 words, low word first (as in CX-Programmer). Neighbouring addresses result in one request; blocks: start address, elements without gaps.

## Driver `kvhostlink` – KEYENCE KV (Host Link)

For KEYENCE KV-8000, KV-7000, KV-5000/5500, KV-3000, KV Nano and KV-X with Ethernet (built-in or KV-EP21V/KV-LE21V). Protocol: Host Link (ASCII) via TCP, port **8501**. Nothing needs to be set up in KV STUDIO. No additional library.

| Parameter                                  | Meaning                               |
|--------------------------------------------|---------------------------------------|
| IP address, port                           | Address of the KV; default port 8501. |
| Words per request, gap, timeout (Advanced) | Default 500 words, 16 words, 2000 ms. |

Connection parameters

**Addresses** in KEYENCE notation:

| Address                                                                | Meaning                                                                                                                          |
|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `DM100`, `EM0`, `FM0`, `ZF10`, `W1A` (hex), `TM0`, `CM10`, `VM0`, `Z1` | Word devices                                                                                                                     |
| `R1000`, `MR500`, `LR0`, `CR3`                                         | Relays (type `BOOL`); the last two digits are the bit number 00–15 (`R1000` = channel 10, bit 0; `R1015` is followed by `R1100`) |
| `B1F`, `VB0`                                                           | Link relays (hexadecimal, type `BOOL`)                                                                                           |
| `T10`, `C5`                                                            | Current value of timer or counter (32 bit, type `DINT`/`UDINT`)                                                                  |
| `DM100.3`                                                              | Bit 3 of a word                                                                                                                  |

**Types** as for the `slmp` driver; values spanning several words: low word first (as in KV STUDIO). Neighbouring word addresses are read with one `RDS` command, and so are neighbouring relays.

Error responses (`E0` invalid device number, `E1` invalid command …) affect only the respective request.

## Driver `toyopuc` – JTEKT TOYOPUC (Computer Link)

For JTEKT TOYOPUC PC10G/PC10, PC3J/PC3JG, Nano 10GX and TOYOPUC-Plus with Ethernet. Protocol: Computer Link (binary) via TCP or UDP. No additional library.

**Preparation (PCwin):** set up a port for *Computer Link* (TCP passive or UDP) on the Ethernet module or the built-in interface.

| Parameter                                  | Meaning                               |
|--------------------------------------------|---------------------------------------|
| IP address, port, protocol                 | As set in PCwin.                      |
| Words per request, gap, timeout (Advanced) | Default 512 words, 16 words, 2000 ms. |

Connection parameters

**Addresses** as in PCwin, numbers **hexadecimal**:

| Address                                                                          | Meaning                                                                                                                              |
|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `D0100`, `R0010`, `S0020`, `N0005`, `B0000`                                      | Registers (data, link, special, current value, file registers)                                                                       |
| `M0010`, `X0007`, `Y0020`, `K0001`, `L0100`, `V0000`, `T0005`, `C0003`, `P0000`  | Relays and contacts (type `BOOL`)                                                                                                    |
| `M010W`                                                                          | 16 relays as a word (`M0100` … `M010F`)                                                                                              |
| `D0100.F`                                                                        | Bit F of a register                                                                                                                  |
| `U00100`, `EN0010`, `H0000`, `ES0000`, `EB00000`                                 | Extended registers                                                                                                                   |
| `EM0010`, `EX0007`, `EY0007`, `EK0000`, `EV0000`, `EL0000`, `GX0000`, `GM0000` … | Extended relays                                                                                                                      |
| `P1-D0100`, `P2-M1000`, `P3-R0000`                                               | Program areas 1–3 (PC3J in 3-program mode, PC10); the upper number ranges (e.g. `D3000` … or `M1000` …) are also addressed this way. |

**Types** as for the `slmp` driver; values spanning several words: low word first. The word addresses of the areas correspond to JTEKT's Computer Link manual (basic area with command 1C, extended area and program areas with command 94).

## Driver `s5as511` – Siemens S5 (PG interface AS511)

For SIMATIC S5-90U, 95U, 100U, 115U, 135U, 155U via the **PG interface** (20 mA current loop). A level converter 20 mA ⇄ RS-232 or USB is required (PG adapter cable, e.g. 6ES5 734-1BD20, or a USB PG adapter). Protocol: AS511 with 9600 baud, 8 data bits, even parity, 1 stop bit. Library: `pyserial`.

| Parameter                                          | Meaning                                             |
|----------------------------------------------------|-----------------------------------------------------|
| Port                                               | Port of the adapter, e.g. `COM1` or `/dev/ttyUSB0`. |
| Baud rate                                          | 9600 (standard of the PG interface).                |
| Parity, bytes per request, gap, timeout (Advanced) | Even parity; 64 bytes; 8 bytes; 500 ms.             |

Connection parameters

**Addresses** in S5 notation (German or English):

| Address                               | Meaning                                                       |
|---------------------------------------|---------------------------------------------------------------|
| `DB10.DW4`                            | Data word 4 of DB 10 (type `WORD`, `INT` or `S5TIME`)         |
| `DB10.DL4`, `DB10.DR4`                | left or right byte of data word 4 (type `BYTE`)               |
| `DB10.DD4`                            | Double word from DW4 and DW5 (type `DWORD`, `DINT` or `REAL`) |
| `DB10.D4.3`                           | Bit 3 of data word 4 (bit 0 … 15; type `BOOL`)                |
| `EB0`, `EW0`, `ED0`, `E0.1` (`I…`)    | Inputs (process image)                                        |
| `AB1`, `AW2`, `AD4`, `A1.0` (`Q…`)    | Outputs (process image)                                       |
| `MB10`, `MW10`, `MD10`, `M5.0` (`F…`) | Flags                                                         |
| `T5`, `Z3` (`C3`)                     | Timer or counter word                                         |

**Types:** `BOOL`, `BYTE`, `WORD`, `INT`, `DWORD`, `DINT`, `REAL` (S5 floating point “KG”: exponent and mantissa in two's complement) and `S5TIME` (timer word with time base → milliseconds). The data in the S5 is in Motorola format (high byte first).

**Sequence:** When connecting, the driver reads the system data of the CPU (location of process image, flags, timers and counters in memory), on the first access to a data block its address and length, and then reads the memory areas with as few jobs as possible. If a data block changes (reloaded, length changed), reconnect with **■ Stop** / **▶ Start**.

**Notes:**

- The PG interface is slow (9600 baud, handshaking): one job takes about 50–100 ms. For many values choose an interval of 1 s or more and create values as contiguously as possible.
- While the logger is reading, the PG interface is occupied – stop the logger to program with STEP 5.
- If a data block is missing, the variable reports “DB… does not exist”; addresses beyond the end of the DB “address outside DB…”.

---

← [Configuration program (`plc_config.py`)](en-Configuration-program) · [Importing configurations of the single programs](en-Importing-configurations-of-the-single-programs) →
