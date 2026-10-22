# Webserver (Diagramme im Browser)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_tablet.png" class="align-center" style="width:90.0%" alt="images/web_tablet.png" />
<figcaption>Die Diagramme im Browser eines Tablets.</figcaption>
</figure>

Mit der Option **Webserver starten** (Reiter *Webserver & Headless*) stellt der Logger die Diagramme als Webseite bereit. Sie lässt sich mit jedem Browser im Netzwerk öffnen, z. B. mit einem Tablet oder Smartphone – auch im Headless-Betrieb.

- **Adresse:** `http://<IP-Adresse des Rechners>:<Port>/` (Standard-Port 8080). Die Adresse zeigt im Logger **Datei › Webserver-Adresse …** – zusammen mit einem **QR-Code**: mit der Kamera des Smartphones scannen statt abtippen (mit Zugriffscode, sofern keine Anmeldung eingerichtet ist). Beim Start steht die Adresse außerdem im Log. Gegebenenfalls muss die Firewall den Port freigeben.
- **Zugriffscode:** Ist im Reiter ein Code eingetragen, wird die Seite mit `http://…:8080/?token=CODE` aufgerufen. Ohne Code und ohne Anmeldung kann jeder im Netzwerk zusehen; die Seite ist nur lesend, es gibt keine Steuerfunktion.
- **HTTPS und Anmeldung:** siehe unten.
- **Prozessbild:** Kacheln mit Werten, Zeigern und Lampen unter `/prozess`, siehe [Prozessbild](#prozessbild).
- **Logos:** Kundenlogo und Logo der Konfiguration (Reiter *Anzeige*) stehen in der Kopfzeile der Seiten (Diagramme, Prozessbild, Anmeldung); leere Felder = kein Logo.
- **Sprache:** Die Seiten (Diagramme, Anmeldung, Prozessbild, IO-Check) erscheinen in der Sprache, die im Programm eingestellt ist (Menü *Sprache*), z. B. Englisch.
- **Darstellung:** Die Seite zeigt je Seite (Tab) die Diagramme mit Chart.js, mit mehreren Y-Achsen, BOOL-Signalen als Treppenlinie und Status-LEDs der Steuerungen. Die Anzeige passt sich der Bildschirmgröße an.
- **Bedienung:** *Live* zeigt das letzte Zeitfenster; mit **◀ ▶** blättert man in der Zeit zurück (Verlauf), **Pause** hält die Anzeige an. Antippen eines Legendeneintrags hebt eine Kurve hervor, langes Drücken oder Doppelklick blendet sie aus.
- **Vollbild:** Der Knopf rechts über einem Diagramm (oder ein Doppelklick ins Diagramm) vergrößert es auf das ganze Fenster; die Kopfzeile mit Zeitfenster, **◀ ▶**, *Live* und *Pause* bleibt sichtbar und bedienbar. Wo der Browser es erlaubt, wird zusätzlich auf echtes Vollbild (ohne Adressleiste) umgeschaltet. Zurück zur normalen Darstellung: derselbe Knopf, Doppelklick, `Esc` oder die Zurück-Taste bzw. -Geste des Browsers. Im Vollbild werden mehr Punkte geladen (passend zur Breite).
- **Chart.js:** Die Bibliothek wird aus `web_static/chart.umd.js` ausgeliefert (die Installationsdatei enthält sie). Fehlt die Datei, lädt der Browser sie ersatzweise aus dem Internet (jsdelivr); im geschlossenen Netzwerk daher die Datei `chart.umd.js` (Chart.js 4) manuell in den Ordner `web_static` legen.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/webserver_qr.png" class="align-center" style="width:70.0%" alt="images/webserver_qr.png" />
<figcaption>Datei › Webserver-Adresse …: Adresse mit QR-Code zum Scannen.</figcaption>
</figure>

Der Server überträgt nur die sichtbaren Daten, auf die Bildschirmbreite reduziert (Minimum und Maximum je Abschnitt bleiben erhalten), und komprimiert sie.

## HTTPS und Anmeldung

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_anmeldung.png" class="align-center" style="width:45.0%" alt="images/web_anmeldung.png" />
<figcaption>Anmeldeseite des Webservers (Smartphone).</figcaption>
</figure>

**HTTPS** (Reiter *Webserver & Headless*, *HTTPS (verschlüsselt)*): Die Seite ist dann unter `https://<IP>:<Port>/` erreichbar. Ohne eigenes Zertifikat erzeugt der Logger beim ersten Start ein **selbstsigniertes** (RSA 2048, zehn Jahre gültig, für Rechnername, IP-Adresse und `localhost`; Ordner `web_tls` im Datenordner). Der Browser warnt beim ersten Aufruf, weil er den Aussteller nicht kennt: Fingerabdruck vergleichen und die Ausnahme bestätigen. Den **SHA-256-Fingerabdruck** zeigt **Datei › Webserver-Adresse …** (im Headless-Betrieb steht er in der Logdatei). Mit einem Zertifikat der Firmen-CA (PEM-Dateien für Zertifikat und Schlüssel eintragen) entfällt die Warnung. Benötigt das Paket `cryptography` (in der Installation enthalten).

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_benutzer.png" class="align-center" style="width:60.0%" alt="images/web_benutzer.png" />
<figcaption>Benutzer des Webservers anlegen (Konfigurationsprogramm, Reiter Webserver &amp; headless).</figcaption>
</figure>

**Anmeldung:** Mit **Benutzer …** Benutzer anlegen (Name und Passwort, mindestens 8 Zeichen); gespeichert wird nur ein Hash des Passworts (PBKDF2-SHA256), nicht das Passwort selbst. Ist mindestens ein Benutzer eingetragen, zeigt der Browser zuerst eine Anmeldeseite; die Anmeldung gilt 12 Stunden bzw. bis **⎋ Abmelden** (rechts oben auf der Seite). Nach fünf Fehlversuchen ist die Adresse eine Minute gesperrt. Ein zusätzlich eingetragener Zugriffscode erlaubt weiterhin den Zugriff ohne Anmeldung (`?token=CODE`, z. B. für ein fest installiertes Anzeigegerät).

<div class="note">

<div class="title">

Note

</div>

Ohne HTTPS werden Passwörter und Messwerte unverschlüsselt übertragen. Anmeldung deshalb zusammen mit HTTPS verwenden. Für Zugriffe aus dem Internet gehört der Server zusätzlich hinter ein VPN oder einen Reverse-Proxy.

</div>

## Prozessbild

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/prozessbild.png" class="align-center" style="width:95.0%" alt="images/prozessbild.png" />
<figcaption>Prozessbild: Text, Zeigerinstrumente, Zahlenwerte (Druck über der Warngrenze), Zustandslampe, Balken und Kurzverlauf.</figcaption>
</figure>

Neben den Diagrammen bietet der Webserver ein **Prozessbild** – eine Übersicht mit großen, gut ablesbaren Kacheln, z. B. für einen Monitor in der Leitwarte oder ein Tablet an der Maschine. Aufruf: `http://<IP>:<Port>/prozess`, der Link **Prozessbild** oben auf der Diagrammseite oder im Logger **Datei › Prozessbild im Browser** (öffnet den Standardbrowser dieses Rechners).

Kachelarten:

- **Zahlenwert** – großer Wert mit Einheit.
- **Zeigerinstrument** – Bogen von Minimum bis Maximum, Warn- und Alarmbereiche farbig.
- **Balken** – waagerecht oder (bei einer hohen, schmalen Kachel) senkrecht, z. B. Füllstand.
- **Zustand (Lampe)** – für BOOL-Signale: Lampe mit Texten und Farben für EIN und AUS (wahlweise umgekehrt).
- **Kurzverlauf** – Linie der letzten Sekunden bis Stunden (*Zeitraum*) mit aktuellem Wert.
- **Text / Überschrift** – z. B. Anlagenteil oder Hinweis.

Für Zahlenwert, Zeiger, Balken und Verlauf lassen sich **obere und untere Warn- und Alarmgrenzen** eintragen: Wird eine überschritten, färbt sich die Kachel gelb bzw. rot. Ohne Messwert (Verbindung gestört) erscheint **—**. Mehrere **Seiten** stehen als Reiter oben. Auf dem Smartphone stehen die Kacheln untereinander (zwei je Zeile oder eine ganze Zeile).

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/prozessbild_bearbeiten.png" class="align-center" style="width:95.0%" alt="images/prozessbild_bearbeiten.png" />
<figcaption>Bearbeiten: Kachel gewählt (blau), rechts ihre Eigenschaften.</figcaption>
</figure>

**Bearbeiten:** Knopf **✎ Bearbeiten** (am PC bzw. Tablet). Kacheln mit der Maus ziehen verschiebt sie auf dem Raster (12 Spalten), die Ecke unten rechts ändert die Größe; Pfeiltasten verschieben die gewählte Kachel, mit `Umschalt` ändern sie die Größe, `Entf` löscht. Rechts stehen die Eigenschaften der gewählten Kachel (Art, Variable, Titel, Einheit, Nachkommastellen, Minimum/Maximum, Grenzen, Farben, Texte). **+ Kachel**, **Kopie**, **Löschen**, Seiten mit **+**/**−** anlegen bzw. löschen und umbenennen; **Vorschlag** füllt die Seite mit je einer Kachel pro Variable. **Speichern** übernimmt das Layout, **Abbrechen** verwirft die Änderungen.

- Gespeichert wird in der Datei `<Konfiguration>.prozessbild.json` neben der Konfigurationsdatei (z. B. `anlage.prozessbild.json`); das Konfigurationsprogramm ändert sie nicht. Die Kacheln verweisen auf den **Namen** der Variable – wird eine Variable umbenannt, zeigt die Kachel „Variable fehlt“ und muss neu zugeordnet werden.
- Ohne gespeichertes Layout zeigt die Seite einen Vorschlag (BOOL als Lampe, sonst Zahlenwert).
- **Wer darf bearbeiten:** Sind Benutzer eingerichtet ([HTTPS und Anmeldung](#https-und-anmeldung)), nur angemeldete Benutzer – wer die Seite nur mit Zugriffscode aufruft, kann sie ansehen, aber nicht ändern (gut für ein fest installiertes Anzeigegerät). Ohne Anmeldung darf jeder mit Zugang zur Seite bearbeiten.

---

← [Demo-Modus](Demo-Modus) · [OPC-UA-Server](OPC-UA-Server) →
