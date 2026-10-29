# Steuerungen und Treiber

Jede Steuerung der Konfiguration hat genau einen Treiber. Er legt fest, welche Verbindungsparameter es gibt, wie Variablen adressiert werden, welche Datentypen lesbar sind, wie Blöcke aussehen und ob es einen Auswahldialog gibt. In einer Konfiguration lassen sich beliebige Treiber mischen.

**Wie gut ist welcher Treiber geprüft?** Bei jedem Hochladen laufen automatische Tests; wo es eine fremde, verbreitete Gegenstelle gibt, prüfen sie den Treiber gegen deren Simulator. Mit echten Steuerungen erprobt sind bisher `s7` und `clx`, `tia` mit der simulierten CPU von S7-PLCSIM Advanced:

| Treiber                                                                                 | Geprüft                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `s7`                                                                                    | **Mit Steuerung** (S7-300/400, auch Ringpuffer; Windows und Raspberry Pi mit Ubuntu 24.04); automatisch gegen den S7-Server von python-snap7 (Einzelwerte, Bits, Blöcke, Ringpuffer).                                                                                                                                                                                                                                                                                      |
| `clx`                                                                                   | **Mit Steuerung** (normales Lesen und Blöcke; Windows und Raspberry Pi mit Ubuntu 24.04); der Ringpuffer nur gegen eine nachgebildete libplctag.                                                                                                                                                                                                                                                                                                                           |
| `tia`                                                                                   | **Mit S7-PLCSIM Advanced** (simulierte S7-1500) erfolgreich erprobt: ohne PUT/GET, mit TLS, Variablenliste aus der CPU, Lesen aus zwei optimierten DBs, Ringpuffer über seinen Namen, verschiedene Zugriffsstufen der CPU ohne Passwort (lesen bzw. Meldung). Noch nicht erprobt: Anmeldung mit Passwort, echte CPU. Automatisch: Ringpuffer mit absoluter Adresse gegen den S7CommPlus-Emulator von s7commplus, mit Namen (optimiert) gegen eine nachgebildete Steuerung. |
| `modbus`                                                                                | Automatisch gegen den Modbus-TCP-Server von pymodbus (alle vier Tabellen, Bits, REAL/DINT, Wortfolge).                                                                                                                                                                                                                                                                                                                                                                     |
| `opcua`                                                                                 | Automatisch gegen einen OPC-UA-Server von asyncua (Zahlen, BOOL, Array als Block).                                                                                                                                                                                                                                                                                                                                                                                         |
| `logo`, `pccc`, `modbus_rtu`, `ads`, `slmp`, `fins`, `kvhostlink`, `toyopuc`, `s5as511` | Noch weder mit Steuerung noch mit Simulator erprobt. Erfahrungen und Fehlermeldungen (z. B. über GitHub) sind willkommen.                                                                                                                                                                                                                                                                                                                                                  |

## Treiber `s7` – Siemens S7 (PUT/GET, snap7)

Für S7-300/400 und S7-1200/1500 über die klassische S7-Kommunikation mit **absoluten Adressen**. Bibliothek: `python-snap7`.

| Parameter  | Bedeutung                                                                                       |
|------------|-------------------------------------------------------------------------------------------------|
| IP-Adresse | Adresse der CPU bzw. des CP.                                                                    |
| Rack       | Baugruppenträger, fast immer `0`.                                                               |
| Slot       | Steckplatz der CPU: S7-300 `2`, S7-1200/1500 `1` (bzw. `0`), S7-400 laut Hardwarekonfiguration. |

Verbindungsparameter

**Vorbereitung:** Bei S7-1200/1500 in TIA Portal in den CPU-Eigenschaften *„PUT/GET-Kommunikation vom Partner erlauben“* aktivieren. Gelesen werden nur Datenbausteine **ohne** „Optimierten Bausteinzugriff“ (für optimierte Bausteine den Treiber `tia` verwenden). TCP-Port 102.

**Adressen** (deutsche oder englische Schreibweise; der Typ kommt aus der Spalte *Typ*, die Größenangabe X/B/W/D in der Adresse ist nur Schreibhilfe):

| Adresse                                              | Bedeutung                          |
|------------------------------------------------------|------------------------------------|
| `DB10.DBX4.2`, `DB10.DBB4`, `DB10.DBW4`, `DB10.DBD4` | Datenbaustein 10, Byte 4 (Bit 2)   |
| `DB10.4`, `DB10.4.2`                                 | Kurzform: DB-Nummer, Byte\[, Bit\] |
| `M5.0`, `MB5`, `MW10`, `MD20`                        | Merker                             |
| `E0.1`, `EB0`, `EW64` bzw. `I0.1`, `IB0`, `IW64`     | Eingänge (Prozessabbild)           |
| `A1.0`, `AB1`, `AW2` bzw. `Q1.0`, `QB1`, `QW2`       | Ausgänge (Prozessabbild)           |

Beim Speichern wird die Adresse einheitlich passend zum Typ geschrieben (z. B. `DB10.4` mit Typ `REAL` → `DB10.DBD4`).

**Typen:** `BOOL`, `BYTE`, `USINT`, `SINT`, `CHAR`, `WORD`, `UINT`, `INT`, `DWORD`, `UDINT`, `DINT`, `REAL`, `TIME` (ms), `LWORD`, `ULINT`, `LINT`, `LREAL`.

**Blöcke:** Startadresse + Anzahl, Elemente lückenlos; ein Block wird mit **einer** Anfrage gelesen. Einzelvariablen werden einzeln gelesen – bei vielen Variablen in einem DB ist ein Block deutlich schneller.

