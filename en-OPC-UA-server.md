# OPC UA server

The logger can provide its values itself as an **OPC UA server** – for a control system, MES, SCADA, Node-RED or another logger. This way, e.g. values from an S5 or a Modbus controller that cannot do OPC UA itself, and the calculated variables, can be used in an OPC UA network. The server is **read-only**.

**Enable:** configuration program, tab *Web server & headless*, **OPC UA …**:

- **Start OPC UA server** – the server runs as long as recording runs (also in headless operation); at start the endpoint is shown in the status bar or the log.
- **Address (host)** and **port** (default 4840). Endpoint: `opc.tcp://<computer>:4840/plc-datenlogger/`. The firewall must allow the port.
- **Update** – how often changed values are taken over into the server (default 500 ms; faster than the sampling time of the controllers is pointless).
- **Security** – one or more levels: *None*, *Basic256Sha256* (sign or sign and encrypt), *Aes128Sha256RsaOaep*, *Aes256Sha256RsaPss*. For the encrypted endpoints the logger creates a self-signed certificate at the first start (folder `opcua` in the data folder, `server_cert.der`); the client may have to accept it as trusted. Own certificate: enter the files.
- **Access** – *Anonymous* and/or *Login with the web server users* (the same names and passwords as in [HTTPS and login](##REF##https-anmeldung)). For a login an encrypted endpoint should be enabled, otherwise the password travels across the network in plain text.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/opcua_server.png" style="width:55.0%" alt="images/en/opcua_server.png" />
<figcaption>OPC UA server dialog: endpoint, security levels and access.</figcaption>
</figure>

**Address space** (namespace `urn:plc-datenlogger`):

``` text
Objects
└─ PLC Datenlogger
   ├─ PLC 1                 one folder per controller with its variables
   │  ├─ Temperature        ns=2;s=Temperature   (Double; BOOL variables: Boolean)
   │  └─ …
   ├─ Calculated            calculated variables (formulas)
   ├─ Events                per trigger: Boolean, True while the event is active
   └─ Status
      ├─ PLC 1              Boolean: connection OK
      ├─ PLC 1_Text         status text of the connection
      ├─ Timestamp          time of the last measurement row
      └─ Recording          True while recording runs
```

The NodeId of a variable is its name (`ns=<index>;s=<name>`; the client gets the index via the namespace `urn:plc-datenlogger`, usually 2). The folders *Calculated*, *Events*, *Timestamp* and *Recording* are named in the language of the interface; their NodeIds do not change. The **source timestamp** is the time of the measurement. If a variable has no value (controller not reachable), it has the status **BadNoCommunication**. Clients can read or subscribe to the values; only changes are reported.

---

← [Web server (charts in the browser)](en-Web-server-charts-in-the-browser) · [Headless operation (recording only)](en-Headless-operation-recording-only) →
