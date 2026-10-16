# Headless-Betrieb (nur Aufzeichnung)

Ohne Oberfläche zeichnet der Logger nur auf: Lesen aus den Steuerungen, Formeln, CSV-Datei, Archivierung und – falls aktiviert – Webserver. Das spart Ressourcen und eignet sich für Dauerbetrieb, z. B. als Autostart-Programm auf einem Industrie-PC.

- **Einschalten:** Option *Headless-Modus* im Reiter *Webserver & Headless* der Konfiguration, oder Startparameter `--headless`. Mit `--gui` lässt sich trotz eingestelltem Headless-Modus die Oberfläche öffnen.
- **Meldungen** (Verbindung, Fehler, Archivierung) stehen in der Logdatei `plc_logger.log` im Programm- bzw. Datenordner (rotierend, mehrere Dateien).
- **Beenden:** Mit `Strg+C` im Konsolenfenster bzw. durch das Signal SIGTERM (Dienst beenden, Windows: Fenster schließen) wird sauber beendet: Die CSV-Datei wird geschlossen und – bei gesetzter Option – archiviert.
- Die installierte Version enthält im Startmenü die Verknüpfung *PLC Datenlogger (Headless, nur Aufzeichnung)*.

---

← [Webserver (Diagramme im Browser)](Webserver-Diagramme-im-Browser) · [Datenbank (SQLite, MariaDB, TimescaleDB)](Datenbank-SQLite-MariaDB-TimescaleDB) →