**Auswahldialog „Aus DB-Quelle wählen…“:** Die SPS liefert über S7-Kommunikation **keine Namen und Strukturen**. Der Baum der Datenbausteine (DB › Struktur › Variable) wird deshalb aus **DB-Quellen** aufgebaut:

1.  In TIA Portal den DB (und benötigte UDTs) markieren, Rechtsklick *Quelle aus Bausteinen generieren*; in STEP 7 den DB als Quelle (`.db`/`.awl`) speichern.
2.  Im Dialog **DB-Quelle importieren…** wählen (mehrere Dateien möglich). Fehlt die DB-Nummer in der Quelle (TIA), wird sie abgefragt.
3.  Optional **Mit SPS abgleichen**: vergleicht die berechnete Größe jedes DB mit der Größe in der SPS (✓ bzw. ⚠ – Abweichung deutet auf einen optimierten Baustein oder eine veraltete Quelle hin).
4.  Variablen anhaken (Häkchen an Struktur/Array/DB wählt alles darin) und übernehmen. Der Name der Variable ist der Symbolpfad.

Die Pfade der Quellen werden in der Konfiguration gespeichert (`treiberdaten`) und beim nächsten Öffnen wieder gelesen.

## Treiber `tia` – Siemens S7-1200/1500 symbolisch (S7CommPlus)

Symbolischer Zugriff wie TIA Portal und Siemens-HMIs – auch auf **optimierte** Datenbausteine, **ohne** PUT/GET. Bibliothek: `s7commplus`.

| Parameter                        | Bedeutung                                                                                                                                                                           |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP-Adresse                       | Adresse der CPU.                                                                                                                                                                    |
| Port                             | ISO-on-TCP-Port, Standard `102`.                                                                                                                                                    |
| TLS                              | *Automatisch* (TLS, wenn die CPU es anbietet), *Aus*, *An (TLS erzwingen)*. Neuere Firmware (S7-1500 ab V3.1, S7-1200 ab V4.7, Projekte ab TIA V19) kommuniziert nur verschlüsselt. |
| Passwort                         | Passwort der Zugriffsstufe, falls die CPU lesenden Zugriff schützt (steht im Klartext in der Konfigurationsdatei).                                                                  |
| Rolle (Erweitert)                | *HMI* (Standard), *Engineering*, *PG*.                                                                                                                                              |
| Variablen je Anfrage (Erweitert) | Höchstzahl Variablen je Leseanfrage (Standard 50); größere Mengen werden aufgeteilt.                                                                                                |

Verbindungsparameter

**Vorbereitung:** In der Regel keine. Variablen müssen „Erreichbar aus HMI/OPC UA/Web API“ sein (Standard). Jede CPU erlaubt nur eine begrenzte Zahl von HMI-Verbindungen; der Logger belegt eine je Steuerung. TCP-Port 102.

**Adressen:** symbolische Namen wie in TIA Portal:

``` text
Mess_DB.Temp                     Variable in einem Datenbaustein
Anlage_DB.Motor[2].Drehzahl      Strukturglied in einem Array
MArea.Start_Merker               Merker (PLC-Variable)
IArea.Taster_1                   Eingang
QArea.Lampe                      Ausgang
```

**Typen:** `BOOL`, `BYTE`, `WORD`, `DWORD`, `LWORD`, `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT`, `REAL`, `LREAL`, `TIME`, `LTIME`, `S5TIME`, `CHAR`, `WCHAR`.

**Blöcke:** Array ohne Index + erster Index (wie in TIA, z. B. `1` bei `Array[1..100]`) + Anzahl.

**Auswahldialog „Aus Variablenliste wählen…“:** lädt die Variablenliste direkt aus der CPU (Datenbausteine, Merker, Ein-/Ausgänge mit Struktur und Typ) und speichert sie im Ordner `taglisten` zwischen.

<div class="warning">

<div class="title">

Warning

</div>

`s7commplus` ist eine **inoffizielle** Implementierung, nicht von Siemens. Neue Konfigurationen zuerst an einer nicht sicherheitsrelevanten Anlage testen.

</div>

## Treiber `logo` – Siemens LOGO! (0BA7/0BA8)

Für LOGO! 7 (0BA7) und LOGO! 8 (0BA8, 8.FS4, 8.3, 8.4) über S7-Kommunikation; Bibliothek `python-snap7` (wie beim Treiber `s7`).

**In der LOGO! einrichten:** In LOGO!Soft Comfort unter *Extras › Ethernet-Verbindungen* (LOGO! 8: *Online-Einstellungen › Zugriffskontrolle*) den Zugriff für HMI bzw. eine **Server-Verbindung (S7)** anlegen. Die TSAP-Werte dieser Verbindung müssen zu den Parametern hier passen: *Lokaler TSAP* der LOGO! = **TSAP der LOGO!**, *Entfernter TSAP* = **TSAP des Loggers**. LOGO! 8 mit freigegebenem HMI-Zugriff: `02.00` und `01.00` (Vorgabe).

| Parameter                         | Bedeutung                                                                                     |
|-----------------------------------|-----------------------------------------------------------------------------------------------|
| IP-Adresse                        | Adresse der LOGO!.                                                                            |
| Gerät                             | *LOGO! 8* oder *LOGO! 7* – bestimmt, wo I, Q, M, AI, AQ, AM im Variablenspeicher (VM) liegen. |
| TSAP der LOGO! / TSAP des Loggers | Als `hh.hh` (z. B. `02.00`, `20.00`) oder Zahl (`0x0200`).                                    |

