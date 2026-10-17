# Webserver (Diagramme im Browser)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_tablet.png" class="align-center" style="width:90.0%" alt="images/web_tablet.png" />
<figcaption>Die Diagramme im Browser eines Tablets.</figcaption>
</figure>

Mit der Option **Webserver starten** (Reiter *Webserver & Headless*) stellt der Logger die Diagramme als Webseite bereit. Sie lässt sich mit jedem Browser im Netzwerk öffnen, z. B. mit einem Tablet oder Smartphone – auch im Headless-Betrieb.

- **Adresse:** `http://<IP-Adresse des Rechners>:<Port>/` (Standard-Port 8080). Die Adresse zeigt im Logger **Datei › Webserver-Adresse …**; beim Start steht sie außerdem im Log. Gegebenenfalls muss die Firewall den Port freigeben.
- **Zugriffscode:** Ist im Reiter ein Code eingetragen, wird die Seite mit `http://…:8080/?token=CODE` aufgerufen. Ohne Code kann jeder im Netzwerk zusehen; die Seite ist nur lesend, es gibt keine Steuerfunktion. Für Zugriffe aus dem Internet gehört der Server hinter einen Reverse-Proxy mit HTTPS.
- **Darstellung:** Die Seite zeigt je Seite (Tab) die Diagramme mit Chart.js, mit mehreren Y-Achsen, BOOL-Signalen als Treppenlinie und Status-LEDs der Steuerungen. Die Anzeige passt sich der Bildschirmgröße an.
- **Bedienung:** *Live* zeigt das letzte Zeitfenster; mit **◀ ▶** blättert man in der Zeit zurück (Verlauf), **Pause** hält die Anzeige an. Antippen eines Legendeneintrags hebt eine Kurve hervor, langes Drücken oder Doppelklick blendet sie aus.
- **Vollbild:** Der Knopf rechts über einem Diagramm (oder ein Doppelklick ins Diagramm) vergrößert es auf das ganze Fenster; die Kopfzeile mit Zeitfenster, **◀ ▶**, *Live* und *Pause* bleibt sichtbar und bedienbar. Wo der Browser es erlaubt, wird zusätzlich auf echtes Vollbild (ohne Adressleiste) umgeschaltet. Zurück zur normalen Darstellung: derselbe Knopf, Doppelklick, `Esc` oder die Zurück-Taste bzw. -Geste des Browsers. Im Vollbild werden mehr Punkte geladen (passend zur Breite).
- **Chart.js:** Die Bibliothek wird aus `web_static/chart.umd.js` ausgeliefert (die Installationsdatei enthält sie). Fehlt die Datei, lädt der Browser sie ersatzweise aus dem Internet (jsdelivr); im geschlossenen Netzwerk daher die Datei `chart.umd.js` (Chart.js 4) manuell in den Ordner `web_static` legen.

Der Server überträgt nur die sichtbaren Daten, auf die Bildschirmbreite reduziert (Minimum und Maximum je Abschnitt bleiben erhalten), und komprimiert sie.

---

← [Demo-Modus](Demo-Modus) · [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung) →
