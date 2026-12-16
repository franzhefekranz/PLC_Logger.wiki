# Control table (writing values)

The **control table** monitors any addresses and writes values to the controller – memory, data blocks, inputs and outputs –, similar to the watch and force table in the TIA Portal. Call: logger › **Analysis › Control table …** or in the configuration program the button **Control table …** with the controllers. Controllers with the driver `s7` (S7-300/400/1200/1500 with PUT/GET) and `tia` (S7-1200/1500 via S7CommPlus: symbolic names such as `Anlage_DB.Sollwert` or `QArea.Lamp`, also in optimized blocks, or absolute addresses such as `MW10`, `A4.0`, `DB5.DBW2` – data blocks then not optimized) can write, as well as `clx` (Allen-Bradley Logix: tag names such as `Setpoint`, `Program:Main.Manual` or a bit `Local:2:O.Data.3`) and `ads` (Beckhoff TwinCAT: symbols such as `MAIN.fSetpoint` or `GVL_IO.bLamp`, `%QX0.1`, `%MW10`); monitoring works with every driver.

**Rows:** *Controller*, *Address* (e.g. `MW10`, `DB5.DBX2.1`, `DB5.DBD4`, `A4.0`, `AW256`), *Type* (suggested from `MW`/`DBD` …), *Measuring range*, *Comment*, *Monitor value*, *Modify value* and the tick *Modify*. **+ Row** and **Remove row** (Del) change the list; several tables can be created (**+ Table**, choice at the top left). The tables are saved in the configuration file when closing (section `steuertabellen`).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/steuertabelle.png" style="width:95.0%" alt="images/en/steuertabelle.png" />
<figcaption>Control table: monitoring (with measuring range in the process value), writing enabled.</figcaption>
</figure>

**Measuring range (analog values):** with e.g. `0..100 bar` monitor and modify value are given in the **process value**: `25 bar` writes the PLC value 6912 (nominal range 0…27648 of the S7 analog modules). A different raw range is appended with `=`: `4..20 mA = 0..16384`. The monitor value then shows `50 bar (13824)`.

**Monitor** reads all rows cyclically (every 0.5 s, an own connection per controller).

**Writing:** only **Enable writing** (the button turns red, the table gets a red frame) activates **Write modify values**. All ticked rows with a modify value are written, after a confirmation with the list *address: before → new* (default: *No*). Integers also as `16#FF` or `2#1010`, decimals with point or comma, BOOL as `0`/`1`; values outside the range of the type are rejected. Single bits are written as a bit – the other bits of the byte stay untouched. Each write is recorded in the **event log** (user, controller, address, type, new and previous value).

**Running PLC program:** values are written into the process image or into memory and data blocks. If the program writes the same address itself (e.g. `= A4.0`), it overwrites the value in the next cycle – as with modifying in the TIA Portal; this is not forcing. Values the program only reads (setpoints, parameters, enables), on the other hand, take effect during operation too.

---

← [IO check (commissioning)](en-IO-check-commissioning) · [Switching and translating the language](en-Switching-and-translating-the-language) →
