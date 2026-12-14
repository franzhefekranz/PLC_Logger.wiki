# PDF reports

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/pdf_bericht.png" style="width:70.0%" alt="images/en/pdf_bericht.png" />
<figcaption>First page of a PDF report.</figcaption>
</figure>

A report summarizes a period on a few pages:

- **Header:** project, period, data basis (number of measurement rows, first and last measurement); above it the customer logo and logo from the configuration (tab *Display*), if entered.
- **Statistics** per variable: minimum, maximum, mean, standard deviation, latest value and number of valid values; for BOOL variables the share of time with value 1 (on time) and the number of switch-on events.
- **Trend** of every chart of the configuration with its Y axes; BOOL variables as traces below the chart (height = share of time with value 1). Peaks are preserved (minimum and maximum per time section).
- **Events and notes** of the period from the event log.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/config_berichte.png" style="width:90.0%" alt="images/en/config_berichte.png" />
<figcaption>Tab Reports (PDF) in the configuration program.</figcaption>
</figure>

**Automatic** (configuration program, tab *Reports (PDF)*): at the end of every **shift**, **day**, **week** or **month** the logger writes the report to the folder `berichte` (name `<CSV name>_bericht_<period>_<start>.pdf`) – also in headless operation. For this it collects the statistics and a condensed version of the trend during the recording, regardless of how many measurements it keeps in memory. When stopping or exiting, a **partial report** (suffix `_teil`, title “incomplete”) is created for the period begun. Shifts start at the configured times; day, week (Monday) and month at the *day start*.

**Manually:** **Analysis › Create PDF report …** – choose the time range (between the rulers, visible, all), confirm the file name; the report then opens in the PDF viewer.

The PDF files are created without additional programs (vector graphics). The supplied font **DejaVu Sans Condensed** is embedded – only the characters used, the file stays small –, so characters outside the Western European character set (✓, Ω, Δ, Ł, ž …) appear as well; the text can be copied and searched in the PDF. The texts in the report follow the language of the program.

---

← [Analysis: XY chart and frequency analysis](en-Analysis-XY-chart-and-frequency-analysis) · [IO check (commissioning)](en-IO-check-commissioning) →