Verbindungsparameter

**Adressen:** Variablenspeicher direkt (`V10` bzw. `VB10` = Byte, `VW12` = Wort, `VD20` = Doppelwort, `V10.3` = Bit) oder die LOGO!-Operanden `I1` … `I24`, `Q1` … `Q20`, `M1` … `M64`, `NI`, `NQ` (BOOL) und `AI1` … `AI8`, `AQ`, `AM1` … `AM64`, `NAI`, `NAQ` (INT). Werte im VM sind wie bei S7 „Big Endian“. Benachbarte Adressen werden zu einer Anfrage zusammengefasst; Blöcke: Startadresse im VM (z. B. `VW100`), die Elemente folgen lückenlos.

## Treiber `clx` – Allen-Bradley Logix (EtherNet/IP)

Für ControlLogix, CompactLogix und Micro800. Gelesen wird mit **libplctag** (`plctag.dll` / `libplctag.so`); alle Tags einer Steuerung werden je Zyklus gleichzeitig angestoßen und zu gemeinsamen CIP-Anfragen zusammengefasst. Die Tag-Liste liefert **pycomm3**.

| Parameter             | Bedeutung                                                                                                                                                |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP-Adresse            | Adresse des Ethernet-Moduls (z. B. 1756-EN2T) bzw. der CPU mit eingebautem Ethernet.                                                                     |
| CIP-Pfad              | Weg zur CPU, `Port,Adresse`; Backplane = Port 1. ControlLogix mit CPU in Steckplatz 0: `1,0` (Steckplatz 3: `1,3`), CompactLogix: `1,0`, Micro800: leer. |
| Steuerungstyp         | ControlLogix, CompactLogix oder Micro800.                                                                                                                |
| Zeitlimit (Erweitert) | Wartezeit je Lesezyklus (Standard 2000 ms).                                                                                                              |

Verbindungsparameter

**Vorbereitung:** *External Access* der Tags *Read/Write* oder *Read Only*. TCP-Port 44818.

**Adressen:** Tag-Namen wie in Studio 5000 bzw. Connected Components Workbench: `Temp_Kessel` (Controller-Tag), `Program:Main.Druck` (Programm-Tag), `Anlage.Motor[2].Drehzahl`, `Status.3` (Bit 3 eines Integers, Typ `BOOL`).

**Typen:** `BOOL`, `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT`, `REAL`, `LREAL` (Bit-Strings `DWORD`/`WORD` als `UDINT`/`UINT` lesen).

**Blöcke:** Array-Tag ohne Index + erster Index + Anzahl; libplctag teilt große Bereiche selbst auf. BOOL-Arrays nicht als Block.

**Auswahldialog „Aus Tag-Liste wählen…“:** Controller-Tags und (Häkchen *Programm-Tags*) die Tags aller Programme, mit UDTs, Arrays (höchstens 500 Elemente einzeln) und Filter; Zwischenspeicher im Ordner `taglisten`.

## Treiber `pccc` – Allen-Bradley MicroLogix / SLC 500 (PCCC)

Für die älteren Allen-Bradley-Steuerungen mit Dateiadressen (RSLogix 500): MicroLogix 1100/1400, SLC 5/05 sowie SLC 5/03/04 über ein Ethernet-Brückenmodul. Bibliothek `pycomm3` (SLCDriver, EtherNet/IP mit PCCC-Befehlen). ControlLogix, CompactLogix und Micro800 laufen über den Treiber `clx`.

| Parameter            | Bedeutung                                                |
|----------------------|----------------------------------------------------------|
| IP-Adresse           | Adresse der Steuerung bzw. des Ethernet-Moduls.          |
| CIP-Pfad (Erweitert) | Nur hinter einem Brückenmodul, z. B. `bp/1`; sonst leer. |

Verbindungsparameter

**Adressen** in RSLogix-500-Schreibweise: `N7:0` (INT), `F8:2` (REAL), `L9:0` (DINT, MicroLogix 1100/1400), `B3:2` (Wort) bzw. `B3:0/5` und `N7:10/3` (Bits, Typ BOOL), `T4:0.ACC`/`T4:0.PRE`/`C5:1.ACC` (Ist-/Vorgabewerte), `T4:0.DN` (Statusbit), `I:0/1`, `O:0/2`, `S:1/5`. Nahe beieinander liegende Elemente derselben N-, F-, L- oder B-Datei werden mit **einer** Anfrage gelesen; Blöcke: erstes Element, z. B. `N7:0`.

## Treiber `modbus` – Modbus TCP

Für alle Geräte mit Modbus TCP (auch Modbus-RTU-Geräte hinter einem TCP-Gateway). Ohne Zusatzbibliothek. Benachbarte Adressen werden automatisch zu möglichst wenigen Anfragen zusammengefasst (Funktionen 1 bis 4).

