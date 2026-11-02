# Headless-Betrieb (nur Aufzeichnung)

Ohne Oberfläche zeichnet der Logger nur auf: Lesen aus den Steuerungen, Formeln, CSV-Datei, Archivierung und – falls aktiviert – Webserver. Das spart Ressourcen und eignet sich für Dauerbetrieb, z. B. als Autostart-Programm auf einem Industrie-PC.

- **Einschalten:** Option *Headless-Modus* im Reiter *Webserver & Headless* der Konfiguration, oder Startparameter `--headless`. Mit `--gui` lässt sich trotz eingestelltem Headless-Modus die Oberfläche öffnen. Unter Linux ohne grafische Sitzung (systemd-Dienst, SSH) startet der Logger immer headless, auch wenn der Schalter aus ist.
- **Meldungen** (Verbindung, Fehler, Archivierung) stehen in der Logdatei `plc_logger.log` im Programm- bzw. Datenordner (rotierend, mehrere Dateien).
- **Beenden:** Mit `Strg+C` im Konsolenfenster bzw. durch das Signal SIGTERM (Dienst beenden, Windows: Fenster schließen) wird sauber beendet: Die CSV-Datei wird geschlossen und – bei gesetzter Option – archiviert.
- **Beenden im Konfigurationsprogramm:** **Datei › Headless-Logger anzeigen/beenden …** oder im Reiter *Webserver & Headless* **Laufende Logger …** listet die laufenden Headless-Logger (Projekt, Konfiguration, Startzeit, Rechner, Prozessnummer, Webserver). **Logger beenden** beendet den gewählten genauso sauber wie SIGTERM, innerhalb von etwa einer Sekunde – auch unter Windows und wenn der Logger ohne Konsole gestartet wurde. Dazu meldet sich jeder Headless-Logger im Ordner `laufend` des Datenordners an; angezeigt werden also die Logger, die mit demselben Datenordner laufen (gleicher Benutzer bzw. gleicher portabler Ordner). Ein Logger, der als Dienst unter einem anderen Benutzer läuft, erscheint hier nicht; startet ein Dienst den Logger automatisch neu, den Dienst selbst stoppen (z. B. `sudo systemctl stop <dienst>`).
- Die installierte Version enthält im Startmenü die Verknüpfung *PLC Datenlogger (Headless, nur Aufzeichnung)*.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/headless_beenden.png" style="width:95.0%" alt="images/headless_beenden.png" />
<figcaption>Laufende Headless-Logger im Konfigurationsprogramm.</figcaption>
</figure>

---

← [OPC-UA-Server](OPC-UA-Server) · [Datenbank-Aufzeichnung](Datenbank-Aufzeichnung) →
