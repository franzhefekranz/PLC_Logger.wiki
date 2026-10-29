# Logger (`plc_logger.py`)

## Bedienelemente

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/logger_hauptfenster.png" class="align-center" style="width:90.0%" alt="images/logger_hauptfenster.png" />
<figcaption>Das Hauptfenster des Loggers mit Werkzeugleiste, Diagrammen, Wertetabelle und Statusleiste.</figcaption>
</figure>

Werkzeugleiste (oben):

| Element                   | Funktion                                                                                                                                                              |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **▶ Start / ■ Stop**      | Startet bzw. beendet Aufzeichnung und CSV-Logging.                                                                                                                    |
| **Online / Offline**      | Schaltet zwischen fortlaufender Anzeige und Rückblick um.                                                                                                             |
| **CSV laden**             | Öffnet eine gespeicherte CSV-Datei zur Ansicht (Offline-Modus).                                                                                                       |
| **Konfiguration**         | Startet das Konfigurationsprogramm.                                                                                                                                   |
| **Werteanzeige**          | Blendet die Wertetabelle (rechts) ein oder aus.                                                                                                                       |
| **Balken**                | Blendet die schmalen Balken neben den Diagrammen ein oder aus.                                                                                                        |
| **Y-Auto**                | Aktiv: alle Y-Achsen werden automatisch skaliert und überschreiben feste Bereiche. Inaktiv: Es gelten die Einstellungen der Konfiguration.                            |
| **Bool im Diagramm**      | Zeichnet BOOL-Variablen zusätzlich als gefüllte Treppenlinie im Diagramm (abhängig von der Y-Achse). Standard: aus, BOOLs erscheinen nur als Streifen in der Legende. |
| **Lineale zurücksetzen**  | Setzt die beiden Lineale (Offline) auf ein Drittel und zwei Drittel des sichtbaren Zeitbereichs.                                                                      |
| **Demo**                  | Simulierte Werte statt SPS (siehe [Demo-Modus](Demo-Modus)).                                                                                                         |
| **Zoom-Rechteck**         | Aktiv: Mit der linken Maustaste einen Bereich aufziehen; Zeit und Werte dieses Diagramms werden darauf vergrößert (siehe [Zoomen und Zeitachsen](#zoomen)).           |
| **Zeitachsen angleichen** | Alle Diagramme zeigen wieder den Zeitausschnitt des zuletzt bedienten Diagramms.                                                                                      |
| **Zoom zurücksetzen**     | Y-Achsen wieder wie konfiguriert skalieren und die Zeitachsen angleichen.                                                                                             |
| **Screenshot**            | Öffnet eine Liste der Diagramme; das gewählte Diagramm wird als PNG oder SVG gespeichert (siehe [Screenshots von Diagrammen](#screenshots-von-diagrammen)).                          |
| **Fenster \[s\]**         | Breite des sichtbaren Zeitfensters in Sekunden (1 bis 604800).                                                                                                        |

Am unteren Fensterrand befindet sich die **Zeit-Scrollleiste** (nur im Offline-Modus aktiv). Die Statuszeile zeigt Verbindungsmeldungen und den Pfad der gespeicherten CSV-Datei.

Das Menü **Ansicht** enthält die Anordnung der Diagramme, eine Liste zum Ein- und Ausblenden einzelner Diagramme sowie die Schalter für Werteanzeige und Balken.

## Aufzeichnung starten und beenden

1.  **▶ Start** drücken. Der Logger lädt die Konfiguration neu, baut die Diagramme auf und verbindet sich mit den Steuerungen.
2.  Jede Steuerung wird in ihrem eigenen Intervall gelesen. Die Messwerte werden zu Zeilen zusammengeführt und in die CSV-Datei geschrieben.
3.  **■ Stop** beendet die Aufzeichnung und schließt die Datei. Beim Beenden des Programms wird automatisch gestoppt und – bei gesetzter Option – die aktuelle CSV-Datei archiviert (siehe [Dateigröße begrenzen und archivieren](CSV-Dateien#dateigröße-begrenzen-und-archivieren)).

Bei Verbindungsverlust versucht der Logger selbstständig, die Verbindung wiederherzustellen, und meldet dies in der Statuszeile. Während der Pause entstehen Lücken in den Daten – nur bei den Variablen der betroffenen Steuerung, die übrigen laufen weiter.

Das Lesen, die Berechnung der Formeln und das Schreiben der CSV-Datei laufen in eigenen Threads, getrennt von der Oberfläche. Die Anzeige holt sich nur etwa zehnmal pro Sekunde einen Ausschnitt der Daten und zeichnet unsichtbare Kurven nicht neu; dadurch bleibt die Bedienung auch bei vielen Variablen flüssig.

Menü **Datei** des Loggers: **Config laden …** (`Strg+O`, Dateidialog für eine beliebig benannte Konfigurationsdatei), **Konfiguration neu laden** (`F5`), **Konfig-Editor**, **CSV laden**, **Webserver-Adresse …** und **Beenden**. Der Fenstertitel zeigt den Projektnamen und die Konfigurationsdatei.

## Status-LEDs der Verbindungen

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/status_leds.png" class="align-center" style="width:70.0%" alt="images/status_leds.png" />
<figcaption>Status-LEDs in der Statusleiste: grün, gelb, rot, grau.</figcaption>
</figure>

In der Statusleiste zeigt für jede Steuerung eine **LED** mit ihrem Namen den Verbindungszustand:

| Farbe | Bedeutung                                                        |
|-------|------------------------------------------------------------------|
| grau  | Steuerung nicht aktiv (abgeschaltet oder Aufzeichnung gestoppt). |
| gelb  | Verbindung wird aufgebaut.                                       |
| grün  | Verbindung steht, es wird gelesen.                               |
| rot   | Verbindungs- oder Lesefehler; der Logger versucht es erneut.     |

Der Tooltip der LED zeigt die Statusmeldung (bei Fehlern den Fehlertext) und die Zykluszeit der letzten Leseanfrage. Im Webserver erscheinen dieselben LEDs.

## Online-Modus

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/logger_online.png" class="align-center" style="width:90.0%" alt="images/logger_online.png" />
<figcaption>Online-Modus: fortlaufende Anzeige der letzten Sekunden.</figcaption>
</figure>

Im Online-Modus läuft die Zeitachse mit den neuesten Daten mit. Es werden immer die letzten *N* Sekunden angezeigt (Einstellung **Fenster \[s\]**). Die Wertetabelle zeigt in der Spalte *Aktuell* den jeweils letzten Messwert. Die Aufzeichnung läuft unabhängig von der Anzeige weiter.

**Werte am Mauszeiger:** Steht die Maus über einem Diagramm, erscheint eine gestrichelte senkrechte Linie am nächstgelegenen Messpunkt. Ein Kästchen daneben zeigt dessen Uhrzeit und die Werte aller eingeblendeten Variablen dieses Diagramms (auch der BOOL-Variablen); Punkte markieren die Werte auf den Kurven. Bleibt die Maus stehen, laufen Linie und Werte mit den neuen Messungen mit. Verlässt die Maus das Diagramm, verschwindet die Anzeige. Abschalten: **Ansicht › Werte am Mauszeiger (online)** (die Einstellung bleibt gespeichert). Im Offline-Modus übernehmen die Lineale diese Aufgabe.

**Zoomen mit der Maus:** Auch online lässt sich die Zeitachse eines Diagramms mit dem **Mausrad** (bzw. Ziehen mit der rechten Maustaste) zoomen; die neue Breite gilt nur für dieses Diagramm, das rechte Ende folgt weiter den neuesten Werten. Mehr dazu unter [Zoomen und Zeitachsen](#zoomen).

<div id="zoomen">

**Zoomen und Zeitachsen** (online und offline):

</div>

- **Mausrad**, Ziehen mit der Maus und das Zoom-Rechteck wirken nur auf das **Diagramm unter dem Mauszeiger**. So kann jedes Diagramm einen anderen Zeitausschnitt zeigen, z. B. oben eine Stunde, darunter wenige Sekunden.
- **Zoom-Rechteck** (Werkzeugleiste, umschaltbar): Mit der linken Maustaste einen Bereich aufziehen – Zeitachse und alle Y-Achsen des Diagramms werden darauf vergrößert. Ist es aus, verschiebt die linke Maustaste die Zeitachse.
- **Zeitachsen angleichen:** Alle Diagramme übernehmen den Ausschnitt des zuletzt bedienten Diagramms. Eine neue Eingabe bei **Fenster \[s\]** gleicht ebenfalls an.
- **Zoom zurücksetzen:** Y-Achsen wieder wie konfiguriert (bzw. *Y-Auto*) und Zeitachsen angleichen.
- **Fenster \[s\]** und die Scrollleiste zeigen den Ausschnitt des zuletzt bedienten Diagramms. Die Scrollleiste verschiebt alle Diagramme gemeinsam; jedes behält seine Breite.

## Offline-Modus

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/logger_offline.png" class="align-center" style="width:90.0%" alt="images/logger_offline.png" />
<figcaption>Offline-Modus: Rückblick mit Scrollleiste.</figcaption>
</figure>

Im Offline-Modus wird die Anzeige eingefroren, und Sie können in der Zeit zurückblättern:

- **Zeit-Scrollleiste** unten: durch die aufgezeichneten Daten blättern.
- **Maus:** Im Diagramm mit gedrückter Maustaste ziehen, um die Zeitachse zu verschieben, und mit dem Mausrad zoomen – jeweils nur in diesem Diagramm (siehe [Zoomen und Zeitachsen](#zoomen)). Scrollleiste und *Fenster \[s\]* folgen automatisch.
- **Fenster \[s\]:** Breite des sichtbaren Zeitbereichs.

<div class="note">

<div class="title">

Note

</div>

Beim Wechsel in den Offline-Modus wird eine Momentaufnahme aller bis dahin gemessenen Daten erstellt. Läuft die Aufzeichnung weiter, erscheinen neuere Daten erst, wenn Sie erneut von *Online* auf *Offline* umschalten.

</div>

Der Speicher im Programm ist auf etwa 300 000 Messpunkte begrenzt; ältere Punkte werden dann aus der Anzeige entfernt. Die CSV-Datei enthält immer alle Daten.

## Lineale (Offline)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/logger_lineale.png" class="align-center" style="width:90.0%" alt="images/logger_lineale.png" />
<figcaption>Zwei Lineale mit Zeit- und Differenzanzeige.</figcaption>
</figure>

Im Offline-Modus erscheinen in allen Diagrammen zwei senkrechte Lineale: **L1** (gelb) und **L2** (cyan). Beide lassen sich mit der Maus verschieben und sind über alle Diagramme hinweg synchron.

Die Wertetabelle zeigt dann:

| Spalte      | Inhalt                                   |
|-------------|------------------------------------------|
| Lineal 1    | Wert jeder Variable am Zeitpunkt von L1. |
| Lineal 2    | Wert jeder Variable am Zeitpunkt von L2. |
| Δ (L2 − L1) | Differenz der beiden Werte.              |

Über der Tabelle werden die Zeitpunkte von L1 und L2 sowie die Zeitdifferenz **Δt** in Sekunden angezeigt. Verwendet wird jeweils der zeitlich nächste Messwert (ohne Interpolation).

## Trigger-Marken an der Zeitachse

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/trigger_marken.png" class="align-center" style="width:90.0%" alt="images/trigger_marken.png" />
<figcaption>Trigger-Marken: Alarm (rot), Warnung (orange), Aufnahme per Trigger (grün), Notiz (grau).</figcaption>
</figure>

Ereignisse aus dem Ereignisprotokoll erscheinen in allen Diagrammen als **senkrechte gestrichelte Linie** mit einem Kurztext unten an der Zeitachse (▲ Name des Triggers): rot = *Alarm*, orange = *Warnung*, blau = *Info*, grün = Beginn einer [Aufzeichnung per Trigger](Aufzeichnung-per-Trigger-Vor--und-Nachlauf), grau = Notiz. Der Tooltip zeigt Zeit, Text sowie Gehen- und Quittierzeit. Die Marken gibt es online und offline, auch beim Anzeigen einer geladenen CSV-Datei oder eines Datenbank-Zeitraums (aus dem Ereignisprotokoll der Konfiguration). Bei sehr vielen Ereignissen im sichtbaren Bereich werden höchstens 150 gezeigt. Abschalten: **Ansicht › Trigger-Marken an der Zeitachse**.

## Seiten, Diagramme und Anordnung

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/anordnung_raster.png" class="align-center" style="width:90.0%" alt="images/anordnung_raster.png" />
<figcaption>Diagramme einer Seite als Raster (Grid) angeordnet.</figcaption>
</figure>

Die Diagramme liegen auf **Seiten**. Eine Seite ist ein Dock-Fenster bzw. ein Tab und kann **mehrere Diagramme** enthalten:

- Ohne Seitenangaben in der Konfiguration liegen alle Diagramme auf einer gemeinsamen Seite *Diagramme*. Im Modus *Tabs* erhält dann jedes Diagramm einen eigenen Tab.
- Mit dem Feld **Seite (Tab)** in der Konfiguration bestimmen Sie selbst, welche Diagramme zusammen auf einer Seite liegen (gleicher Seitenname = gleiche Seite). So können Sie z. B. die Tabs *Prozess* und *Alarme* mit je mehreren Diagrammen bilden.

**Mindesthöhe und Scrollleiste:** Jedes Diagramm hat eine Mindesthöhe. Passen nicht alle Diagramme einer Seite ins Fenster, erscheint an der Seite eine Scrollleiste. Im Modus *Nebeneinander* gilt entsprechend eine Mindestbreite mit waagerechter Scrollleiste.

**Anordnung der Seiten** (Menü **Ansicht › Anordnung**):

| Modus         | Wirkung                                                                                |
|---------------|----------------------------------------------------------------------------------------|
| Untereinander | Seiten liegen übereinander; die Diagramme einer Seite stehen untereinander.            |
| Nebeneinander | Seiten liegen nebeneinander; die Diagramme einer Seite stehen ebenfalls nebeneinander. |
| Tabs          | Jede Seite ist ein Tab; die Diagramme einer Seite stehen untereinander.                |

**Anordnung der Diagramme auf einer Seite** (Menü **Ansicht › Diagramme auf der Seite**): *Automatisch* richtet sich nach der Anordnung der Seiten; *Untereinander* und *Nebeneinander* erzwingen eine Spalte bzw. eine Zeile; **Raster (Grid)** legt die Diagramme in Zeilen und Spalten. Die Spaltenzahl stellt **Ansicht › Raster-Spalten** ein (*Automatisch* wählt etwa die Wurzel der Diagrammzahl, bei sechs Diagrammen also drei Spalten). Ein letztes einzelnes Diagramm füllt die Restzeile. Die Voreinstellung steht in der Konfiguration (Reiter *Anzeige*).

Per **Drag & Drop** lässt sich die Anordnung weiter anpassen:

- **Seiten:** An der Titelleiste einer Seite anfassen und an den Rand einer anderen Seite ziehen (daneben bzw. darüber) oder auf deren Mitte ziehen (als Tab). Ein Doppelklick auf die Titelleiste löst die Seite als frei schwebendes Fenster.
- **Diagramme innerhalb einer Seite:** Die Titelzeile eines Diagramms (fett, über dem Diagramm) fassen und auf die Titelzeile eines anderen Diagramms derselben Seite ziehen. Das Diagramm wird an dieser Position eingefügt.

Seiten lassen sich über **Ansicht › Seiten / Diagramme** aus- und wieder einblenden. Die per Drag & Drop angepasste Anordnung der Seiten bleibt bei erneutem Start innerhalb derselben Programmsitzung erhalten, solange die Seitennamen und der Modus gleich bleiben. Nach einem Programmneustart gilt wieder die Standard-Anordnung.

Alle Diagramme teilen sich dieselbe Zeitachse.

## Legende mit Livewerten

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/legende.png" class="align-center" style="width:90.0%" alt="images/legende.png" />
<figcaption>Legende mit Livewerten; eine Kurve ist hervorgehoben, eine ausgeblendet.</figcaption>
</figure>

Die Legende in jedem Diagramm zeigt hinter dem Namen jeder Variable den **aktuellen Wert** in der Farbe der Variable, z. B. `Temperatur: 51.234`. Online ist das der letzte Messwert, offline der Wert am Lineal 1.

**Kurve hervorheben:** Ein **Linksklick** auf den Namen (oder das Muster) einer Kurve in der Legende hebt sie hervor: Die Kurve wird dicker gezeichnet und liegt im Vordergrund, der Name erscheint **fett**, alle übrigen Kurven des Diagramms werden abgeblendet. Ein erneuter Klick auf denselben Namen hebt die Hervorhebung wieder auf; ein Klick auf einen anderen Namen verschiebt sie.

**Kurve aus- und einblenden:** Rechtsklick auf den Namen einer Kurve in der Legende öffnet ein Menü mit *Kurve ausblenden* bzw. *Kurve einblenden* sowie *Alle Kurven dieses Diagramms einblenden*. Ausgeblendete Kurven erscheinen in der Legende grau mit dem Zusatz *(aus)*. Das Häkchen in der Wertetabelle bleibt damit synchron. Die Auswahl bleibt beim Wechseln der Anordnung erhalten.

## Screenshots von Diagrammen

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/screenshot_menue.png" class="align-center" style="width:70.0%" alt="images/screenshot_menue.png" />
<figcaption>Menü „Screenshot“ mit Auswahl des Diagramms und heller Hintergrund.</figcaption>
</figure>

Einzelne Diagramme lassen sich als Bild speichern:

1.  In der Werkzeugleiste auf **Screenshot** klicken (oder im Menü **Screenshot**) und das gewünschte Diagramm auswählen.
2.  Im Speichern-Dialog Dateinamen und Format wählen: **PNG** (Pixelbild) oder **SVG** (Vektorgrafik). Das Format ergibt sich aus der Dateiendung bzw. dem gewählten Dateityp.

Der Screenshot enthält das Diagramm genau so, wie es angezeigt wird: Kurven, alle Y-Achsen, Legende, Balken und im Offline-Modus auch die Lineale. PNG-Dateien werden mit doppelter Auflösung erzeugt. Die **SVG-Datei** wird aus den Messdaten selbst gezeichnet (Achsen mit Teilung, Raster, Zeitachse, Kurven, BOOL-Verläufe, Lineale mit Beschriftung und Legende mit Werten) und lässt sich verlustfrei skalieren und z. B. in Inkscape oder Office-Programmen weiter bearbeiten. Liegt das Diagramm in einem verdeckten Tab, wird es dafür automatisch in den Vordergrund geholt.

Für Berichte und Ausdrucke lässt sich im Menü **Screenshot** die Option **Heller Hintergrund (für Berichte/Druck)** einschalten. Der Screenshot wird dann mit weißem Hintergrund und dunkler Schrift gespeichert; Lineale werden dafür in dunkleren Farben gezeichnet. Die Bildschirmanzeige selbst bleibt unverändert. Die Einstellung gilt für die laufende Programmsitzung.

## Wertetabelle (Werteanzeige)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/wertetabelle.png" class="align-center" style="width:90.0%" alt="images/wertetabelle.png" />
<figcaption>Wertetabelle mit Aktualwerten (online) bzw. Linealwerten (offline).</figcaption>
</figure>

Die Tabelle am rechten Rand listet alle Variablen, bei denen in der Konfiguration *Werteanzeige* aktiviert ist.

- Der Name wird in der Variablenfarbe dargestellt. Ein Mauszeiger über dem Namen zeigt die Adresse (bei berechneten Variablen die Formel).
- Mit dem **Häkchen** vor dem Namen blenden Sie die Kurve der Variable im Diagramm aus oder ein (alternativ per Rechtsklick in der Legende).
- Die Spalten wechseln je nach Modus (*Aktuell* online, *Lineal 1 / Lineal 2 / Δ* offline).
- Offline zeigt die Tabelle zusätzlich die **Kennwerte zwischen den Linealen**: *Minimum*, *Maximum*, *Mittelwert* und *Std.-Abw.* (Standardabweichung der Stichprobe, wie `STABW` in Excel). Berücksichtigt werden alle Messpunkte vom Messpunkt an Lineal 1 bis zum Messpunkt an Lineal 2 (einschließlich); fehlende Werte werden übergangen. Bei BOOL-Variablen ist der Mittelwert der Anteil der Zeit, in der das Signal an war (0,25 = 25 %). Die Werte folgen jedem Verschieben der Lineale.

## Y-Achsen und Skalierung

- Jede Y-Achse ist in der Farbe ihrer ersten Variable beschriftet.
- Achsen mit **Auto-Skalierung** passen sich an die im Zeitfenster sichtbaren Daten an. Achsen mit festen Grenzen behalten ihren Bereich.
- Der Schalter **Y-Auto** in der Werkzeugleiste überschreibt vorübergehend alle festen Bereiche. Wird er wieder ausgeschaltet, gelten die Einstellungen der Konfiguration.

## Balken für Aktualwerte

Neben jedem Diagramm zeigt je Variable ein schmaler Balken den aktuellen Wert (Breite einstellbar: Konfiguration › Anzeige › *Balkenbreite*). Die Skalierung entspricht der Y-Achse der Variable. Im Offline-Modus zeigen die Balken die Werte am Lineal 1. Fahren Sie mit der Maus über die Balken, um Namen und Werte als Tooltip zu sehen.

## BOOL-Variablen

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/bool_signale.png" class="align-center" style="width:90.0%" alt="images/bool_signale.png" />
<figcaption>BOOL-Signale: Linie bei 0, nach oben gehender Streifen bei 1, neben den Legendenzeilen.</figcaption>
</figure>

Boolesche Variablen werden unabhängig von den Y-Achsen dargestellt:

- **In der Legende** stehen Name und Wert wie bei den analogen Kurven untereinander. Neben jedem BOOL-Eintrag, in der Höhe seiner Legendenzeile, läuft über die **Breite des Diagramms** wie bei einem digitalen Signal eine **Linie** auf der Grundlinie (Wert 0) bzw. ein **nach oben gehender Streifen** (Wert 1) in der Variablenfarbe. Wie eine Kurve deckt sie den dargestellten Zeitbereich ab (online die letzten *N* Sekunden, offline den sichtbaren Ausschnitt). So lassen sich mehrere BOOL-Variablen auf einen Blick vergleichen, ohne das Diagramm zu verdecken.
- **Als Kurve** werden BOOLs standardmäßig nicht gezeichnet (sie hängen sonst an einer Y-Achse). Mit **Bool im Diagramm** in der Werkzeugleiste erscheinen sie zusätzlich als transparent gefüllte Treppenlinie.
- **In der Wertetabelle** ist die Zelle bei Wert 1 in der Variablenfarbe **gefüllt**, bei Wert 0 leer.

Ausgeblendete BOOLs (Rechtsklick in der Legende) und hervorgehobene BOOLs (Linksklick) werden abgeblendet bzw. mit dickerem Streifen gezeichnet. Der SVG-Export und der Webserver (dort steht der Name in der Zeile des Streifens) zeigen die BOOL-Signale ebenso.

---

← [Übernahme von Konfigurationen der Einzelprogramme](Übernahme-von-Konfigurationen-der-Einzelprogramme) · [Demo-Modus](Demo-Modus) →
