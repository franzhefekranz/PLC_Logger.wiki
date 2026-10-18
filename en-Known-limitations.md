# Known limitations

- A block belongs to exactly one controller; formulas can, however, combine variables of different controllers (also of different drivers) – the latest value of each counts. The measurement times of the controllers are not synchronous.
- Read-only access; the logger writes nothing to the controllers.
- `opcua`: structures and strings cannot be recorded.
- `s5as511`: slow (9600 baud); read-only; data block addresses are determined when connecting.
- `slmp`, `kvhostlink`, `toyopuc`, `s5as511`, `fins`, `ads` and `logo` have been tested against protocol simulators, `pccc` only with a simulated library; check with **Test connection** on the real controller before productive use.
- `ads`: only data types of fixed size (numbers, BOOL), no references/pointers and properties; a route in the controller is required.
- `s7`: only non-optimized blocks; names only via DB sources.
- `tia`: unofficial library; function depends on firmware and protection settings of the CPU.
- Numbers and `BOOL` are recorded; strings and whole structures are not (their members are, though).
- A block has at most 1000 elements and exactly one format. If part of the range cannot be read, the whole block fails.
- Own drivers run with the rights of the program; only put drivers from a trustworthy source into the driver folder.
- The web server is read-only; without HTTPS unencrypted.
- PDF reports use the standard font Helvetica: characters outside the Western European character set (Windows-1252) appear as “?”.
- Automatic reports and recording by trigger refer to a running recording; after a restart the report period begins with the new data (partial report when stopping).
- Calculated variables only know values of the current measurement (except `ddt`, `integ` and `avg`); when loading a CSV file they are taken from the file.
- Charts can only be rearranged by drag & drop within their page.
- The minimum sampling time depends on the communication with the controller; with many variables the set interval may not be kept.
- The demo switch and the window layout are not stored in the configuration file.

---

← [Troubleshooting](en-Troubleshooting) · [Licence](en-Licence) →
