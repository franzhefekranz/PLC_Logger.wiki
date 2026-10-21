# PID controller tuning

If a chart shows a control loop – **setpoint**, **process value** and **controller output** – the logger calculates suitable controller parameters (Kp, Ti, Td) from the recorded data. To do this, it first identifies a model of the process and then applies proven tuning rules.

## Switching on (configuration program)

Select the chart in the assignment tree and tick **PID controller tuning** under *Properties of the selection*. In the window **Settings …** you define:

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/pid_einstellen.png" class="align-center" alt="images/en/pid_einstellen.png" />
<figcaption>Assign setpoint, process value and controller output of the chart.</figcaption>
</figure>

| Field             | Meaning                                                                                           |
|-------------------|---------------------------------------------------------------------------------------------------|
| Setpoint          | Variable with the setpoint (optional, for display only).                                          |
| Process value     | Controlled variable (measured value), e.g. temperature.                                           |
| Controller output | Controller output, e.g. valve position or heating power in %.                                     |
| Controller type   | *PI* (usually sufficient, insensitive to measurement noise) or *PID*.                             |
| Control behaviour | *fast* (aggressive, small margin), *normal* or *robust* (slow, safe even with a varying process). |

The assignment is suggested from common names (Soll/SP, Ist/PV, Stell/CV/Out …).

## Recording data

The calculation needs a time range in which the **controller output changes noticeably** and the process value reacts to it:

- **Step of the controller output in manual mode** (best): set the controller to manual, let the process settle, step the output by 5 … 20 % and wait until the process value is steady again.
- **Setpoint step in automatic mode**: works as well, as long as the controller is not too sluggish and the output is not permanently at its limit (0 / 100 %).

The range should begin with a steady process and contain no large disturbances.

## Calculating (logger)

Menu **Analysis → PID tuning: \<chart\> …** or right-click into the chart → **Tune PID controller …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/pid_optimierung.png" class="align-center" style="width:95.0%" alt="images/en/pid_optimierung.png" />
<figcaption>Left model and parameters, right measurement/model, controller output and simulated setpoint step.</figcaption>
</figure>

1.  Choose the **time range**: *Between ruler 1 and 2* (offline mode, place the rulers around the step beforehand), *Visible range* or *All data*.

2.  Click **Identify process and calculate**. The process model is shown at the top:

    - *first order with dead time* – gain K, time constant T, dead time θ (temperature, pressure, flow, speed …);
    - *integrating process with dead time* – integral gain Ki (e.g. level).

    The **fit** states how well the model matches the measurement (100 % = perfect). Below about 50 % the parameters are uncertain; notes below name possible causes. In the chart on the right the model curve (orange) lies over the measured process value (grey).

3.  The **table** shows the parameters according to several tuning rules; the first (bold) is the recommended one:

    | Rule             | Properties                                                                          |
    |------------------|-------------------------------------------------------------------------------------|
    | SIMC (Skogestad) | Recommendation: good setpoint tracking and disturbance rejection, little overshoot. |
    | IMC / Lambda     | Smooth, practically without overshoot; spares actuators.                            |
    | AMIGO            | Robust (Åström/Hägglund), good disturbance rejection.                               |
    | CHR (aperiodic)  | Chien-Hrones-Reswick, setpoint response without overshoot.                          |
    | Ziegler-Nichols  | Classic, fast, but poorly damped – for comparison only.                             |

    Columns: **Kp** (gain), **Ti** and **Td** in seconds (standard form `u = Kp·(e + 1/Ti·∫e dt + Td·de/dt)`), plus the parallel form **Ki** = Kp/Ti and **Kd** = Kp·Td as well as **overshoot** and **settling time** (2 % band) from the simulation.

4.  At the bottom right the **simulated setpoint step** with the selected rule is shown (red; the others grey). Controller type and control behaviour can be switched in the window – the table is recalculated immediately.

5.  **Copy result** puts the model and all parameters as text on the clipboard.

## Notes

- Kp applies in the recorded units (output unit per process value unit, e.g. %/°C). If the controller in the PLC works with normalized values, convert: `Kp_norm = Kp · process value span / output span`.
- A **negative Kp** means: the process value falls when the output rises (e.g. cooling). Reverse the action in the controller and enter the absolute value.
- The simulation does not take output limits into account. Introduce new parameters carefully and observe the control loop.
- In **demo mode** the example configuration contains the chart *Regelkreis* with a simulated, deliberately sluggish controller (setpoint changes every minute) – after a few minutes of recording the tuning can be tried out.
- **Transfer to the controller:** *PIDE* with independent gains: `PGain` = Kp, `IGain` = Ki·60 \[1/min\], `DGain` = Kd/60 \[min\]. *PIDE* dependent form or *PID* instruction: `Kc` = Kp, Ti and Td in **minutes** (divide the values from the table by 60). *PIDE* computes in % of the ranges `PVEUMax/Min` and `CVEUMax/Min` – convert Kp accordingly.

---

← [Recording by trigger (pre- and post-trigger)](en-Recording-by-trigger-pre--and-post-trigger) · [Analysis: XY chart and frequency analysis](en-Analysis-XY-chart-and-frequency-analysis) →
