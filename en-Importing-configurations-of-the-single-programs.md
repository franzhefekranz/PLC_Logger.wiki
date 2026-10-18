# Importing configurations of the single programs

Configuration files of the **S7 Datenlogger**, **TIA Datenlogger** and **CLX Datenlogger** are taken over – as JSON file directly with **File › Open…**, as older INI file after the one-time conversion (**File › Convert INI file …**, see [Converting older INI files](en-Configuration-program#converting-older-ini-files)). The following applies:

- The driver of each controller is recognized from its entries: `rack`/`slot` → `s7`, `pfad`/`cpu` → `clx`, `tls`/`rolle`/`port` → `tia`.
- S7 variables (`bereich`, `db`, `byte`, `bit`) are converted into addresses, e.g. `DB10.DBD4` or `M5.0`; S7 blocks get their start address. Tag names of TIA and CLX are taken over unchanged.
- The paths of the S7 DB sources (`symbolquellen`) move to `treiberdaten`.
- Charts, axes, formulas, blocks, triggers, PID settings, database, web server and display are taken over unchanged.

Saving uses the format of the PLC Datenlogger (keys `treiber` and `adresse`). The single programs can **no longer** read this file afterwards – so save with **Save as…** under a new name if the file is still to be used in the single program.

Configurations of several single programs can be merged by creating the controllers and variables again in the configuration program or by copying the entries of the lists `steuerungen` and `variablen` in the JSON file by hand (adapt `steuerung` of the variables).

---

← [Controllers and drivers](en-Controllers-and-drivers) · [Logger (`plc_logger.py`)](en-Logger) →
