# Demo mode

Demo mode creates simulated values without a PLC being connected:

1.  Activate **Demo** in the toolbar.
2.  Press **▶ Start**.

The variables of your configuration are supplied with test signals (REAL: sine with noise, BOOL: square wave, integers: sawtooth). If nothing is configured yet, demo mode creates example charts with several Y axes, a BOOL signal and a control loop for the PID tuning. The switch is locked during recording; its position is saved in the configuration file when closing (section `fenster`) and taken over at the next start – headless operation only follows `--demo`. The demo data is stored as `demo_YYYYMMDD_HHMMSS.csv`.

---

← [Logger (`plc_logger.py`)](en-Logger) · [Web server (charts in the browser)](en-Web-server-charts-in-the-browser) →