| Parameter                            | Bedeutung                                                                                                                                                                                                                           |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP-Adresse, Port                     | Adresse des Geräts bzw. Gateways, Port Standard `502`.                                                                                                                                                                              |
| Geräteadresse (Unit-ID)              | Slave-/Unit-ID (Standard 1); bei Gateways die Adresse am seriellen Bus.                                                                                                                                                             |
| Byte-/Wortfolge                      | Reihenfolge bei Werten über mehrere Register (`DINT`, `REAL` …) laut Gerätehandbuch: `ABCD` Big Endian (Standard), `CDAB` Wörter getauscht (häufig, z. B. bei vielen Energiezählern), `BADC` Bytes getauscht, `DCBA` Little Endian. |
| Register je Anfrage (Erweitert)      | Höchstzahl Register einer Anfrage (1 bis 125, Standard 120).                                                                                                                                                                        |
| Lücke zusammenfassen bis (Erweitert) | Adressen mit kleinerem Abstand werden in einer Anfrage mitgelesen (Standard 8 Register; 0 = nur lückenlose).                                                                                                                        |
| Zeitlimit (Erweitert)                | Wartezeit auf eine Antwort (Standard 2000 ms).                                                                                                                                                                                      |

Verbindungsparameter

**Adressen** – Modicon-Schreibweise (ab 1 gezählt) oder Tabelle + Offset (ab 0):

| Modicon                        | ab 0    | Bereich, Funktion                            |
|--------------------------------|---------|----------------------------------------------|
| `40001` … (6-stellig `400001`) | `HR0` … | Holding-Register, FC 3                       |
| `30001` … (`300001`)           | `IR0` … | Input-Register, FC 4                         |
| `00001` … bzw. `1` …           | `C0` …  | Coils, FC 1 (Typ `BOOL`)                     |
| `10001` … (`100001`)           | `DI0` … | Discrete Inputs, FC 2 (Typ `BOOL`)           |
| `40001.3`                      | `HR0.3` | Bit 3 eines Registers (Typ `BOOL`, Bit 0–15) |

`40001` und `HR0` bezeichnen dasselbe Register. Steht im Gerätehandbuch „Register 100“ ohne Zusatz, ist meist `HR100` (= `40101`) gemeint – im Zweifel mit **Verbindung testen** beide prüfen. `%MW0` (Schneider) wird als `HR0` verstanden.

**Typen:** `BOOL`, `INT`, `UINT`, `WORD` (1 Register), `DINT`, `UDINT`, `DWORD`, `REAL` (2 Register), `LINT`, `ULINT`, `LWORD`, `LREAL` (4 Register).

**Blöcke:** Startadresse + Anzahl, Elemente lückenlos (bei `REAL` im Abstand von 2 Registern).

**Fehler:** Antwortet das Gerät mit einer Modbus-Ausnahme (z. B. *ungültige Adresse*), bleibt nur die betroffene Anfrage ohne Wert; die Meldung erscheint in der Statuszeile bzw. als Testwert.

## Treiber `modbus_rtu` – Modbus RTU (seriell)

Für Geräte mit Modbus RTU an RS-485 oder RS-232 (Frequenzumrichter, Energiezähler, Temperaturregler, Kompaktsteuerungen …), angeschlossen über eine eingebaute Schnittstelle oder einen USB-Adapter. Bibliothek: `pymodbus` (3.x oder 4.x) und `pyserial`.

Adressen, Datentypen, Byte-/Wortfolge, Blöcke und das Zusammenfassen benachbarter Adressen sind **dieselben wie beim Treiber** `modbus` (`40001`/`HR0`, `30001`/`IR0`, `00001`/`C0`, `10001`/`DI0`, `40001.3`).

| Parameter                                                                    | Bedeutung                                                                                                      |
|------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Schnittstelle                                                                | Windows `COM3` …, Linux `/dev/ttyUSB0`, `/dev/ttyAMA0` …                                                       |
| Geräteadresse                                                                | Modbus-Slave-Adresse 1–247.                                                                                    |
| Baudrate, Parität, Stoppbits                                                 | Laut Gerät; üblich 19200 Baud, gerade Parität, 1 Stoppbit (bzw. 9600 8N2).                                     |
| Byte-/Wortfolge                                                              | Wie beim Treiber `modbus`.                                                                                     |
| Datenbits, Register je Anfrage, Lücke, Zeitlimit, Wiederholungen (Erweitert) | Register je Anfrage Standard 60 (kleinere Werte entlasten langsame Geräte), Zeitlimit 1000 ms, 1 Wiederholung. |

Verbindungsparameter

**Mehrere Geräte an einem Bus:** Je Gerät eine Steuerung mit **gleicher Schnittstelle** und eigener Geräteadresse anlegen. Die Steuerungen teilen sich die Schnittstelle automatisch; die Telegramme gehen nacheinander auf den Bus. Baudrate, Parität, Stoppbits und Datenbits müssen dabei gleich sein (sonst meldet die zweite Steuerung einen Fehler). Die Abtastintervalle aller Geräte zusammen müssen zur Busgeschwindigkeit passen – bei 9600 Baud dauert eine Anfrage mit 10 Registern etwa 30 ms.

Antwortet ein Gerät nicht, wird nur dessen Steuerung als gestört gemeldet (LED rot), die übrigen Geräte am Bus werden weiter gelesen.

## Treiber `opcua` – OPC UA

Für alle Steuerungen und Server mit OPC UA – z. B. Beckhoff TwinCAT, B&R, Codesys-Steuerungen (Wago, Festo, Schneider, Eaton …), Siemens S7-1500 und WinCC, Omron NX/NJ, Rockwell über FactoryTalk Linx Gateway, Mitsubishi iQ-R mit OPC-UA-Modul, Kepware/KEPServerEX. Bibliothek: `asyncua`.

