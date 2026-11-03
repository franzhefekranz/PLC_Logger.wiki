# Webserver (Diagramme im Browser)

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_tablet.png" style="width:90.0%" alt="images/web_tablet.png" />
<figcaption>Die Diagramme im Browser eines Tablets.</figcaption>
</figure>

Mit der Option **Webserver starten** (Reiter *Webserver & Headless*) stellt der Logger die Diagramme als Webseite bereit. Sie lässt sich mit jedem Browser im Netzwerk öffnen, z. B. mit einem Tablet oder Smartphone – auch im Headless-Betrieb.

- **Adresse:** `http://<IP-Adresse des Rechners>:<Port>/` (Standard-Port 8080). Die Adresse zeigt im Logger **Datei › Webserver-Adresse …** – zusammen mit einem **QR-Code**: mit der Kamera des Smartphones scannen statt abtippen (mit Zugriffscode, sofern keine Anmeldung eingerichtet ist). Beim Start steht die Adresse außerdem im Log. Gegebenenfalls muss die Firewall den Port freigeben.
- **Zugriffscode:** Ist im Reiter ein Code eingetragen, wird die Seite mit `http://…:8080/?token=CODE` aufgerufen. Ohne Code und ohne Anmeldung kann jeder im Netzwerk zusehen. Steuerfunktionen gibt es keine; mit Schreibrecht lassen sich Ereignisse quittieren, Notizen eintragen und das Prozessbild bearbeiten (siehe [HTTPS und Anmeldung](##REF##https-anmeldung)).
- **HTTPS und Anmeldung:** siehe unten.
- **Prozessbild:** Kacheln mit Werten, Zeigern und Lampen unter `/prozess`, siehe [Prozessbild](#prozessbild).
- **Logos:** Kundenlogo und Logo der Konfiguration (Reiter *Anzeige*) stehen in der Kopfzeile der Seiten (Diagramme, Prozessbild, Anmeldung); leere Felder = kein Logo.
- **Sprache:** Die Seiten (Diagramme, Anmeldung, Prozessbild, IO-Check) erscheinen in der Sprache, die im Programm eingestellt ist (Menü *Sprache*), z. B. Englisch.
- **Darstellung:** Die Seite zeigt je Seite (Tab) die Diagramme mit Chart.js, mit mehreren Y-Achsen, BOOL-Signalen als Treppenlinie und Status-LEDs der Steuerungen. Die Anzeige passt sich der Bildschirmgröße an.
- **Bedienung:** *Live* zeigt das letzte Zeitfenster; mit **◀ ▶** blättert man in der Zeit zurück (Verlauf), **Pause** hält die Anzeige an. Antippen eines Legendeneintrags hebt eine Kurve hervor, langes Drücken oder Doppelklick blendet sie aus. Zoom, Lineale, Verlauf aus der Datenbank, Export und Ereignisse: siehe [Auswerten im Browser](#auswerten-im-browser).
- **Vollbild:** Der Knopf rechts über einem Diagramm (oder ein Doppelklick ins Diagramm) vergrößert es auf das ganze Fenster; die Kopfzeile mit Zeitfenster, **◀ ▶**, *Live* und *Pause* bleibt sichtbar und bedienbar. Wo der Browser es erlaubt, wird zusätzlich auf echtes Vollbild (ohne Adressleiste) umgeschaltet. Zurück zur normalen Darstellung: derselbe Knopf, Doppelklick, `Esc` oder die Zurück-Taste bzw. -Geste des Browsers. Im Vollbild werden mehr Punkte geladen (passend zur Breite).
- **Chart.js:** Die Bibliothek wird aus `web_static/chart.umd.js` ausgeliefert (die Installationsdatei enthält sie). Fehlt die Datei, lädt der Browser sie ersatzweise aus dem Internet (jsdelivr); im geschlossenen Netzwerk daher die Datei `chart.umd.js` (Chart.js 4) manuell in den Ordner `web_static` legen.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/webserver_qr.png" style="width:70.0%" alt="images/webserver_qr.png" />
<figcaption>Datei › Webserver-Adresse …: Adresse mit QR-Code zum Scannen.</figcaption>
</figure>

Der Server überträgt nur die sichtbaren Daten, auf die Bildschirmbreite reduziert (Minimum und Maximum je Abschnitt bleiben erhalten), und komprimiert sie.

## Auswerten im Browser

Die Webseite bietet die wichtigsten Auswertungen des Loggers – am PC, Tablet oder Smartphone, ohne Installation. Ein Logger zeichnet auf (z. B. headless auf einem Raspberry Pi), beliebig viele Browser zeigen dieselben Daten an.

- **Zoom:** Mit dem **Mausrad** über einem Diagramm (bzw. mit **zwei Fingern** auf dem Tablet) wird die Zeitachse dieses Diagramms gedehnt oder gestaucht, mit zwei Fingern auch verschoben. **Bereich aufziehen** mit der Maus zoomt auf den gewählten Ausschnitt – zieht man auch in der Höhe, werden die Y-Achsen mit gezoomt. Das Diagramm hat dann eine **eigene Zeitachse** (Hinweis über dem Diagramm) und folgt *Live* nicht mehr. **⇔ Angleichen** übernimmt den Zeitbereich des markierten Diagramms (blauer Rahmen) für alle, **⟲ Zoom** setzt alle Diagramme zurück (live, Y-Achsen wie eingestellt).
- **Lineale:** **┆ Lineale** blendet zwei senkrechte Lineale ein und hält die Anzeige an. Lineal ziehen oder ins Diagramm klicken/tippen setzt das nähere Lineal. Die Legende zeigt je Variable die Werte an Lineal 1 und 2 und die Differenz, die Zeile unter den Knöpfen beide Zeitpunkte und den Abstand.
- **Verlauf aus der Datenbank:** Der Logger hält die letzten Messwerte im Speicher (bis 300 000 Zeilen). Ist eine Datenbank eingestellt, holt der Server ältere Zeiträume von dort – mit **◀**, dem Zeitfenster bis **7 Tage** oder dem Feld **Datum/Uhrzeit** (springt zu diesem Zeitpunkt). Die Kopfzeile zeigt dann *Datenbank*. Lange Zeiträume liest der Server als Mittelwerte; der Browser braucht keinen Zugang zur Datenbank. Lücken (Logger gestoppt) bleiben im Diagramm offen.
- **Export:** **⇩ Export** speichert die Werte des angezeigten Zeitbereichs, zwischen den Linealen oder eines freien Zeitraums als **Excel**- oder **CSV**-Datei (Rohdaten, auch aus der Datenbank), wahlweise nur die angezeigten Kurven. **PDF-Bericht** erstellt für denselben Zeitraum den Bericht wie im Logger (Statistik, Diagramme, Ereignisse).
- **Ereignisse:** **🔔 Ereignisse** (oder ein Klick auf die rote Anzeige *offen*) listet Ereignisse und Notizen des letzten Tags bis Jahres, wahlweise nur offene. **⌖** springt zur Stelle im Diagramm (Lineal 1 am Zeitpunkt). Mit Schreibrecht: **✓ Quittieren** (einzeln oder alle) und **✎ Notiz …** (zum Zeitpunkt von Lineal 1, sonst jetzt); die Quittierung trägt den angemeldeten Benutzer ein. Ereignisse und Notizen erscheinen als gestrichelte Marken in den Diagrammen.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_lineale.png" style="width:95.0%" alt="images/web_lineale.png" />
<figcaption>Lineale: Werte an beiden Zeitpunkten und Differenz in der Legende, Ereignis-Marken (gestrichelt).</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_ereignisse.png" style="width:80.0%" alt="images/web_ereignisse.png" />
<figcaption>Ereignisse und Notizen: ⌖ springt ins Diagramm, Quittieren mit Schreibrecht.</figcaption>
</figure>

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_export.png" style="width:80.0%" alt="images/web_export.png" />
<figcaption>Export des Zeitbereichs als Excel/CSV oder PDF-Bericht.</figcaption>
</figure>

## HTTPS und Anmeldung

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_anmeldung.png" style="width:45.0%" alt="images/web_anmeldung.png" />
<figcaption>Anmeldeseite des Webservers (Smartphone).</figcaption>
</figure>

**HTTPS** (Reiter *Webserver & Headless*, *HTTPS (verschlüsselt)*): Die Seite ist dann unter `https://<IP>:<Port>/` erreichbar. Ohne eigenes Zertifikat erzeugt der Logger beim ersten Start ein **selbstsigniertes** (RSA 2048, zehn Jahre gültig, für Rechnername, IP-Adresse und `localhost`; Ordner `web_tls` im Datenordner). Der Browser warnt beim ersten Aufruf, weil er den Aussteller nicht kennt: Fingerabdruck vergleichen und die Ausnahme bestätigen. Den **SHA-256-Fingerabdruck** zeigt **Datei › Webserver-Adresse …** (im Headless-Betrieb steht er in der Logdatei). Mit einem Zertifikat der Firmen-CA (PEM-Dateien für Zertifikat und Schlüssel eintragen) entfällt die Warnung. Benötigt das Paket `cryptography` (in der Installation enthalten).

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/web_benutzer.png" style="width:60.0%" alt="images/web_benutzer.png" />
<figcaption>Benutzer des Webservers anlegen (Konfigurationsprogramm, Reiter Webserver &amp; headless).</figcaption>
</figure>

**Anmeldung:** Mit **Benutzer …** Benutzer anlegen (Name und Passwort, mindestens 8 Zeichen); gespeichert wird nur ein Hash des Passworts (PBKDF2-SHA256), nicht das Passwort selbst. Ist mindestens ein Benutzer eingetragen, zeigt der Browser zuerst eine Anmeldeseite; die Anmeldung gilt 12 Stunden bzw. bis **⎋ Abmelden** (rechts oben auf der Seite). Nach fünf Fehlversuchen ist die Adresse eine Minute gesperrt. Ein zusätzlich eingetragener Zugriffscode erlaubt weiterhin den Zugriff ohne Anmeldung (`?token=CODE`, z. B. für ein fest installiertes Anzeigegerät).

**Schreibrecht:** Das Häkchen vor dem Benutzernamen gibt Schreibrecht – Ereignisse quittieren, Notizen eintragen, Prozessbild bearbeiten. Ohne Häkchen darf der Benutzer nur ansehen und exportieren. Neue Benutzer haben zunächst kein Schreibrecht; Benutzer aus älteren Konfigurationen behalten es. Der Zugriffscode allein gibt nur Leserecht, sobald Benutzer eingerichtet sind; ohne Benutzer darf jeder mit Zugang schreiben. Neben **Benutzer …** kennzeichnet ✎ die Benutzer mit Schreibrecht.

> [!NOTE]
> Ohne HTTPS werden Passwörter und Messwerte unverschlüsselt übertragen. Anmeldung deshalb zusammen mit HTTPS verwenden. Für Zugriffe aus dem Internet gehört der Server zusätzlich hinter ein VPN oder einen Reverse-Proxy.

## Prozessbild

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/prozessbild.png" style="width:95.0%" alt="images/prozessbild.png" />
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

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/prozessbild_bearbeiten.png" style="width:95.0%" alt="images/prozessbild_bearbeiten.png" />
<figcaption>Bearbeiten: Kachel gewählt (blau), rechts ihre Eigenschaften.</figcaption>
</figure>

**Bearbeiten:** Knopf **✎ Bearbeiten** (am PC bzw. Tablet). Kacheln mit der Maus ziehen verschiebt sie auf dem Raster (12 Spalten), die Ecke unten rechts ändert die Größe; Pfeiltasten verschieben die gewählte Kachel, mit `Umschalt` ändern sie die Größe, `Entf` löscht. Rechts stehen die Eigenschaften der gewählten Kachel (Art, Variable, Titel, Einheit, Nachkommastellen, Minimum/Maximum, Grenzen, Farben, Texte). **+ Kachel**, **Kopie**, **Löschen**, Seiten mit **+**/\*\*−\*\* anlegen bzw. löschen und umbenennen; **Vorschlag** füllt die Seite mit je einer Kachel pro Variable. **Speichern** übernimmt das Layout, **Abbrechen** verwirft die Änderungen.

- Gespeichert wird in der Datei `<Konfiguration>.prozessbild.json` neben der Konfigurationsdatei (z. B. `anlage.prozessbild.json`); das Konfigurationsprogramm ändert sie nicht. Die Kacheln verweisen auf den **Namen** der Variable – wird eine Variable umbenannt, zeigt die Kachel „Variable fehlt“ und muss neu zugeordnet werden.
- Ohne gespeichertes Layout zeigt die Seite einen Vorschlag (BOOL als Lampe, sonst Zahlenwert).
- **Wer darf bearbeiten:** Sind Benutzer eingerichtet ([HTTPS und Anmeldung](##REF##https-anmeldung)), nur angemeldete Benutzer mit Schreibrecht – wer die Seite nur mit Zugriffscode aufruft, kann sie ansehen, aber nicht ändern (gut für ein fest installiertes Anzeigegerät). Ohne Anmeldung darf jeder mit Zugang zur Seite bearbeiten.

## Logger als Client

Ein Logger kann die Aufzeichnung eines **anderen** Loggers anzeigen – etwa eines Raspberry Pi, der headless an der Anlage aufzeichnet, während im Büro ein zweiter Logger nur anzeigt und auswertet. Der Client braucht **keine eigene Konfiguration** und keine Verbindung zur Steuerung: Diagramme, Variablen, Seitenanordnung, Fensterbreite und die Namen der Steuerungen kommen vom aufzeichnenden Logger, ebenso die Messwerte. Am Server muss nur der Webserver eingeschaltet sein ([Webserver (Diagramme im Browser)](#webserver-diagramme-im-browser)).

**Verbinden**

- im Startbild *Mit Logger verbinden …*,
- im Logger *Datei › Mit Logger verbinden (Client) …* (Strg+K) oder
- von der Befehlszeile `plc_logger.py --client https://logger-kessel:8080/ --benutzer chef` (ohne Adresse erscheint nur der Dialog).

Im Dialog stehen **Adresse** (`http://` oder `https://`, Rechnername oder IP-Adresse und Port des Webservers), **Benutzer** und **Passwort** – bzw. ohne eingerichtete Benutzer der **Zugriffscode**. Adresse und Benutzer werden für das nächste Mal gemerkt, das Passwort nie. Verwendet der Server ein selbstsigniertes Zertifikat, zeigt der Client dessen **SHA-256-Fingerabdruck**; vergleichen Sie ihn mit *Datei › Webserver-Adresse …* am Server (headless: Logdatei). Nach dem Bestätigen merkt sich der Client das Zertifikat; ändert es sich später, verweigert er die Verbindung.

**Im Client**

- Die Anzeige läuft live mit (die neuen Zeilen holt der Client im Takt des Webservers); beim Verbinden kommen die letzten 30 000 Zeilen aus dem Speicher des Servers. Offline-Ansicht, Lineale, Zoom, Wertetabelle, Analyse (XY, FFT, PID), Bericht, Screenshots und *Werte exportieren* arbeiten wie beim eigenen Aufzeichnen.
- *Aus Datenbank laden …* und *Im Diagramm zeigen* (Ereignisse) holen ältere Zeiträume vom Server – aus seinem Speicher, davor aus seiner Datenbank (lange Zeiträume als Mittelwerte). Zurück zur Live-Anzeige mit *Online*.
- Die Status-LEDs zeigen den Zustand der Steuerungen **am Server**; ist der Server nicht erreichbar, werden sie rot und der Client versucht es weiter.
- **Ereignisse:** Zähler, Ereignisprotokoll und Marken kommen vom Server. Quittieren und Notizen gehen an den Server – nur für Benutzer mit Schreibrecht ([HTTPS und Anmeldung](##REF##https-anmeldung)).
- Startet der Server eine neue Aufzeichnung (z. B. mit geänderter Konfiguration), verbindet sich der Client selbständig neu und baut die Anzeige neu auf.
- *▶ Verbinden* / *■ Trennen* ersetzen Start/Stopp. Nicht verfügbar sind Demo, Konfig-Editor, IO-Check, Webserver und Prozessbild des Clients – sie gehören zum aufzeichnenden Logger. *Datei › Verbindung trennen (eigene Konfiguration)* oder *Config laden …* kehren zur eigenen Konfiguration zurück.
- Der Client schreibt keine CSV-Dateien und nichts in die Datenbank; es gibt also nur eine Aufzeichnung und eine Datenbasis.

---

← [Demo-Modus](Demo-Modus) · [OPC-UA-Server](OPC-UA-Server) →
