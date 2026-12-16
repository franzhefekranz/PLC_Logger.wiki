# IO-Check (Inbetriebnahme)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_fenster.png" style="width:95.0%" alt="images/iocheck_fenster.png" />
<figcaption>Das IO-Check-Fenster: Signalliste mit Live-Werten und Status, rechts „Was hat sich bewegt?“.</figcaption>
</figure>

Der IO-Check hilft bei der Inbetriebnahme, alle Ein- und Ausgänge einer Anlage zu prüfen: Jedes Signal der IO-Liste wird live angezeigt und abgehakt; was sich gerade bewegt hat, steht oben, vertauschte Signale fallen sofort auf. Der IO-Check liest selbst aus den Steuerungen der Konfiguration – eine Aufzeichnung muss nicht laufen.

Öffnen:

- als eigenes Programm `PLCIOCheck.exe` (Startmenü *PLC IO-Check*, optional auch auf dem Desktop). Das Startbild zeigt die zuletzt benutzten Konfigurationen – mit Prüfstand (weitermachen) oder ohne (beginnt einen neuen mit deren Steuerungen) – und ältere Prüfstände (`*.iocheck.json`), **Demo** startet mit simulierten Werten;
- im Konfigurationsprogramm **Datei › IO-Check mit dieser Konfiguration starten**;
- im Logger **Analyse › IO-Check …**;
- Linux/AppImage bzw. aus dem Quelltext: `--iocheck` (`plc_logger.py --iocheck`), optional mit einer Konfiguration oder einem Prüfstand.

**▶ Lesen starten** (F5) verbindet sich mit den Steuerungen; mit **Demo** werden die Signale simuliert (zum Ausprobieren ohne Steuerung).

> [!NOTE]
> Der IO-Check liest nur. Ausgänge werden wie bisher über das Engineering-Werkzeug (Beobachtungs-/Forcetabelle) bzw. das Programm geschaltet und im IO-Check abgehakt.

## IO-Liste importieren

**IO-Liste importieren …** übernimmt eine CSV-, Excel- oder ODS-Tabelle (LibreOffice), z. B. aus EPLAN, die Variablentabelle des TIA Portals (Export nach Excel) oder eine eigene Liste. Hat die Mappe mehrere Tabellenblätter, wird das mit den erkannten Spalten (Adresse, Symbol, Kommentar) gelesen; die Meldung nach dem Import nennt es. Die Spalten werden an ihrer Überschrift erkannt (Groß-/Kleinschreibung egal):

| Feld | Erkannte Überschriften (Auswahl) |
|----|----|
| Adresse (Pflicht) | Adresse, Address, Logische Adresse / Logical Address, Operand, Tag-Name, NodeId |
| Symbol | Symbol, Name, Variable, Signal |
| Kommentar | Kommentar, Comment, Beschreibung, Funktion, Bezeichnung |
| BMK | BMK, Betriebsmittelkennzeichen, Kennzeichen, AKZ |
| Gruppe | Gruppe, Schrank, Baugruppe, Station, Modul, Anlagenteil |
| Ort | Ort, Ortskennzeichen, Einbauort, Standort, Raum, Location |
| Typ | Typ, Art, Signalart (DI/DO/AI/AO, DE/DA/AE/AA, Eingang/Ausgang …) |
| Datentyp | Datentyp, Data Type (Bool, Int, Word, Real …) |
| Steuerung | Steuerung, SPS, PLC – Name der Steuerung in der Konfiguration; leer = erste |
| Messbereich | Messbereich (z. B. `0 … 10 bar`, `4-20 mA`) oder getrennt *Messbereich von/bis*, *Einheit*; Rohwerte mit *Rohwert min/max* (Vorgabe 0 … 27648) |

Fehlen Typ und Datentyp, werden sie aus der Adresse abgeleitet: `E0.0`/`%I0.0` = Digitaleingang, `A4.0`/`%Q4.0` = Digitalausgang, `EW256`/`%IW256`/`PEW256` = Analogeingang, `AW`/`%QW` = Analogausgang. Für den Treiber `s7` werden `%` und `P` entfernt, für `ads` die TwinCAT-Schreibweise (`%IX0.1`) und für `tia` der Symbolname (`IArea.<Name>`) verwendet. Zeilen ohne Adresse (Zwischenüberschriften) und doppelte Adressen entfallen. Die Meldung nach dem Import nennt die erkannten Spalten.

**Allen-Bradley ControlLogix/CompactLogix (Treiber** `clx`\*\*):\*\* Als Adresse den Tag-Namen eintragen, wie er in Studio 5000 steht:

