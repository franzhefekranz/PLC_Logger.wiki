# Aufzeichnung per Trigger (Vor- und Nachlauf)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/config_aufzeichnung_trigger.png" class="align-center" style="width:90.0%" alt="images/config_aufzeichnung_trigger.png" />
<figcaption>Reiter Aufzeichnung: Aufzeichnung per Trigger mit Startbedingung, Vor- und Nachlauf.</figcaption>
</figure>

Statt dauernd aufzuzeichnen, kann der Logger nur dann in CSV-Datei und Datenbank schreiben, wenn etwas passiert – mit den Werten **vor** dem Ereignis (Vorlauf) und **danach** (Nachlauf). Typische Anwendungen: Störungsanalyse, Prüfzyklen, Chargen.

**Einstellen** (Konfigurationsprogramm, Reiter *Aufzeichnung*):

- **Aufzeichnung:** *Per Trigger mit Vor- und Nachlauf*.
- **Startbedingung:** eine Bedingung wie bei Triggern, z. B. `{Druck} > 5`, `{Störung} == 1` oder `abs(ddt({Kraft})) > 100`; **…** öffnet den Formeleditor mit Variablenliste und Prüfung. Verwendbar sind alle Variablen einschließlich der berechneten.
- **Vorlauf:** so viele Sekunden vor dem Trigger werden mitgespeichert. Dafür hält der Logger die letzten Messwerte in einem **Ringspeicher**.
- **Nachlauf:** so lange wird nach dem Ende der Bedingung weiter gespeichert. Wird die Bedingung in dieser Zeit erneut wahr, verlängert sich die Aufnahme.
- **max.:** Höchstdauer einer Aufnahme (*unbegrenzt* = 0). Danach endet die Aufnahme auch bei weiter erfüllter Bedingung; die nächste beginnt erst, wenn die Bedingung einmal falsch war.

**Ablauf:** Nach dem Start zeigt die Statusleiste *⏸ wartet auf Trigger*. Wird die Bedingung wahr, beginnt eine Aufnahme (*⏺ Aufnahme läuft*): eine **neue CSV-Datei** (`<CSV-Name>_<Datum>_<Uhrzeit>.csv`) mit dem Vorlauf und allen folgenden Werten bis zum Ende des Nachlaufs. Jede Aufnahme bekommt ihre eigene Datei; sie bleibt im CSV-Ordner. Mit Datenbank werden dieselben Zeilen in die Datenbank geschrieben. Beginn und Ende stehen als Ereignis *Aufnahme* (Priorität *Info*, ohne Quittierpflicht) im Ereignisprotokoll und erscheinen als grüne [Trigger-Marke](Logger#trigger-marken-an-der-zeitachse) im Diagramm.

Die **Anzeige** im Logger (und im Webserver) läuft immer weiter, auch zwischen den Aufnahmen. Ist die Startbedingung fehlerhaft (z. B. unbekannte Variable), meldet der Logger das und zeichnet sicherheitshalber dauernd auf.

<div class="tip">

<div class="title">

Tip

</div>

Mehrere Aufnahmen lassen sich mit **Datei › CSV-Dateien aneinanderhängen und speichern …** wieder zu einer Datei zusammenfügen (siehe [Mehrere CSV-Dateien aneinanderhängen](CSV-Dateien#mehrere-csv-dateien-aneinanderhängen)).

</div>

---

← [Trigger und Ereignisprotokoll](Trigger-und-Ereignisprotokoll) · [PID-Regler-Optimierung](PID-Regler-Optimierung) →