| Parameter                                                | Bedeutung                                                                                                                                                         |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Endpunkt                                                 | z\. B. `opc.tcp://192.168.0.10:4840` (Codesys, TwinCAT, S7-1500: Port 4840; Kepware: 49320). Ein Pfad nach dem Port gehört dazu, falls der Server ihn verlangt.   |
| Betriebsart                                              | *Zyklisch lesen (Read)* (Standard) oder *Subscription* – der Server meldet nur Änderungen (siehe unten).                                                          |
| Meldeintervall, Abtastrate (Erweitert, nur Subscription) | Wie oft der Server gesammelte Änderungen schickt bzw. die Werte prüft; `0` = Intervall der Steuerung.                                                             |
| Sicherheit                                               | *Keine*, oder *Basic256Sha256*, *Aes128Sha256RsaOaep*, *Aes256Sha256RsaPss* jeweils mit *Signieren* bzw. *Signieren und verschlüsseln* – was der Server anbietet. |
| Benutzer, Passwort                                       | Leer = anonym. Das Passwort steht im Klartext in der Konfigurationsdatei.                                                                                         |
| Client-Zertifikat, privater Schlüssel (Erweitert)        | Nur mit Sicherheit. Leer = der Treiber erzeugt beim ersten Verbinden ein selbstsigniertes Zertifikat (Ordner `opcua` im Datenordner, gültig ein Jahr).            |
| Zeitlimit, Knoten je Anfrage (Erweitert)                 | Standard 4 s und 500 Knoten je Read-Anfrage (manche Server erlauben weniger, dann z. B. 100 einstellen).                                                          |

Verbindungsparameter

**Zertifikat freigeben:** Mit Sicherheit muss der Server das Client-Zertifikat meist erst als vertrauenswürdig akzeptieren (TwinCAT, Codesys, S7-1500: im Zertifikatsspeicher des Servers „Vertrauen“ wählen). Der erste Verbindungsversuch wird dann abgelehnt, nach der Freigabe klappt es.

**Adressen:** die NodeId des Knotens, wie sie Server und Engineering-Werkzeug anzeigen:

``` text
ns=4;s=|var|CODESYS Control.Application.GVL.Temperatur     Codesys
ns=4;s=MAIN.fTemperatur                                     TwinCAT
ns=3;s="DB_Prozess"."Temperatur"                            S7-1500
ns=2;s=Kanal1.Geraet1.Temperatur                            Kepware
ns=2;i=1001                                                 numerische Kennung
```

Der Server liefert jeden Wert mit seinem eigenen OPC-UA-Datentyp; die Spalte *Typ* dient nur der Anzeige. Zeitstempel (DateTime) werden als Unix-Zeit aufgezeichnet, Texte sind nicht aufzeichenbar.

**Blöcke:** Array-Knoten (NodeId ohne Index) + erster Index + Anzahl. Der Ausschnitt wird mit einem Indexbereich in **einer** Anfrage gelesen. Ein Array als einzelne Variable meldet „Array – bitte als Block lesen“.

**Auswahldialog „Aus OPC-UA-Server wählen…“:** verbindet sich mit dem Server und zeigt den Adressraum ab *Objects*; Ordner werden beim Aufklappen nachgeladen. Lesbare Variablen (Zahlen, BOOL) anhaken, Arrays per Doppelklick bzw. **Markiertes Array als Block …** übernehmen. Das Filterfeld durchsucht die bereits geladenen Knoten. Name der neuen Variable ist der Pfad aus den Anzeigenamen.

Alle Knoten einer Steuerung werden je Zyklus mit möglichst wenigen Read-Anfragen gelesen. Ein ungültiger Knoten (z. B. *BadNodeIdUnknown*) betrifft nur seine eigene Variable.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/opcua_subscription.png" class="align-center" style="width:75.0%" alt="images/opcua_subscription.png" />
<figcaption>Verbindungseinstellungen des Treibers opcua mit Betriebsart Subscription.</figcaption>
</figure>

**Subscription:** Statt in jedem Zyklus alle Knoten zu lesen, richtet der Treiber beim Verbinden ein Abonnement ein; der Server meldet nur noch geänderte Werte. Der Logger zeichnet weiterhin im Intervall der Steuerung auf (mit dem zuletzt gemeldeten Wert). Das spart bei vielen, selten wechselnden Werten Netzlast und Serverleistung. Die Anfangswerte werden einmal gelesen; die Verbindung prüft der Treiber alle paar Sekunden mit einer kleinen Leseanfrage und verbindet bei Bedarf neu. Arrays (Blöcke) werden mit Indexbereich abonniert.

## Treiber `ads` – Beckhoff TwinCAT (ADS)

Für TwinCAT 2 und 3 über das Beckhoff-Protokoll ADS (AMS/TCP, Port 48898) – ohne Zusatzbibliothek und ohne TwinCAT auf dem Logger-Rechner. (Alternativ funktioniert TwinCAT auch über den Treiber `opcua`, wenn der TF6100-Server lizenziert ist.)

**Route anlegen:** Die Steuerung beantwortet ADS-Anfragen nur von Rechnern, für die eine **Route** eingetragen ist: im TwinCAT-System-Manager bzw. XAE unter *SYSTEM › Routes* (oder im TwinCAT-Symbol der Steuerung) eine statische Route mit der **AMS-Net-ID dieses Rechners** (Parameter *Eigene AMS-Net-ID*, Standard: IP-Adresse + `.1.1`) und seiner IP-Adresse anlegen. Ohne Route meldet der Treiber „ADS-Fehler 0x7: Zielrechner nicht gefunden“.

