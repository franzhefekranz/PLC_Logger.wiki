# Installation und Start

## Voraussetzungen

- Python 3.9 oder neuer (64 Bit)

- Bibliotheken installieren (alle auf einmal):

  ``` console
  pip install -r requirements.txt
  ```

  bzw. einzeln:

  ``` console
  pip install PySide6-Essentials pyqtgraph numpy Flask    # Oberfläche, Webserver
  pip install python-snap7                                # Treiber s7 und logo
  pip install s7commplus                                  # Treiber tia
  pip install pycomm3                                     # Treiber clx (Tag-Liste), Treiber pccc
  pip install pymodbus pyserial                           # Treiber modbus_rtu
  pip install asyncua                                     # Treiber opcua
  pip install pyserial                                    # Treiber s5as511
  pip install cryptography                                # Webserver mit HTTPS
  ```

  Benötigt werden nur die Bibliotheken der Treiber, die Sie tatsächlich verwenden. Fehlt eine, wird der Treiber trotzdem angezeigt; der Einstellungsdialog der Steuerung und **Treiber › Installierte Treiber …** zeigen dann „✗ Bibliothek fehlt“. Die Treiber `modbus`, `slmp`, `kvhostlink`, `toyopuc`, `fins` und `ads` brauchen keine Bibliothek. Der Headless-Betrieb braucht kein PySide6 und kein pyqtgraph.

- **libplctag** (nur Treiber `clx`) ist kein pip-Paket. Benötigt wird `plctag.dll` (Windows, 64 Bit); sie liegt dem Programm bei. Sonst aus <https://github.com/libplctag/libplctag/releases> das Paket `libplctag_<Version>_windows_x64.zip` laden und `plctag.dll` **neben die Programmdateien** legen, oder ihren Pfad in der Umgebungsvariablen `CLX_PLCTAG_LIB` angeben. Unter Linux wird `libplctag.so` verwendet. libplctag steht unter MPL 2.0 bzw. LGPL 2; bei Weitergabe die Lizenzhinweise beachten.

## Programme starten

``` console
python src/plc_config.py [datei.json]     # Konfiguration
python src/plc_logger.py [datei.json]     # Logger (Oberfläche oder Headless)
```

Ohne Dateiangabe wird die **zuletzt benutzte** Konfigurationsdatei geöffnet (Standard: `plc_config.json`). Der Name der Datei ist beliebig. Weitere Parameter des Loggers:

| Parameter                               | Wirkung                                                                                             |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------|
| `datei.json` oder `--config datei.json` | Konfigurationsdatei, die verwendet wird (und beim nächsten Start ohne Angabe wieder geöffnet wird). |
| `--headless`                            | Ohne Oberfläche starten, nur aufzeichnen (überstimmt die Konfiguration).                            |
| `--gui`                                 | Oberfläche öffnen, auch wenn die Konfiguration *Headless* verlangt.                                 |
| `--demo`                                | Simulierte Werte statt SPS-Verbindung (siehe [Demo-Modus](Demo-Modus)).                            |
| `--iocheck`                             | Nur den [IO-Check](IO-Check-Inbetriebnahme) öffnen (Inbetriebnahme: Signalliste prüfen).                          |

Der Logger kann das Konfigurationsprogramm auch selbst öffnen (**Konfig-Editor** in der Werkzeugleiste), und das Konfigurationsprogramm kann den Logger bzw. den IO-Check starten (**Datei › Logger mit dieser Konfiguration starten**, **Datei › IO-Check mit dieser Konfiguration starten**). Der IO-Check hat außerdem ein eigenes Startprogramm: `python src/plc_iocheck_start.py` (installiert: `PLCIOCheck.exe`).

Jedes Programm hat ein eigenes Icon: das „Ti“ des Logos mit einem farbigen Abzeichen. So lassen sich Logger, Konfiguration, IO-Check, Ereignisprotokoll und Headless-Betrieb in Taskleiste, Startmenü und Dock auseinanderhalten. Ein in der Konfiguration eingetragenes eigenes Icon (Reiter *Anzeige*) gilt für Logger und Ereignisprotokoll.

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/programm_icons.png" class="align-center" style="width:90.0%" alt="images/programm_icons.png" />
<figcaption>Icons der Programme (groß und in den Größen der Taskleiste).</figcaption>
</figure>

