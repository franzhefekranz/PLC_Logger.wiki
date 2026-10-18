# PID-Regler-Optimierung

Zeigt ein Diagramm einen Regelkreis – **Sollwert**, **Istwert** und **Stellwert** –, berechnet der Logger aus den aufgezeichneten Daten passende Reglerparameter (Kp, Ti, Td). Dazu bestimmt er zuerst ein Modell der Regelstrecke und wendet darauf bewährte Einstellregeln an.

## Einschalten (Konfigurationsprogramm)

Im Zuordnungsbaum das Diagramm auswählen und unter *Eigenschaften der Auswahl* den Haken **PID-Regler-Optimierung** setzen. Im Fenster **Einstellen …** werden festgelegt:

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/pid_einstellen.png" class="align-center" alt="images/pid_einstellen.png" />
<figcaption>Soll-, Ist- und Stellwert des Diagramms zuordnen.</figcaption>
</figure>

| Feld           | Bedeutung                                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------|
| Sollwert       | Variable mit dem Sollwert (optional, nur zur Anzeige).                                                         |
| Istwert        | Regelgröße (Messwert), z. B. Temperatur.                                                                       |
| Stellwert      | Reglerausgang, z. B. Ventilstellung oder Heizleistung in %.                                                    |
| Reglertyp      | *PI* (meist ausreichend, unempfindlich gegen Messrauschen) oder *PID*.                                         |
| Regelverhalten | *schnell* (aggressiv, kleine Reserve), *normal* oder *robust* (langsam, sicher auch bei schwankender Strecke). |

Die Zuordnung wird anhand üblicher Namen (Soll/SP, Ist/PV, Stell/CV/Out …) vorgeschlagen.

## Daten aufzeichnen

Die Berechnung braucht einen Zeitbereich, in dem sich der **Stellwert deutlich ändert** und der Istwert darauf reagiert:

- **Stellwertsprung im Handbetrieb** (am besten): Regler auf Hand, Prozess zur Ruhe kommen lassen, Stellwert um 5 … 20 % springen lassen und warten, bis der Istwert wieder ruhig ist.
- **Sollwertsprung im Automatikbetrieb**: geht ebenso, solange der Regler nicht zu träge ist und der Stellwert nicht dauerhaft an der Grenze (0 / 100 %) steht.

Der Bereich sollte mit ruhigem Prozess beginnen und keine großen Störungen enthalten.

## Berechnen (Logger)

Menü **Analyse → PID-Optimierung: \<Diagramm\> …** oder Rechtsklick in das Diagramm → **PID-Regler optimieren …**.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/pid_optimierung.png" class="align-center" style="width:95.0%" alt="images/pid_optimierung.png" />
<figcaption>Links Modell und Parameter, rechts Messung/Modell, Stellwert und simulierter Sollwertsprung.</figcaption>
</figure>

1.  **Zeitbereich** wählen: *Zwischen Lineal 1 und 2* (Offline-Modus, Lineale vorher um den Sprung legen), *Sichtbarer Bereich* oder *Alle Daten*.

2.  **Strecke bestimmen und berechnen** klicken. Oben steht das Streckenmodell:

    - *PT1 mit Totzeit* – Verstärkung K, Zeitkonstante T, Totzeit θ (Temperatur, Druck, Durchfluss, Drehzahl …);
    - *I-Strecke mit Totzeit* – Integrierbeiwert Ki (z. B. Füllstand).

    Die **Übereinstimmung** gibt an, wie gut das Modell die Messung trifft (100 % = perfekt). Unter etwa 50 % sind die Parameter unsicher; Hinweise darunter nennen mögliche Ursachen. Im Diagramm rechts liegt die Modellkurve (orange) über dem gemessenen Istwert (grau).

3.  Die **Tabelle** zeigt die Parameter nach mehreren Einstellregeln; die erste (fett) ist die empfohlene:

    | Regel             | Eigenschaften                                                           |
    |-------------------|-------------------------------------------------------------------------|
    | SIMC (Skogestad)  | Empfehlung: gute Führung und Störunterdrückung, geringes Überschwingen. |
    | IMC / Lambda      | Ruhig, praktisch ohne Überschwingen; schont Stellglieder.               |
    | AMIGO             | Robust (Åström/Hägglund), gute Störunterdrückung.                       |
    | CHR (aperiodisch) | Chien-Hrones-Reswick, Führungsverhalten ohne Überschwingen.             |
    | Ziegler-Nichols   | Klassisch, schnell, aber schwach gedämpft – nur zum Vergleich.          |

    Spalten: **Kp** (Verstärkung), **Ti** und **Td** in Sekunden (Standardform `u = Kp·(e + 1/Ti·∫e dt + Td·de/dt)`), dazu die Parallelform **Ki** = Kp/Ti und **Kd** = Kp·Td sowie **Überschwingen** und **Ausregelzeit** (2-%-Band) aus der Simulation.

4.  Unten rechts ist der **simulierte Sollwertsprung** mit der markierten Regel zu sehen (rot; grau die übrigen). Reglertyp und Regelverhalten lassen sich im Fenster umschalten – die Tabelle wird sofort neu berechnet.

5.  **Ergebnis kopieren** legt Modell und alle Parameter als Text in die Zwischenablage.

## Hinweise

- Kp gilt in den aufgezeichneten Einheiten (Stellwert-Einheit je Istwert-Einheit, z. B. %/°C). Rechnet der Regler in der Steuerung mit normierten Werten, umrechnen: `Kp_norm = Kp · Istwert-Spanne / Stellwert-Spanne`.
- Ein **negatives Kp** bedeutet: Der Istwert sinkt bei steigendem Stellwert (z. B. Kühlung). In der Steuerung den Wirksinn umkehren und den Betrag eintragen.
- Die Simulation berücksichtigt keine Stellwertbegrenzung. Neue Parameter vorsichtig einführen und den Regelkreis beobachten.
- Im **Demo-Modus** enthält die Beispielkonfiguration das Diagramm *Regelkreis* mit einem simulierten, absichtlich träge eingestellten Regler (Sollwert wechselt jede Minute) – nach einigen Minuten Aufzeichnung lässt sich die Optimierung ausprobieren.
- **Übernahme in die Steuerung:** *PIDE* mit unabhängigen Verstärkungen: `PGain` = Kp, `IGain` = Ki·60 \[1/min\], `DGain` = Kd/60 \[min\]. *PIDE* abhängige Form bzw. *PID*-Anweisung: `Kc` = Kp, Ti und Td in **Minuten** (Werte aus der Tabelle durch 60 teilen). *PIDE* rechnet in % der Bereiche `PVEUMax/Min` und `CVEUMax/Min` – Kp entsprechend umrechnen.

---

← [Aufzeichnung per Trigger (Vor- und Nachlauf)](Aufzeichnung-per-Trigger-Vor--und-Nachlauf) · [Analyse: XY-Diagramm und Frequenzanalyse](Analyse-XY-Diagramm-und-Frequenzanalyse) →