<table>
<caption>Verbindungsparameter</caption>
<colgroup>
<col style="width: 30%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th>Parameter</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>IP-Adresse</td>
<td>Adresse der Steuerung.</td>
</tr>
<tr class="even">
<td>AMS-Net-ID der Steuerung</td>
<td><ol start="26" type="a">
<li><ol start="2" type="A">
<li><code>5.12.34.56.1.1</code> (TwinCAT zeigt sie im Router an); leer = IP + <code>.1.1</code>.</li>
</ol></li>
</ol></td>
</tr>
<tr class="odd">
<td>AMS-Port</td>
<td><code>851</code> = erste SPS-Laufzeit von TwinCAT 3 (<code>852</code> … weitere), <code>801</code> = TwinCAT 2.</td>
</tr>
<tr class="even">
<td>Eigene AMS-Net-ID, eigener AMS-Port (Erweitert)</td>
<td>Muss zur Route passen; leer = eigene IP-Adresse + <code>.1.1</code>.</td>
</tr>
<tr class="odd">
<td>Variablen je Anfrage (Erweitert)</td>
<td>Höchstzahl Teile einer Summenanfrage (TwinCAT: 500).</td>
</tr>
</tbody>
</table>

Verbindungsparameter

**Adressen:** symbolisch wie im SPS-Projekt – `MAIN.fTemperatur`, `GVL.aWerte[3]`, `MAIN.stMotor.nDrehzahl`, TwinCAT 2 global `.gWert` – oder Merker/E/A `%MW10`, `%MD4`, `%MX2.3`, `%IW0`, `%QX0.1` bzw. Indexgruppe:Offset (`0x4020:16`). Symbolnamen werden beim Verbinden einmal aufgelöst; danach werden alle Variablen mit Summenanfragen gelesen (bis zu 500 je Anfrage). Nach einem Download in die Steuerung verbindet der Treiber neu und löst die Namen erneut auf.

**Blöcke:** Array-Name ohne Index (`MAIN.aWerte`) + erster Index + Anzahl – der Ausschnitt wird am Stück gelesen.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/ads_auswahl.png" class="align-center" style="width:90.0%" alt="images/ads_auswahl.png" />
<figcaption>Verbindungseinstellungen des Treibers ads (AMS-Net-ID, Ports, Erweitert).</figcaption>
</figure>

**Auswahldialog „Aus TwinCAT wählen…“:** liest die Symboltabelle der Steuerung und zeigt sie als Baum (`MAIN` › `Pumpe` › `fDruck`) mit Typ und Kommentar; Filterfeld, Variablen anhaken, Arrays aus Zahlen per Doppelklick als Block übernehmen.

## Treiber `slmp` – Mitsubishi MELSEC (SLMP / MC-Protokoll)

Für MELSEC iQ-R, iQ-F (FX5), Q (QnU, QnUDE …) und L mit eingebautem Ethernet oder Ethernet-Modul. Protokoll SLMP (MC-Protokoll) mit 3E-Rahmen, binär, über TCP oder UDP. Keine Zusatzbibliothek.

**Vorbereitung (GX Works):** In den Ethernet-Einstellungen eine Verbindung „SLMP“ (iQ-R/iQ-F) bzw. „MC-Protokoll“ (Q/L), **binär**, TCP oder UDP, mit Port anlegen und auf die Steuerung übertragen. Der Logger liest nur.

| Parameter                                       | Bedeutung                                                                                                        |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| IP-Adresse, Port, Protokoll                     | Wie in GX Works eingestellt (z. B. Port 5007, TCP).                                                              |
| Serie                                           | *Q/L/iQ-F* (Standardformat) oder *iQ-R* (erweitertes Format mit 4-Byte-Gerätenummern). Eine iQ-R versteht beide. |
| Netzwerk-Nr., Station, Ziel-Modul (Erweitert)   | Für die eigene Station `0`, `255`, `03FF`. Bei Multi-CPU-Systemen Ziel-Modul `03E0` … `03E3` für CPU 1 … 4.      |
| Wörter je Anfrage, Lücke, Zeitlimit (Erweitert) | Standard 960 Wörter (Höchstwert des Protokolls), 16 Wörter, 2000 ms.                                             |

Verbindungsparameter

**Adressen** in MELSEC-Schreibweise. `X`, `Y`, `B`, `W`, `SB`, `SW`, `DX`, `DY` sind **hexadezimal**, alle übrigen dezimal:

| Adresse                                                      | Bedeutung                                                         |
|--------------------------------------------------------------|-------------------------------------------------------------------|
| `D100`, `W1A`, `R200`, `ZR1000`, `SD10`, `Z0`                | Wortgeräte (Datenregister, Link-Register, Dateiregister …)        |
| `TN5`, `CN3`, `SN0`                                          | Istwerte von Timern, Zählern, remanenten Timern                   |
| `M10`, `X1F`, `Y20`, `B3`, `L5`, `F0`, `SM400`, `TS5`, `CS3` | Bitgeräte (Typ `BOOL`)                                            |
| `D100.3`                                                     | Bit 3 eines Wortes (Bit `0` … `F`)                                |
| `M16` mit Typ `UINT`                                         | 16 Bits eines Bitgeräts als Wort (nur ab einem Vielfachen von 16) |

**Typen:** `BOOL`, `INT`, `UINT`, `WORD`, `DINT`, `UDINT`, `DWORD`, `REAL`, `LINT`, `ULINT`, `LWORD`, `LREAL`. Werte über mehrere Wörter belegen aufeinanderfolgende Register, niederwertiges Wort zuerst (wie in GX Works).

