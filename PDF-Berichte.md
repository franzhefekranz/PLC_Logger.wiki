# PDF-Berichte

Ein Bericht fasst einen Zeitraum auf wenigen Seiten zusammen:

- **Kopf:** Projekt, Zeitraum, Datenbasis (Anzahl der Messzeilen, erste und letzte Messung).
- **Kennwerte** je Variable: Minimum, Maximum, Mittelwert, Standardabweichung, letzter Wert und Anzahl gültiger Werte; bei BOOL-Variablen der Anteil der Zeit mit Wert 1 (Einschaltdauer) und die Zahl der Einschaltvorgänge.
- **Verlauf** jedes Diagramms der Konfiguration mit seinen Y-Achsen; BOOL-Variablen als Spuren unter dem Diagramm (Höhe = Anteil der Zeit mit Wert 1). Spitzen bleiben erhalten (Minimum und Maximum je Zeitabschnitt).
- **Ereignisse und Notizen** des Zeitraums aus dem Ereignisprotokoll.

**Automatisch** (Konfigurationsprogramm, Reiter *Berichte (PDF)*): Am Ende jeder **Schicht**, jedes **Tages**, jeder **Woche** oder jedes **Monats** schreibt der Logger den Bericht in den Ordner `berichte` (Name `<CSV-Name>_bericht_<Zeitraum>_<Beginn>.pdf`) – auch im Headless-Betrieb. Dafür sammelt er während der Aufzeichnung die Kennwerte und eine verdichtete Fassung des Verlaufs, unabhängig davon, wie viele Messwerte er im Speicher hält. Beim Stoppen bzw. Beenden entsteht ein **Teilbericht** (Zusatz `_teil`, Titel „unvollständig“) für den angefangenen Zeitraum. Schichten beginnen zu den eingestellten Uhrzeiten; Tag, Woche (Montag) und Monat zum *Tagesbeginn*.

**Von Hand:** **Analyse › PDF-Bericht erstellen …** – Zeitbereich wählen (zwischen den Linealen, sichtbar, alles), Dateinamen bestätigen; der Bericht öffnet sich anschließend im PDF-Betrachter.

Die PDF-Dateien entstehen ohne Zusatzprogramm (Standardschrift Helvetica, Vektorgrafik).

---

← [Analyse: XY-Diagramm und Frequenzanalyse](Analyse-XY-Diagramm-und-Frequenzanalyse) · [Sprache umschalten und übersetzen](Sprache-umschalten-und-übersetzen) →
