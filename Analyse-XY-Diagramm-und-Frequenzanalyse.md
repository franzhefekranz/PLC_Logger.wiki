# Analyse: XY-Diagramm und Frequenzanalyse

Beide Auswertungen stehen im Logger im Menü **Analyse** und arbeiten mit den angezeigten Daten – während der Aufzeichnung, offline oder mit einer geladenen CSV-Datei bzw. einem Datenbank-Zeitraum. Der **Zeitbereich** ist wählbar: *Zwischen Lineal 1 und 2* (offline), *Sichtbarer Bereich* oder *Alle Daten*. Die Fenster bleiben neben dem Hauptfenster offen; **Aktualisieren** holt die Daten neu. **Bild speichern …** legt das Diagramm als PNG ab, **Werte speichern (CSV) …** die dargestellten Werte.

## XY-Diagramm

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/xy_diagramm.png" class="align-center" style="width:90.0%" alt="images/xy_diagramm.png" />
<figcaption>XY-Diagramm mit Regressionsgerade.</figcaption>
</figure>

Eine oder mehrere Variablen (Y) über einer anderen Variable (X) – z. B. Druck über Hub, Kraft über Weg oder eine Kennlinie. **X-Achse** wählen, **Y-Achse** in der Liste anhaken (Farben wie in der Konfiguration). Darstellung als *Punkte*, *Linie (zeitliche Reihenfolge)* oder beides. **Ausgleichsgerade und Korrelation** zeichnet je Y-Variable die Regressionsgerade und nennt den Korrelationskoeffizienten *r* sowie die Geradengleichung.

## Frequenzanalyse (FFT)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/fft.png" class="align-center" style="width:90.0%" alt="images/fft.png" />
<figcaption>Amplitudenspektrum mit den stärksten Frequenzen.</figcaption>
</figure>

Das **Amplitudenspektrum** einer Variable, z. B. um Schwingungen, Pendeln eines Regelkreises oder periodische Störungen zu finden. Die Messwerte werden zuerst auf gleichmäßige Abstände (üblicher Messabstand) umgerechnet; fehlende Werte werden überbrückt.

- **Fenster:** *Hann* (Standard), *Hamming*, *Blackman*, *Flat-Top* (genaue Amplituden) oder *Rechteck* (ohne Fenster).
- **Vorbehandlung:** Mittelwert oder linearen Trend abziehen (sonst überdeckt der Gleichanteil die kleinen Frequenzen).
- **X-Achse:** Frequenz in Hz oder Periodendauer in s (logarithmisch); Amplitude wahlweise logarithmisch.

Unter dem Diagramm stehen Abtastrate, Auflösung (= 1 / Dauer des Zeitbereichs), höchste darstellbare Frequenz (halbe Abtastrate) und die **stärksten Frequenzen** mit Periodendauer und Amplitude (gelbe Dreiecke im Diagramm). Ein Sinus der Amplitude *A* erscheint etwa mit der Höhe *A*.

<div class="tip">

<div class="title">

Tip

</div>

Für feine Frequenzauflösung einen langen Zeitbereich wählen; für hohe Frequenzen ein kurzes Intervall der Steuerung (bei 100 ms sind höchstens 5 Hz sichtbar).

</div>

---

← [PID-Regler-Optimierung](PID-Regler-Optimierung) · [PDF-Berichte](PDF-Berichte) →