**Blöcke:** Startgerät + Anzahl (z. B. `D100`, `REAL`, 10 → `D100`, `D102` … `D118`). Unabhängig davon fasst der Treiber benachbarte Adressen zu möglichst wenigen Anfragen zusammen; Bitgeräte werden wortweise (16 Bits je Wort) gelesen.

Fehlerantworten der Steuerung erscheinen mit Code, z. B. *SLMP-Fehler 0xC056: Adresse außerhalb des Bereichs*; betroffen ist nur die jeweilige Anfrage.

## Treiber `fins` – Omron (FINS)

Für Omron CJ1/CJ2, CS1, CP1L/CP1H (Ethernet), CP2E und NJ/NX (mit FINS-Freigabe) über FINS/TCP oder FINS/UDP, Port 9600 – ohne Zusatzbibliothek.

| Parameter                                      | Bedeutung                                                                                                                                                                                                              |
|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IP-Adresse, Port                               | Adresse der Steuerung bzw. der Ethernet-Einheit; Port 9600.                                                                                                                                                            |
| Protokoll                                      | *FINS/TCP* (empfohlen; die Steuerung vergibt die Knotennummern) oder *FINS/UDP*.                                                                                                                                       |
| Ziel-/Quellknoten, Ziel-/Quellnetz (Erweitert) | FINS-Adressen. `0` = automatisch: bei TCP von der Steuerung, bei UDP das letzte Byte der IP-Adresse (Steuerung bzw. eigener Rechner). Bei UDP muss die Knotentabelle der Steuerung zur Adresse dieses Rechners passen. |
| Wörter je Anfrage (Erweitert)                  | Höchstens 999 (ältere CPUs über UDP ggf. weniger).                                                                                                                                                                     |

Verbindungsparameter

**Adressen** in Omron-Schreibweise (dezimal): `D100`/`DM100`, `W10`, `H20`, `A300`, `CIO100` (oder nur `100`), erweiterter Datenspeicher `E0_100` (Bank 0 … 24), Timer-/Zähler-Istwerte `T5`, `C3`; Bits mit Punkt und Bitnummer 00 … 15: `D100.05`, `CIO0.01`, `W3.15` (Typ BOOL). DINT/REAL/LREAL belegen 2 bzw. 4 Wörter, niederwertiges Wort zuerst (wie CX-Programmer). Benachbarte Adressen ergeben eine Anfrage; Blöcke: Startadresse, Elemente lückenlos.

## Treiber `kvhostlink` – KEYENCE KV (Host Link)

Für KEYENCE KV-8000, KV-7000, KV-5000/5500, KV-3000, KV Nano und KV-X mit Ethernet (eingebaut oder KV-EP21V/KV-LE21V). Protokoll: Host Link (ASCII) über TCP, Port **8501**. In KV STUDIO ist nichts einzurichten. Keine Zusatzbibliothek.

| Parameter                                       | Bedeutung                                |
|-------------------------------------------------|------------------------------------------|
| IP-Adresse, Port                                | Adresse der KV; Port Standard 8501.      |
| Wörter je Anfrage, Lücke, Zeitlimit (Erweitert) | Standard 500 Wörter, 16 Wörter, 2000 ms. |

Verbindungsparameter

**Adressen** in KEYENCE-Schreibweise:

| Adresse                                                                | Bedeutung                                                                                                                       |
|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `DM100`, `EM0`, `FM0`, `ZF10`, `W1A` (hex), `TM0`, `CM10`, `VM0`, `Z1` | Wortgeräte                                                                                                                      |
| `R1000`, `MR500`, `LR0`, `CR3`                                         | Relais (Typ `BOOL`); die letzten beiden Ziffern sind die Bitnummer 00–15 (`R1000` = Kanal 10, Bit 0; auf `R1015` folgt `R1100`) |
| `B1F`, `VB0`                                                           | Link-Relais (hexadezimal, Typ `BOOL`)                                                                                           |
| `T10`, `C5`                                                            | Istwert von Timer bzw. Zähler (32 Bit, Typ `DINT`/`UDINT`)                                                                      |
| `DM100.3`                                                              | Bit 3 eines Wortes                                                                                                              |

**Typen** wie beim Treiber `slmp`; Werte über mehrere Wörter: niederwertiges Wort zuerst (wie in KV STUDIO). Benachbarte Wortadressen werden mit einem `RDS`-Befehl gelesen, benachbarte Relais ebenso.

Fehlerantworten (`E0` Gerätenummer ungültig, `E1` Befehl ungültig …) betreffen nur die jeweilige Anfrage.

## Treiber `toyopuc` – JTEKT TOYOPUC (Computer Link)

Für JTEKT TOYOPUC PC10G/PC10, PC3J/PC3JG, Nano 10GX und TOYOPUC-Plus mit Ethernet. Protokoll: Computer Link (binär) über TCP oder UDP. Keine Zusatzbibliothek.

**Vorbereitung (PCwin):** Am Ethernet-Modul bzw. der eingebauten Schnittstelle einen Port für *Computer Link* (TCP passiv bzw. UDP) einrichten.

| Parameter                                       | Bedeutung                                |
|-------------------------------------------------|------------------------------------------|
| IP-Adresse, Port, Protokoll                     | Wie in PCwin eingestellt.                |
| Wörter je Anfrage, Lücke, Zeitlimit (Erweitert) | Standard 512 Wörter, 16 Wörter, 2000 ms. |

Verbindungsparameter

**Adressen** wie in PCwin, Nummern **hexadezimal**:

