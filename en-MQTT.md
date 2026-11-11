# MQTT

The logger can send its values to an **MQTT broker** – for Home Assistant, Node-RED, IoT platforms, dashboards or an MES. Like the web server and the OPC UA server this is optional and runs as long as the recording runs (also headless). To record values **from** a broker: driver `mqtt` (see [Controllers and drivers](#controllers-and-drivers)).

**Switching on:** configuration program, tab *Web server & headless*, **MQTT …**:

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/mqtt.png" style="width:60.0%" alt="images/en/mqtt.png" />
<figcaption>MQTT dialog: broker, topics, sending and Home Assistant discovery.</figcaption>
</figure>

- **Broker:** address and port (1883, with TLS usually 8883), **TLS** with *Check certificate* (off = also accept self-signed ones) and optionally an own CA certificate, **User**/\*\*Password\*\*, **Client ID** (empty = automatic). **Test connection** logs in with these data.
- **Base topic** – start of all topics, default `plc-logger/<project>`.
- **Send** – *On change* (only changed values, per variable at most once per interval) or *Cyclic* (all values in every interval). **Interval** default 1 s.
- **Format** – *One topic per variable*, *One JSON with all values* or both.
- **QoS** 0 or 1; **retain** (default on): the broker stores the last value, new subscribers receive it immediately.
- **Home Assistant discovery:** the variables appear in Home Assistant automatically as sensors (BOOL as binary sensor) of a device “PLC Datenlogger \<project\>”, the triggers as problem sensors; without the logger they become “unavailable”.

**Topics:**

``` text
<base>/<controller>/<variable>   value as text: 21.5, BOOL 1/0; empty = no value
<base>/Berechnet/<variable>      computed variables
<base>/werte                     {"zeit": "…", "ts": …, "werte": {"Temperature": 21.5, …}}
<base>/ereignis/<trigger>        1/0: event is active
<base>/ereignisse                {"art": "KOMMT", "trigger": …, "prio": …, "text": …, "zeit": …}
<base>/status                    online/offline (last will: offline on disconnect)
<base>/status/<controller>       1/0: connection to the controller; …/text: state text
```

The characters `/`, `+` and `#` in names are replaced by `_`. If the connection to the broker breaks, the logger reconnects by itself and then sends all values again. Messages (connected, disconnected, login refused) appear in the status bar or in the log. The topic names (`werte`, `ereignis`, `Berechnet` …) are German and the same in both languages, so that subscribers keep working when the language is switched.

---

← [OPC UA server](en-OPC-UA-server) · [Headless operation (recording only)](en-Headless-operation-recording-only) →
