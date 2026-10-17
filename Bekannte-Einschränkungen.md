# Bekannte Einschränkungen

- Ein Block gehört zu genau einer Steuerung; Formeln können aber Variablen verschiedener Steuerungen (auch verschiedener Treiber) verknüpfen – es zählt der jeweils letzte Wert. Die Messzeitpunkte der Steuerungen sind nicht synchron.
- Nur lesender Zugriff; der Logger schreibt nichts in die Steuerungen.
- `opcua`: gelesen wird zyklisch (kein Abonnement); Strukturen und Texte sind nicht aufzeichenbar.
- `s5as511`: langsam (9600 Baud); nur lesend; Datenbaustein-Adressen werden beim Verbinden ermittelt.
- `slmp`, `kvhostlink`, `toyopuc`, `s5as511` wurden gegen Protokoll-Simulatoren getestet; vor dem Produktiveinsatz an der realen Steuerung mit **Verbindung testen** prüfen.
- `s7`: nur nicht optimierte Bausteine; Namen nur über DB-Quellen.
- `tia`: inoffizielle Bibliothek; Funktion hängt von Firmware und Schutzeinstellungen der CPU ab.
- Aufgezeichnet werden Zahlen und `BOOL`; Strings und ganze Strukturen nicht (deren Glieder aber schon).
- Ein Block hat höchstens 1000 Elemente und genau ein Format. Ist ein Teil des Bereichs nicht lesbar, schlägt der gesamte Block fehl.
- Eigene Treiber laufen mit den Rechten des Programms; nur Treiber aus vertrauenswürdiger Quelle in den Treiber-Ordner legen.
- Der Webserver ist nur lesend und ohne Verschlüsselung (HTTP).
- Berechnete Variablen kennen nur Werte der aktuellen Messung (außer `ddt`, `integ` und `avg`); beim Laden einer CSV-Datei werden sie aus der Datei übernommen.
- Diagramme lassen sich per Drag & Drop nur innerhalb ihrer Seite umordnen.
- Die minimale Abtastzeit hängt von der Kommunikation mit der Steuerung ab; bei vielen Variablen kann das eingestellte Intervall nicht eingehalten werden.
- Der Demo-Schalter und die Fensteranordnung werden nicht in der Konfigurationsdatei gespeichert.

---

← [Fehlersuche](Fehlersuche) · [Lizenz](Lizenz) →