| Adresse                                                                          | Bedeutung                                                                                                                                     |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `D0100`, `R0010`, `S0020`, `N0005`, `B0000`                                      | Register (Daten-, Link-, Sonder-, Istwert-, Dateiregister)                                                                                    |
| `M0010`, `X0007`, `Y0020`, `K0001`, `L0100`, `V0000`, `T0005`, `C0003`, `P0000`  | Relais und Kontakte (Typ `BOOL`)                                                                                                              |
| `M010W`                                                                          | 16 Relais als Wort (`M0100` … `M010F`)                                                                                                        |
| `D0100.F`                                                                        | Bit F eines Registers                                                                                                                         |
| `U00100`, `EN0010`, `H0000`, `ES0000`, `EB00000`                                 | Erweiterte Register                                                                                                                           |
| `EM0010`, `EX0007`, `EY0007`, `EK0000`, `EV0000`, `EL0000`, `GX0000`, `GM0000` … | Erweiterte Relais                                                                                                                             |
| `P1-D0100`, `P2-M1000`, `P3-R0000`                                               | Programmbereiche 1–3 (PC3J im 3-Programm-Modus, PC10); auch die oberen Nummernbereiche (z. B. `D3000` … bzw. `M1000` …) werden so adressiert. |

**Typen** wie beim Treiber `slmp`; Werte über mehrere Wörter: niederwertiges Wort zuerst. Die Wortadressen der Bereiche entsprechen dem Computer-Link-Handbuch von JTEKT (Grundbereich mit Befehl 1C, erweiterter Bereich und Programmbereiche mit Befehl 94).

## Treiber `s5as511` – Siemens S5 (PG-Schnittstelle AS511)

Für SIMATIC S5-90U, 95U, 100U, 115U, 135U, 155U über die **PG-Schnittstelle** (20-mA-Linienstrom). Benötigt wird ein Pegelwandler 20 mA ⇄ RS-232 oder USB (PG-Adapterkabel, z. B. 6ES5 734-1BD20, oder ein USB-PG-Adapter). Protokoll: AS511 mit 9600 Baud, 8 Datenbits, gerade Parität, 1 Stoppbit. Bibliothek: `pyserial`.

| Parameter                                               | Bedeutung                                                     |
|---------------------------------------------------------|---------------------------------------------------------------|
| Schnittstelle                                           | Schnittstelle des Adapters, z. B. `COM1` oder `/dev/ttyUSB0`. |
| Baudrate                                                | 9600 (Standard der PG-Schnittstelle).                         |
| Parität, Bytes je Anfrage, Lücke, Zeitlimit (Erweitert) | Gerade Parität; 64 Bytes; 8 Bytes; 500 ms.                    |

Verbindungsparameter

**Adressen** in S5-Schreibweise (deutsch oder englisch):

| Adresse                               | Bedeutung                                                    |
|---------------------------------------|--------------------------------------------------------------|
| `DB10.DW4`                            | Datenwort 4 des DB 10 (Typ `WORD`, `INT` oder `S5TIME`)      |
| `DB10.DL4`, `DB10.DR4`                | linkes bzw. rechtes Byte von Datenwort 4 (Typ `BYTE`)        |
| `DB10.DD4`                            | Doppelwort aus DW4 und DW5 (Typ `DWORD`, `DINT` oder `REAL`) |
| `DB10.D4.3`                           | Bit 3 von Datenwort 4 (Bit 0 … 15; Typ `BOOL`)               |
| `EB0`, `EW0`, `ED0`, `E0.1` (`I…`)    | Eingänge (Prozessabbild)                                     |
| `AB1`, `AW2`, `AD4`, `A1.0` (`Q…`)    | Ausgänge (Prozessabbild)                                     |
| `MB10`, `MW10`, `MD10`, `M5.0` (`F…`) | Merker                                                       |
| `T5`, `Z3` (`C3`)                     | Timer- bzw. Zählerwort                                       |

**Typen:** `BOOL`, `BYTE`, `WORD`, `INT`, `DWORD`, `DINT`, `REAL` (S5-Gleitpunktzahl „KG“: Exponent und Mantisse im Zweierkomplement) und `S5TIME` (Timerwort mit Zeitbasis → Millisekunden). Die Daten liegen im S5 im Motorola-Format (höherwertiges Byte zuerst).

**Ablauf:** Beim Verbinden liest der Treiber die Systemdaten der CPU (Lage von Prozessabbild, Merkern, Timern und Zählern im Speicher), beim ersten Zugriff auf einen Datenbaustein dessen Adresse und Länge, und liest dann die Speicherbereiche mit möglichst wenigen Aufträgen. Ändert sich ein Datenbaustein (neu geladen, Länge geändert), mit **■ Stop** / **▶ Start** neu verbinden.

**Hinweise:**

- Die PG-Schnittstelle ist langsam (9600 Baud, Quittungsverkehr): Ein Auftrag dauert etwa 50–100 ms. Für viele Werte ein Intervall von 1 s oder mehr wählen und Werte möglichst zusammenhängend anlegen.
- Solange der Logger liest, ist die PG-Schnittstelle belegt – zum Programmieren mit STEP 5 den Logger stoppen.
- Fehlt ein Datenbaustein, meldet die Variable „DB… nicht vorhanden“; Adressen hinter dem Ende des DB „Adresse außerhalb von DB…“.

---

← [Konfigurationsprogramm (`plc_config.py`)](Konfigurationsprogramm) · [Übernahme von Konfigurationen der Einzelprogramme](Übernahme-von-Konfigurationen-der-Einzelprogramme) →
