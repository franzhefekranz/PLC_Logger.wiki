# Demo-Modus

Der Demo-Modus erzeugt simulierte Werte, ohne dass eine SPS verbunden sein muss:

1.  In der Werkzeugleiste **Demo** aktivieren.
2.  **▶ Start** drücken.

Die Variablen aus Ihrer Konfiguration werden dabei mit Testsignalen versorgt (REAL: Sinus mit Rauschen, BOOL: Rechteck, Ganzzahlen: Sägezahn). Ist noch nichts konfiguriert, legt der Demo-Modus zwei Beispiel-Diagramme mit mehreren Y-Achsen und einem BOOL-Signal an. Der Schalter ist während der Aufzeichnung gesperrt; seine Stellung wird beim Beenden in der Konfigurationsdatei gespeichert (Abschnitt `fenster`) und beim nächsten Start übernommen – der Headless-Betrieb richtet sich nur nach `--demo`. Die Demo-Daten werden als `demo_JJJJMMTT_HHMMSS.csv` abgelegt.

---

← [Logger (`plc_logger.py`)](Logger) · [Webserver (Diagramme im Browser)](Webserver-Diagramme-im-Browser) →
