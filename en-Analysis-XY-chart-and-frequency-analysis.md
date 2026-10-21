# Analysis: XY chart and frequency analysis

Both evaluations are available in the logger in the **Analysis** menu and work with the displayed data – during recording, offline or with a loaded CSV file or database time range. The **time range** can be chosen: *Between ruler 1 and 2* (offline), *Visible range* or *All data*. The windows stay open next to the main window; **Refresh** fetches the data again. **Save image …** saves the chart as PNG, **Save values (CSV) …** the displayed values.

## XY chart

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/xy_diagramm.png" class="align-center" style="width:90.0%" alt="images/en/xy_diagramm.png" />
<figcaption>XY chart with regression line.</figcaption>
</figure>

One or more variables (Y) against another variable (X) – e.g. pressure over stroke, force over distance or a characteristic curve. Choose the **X axis**, tick the **Y axis** variables in the list (colours as in the configuration). Display as *Points*, *Line (in time order)* or both. **Regression line and correlation** draws the regression line per Y variable and gives the correlation coefficient *r* and the line equation.

## Frequency analysis (FFT)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/fft.png" class="align-center" style="width:90.0%" alt="images/en/fft.png" />
<figcaption>Amplitude spectrum with the strongest frequencies.</figcaption>
</figure>

The **amplitude spectrum** of a variable, e.g. to find oscillations, hunting of a control loop or periodic disturbances. The measurements are first resampled to equal intervals (usual sampling interval); missing values are bridged.

- **Window:** *Hann* (default), *Hamming*, *Blackman*, *Flat-top* (accurate amplitudes) or *Rectangle* (no window).
- **Preprocessing:** subtract the mean or a linear trend (otherwise the DC component hides the low frequencies).
- **X axis:** frequency in Hz or period in s (logarithmic); amplitude optionally logarithmic.

Below the chart the sampling rate, resolution (= 1 / duration of the time range), highest frequency that can be shown (half the sampling rate) and the **strongest frequencies** with period and amplitude (yellow triangles in the chart) are given. A sine of amplitude *A* appears with about the height *A*.

<div class="tip">

<div class="title">

Tip

</div>

For a fine frequency resolution choose a long time range; for high frequencies a short interval of the controller (at 100 ms at most 5 Hz are visible).

</div>

---

← [PID controller tuning](en-PID-controller-tuning) · [PDF reports](en-PDF-reports) →