## Vorbereitung der Steuerungen

Der Logger liest nur; er schreibt nichts in die Steuerungen. Was in den Steuerungen einzurichten ist, hängt vom Treiber ab und steht im Kapitel [Steuerungen und Treiber](Steuerungen-und-Treiber) beim jeweiligen Treiber. Kurz:

- `s7`: Bei S7-1200/1500 *PUT/GET-Kommunikation vom Partner erlauben* und nur **nicht optimierte** Datenbausteine lesen. TCP-Port 102.
- `tia`: Nichts einzurichten; ggf. Passwort der Zugriffsstufe und TLS. TCP-Port 102.
- `clx`: *External Access* der Tags *Read/Write* oder *Read Only*. TCP-Port 44818.
- `modbus`: Modbus TCP im Gerät eingeschaltet, Register laut Gerätehandbuch. TCP-Port 502.
- `modbus_rtu`: Geräteadresse, Baudrate und Parität laut Gerät; Bus abgeschlossen (120 Ω an beiden Enden).
- `opcua`: OPC-UA-Server der Steuerung eingeschaltet, Variablen freigegeben; mit Sicherheit das Client-Zertifikat im Server als vertrauenswürdig freigeben. Meist TCP-Port 4840.
- `ads`: Route auf diesen PC in TwinCAT eintragen. TCP-Port 48898.
- `slmp`: In GX Works eine SLMP-/MC-Protokoll-Verbindung (binär) mit Port anlegen.
- `fins`: FINS an der Ethernet-Einheit eingeschaltet. Port 9600.
- `logo`: Server-Verbindung (S7) bzw. HMI-Zugriff in LOGO!Soft. TCP-Port 102.
- `pccc`: Nichts einzurichten. TCP-Port 44818.
- `kvhostlink`: Nichts einzurichten. TCP-Port 8501.
- `toyopuc`: In PCwin einen Computer-Link-Port einrichten.
- `s5as511`: PG-Adapter (20 mA) an der PG-Schnittstelle; STEP 5 währenddessen nicht verbinden.

Die Firewall des PCs muss die Verbindungen auf den genannten Ports zulassen.

## Startbild

Beim Start von Logger und Konfigurationsprogramm erscheint das **Startbild**:

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/startbild.png" class="align-center" style="width:80.0%" alt="images/startbild.png" />
<figcaption>Startbild des Konfigurationsprogramms: Konfiguration wählen oder neu anlegen.</figcaption>
</figure>

- **Zuletzt benutzt**: die zuletzt geöffneten Konfigurationen mit Ordner und Änderungsdatum. Doppelklick oder **Öffnen** (Eingabetaste) startet mit der markierten Datei.
- **Durchsuchen …**: beliebige Konfigurationsdatei wählen.
- **Neue Konfiguration …**: im Logger wird nach einem Dateinamen gefragt, eine leere Konfiguration angelegt und zusätzlich das Konfigurationsprogramm geöffnet; im Konfigurationsprogramm beginnt eine neue, noch ungespeicherte Konfiguration.
- **Demo** (nur Logger): mit simulierten Werten starten.
- **Beim Start nicht mehr anzeigen**: künftig sofort mit der zuletzt benutzten Datei starten. Wieder einschalten: im Logger **Datei → Startbild beim Programmstart zeigen**.

Nach der Auswahl zeigt das Startbild den Ladefortschritt, bis das Hauptfenster bereit ist. Wird beim Aufruf eine Konfigurationsdatei angegeben (z. B. `PLCLogger.exe anlage.json`), entfällt die Auswahl. Das Fenster lässt sich mit der Maus verschieben; **Esc** oder ✕ beendet.

---

← [Überblick](Home) · [Schnellstart](Schnellstart) →