- **Modul-Tags** der E/A-Baugruppen: `Local:1:I.Data.0` (Digitaleingang, Steckplatz 1, Bit 0), `Local:2:O.Data.5` (Digitalausgang), neuere Baugruppen `Local:1:I.Pt05.Data`, Analog `Local:3:I.Ch0Data` bzw. `Local:3:I.Ch00.Data`, Ausgang `Local:4:O.Ch0Data`; dezentrale E/A mit dem Namen des Adapters, z. B. `Rack2:3:I.Data.7`. Typ und Datentyp ergeben sich daraus: `:I` = Eingang, `:O` = Ausgang, Bitnummer bzw. `Pt…Data` = digital (BOOL), `Ch…` = analog (REAL). Analogbaugruppen im Ganzzahlmodus: Spalte *Datentyp* `INT`.
- **Controller-Tags** (Alias-Tags, z. B. `B101_Endlage`, `Program:Main.Ventil[2].Auf`): Aus dem Namen lässt sich die Signalart nicht ableiten – dafür die Spalten *Typ* (DI/DO/AI/AO) und bei Analogwerten *Datentyp* (INT, DINT, REAL) mitliefern; ohne sie gilt ein Tag als Digitaleingang.
- **Tag-Export aus Studio 5000** (*Tools › Export › Tags and Logic Comments*, CSV): lässt sich direkt als IO-Liste importieren. Jedes **Alias-Tag auf einen E/A-Kanal** wird ein Signal: Adresse = Kanal (`Local:1:I.Data.2` – gelesen wird die Klemme), Symbol = Alias-Name, Kommentar = Beschreibung des Alias, Gruppe = Baugruppe (`Local:1`); Kommentare direkt an Kanälen werden ebenfalls übernommen. Aliase auf Diagnose (`.Fault`, `.Status`) und auf interne Tags entfallen; die Liste ist nach Baugruppe und Kanal sortiert. Analogkanäle (REAL) zeigen den Wert der Baugruppe ohne Umrechnung – Messbereich und Einheit bei Bedarf im Feld *Analogwert* eintragen.

**Geänderte IO-Liste übernehmen:** Gibt es schon eine Liste, fragt ein zweiter Import:

- **Liste aktualisieren** (Vorgabe) – die neue Liste gilt: geänderte Symbole, Kommentare, BMK, Gruppen und Messbereiche, neue und entfallene Signale. **Status, Prüfzeit, Prüfer, Bemerkung und Messpunkte** bleiben bei allen Signalen mit gleicher Adresse (auch in anderer Schreibweise, z. B. `%I0.0` statt `E0.0`) erhalten. Die Meldung nennt die Zahl der übernommenen Prüfeinträge und die Signale, die nicht mehr in der Liste stehen.
- **Ersetzen** – die neue Liste ohne die bisherigen Prüfeinträge.
- **Ergänzen** – nur Signale mit neuen Adressen hinzufügen.

Einzelne Änderungen gehen ohne Import direkt in der Tabelle (siehe unten).

**Eigene Spaltenüberschriften:** Unter **Spalten …** steht je Feld, unter welchen Überschriften es in der Liste gesucht wird (mehrere durch Komma getrennt; Groß- und Kleinschreibung, Leer- und Sonderzeichen zählen nicht). Heißt die Spalte in den eigenen Listen z. B. „E/A“ oder „Klartext“, trägt man das hier einmal ein. **Ein leeres Feld schaltet die Spalte ab:** sie wird nicht eingelesen und in der Signalliste nicht angezeigt (z. B. BMK oder Steuerung, wenn es sie nicht gibt). Die Adresse ist Pflicht. **Vorgabe** stellt die eingebauten Namen wieder her. Die Einstellung gilt für alle Prüfstände dieses Benutzers.

**Spalten ein- und ausblenden:** Über den Pfeil am Knopf **Spalten …** (oder Rechtsklick auf eine Spaltenüberschrift › *Spalten anzeigen*) wird jede Spalte der Signalliste per Haken ein- oder ausgeblendet; *Spalte „…“ ausblenden* im Rechtsklick-Menü blendet die angeklickte aus, *Alle Spalten anzeigen* holt alle zurück. Das ist eine persönliche Einstellung und ändert nichts am Import – ausgeblendete Spalten werden weiter eingelesen und gespeichert.

## Signalliste und Prüfstatus

Die Tabelle zeigt je Signal Status, Live-Wert (Digital: LED und 0/1; Analog: Wert in technischer Einheit und Rohwert), Adresse, Symbol, Kommentar, BMK, Gruppe, Typ, Prüfzeit, Prüfer und Bemerkung. Ein Wechsel leuchtet kurz gelb auf. Über der Tabelle: Suchfeld, Filter nach Gruppe, Typ und Status sowie der Fortschritt („312 von 480 geprüft – 305 OK, 4 Fehler, 3 übersprungen“).

**Sortieren und Spaltenfilter:** Klick auf eine Spaltenüberschrift sortiert (noch einmal klicken: absteigend). Adressen und Texte werden natürlich sortiert (`E0.2` vor `E0.10`), der Status in Prüfreihenfolge (offen, Fehler, übersprungen, OK), Werte als Zahl. **Rechtsklick auf die Überschrift** öffnet den Filter dieser Spalte: Text (*enthält …*) und/oder Auswahl der vorkommenden Werte (*Alle*, *Keine*, einzelne anhaken), dann **Filtern**; **Aufheben** nimmt den Filter der Spalte zurück, **Alle Spaltenfilter aufheben** alle. Gefilterte Spalten sind fett und mit „▾“ markiert; der Fortschritt zeigt dann zusätzlich, wie viele Signale angezeigt werden. Spaltenfilter, Suchfeld und Auswahllisten wirken zusammen.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_spaltenfilter.png" style="width:70.0%" alt="images/iocheck_spaltenfilter.png" />
<figcaption>Spaltenfilter: Rechtsklick auf die Überschrift, hier die Gruppen.</figcaption>
</figure>

**Nur angezeigte lesen** (Werkzeugleiste, wird im Prüfstand gespeichert): Gelesen werden nur die Signale, die die Filter gerade zeigen – z. B. nur ein Schrank oder eine Gruppe; das entlastet Steuerung und Netz bei großen Listen. Ändert sich der Filter, startet das Lesen nach einem Augenblick mit der neuen Auswahl neu; nicht gelesene Signale zeigen „–“.

