# Steuertabelle (Werte schreiben)

Die **Steuertabelle** beobachtet beliebige Adressen und schreibt Werte in die Steuerung – Merker, Datenbausteine, Ein- und Ausgänge –, ähnlich der Beobachtungs- und Steuertabelle im TIA Portal. Aufruf: Logger › **Analyse › Steuertabelle …** oder im Konfigurationsprogramm der Knopf **Steuertabelle …** bei den Steuerungen. Schreiben können Steuerungen mit dem Treiber `s7` (S7-300/400/1200/1500 mit PUT/GET) und `tia` (S7-1200/1500 über S7CommPlus: symbolische Namen wie `Anlage_DB.Sollwert` oder `QArea.Lampe`, auch in optimierten Bausteinen, oder absolute Adressen wie `MW10`, `A4.0`, `DB5.DBW2` – Datenbausteine dann nicht optimiert) sowie `clx` (Allen-Bradley Logix: Tag-Namen wie `Sollwert`, `Program:Main.Hand` oder ein Bit `Local:2:O.Data.3`) und `ads` (Beckhoff TwinCAT: Symbole wie `MAIN.fSoll` oder `GVL_IO.bLampe`, `%QX0.1`, `%MW10`); beobachten lässt sich mit jedem Treiber.

**Zeilen:** *Steuerung*, *Adresse* (z. B. `MW10`, `DB5.DBX2.1`, `DB5.DBD4`, `A4.0`, `AW256`), *Typ* (wird aus `MW`/`DBD` … vorgeschlagen), *Messbereich*, *Kommentar*, *Beobachtungswert*, *Steuerwert* und der Haken *Steuern*. **+ Zeile** und **Zeile entfernen** (Entf) ändern die Liste; mehrere Tabellen lassen sich anlegen (**+ Tabelle**, Auswahl oben links). Die Tabellen werden beim Schließen in der Konfigurationsdatei gespeichert (Abschnitt `steuertabellen`).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/steuertabelle.png" style="width:95.0%" alt="images/steuertabelle.png" />
<figcaption>Steuertabelle: beobachten (mit Messbereich in der Prozessgröße), Schreiben freigegeben.</figcaption>
</figure>

**Messbereich (Analogwerte):** Mit z. B. `0..100 bar` werden Beobachtungs- und Steuerwert in der **Prozessgröße** angegeben: `25 bar` schreibt den SPS-Wert 6912 (Nennbereich 0…27648 der S7-Analogbaugruppen). Ein anderer Rohbereich wird mit `=` angehängt: `4..20 mA = 0..16384`. Der Beobachtungswert zeigt dann `50 bar (13824)`.

**Beobachten** liest alle Zeilen zyklisch (alle 0,5 s, eine eigene Verbindung je Steuerung).

**Schreiben:** Erst **Schreiben freigeben** (der Knopf wird rot, die Tabelle rot umrandet) aktiviert **Steuerwerte schreiben**. Geschrieben werden alle angehakten Zeilen mit Steuerwert, nach einer Rückfrage mit der Liste *Adresse: bisher → neu* (Vorgabe: *Nein*). Ganzzahlen auch als `16#FF` oder `2#1010`, Kommazahlen mit Punkt oder Komma, BOOL als `0`/`1`; Werte außerhalb des Bereichs des Typs werden abgewiesen. Einzelne Bits werden als Bit geschrieben – die übrigen Bits des Bytes bleiben unberührt. Jeder Schreibvorgang steht im **Ereignisprotokoll** (Benutzer, Steuerung, Adresse, Typ, neuer und bisheriger Wert).

**Laufendes SPS-Programm:** Geschrieben wird ins Prozessabbild bzw. in Merker und Datenbausteine. Beschreibt das Programm dieselbe Adresse selbst (z. B. `= A4.0`), überschreibt es den Wert im nächsten Zyklus – wie beim Steuern im TIA Portal; Forcen ist das nicht. Werte, die das Programm nur liest (Sollwerte, Parameter, Freigaben), wirken dagegen auch im laufenden Betrieb.

---

← [IO-Check (Inbetriebnahme)](IO-Check-Inbetriebnahme) · [Sprache umschalten und übersetzen](Sprache-umschalten-und-übersetzen) →
