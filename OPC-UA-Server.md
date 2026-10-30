# OPC-UA-Server

Der Logger kann seine Werte selbst als **OPC-UA-Server** bereitstellen – für ein Leitsystem, MES, SCADA, Node-RED oder einen weiteren Logger. Damit lassen sich z. B. Werte aus einer S5 oder einer Modbus-Steuerung, die selbst kein OPC UA kann, und die berechneten Variablen in einem OPC-UA-Netz weiterverwenden. Der Server ist **nur lesend**.

**Einschalten:** Konfigurationsprogramm, Reiter *Webserver & Headless*, **OPC UA …**:

- **OPC-UA-Server starten** – der Server läuft, solange die Aufzeichnung läuft (auch im Headless-Betrieb); beim Start steht der Endpunkt in der Statuszeile bzw. im Log.
- **Adresse (Host)** und **Port** (Standard 4840). Endpunkt: `opc.tcp://<Rechner>:4840/plc-datenlogger/`. Die Firewall muss den Port freigeben.
- **Aktualisierung** – so oft werden geänderte Werte in den Server übernommen (Standard 500 ms; schneller als die Abtastzeit der Steuerungen bringt nichts).
- **Sicherheit** – eine oder mehrere Stufen: *Keine*, *Basic256Sha256* (Signieren bzw. Signieren und verschlüsseln), *Aes128Sha256RsaOaep*, *Aes256Sha256RsaPss*. Für die verschlüsselten Endpunkte erzeugt der Logger beim ersten Start ein selbstsigniertes Zertifikat (Ordner `opcua` im Datenordner, `server_cert.der`); im Client muss es ggf. als vertrauenswürdig angenommen werden. Eigenes Zertifikat: Dateien eintragen.
- **Zugriff** – *Anonym* und/oder *Anmeldung mit den Benutzern des Webservers* (dieselben Namen und Passwörter wie unter [HTTPS und Anmeldung](##REF##https-anmeldung)). Für eine Anmeldung sollte ein verschlüsselter Endpunkt eingeschaltet sein, sonst geht das Passwort im Klartext über das Netz.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/opcua_server.png" style="width:55.0%" alt="images/opcua_server.png" />
<figcaption>Dialog OPC-UA-Server: Endpunkt, Sicherheitsstufen und Zugriff.</figcaption>
</figure>

**Adressraum** (Namensraum `urn:plc-datenlogger`):

``` text
Objects
└─ PLC Datenlogger
   ├─ SPS 1                 je Steuerung ein Ordner mit ihren Variablen
   │  ├─ Temperatur         ns=2;s=Temperatur   (Double; BOOL-Variablen: Boolean)
   │  └─ …
   ├─ Berechnet             berechnete Variablen (Formeln)
   ├─ Ereignisse            je Trigger: Boolean, True solange das Ereignis ansteht
   └─ Status
      ├─ SPS 1              Boolean: Verbindung in Ordnung
      ├─ SPS 1_Text         Zustandstext der Verbindung
      ├─ Zeitstempel        Zeit der letzten Messzeile
      └─ Aufzeichnung       True, solange die Aufzeichnung läuft
```

Die NodeId einer Variable ist ihr Name (`ns=<Index>;s=<Name>`; den Index liefert der Client über den Namensraum `urn:plc-datenlogger`, meist 2). Der **Quellzeitstempel** ist die Zeit der Messung. Hat eine Variable keinen Wert (Steuerung nicht erreichbar), trägt sie den Status **BadNoCommunication**. Clients können die Werte lesen oder abonnieren (Subscription); gemeldet wird nur, was sich geändert hat.

---

← [Webserver (Diagramme im Browser)](Webserver-Diagramme-im-Browser) · [Headless-Betrieb (nur Aufzeichnung)](Headless-Betrieb-nur-Aufzeichnung) →