**Hardware überwachen** (Werkzeugleiste, Vorgabe: an, wird im Prüfstand gespeichert): Bei einer **S7-300/400** (Treiber `s7`) fragt der IO-Check beim Lesen über eine eigene Verbindung alle 15 s den Zustand der Baugruppen und der Stationen am PROFIBUS/PROFINET ab (wie [Hardware …](Konfigurationsprogramm#hardware-busteilnehmer)). Jedes E/A-Signal wird über seine Adresse der Baugruppe zugeordnet; der Tooltip nennt den Ort (z. B. *PN 100, Station 2, Steckplatz 3*). Liegt ein Signal auf einer **ausgefallenen oder deaktivierten Station** oder einer **gestörten Baugruppe**, zeigt die Wertspalte statt des Werts ⛔ mit dem Grund (z. B. *Station 2 (PN 100) ausgefallen*) – der eingefrorene Wert im Prozessabbild täuscht dann nicht über den Ausfall hinweg; die Statuszeile nennt die Zahl der betroffenen Signale. Die CPU nennt nur die Anfangsadresse einer Baugruppe; sie reicht bis zur nächsten Anfangsadresse (höchstens 64 Byte). Baugruppen mit gepackten Adressen (ET 200S) lassen sich so nicht zuordnen. S7-1200/1500 werden nach dem ersten Versuch nicht weiter gefragt.

- **✓ OK** (Strg+1), **✗ Fehler …** (Strg+2, fragt nach einer Bemerkung), **– Übersprungen** (Strg+3), **↻ Wiederholen** (Strg+4), **Zurücksetzen** (Strg+0) – für die markierten Zeilen (auch per Rechtsklick in die Liste). Zeit und Prüfer werden eingetragen. **Wiederholen** markiert ein Signal, das noch einmal geprüft werden muss (z. B. nach einer Reparatur der Verdrahtung): Es zählt nicht als geprüft, wird orange hervorgehoben, im Protokoll bei den offenen Signalen aufgeführt und wie ein offenes Signal automatisch abgehakt bzw. unter „Was hat sich bewegt?“ gemeldet; Zeit und Prüfer zeigen, wer die Wiederholung angeordnet hat, die **Bemerkung bleibt**. **Zurücksetzen** löscht Status, Zeit, Prüfer und **Bemerkung** (Fotos bleiben).
- **Spalte Nr.:** Zeilennummer in der Reihenfolge der IO-Liste; ein Klick auf die Überschrift sortiert wieder in diese Reihenfolge. **Alle markieren:** Strg+A oder Rechtsklick › *Alle markieren* – z. B. für eine neue Prüfrunde alles markieren und **Zurücksetzen** (mit Rückfrage). Mit einem Filter markiert Strg+A nur die angezeigten Signale.
- **＋ Signal …** (rechts unter der Liste, auch per Rechtsklick) legt ein Signal von Hand an: Adresse, Symbol, Kommentar, BMK, Gruppe, Typ (Vorgabe: aus der Adresse abgeleitet), bei Analogwerten der Messbereich (z. B. `0..10 bar`) und bei mehreren Steuerungen die Steuerung. Das Signal kommt in die IO-Liste des Prüfstands. Gibt es die Adresse schon, wird sie gewählt; stammt sie aus einem Scan-Bereich, wird sie mit den eingegebenen Texten in die Liste übernommen.
- **Rechtsklick in die Liste:** Status setzen, Signal hinzufügen, **In die IO-Liste übernehmen** (Signale aus Scan-Bereichen fest übernehmen, siehe unten) und **Aus der IO-Liste entfernen …** (mit Rückfrage; ein Prüfeintrag geht dabei verloren).
- **Prüfer: …** in der Werkzeugleiste legt fest, wer beim Abhaken am PC eingetragen wird: Klartextname (z. B. „Max Mustermann“) oder Kürzel („MM“). Vorgabe ist der angemeldete Windows- bzw. Linux-Benutzer; ein leeres Feld stellt ihn wieder her. Die Einstellung gilt für alle Prüfstände dieses Benutzers; auf Smartphone und Tablet gilt der Anmeldename im Webserver.
- **Adresse, Symbol, Kommentar, BMK, Gruppe** und **Bemerkung** lassen sich per Doppelklick (oder F2) direkt in der Tabelle ändern, z. B. wenn sich ein BMK geändert hat; der Prüfeintrag bleibt. Eine **neue Adresse** darf es noch nicht geben; wechselt dabei der Bereich (z. B. `E` → `A`), werden Typ und Datentyp neu abgeleitet. Ist das Signal schon geprüft, fragt der IO-Check, ob der Prüfeintrag zurückgesetzt wird (*Ja*: neu prüfen; *Nein*: behalten, z. B. bei einem Schreibfehler in der Liste). Adressen aus Scan-Bereichen ergeben sich aus dem Bereich. Auch bearbeitete Signale aus Scan-Bereichen werden mit dem Prüfstand gespeichert.
- **Fotos …** (oder Doppelklick in die Spalte *Fotos*) zeigt die Fotos des markierten Signals: **Hinzufügen …** (JPEG, PNG und andere Bildformate; Bilder über 1920 Pixel werden verkleinert), **Öffnen**, **Entfernen** (löscht die Datei). Die Spalte *Fotos* zeigt die Anzahl. Die Bilder liegen im Ordner **\<Konfiguration\>\_fotos** neben der Konfigurationsdatei (`Anlage.json` → `Anlage_fotos`), der Prüfstand muss daher gespeichert sein; *Speichern unter* kopiert sie in den neuen Ordner. Am Smartphone geht es direkt mit der Kamera (siehe unten).
- **Signale automatisch abhaken** (optional, aus): Ein Signal mit Status *offen* wird OK, sobald ein Digitalsignal 0→1→0 gewechselt hat (Sensor betätigt und losgelassen) bzw. ein Analogeingang die Drahtbruchprüfung bestanden hat (siehe unten). Abgehakt werden nur Signale, die in der IO-Liste bzw. einem Scan-Bereich stehen; welche Signale zu prüfen sind, bestimmt also die Liste.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_signal_neu.png" style="width:55.0%" alt="images/iocheck_signal_neu.png" />
<figcaption>Ein Signal von Hand hinzufügen; Typ und Datentyp ergeben sich aus der Adresse.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_fotos.png" style="width:65.0%" alt="images/iocheck_fotos.png" />
<figcaption>Fotos eines Signals (am PC hinzugefügt oder mit dem Smartphone aufgenommen).</figcaption>
</figure>

## Ausgänge setzen

Digital- und Analogausgänge lassen sich aus dem IO-Check heraus setzen, um Aktoren (Schütze, Ventile, Stellglieder) zu prüfen – mit den Treibern `s7` (snap7) und `tia` (S7-1200/1500; geschrieben wird über das Symbol `QArea.<Symbol>`, ohne Symbol absolut) sowie `clx` (Allen-Bradley Logix) und `ads` (Beckhoff TwinCAT). Bei `clx` ist die Adresse der Tag des Ausgangs, z. B. `Local:2:O.Data.3`; ein Bit wird mit *Read-Modify-Write* geschrieben, die übrigen Bits bleiben unberührt. Direkt geschrieben hält ein Logix-Ausgang, solange das Programm den Tag nicht selbst beschreibt; im Programm-Modus nehmen die Ausgangsbaugruppen den dafür eingestellten Zustand an (meist aus), geschriebene Werte wirken dann nicht – auch nicht über den Override. Forcen wie in Studio 5000 ist nicht möglich (die Dienste dafür sind nicht offengelegt); bei laufendem Programm hilft der Override (siehe unten). Ebenso `ads` (Beckhoff TwinCAT; die Adresse ist das Symbol des Ausgangs, z. B. `GVL_IO.bMotor`, oder `%QX0.1`): Direkt geschrieben hält der Ausgang, solange das Programm die Variable nicht selbst beschreibt; ist die SPS gestoppt, aktualisiert die Task die Ausgänge nicht – geschriebene Werte kommen dann nicht an.

- **Ausgänge schreiben** (Werkzeugleiste, beim Öffnen immer aus) gibt das Schreiben frei; eingeschaltet erscheint es rot. Geschrieben wird über die Verbindung zum Lesen, also erst **Lesen starten**.
- **Rechtsklick in die Liste** auf markierte Ausgänge: **✋ Ausgang setzen: 1** bzw. **: 0** (alle markierten Digitalausgänge) und **✋ Analogwert schreiben …** (genau ein Analogausgang): Der Wert wird in der **Prozessgröße** eingegeben (z. B. *25 bar*) und über den Messbereich des Signals auf den SPS-Wert umgerechnet (0 … 100 bar → 0 … 27648, also 6912). Vor jedem Schreiben zeigt eine Rückfrage Adressen, Werte und Weg (Vorgabe *Nein*).
- Digitalausgänge lassen sich genauso per **Rechtsklick in der Matrix** setzen (unter den Statuseinträgen).
- Ein gesetzter Ausgang zeigt in der Wertspalte und in der Matrix ✋, der Tooltip den geschriebenen Wert. Jeder Schreibvorgang steht mit Prüfer im **Ereignisprotokoll**.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_ausgaenge.png" style="width:85.0%" alt="images/iocheck_ausgaenge.png" />
<figcaption>Rechtsklick auf markierte Ausgänge; gesetzte Ausgänge sind mit ✋ gekennzeichnet.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_ausgang_rueckfrage.png" style="width:60.0%" alt="images/iocheck_ausgang_rueckfrage.png" />
<figcaption>Rückfrage vor dem Schreiben mit Adressen, Werten und Weg.</figcaption>
</figure>

Ein **laufendes SPS-Programm** schreibt das Prozessabbild der Ausgänge in jedem Zyklus neu – ein direkt geschriebener Ausgang hält dann nur bis zum nächsten Zyklus. Unter **Ausgänge …** wird deshalb der Weg gewählt (wird im Prüfstand gespeichert):

- **Direkt ins Prozessabbild:** für eine CPU ohne bzw. mit leerem Programm oder Ausgänge, die das Programm nicht beschreibt. Auch mit geladenem Programm funktioniert das Setzen der Ausgänge, wenn die **CPU in STOP** ist – das Programm schreibt die Ausgänge dann nicht.
- **Über Override-DB:** Der IO-Check schreibt Wert und Freigabe in einen Datenbaustein; ein kleiner Baustein, **am Ende von OB1** aufgerufen, überschreibt die freigegebenen Ausgänge nach dem Anwenderprogramm. **Override aufheben** (Rechtsklick) bzw. **Alle Overrides aufheben** (Menü *Ausgänge …*) setzt die Freigabe zurück; das geschieht auch beim Ausschalten von *Ausgänge schreiben* und beim Schließen des IO-Checks.

**Override-Baustein erzeugen …** (Menü *Ausgänge …*) legt aus den Ausgängen der IO-Liste eine Quelle an: Steuerung, Format (**SCL-Quelle für TIA Portal**, **SCL-** oder **AWL-Quelle für Step 7**), DB-Nummer (Vorgabe 100) und FC-Nummer (Step 7). Der DB enthält je Ausgang `…_EN` (Freigabe) und `…_VAL` (Wert, Kommentar mit Adresse und Symbol), der Baustein je Ausgang `IF …_EN THEN Ausgang := …_VAL`. Die Mnemonik (`A`/`Q`) richtet sich nach der IO-Liste. Quelle übersetzen, den Aufruf am Ende von OB1 ergänzen und beides laden. Mit dem Treiber `s7` muss der DB im TIA Portal **nicht optimiert** sein und die Nummer aus dem Dialog haben (*Eigenschaften › Allgemein*), außerdem *PUT/GET-Kommunikation zulassen*. Mit dem Treiber `tia` (und *SCL-Quelle für TIA Portal*) schreibt der IO-Check symbolisch in `IO_Override_DB` – der DB bleibt optimiert, die Nummer ist beliebig, PUT/GET ist nicht nötig.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_override.png" style="width:60.0%" alt="images/iocheck_override.png" />
<figcaption>Override-Baustein erzeugen: Steuerung, Quellformat, DB- und FC-Nummer.</figcaption>
</figure>

> [!NOTE]
> Der Override wirkt nur, wenn die Ausgänge über das Prozessabbild von OB1 ausgegeben werden: Das gesamte Prozessabbild der Ausgänge wird am Ende des OB1-Zyklus geschrieben (Prozessabbild-Partition „OB1-PA“ bzw. „Automatische Aktualisierung“), und es gibt **keine Teilprozessabbilder** (TPA), die in anderen OBs (z. B. Weckalarm-OB35/OB30 …) aktualisiert werden. Ausgänge in einem Teilprozessabbild oder direkte Peripheriezugriffe (`PAW`, `:P`) überschreibt der Baustein am Ende von OB1 nicht zuverlässig.

**Logix (Treiber clx):** Für eine Logix-Steuerung bietet der Dialog **L5X-Routine für Studio 5000** und **Structured Text für Studio 5000** (Text zum Einfügen). Erzeugt werden die Controller-Tags `IO_Override_EN` und `IO_Override_DO` (DINT-Arrays, je Ausgang ein Bit für Freigabe und Digitalwert) und `IO_Override_AV` (REAL-Array, Analogwerte) sowie die Routine `IO_Override` mit je Ausgang `IF IO_Override_EN[..].b THEN <Ausgang> := …; END_IF;`. In Studio 5000: Rechtsklick auf das Programm der Haupt-Task › *Import Routine …*, die Tags dabei anlegen lassen, und die Routine **als letzte** per JSR aus der MainRoutine aufrufen. Analogwerte werden beim Zuweisen an INT-/DINT-Ausgänge gewandelt.

**TwinCAT (Treiber ads):** Für eine TwinCAT-Steuerung bietet der Dialog **TwinCAT 3: GVL und Programm (TcGVL/TcPOU)** und **Structured Text für TwinCAT** (Text zum Einfügen, auch für TwinCAT 2). Erzeugt werden die globale Variablenliste `GVL_IoOverride` mit `aEn`, `aDO` (`ARRAY OF BOOL`: Freigabe, Digitalwert) und `aAV` (`ARRAY OF LREAL`, Analogwert) sowie das Programm `P_IoOverride` mit je Ausgang `IF GVL_IoOverride.aEn[k] THEN <Ausgang> := …; END_IF`; Analogwerte werden mit `LREAL_TO_INT` usw. in den Typ des Ausgangs gewandelt. Beide Dateien landen im gewählten Ordner. In TwinCAT 3: Rechtsklick auf den Ordner im SPS-Projekt › *Hinzufügen › Vorhandenes Element …*, beide Dateien wählen, und `P_IoOverride();` in **derselben Task nach MAIN** aufrufen (z. B. als letzte Zeile von MAIN). Der IO-Check schreibt dann symbolisch in `GVL_IoOverride`.

Der Aufbau des DB (Reihenfolge der Ausgänge, DB-Nummer) wird beim Erzeugen im Prüfstand gespeichert; der IO-Check schreibt genau dorthin. Kommen neue Ausgänge in die IO-Liste, meldet er sie als *nicht im Override-DB* – dann den Baustein neu erzeugen und laden.

> [!WARNING]
> Der Override setzt die Logik des Anwenderprogramms für die freigegebenen Ausgänge außer Kraft (auch Verriegelungen). Nur zur Inbetriebnahme verwenden, den Baustein danach entfernen und die Anlage sichern.

## Was hat sich bewegt? (Vertauschungen)

Rechts stehen die letzten Wechsel, der neueste groß oben (Zeit, Signal, z. B. `0 → 1` bzw. `4.98 → 7.51 bar`). So findet man ein Signal, ohne die Adresse zu kennen: im Feld auslösen und ablesen, welches kam. Doppelklick auf einen Eintrag wählt das Signal.

Das in der Liste oder Matrix **gewählte Signal** gilt als *erwartet*. Wechselt stattdessen ein anderer Digitaleingang (und das erwartete nicht), erscheint eine rote Warnung „Vertauschung? Erwartet B12, gekommen B13“ mit Signalton; der Eintrag wird rot markiert.

**Nur offene Signale** (oben in der Seitenleiste, Vorgabe an, wird im Prüfstand gespeichert): Wechsel von Signalen mit Status *OK*, *Fehler* oder *übersprungen* werden nicht gemeldet – erledigte Signale stören dann nicht mehr, z. B. ein Analogeingang mit codiertem Signal, dessen Wert ständig springt: einfach auf *übersprungen* (oder nach der Prüfung *OK*) setzen. Das gewählte Signal wird immer gemeldet; zum erneuten Prüfen den Status auf *offen* zurücksetzen.

**Signalton** (Seitenleiste, Vorgabe *aus*; persönliche Einstellung) für das gewählte Digitalsignal:

- **bei richtigem Wechsel:** Hat das Signal 0→1→0 oder 1→0→1 gewechselt (Sensor betätigt und losgelassen), ertönt ein kurzer Zweiklang.
- **Dauerton bei 1 (wie Durchgangsprüfer):** Ein Ton klingt, solange das Signal 1 ist –
  26. 2.  beim Abklemmen oder Durchmessen einer Ader.

Unter Windows über die Soundausgabe, unter Linux über `paplay`/`pw-play`/`aplay`, unter macOS über `afplay`. Auf dem Smartphone gibt es dieselben Töne (siehe unten).

Der Knopf **Was hat sich bewegt?** in der Werkzeugleiste blendet die Seitenleiste aus und wieder ein (mehr Platz für die Signalliste; die Wahl wird gemerkt). Die Warnung bei einer Vertauschung erscheint dann in der Statuszeile.

## Analogwerte prüfen

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_analog.png" style="width:90.0%" alt="images/iocheck_analog.png" />
<figcaption>Analogwert mit Drahtbruchprüfung und optionalen Prüfpunkten.</figcaption>
</figure>

Ist ein Analogsignal gewählt, zeigt das Feld **Analogwert** den skalierten Wert, den Rohwert und Fehlerwerte. Messbereich (Rohwert bei 0 und 100 %, technischer Bereich, Einheit) lässt sich dort anpassen.

Der **Rohwert** steht dort dezimal, hexadezimal und binär nebeneinander, z. B. `27648 · 16#6C00 · 2#0110_1100_0000_0000` – praktisch, wenn der Analogwert Diagnosebits enthält. Breite nach Datentyp (INT/WORD 16 Bit, DINT/DWORD 32 Bit), negative Werte im Zweierkomplement; REAL-Werte nur dezimal. **Rohwert in der Liste** stellt ein, wie der Rohwert in der Spalte *Wert* der Signalliste erscheint (dezimal, hexadezimal oder binär; persönliche Einstellung).

- **Drahtbruchprüfung** (Analogeingänge, üblicher Weg): Verdrahtung des Signals öffnen (Klemme lösen) – die Baugruppe meldet einen Fehlerwert, Schritt 1 wird abgehakt – und wieder schließen – der Wert ist wieder gültig, Schritt 2 wird abgehakt. Danach das Signal mit **✓ OK** bestätigen bzw. bei *Signale automatisch abhaken* automatisch. Wird dabei ein anderer Analogeingang unterbrochen als der gewählte, erscheint die Vertauschungswarnung. Als Unterbrechung gilt ein Fehlerwert (Siemens: über 32511,

  z\. B. 32767; unter −4864 bei 4 … 20 mA, z. B. bei 0 mA; −32768) bzw. bei anderen Rohwertbereichen ein Wert mehr als 17,6 % außerhalb. Bei 0 … 10 V und 0 … 20 mA ist eine Unterbrechung nicht vom Wert 0 zu unterscheiden – dann von Hand abhaken oder die Prüfpunkte verwenden.

- **Prüfpunkte 0/50/100 %** (optional, z. B. mit Kalibrator): Liegt der Wert 1 s lang innerhalb der **Toleranz** (in der Werkzeugleiste, Vorgabe 1 % des Messbereichs) um einen Prüfpunkt, wird er übernommen –

  z\. B. 4, 12 und 20 mA mit einem Kalibrator einspeisen. **Übernehmen** übernimmt den aktuellen Wert von Hand. Sind alle drei Punkte in Toleranz, wird das Signal OK.

- **Fehlerwerte** (Siemens-Rohwerte): 32767 = Überlauf bzw. Drahtbruch, −32768 = Unterlauf, 27649 … 32511 = Übersteuerungsbereich, unter −4864 = Unterlauf (bei 4 … 20 mA Drahtbruch). Bei anderen Rohwertbereichen: Wert außerhalb des Messbereichs.

## Matrix und Bereiche scannen

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_matrix.png" style="width:90.0%" alt="images/iocheck_matrix.png" />
<figcaption>Matrix: Ein-/Ausgänge als LEDs, geprüfte grün mit Haken.</figcaption>
</figure>

Der Reiter **Matrix** zeigt alle Binärsignale als **LEDs**: Siemens-Bitadressen nach Byte (Zeile) und Bit (Spalte 0 … 7), getrennt nach Eingängen, Ausgängen und Merkern; andere Adressen der Reihe nach.

- LED grün = Eingang 1, orange = Ausgang 1, grau = 0, rot = nicht lesbar.
- Hintergrund grün mit ✓ = geprüft, rot mit ✗ = Fehler, grau mit – = übersprungen, orange mit ↻ = wiederholen. Ein blauer Punkt bedeutet: 0→1 gesehen, aber noch nicht wieder 1→0. Ein gelber Rahmen markiert einen eben erfolgten Wechsel, ein blauer Rahmen das gewählte Signal.
- Klick wählt das Signal (auch in der Liste), Doppelklick schaltet OK ein/aus, Rechtsklick öffnet die Statusauswahl; der Tooltip zeigt Symbol, Kommentar, BMK und Status.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_scan.png" style="width:60.0%" alt="images/iocheck_scan.png" />
<figcaption>Bereiche ohne IO-Liste scannen.</figcaption>
</figure>

**Bereiche scannen …** liest zusammenhängende Bits auch ohne IO-Liste, z. B. Startadresse `E0.0` und 256 Bits (= E0.0 … E31.7) oder `A0.0` und 64 Bits – praktisch, wenn es noch keine Liste gibt. Adressen in der Schreibweise des Treibers der gewählten Steuerung; Signale, die in der IO-Liste stehen, behalten deren Symbol und Status. Für `s7` werden benachbarte Adressen mit einer Anfrage je Bereich gelesen.

Gescannte Signale stehen sofort in der Signalliste und lassen sich wie alle anderen prüfen, beschriften und speichern. Fest **in die IO-Liste übernehmen**: in der Signalliste markieren (z. B. Filter auf die Spalte *Steuerung* oder die Adressen), Rechtsklick › **In die IO-Liste übernehmen**. Übernommene Signale bleiben auch, wenn der Scan-Bereich entfernt wird, und ihre Adresse lässt sich ändern.

## Speichern und Ergebnis

**Speichern** legt den Prüfstand (Signale, Status, Bemerkungen, Messpunkte, Scan-Bereiche, Optionen) in der **Konfigurationsdatei** ab, im Abschnitt `iocheck` – Steuerungen und Prüfstand stehen in einer Datei, die sich als Ganzes kopieren und weitergeben lässt. Konfigurationsprogramm und Logger lassen den Abschnitt beim Speichern unverändert, auch wenn der IO-Check gleichzeitig offen ist. **Speichern unter …** legt eine Kopie der Konfiguration mit dem Prüfstand an (ohne Konfiguration, etwa im Demo-Modus: eine neue mit den aktuellen Steuerungen); wird eine vorhandene Konfiguration gewählt, kommt der Prüfstand dort hinein und deren Steuerungen gelten. Ein älterer Prüfstand (`*.iocheck.json`, bis Version 3.25) lässt sich weiter öffnen; der IO-Check bietet an, ihn in seine Konfiguration zu übernehmen (die alte Datei bleibt unverändert, die Fotos werden mitkopiert). Mit **Automatisch speichern** (Pfeil am Knopf *Speichern*, Vorgabe: an) wird jede Änderung sofort gesichert – man kann jederzeit aufhören und am nächsten Tag mit **Öffnen …** weitermachen. Ausgeschaltet zeigt ein `*` im Fenstertitel ungesicherte Änderungen; beim Schließen fragt der IO-Check nach. Die Wahl wird gemerkt; beim Einschalten ohne Dateinamen bietet er an, den Prüfstand gleich zu speichern. **Ergebnis exportieren …** schreibt die Liste mit Status, Prüfzeit, Prüfer, Bemerkung und Messpunkten als Excel- oder CSV-Datei; in Excel mit den Farben der Signalliste (Zeilen grün/rot/grau je Status, Status fett in Farbe).

## Auf Smartphone oder Tablet prüfen

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_mobil.png" style="width:45.0%" alt="images/iocheck_mobil.png" />
<figcaption>IO-Check auf dem Smartphone: Signal gewählt, unten die Statusknöpfe.</figcaption>
</figure>

Der Monteur an der Maschine sieht live, was ankommt, und hakt direkt dort ab; mehrere Geräte können gleichzeitig prüfen. **📱 Mobil …** in der Werkzeugleiste zeigt die Adresse (z. B. `https://192.168.0.20:8080/io`) mit einem **QR-Code** zum Scannen und kopiert sie in die Zwischenablage. Läuft im Logger bereits der Webserver, wird dieser verwendet (Link *IO-Check* oben auf der Diagrammseite); sonst startet der IO-Check einen eigenen mit den Einstellungen der Konfiguration (Reiter *Webserver & headless*: Port, HTTPS, Benutzer, Zugriffscode; ist der Port belegt, der nächste freie).

- Reiter **Liste** (Suche, Filter nach Gruppe und Status), **Matrix** (LEDs wie am PC) und **Bewegt** (letzte Wechsel). Ein Antippen wählt ein Signal; unten erscheinen Wert, **✓ OK**, **✗ Fehler** (mit Bemerkung), **Übersprungen**, **Wiederholen**, **Zurück**, das Bemerkungsfeld und bei Analogeingängen die Drahtbruchprüfung und die Prüfpunkte (automatische Übernahme wie am PC, solange das Signal auf dem Gerät gewählt ist).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_mobil_matrix.png" style="width:45.0%" alt="images/iocheck_mobil_matrix.png" />
<figcaption>Matrix und Vertauschungswarnung auf dem Smartphone.</figcaption>
</figure>

- Das gewählte Signal gilt auf diesem Gerät als *erwartet*: Wechselt ein anderer Digitaleingang, erscheint die Warnung „Vertauschung?“ und das Gerät vibriert.
- **🔕/🔔/🔊** oben rechts schaltet den **Signalton** für das gewählte Digitalsignal um: 🔔 = kurzer Zweiklang nach 0→1→0 bzw. 1→0→1, 🔊 = Dauerton, solange das Signal 1 ist (wie ein Durchgangsprüfer) – der Monteur hört, dass das Signal richtig ankommt, ohne auf das Display zu sehen. Die Wahl merkt sich der Browser.
- **Prüfer** ist der **Anmeldename** im Webserver (Benutzer im Konfigurationsprogramm anlegen, siehe [HTTPS und Anmeldung](Webserver-Diagramme-im-Browser#https-und-anmeldung)); er steht in Liste, Ergebnis und Protokoll. Ohne Anmeldung wird „Web (Zugriffscode)“ bzw. „Web (IP-Adresse)“ eingetragen – dann kann jeder im Netz den Status ändern, daher Benutzer anlegen. Benutzer mit dem Recht **lesen** sehen Liste, Matrix, Werte, Fotos und das Protokoll, können aber nichts ändern (keine Statusknöpfe, Bemerkungen, Messpunkte oder Fotos).
- **📷 Foto** nimmt mit der Kamera ein Foto zum gewählten Signal auf, **🖼 Bild wählen** nimmt eines aus der Galerie. Das Bild wird auf dem Gerät auf höchstens 1600 Pixel verkleinert (spart Datenvolumen) und im Fotoordner des Prüfstands am PC gespeichert; die Vorschaubilder erscheinen unter dem Bemerkungsfeld (Antippen: groß, **×**: entfernen). Der Prüfstand muss am PC gespeichert sein.
- **✋ Ausgang setzen** (rot umrandet, unter dem Wert eines Digital- oder Analogausgangs): erscheint nur mit Schreibrecht und wenn am PC **Ausgänge schreiben** eingeschaltet ist (siehe [Ausgänge setzen](#ausgänge-setzen)). Digitalausgang: **1** / **0**; Analogausgang: Wert in der Prozessgröße (z. B. *25* bar) und **Schreiben**; beim Override zusätzlich **Aufheben**. Vor dem Schreiben fragt das Gerät nach; geschrieben wird am PC auf dem dort gewählten Weg (direkt oder über Override), im Ereignisprotokoll mit dem Anmeldenamen. Gesetzte Ausgänge zeigen ✋ vor dem Wert.
- **PDF** oben rechts öffnet das Abnahmeprotokoll auf dem Gerät.
- Die Änderungen übernimmt das IO-Check-Fenster am PC und speichert sie; es muss dafür geöffnet bleiben.

## Abnahmeprotokoll (PDF)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/iocheck_protokoll.png" style="width:70.0%" alt="images/iocheck_protokoll.png" />
<figcaption>Erste Seite eines Abnahmeprotokolls.</figcaption>
</figure>

**Protokoll (PDF) …** erzeugt das Abnahmeprotokoll und öffnet es. Über den Pfeil am Knopf lässt sich **Querformat** wählen (A4 quer, mehr Platz für Symbol, Kommentar und Bemerkung) und **Fotos anhängen** ab- oder einschalten (Vorgabe: an); beide Einstellungen werden gemerkt und gelten auch für **PDF** auf der Mobilseite.

- Kopf: Projekt, Prüfstand, Steuerungen, Prüfzeitraum und Ergebnis (geprüft in %, OK, Fehler, übersprungen, offen); darüber Kundenlogo und Logo der Konfiguration.
- **Zusammenfassung** je Signalart, je Gruppe und je Ort, **Prüfer** mit Anzahl der geprüften Signale (PC-Benutzer bzw. Anmeldename im Webserver).
- **Fehler und offene Signale** – die Restpunkte.
- **Alle Signale** je Gruppe mit Adresse, Symbol, Kommentar, BMK, Typ, Status, Prüfdatum (ohne Uhrzeit), Prüfer und Bemerkung bzw. Messpunkten der Analogwerte. Kommentar und Bemerkung werden mehrzeilig gedruckt, andere zu lange Einträge gekürzt („…“).
- **Bestätigung:** Unterschriftsfelder für Prüfer und Abnahme (Auftraggeber).
- **Anhang: Fotos** (wenn eingeschaltet): alle Fotos fortlaufend nummeriert, zwei nebeneinander (quer: drei), darunter Signal, BMK, Status und Bemerkung; in der Spalte Bemerkung steht der Verweis („Foto 3“).

**Kurzbericht (PDF) …** (Pfeil am Knopf *Protokoll (PDF) …*) enthält nur die Zusammenfassung auf einer Seite – für den Stand der Inbetriebnahme zwischendurch: Kopf (Projekt, Prüfstand, Steuerungen, Prüfzeitraum) und **Fortschrittsbalken** gesamt, je Signalart, je Gruppe und je Ort. Jeder Balken zeigt die Anteile OK (grün), Fehler (rot), übersprungen (grau), wiederholen (orange) und offen (hell), rechts „geprüft/gesamt (%)“. Abschnitte ohne Einträge (z. B. keine Orte in der Liste) entfallen.

Aus Scan-Bereichen erscheinen nur bearbeitete Signale. Das Protokoll entsteht ohne Zusatzprogramm (wie die PDF-Berichte); Zeichen außerhalb des westeuropäischen Zeichensatzes erscheinen als „?“.

---

← [PDF-Berichte](PDF-Berichte) · [Steuertabelle (Werte schreiben)](Steuertabelle-Werte-schreiben) →
