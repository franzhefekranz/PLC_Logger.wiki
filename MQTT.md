# MQTT

Der Logger kann seine Werte an einen **MQTT-Broker** senden – für Home Assistant, Node-RED, IoT-Plattformen, Dashboards oder ein MES. Wie Webserver und OPC-UA-Server ist das optional und läuft, solange die Aufzeichnung läuft (auch headless). Werte **von** einem Broker aufzeichnen: Treiber `mqtt` (siehe [Steuerungen und Treiber](#steuerungen-und-treiber)).

**Einschalten:** Konfigurationsprogramm, Reiter *Webserver & Headless*, **MQTT …**:

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/mqtt.png" style="width:60.0%" alt="images/mqtt.png" />
<figcaption>Dialog MQTT: Broker, Topics, Senden und Home-Assistant-Discovery.</figcaption>
</figure>

- **Broker:** Adresse und Port (1883, mit TLS meist 8883), **TLS** mit *Zertifikat prüfen* (aus = auch selbstsignierte annehmen) und optional eigenem CA-Zertifikat, **Benutzer**/\*\*Passwort\*\*, **Client-ID** (leer = automatisch). **Verbindung testen** meldet sich mit diesen Daten an.
- **Basis-Topic** – Anfang aller Topics, Vorgabe `plc-logger/<Projekt>`.
- **Senden** – *Bei Änderung* (nur geänderte Werte, je Variable höchstens einmal je Intervall) oder *Zyklisch* (alle Werte in jedem Intervall). **Intervall** Vorgabe 1 s.
- **Format** – *Ein Topic je Variable*, *Ein JSON mit allen Werten* oder beides.
- **QoS** 0 oder 1; **retain** (Vorgabe an): der Broker speichert den letzten Wert, neue Abonnenten bekommen ihn sofort.
- **Home-Assistant-Discovery:** Die Variablen erscheinen in Home Assistant automatisch als Sensoren (BOOL als binärer Sensor) eines Geräts „PLC Datenlogger \<Projekt\>“, die Trigger als Problem-Sensoren; ohne Logger werden sie „nicht verfügbar“.

**Topics:**

``` text
<Basis>/<Steuerung>/<Variable>   Wert als Text: 21.5, BOOL 1/0; leer = kein Wert
<Basis>/Berechnet/<Variable>     berechnete Variablen
<Basis>/werte                    {"zeit": "…", "ts": …, "werte": {"Temperatur": 21.5, …}}
<Basis>/ereignis/<Trigger>       1/0: Ereignis steht an
<Basis>/ereignisse               {"art": "KOMMT", "trigger": …, "prio": …, "text": …, "zeit": …}
<Basis>/status                   online/offline (letzter Wille: offline bei Abbruch)
<Basis>/status/<Steuerung>       1/0: Verbindung zur Steuerung; …/text: Zustandstext
```

Die Zeichen `/`, `+` und `#` in Namen werden durch `_` ersetzt. Bricht die Verbindung zum Broker ab, verbindet der Logger selbst neu und sendet danach alle Werte erneut. Meldungen (verbunden, getrennt, Anmeldung abgelehnt) stehen in der Statuszeile bzw. im Log. Die Topic-Namen (`werte`, `ereignis`, `Berechnet` …) sind in beiden Sprachen gleich, damit Abonnenten beim Umschalten der Sprache weiter funktionieren.

---

← [OPC-UA-Server](OPC-UA-Server) · [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung) →
