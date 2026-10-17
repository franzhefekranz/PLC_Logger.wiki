# Treiber entwickeln

Ein Treiber ist **eine Python-Datei**. Sie wird beim Programmstart automatisch geladen; das Programm selbst muss weder geändert noch neu gebaut werden – auch die installierte `.exe` bzw. das AppImage lädt eigene Treiber.

## Wo Treiber gesucht werden

| Ort                                            | Hinweis                                                                                                                                                                                                                                                                    |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ordner `treiber` im **Datenordner**            | Empfohlen. Windows installiert: `%APPDATA%\PLCDatenlogger\treiber`, Linux: `~/PLCDatenlogger/treiber`, portabel bzw. Python-Quellen: Ordner `treiber` neben den Programmdateien. Bleibt bei Updates erhalten. Öffnen mit **Treiber › Ordner für eigene Treiber öffnen …**. |
| Ordner in der Umgebungsvariablen `PLC_TREIBER` | Mehrere Ordner mit `;` (Windows) bzw. `:` (Linux) trennen – z. B. für einen gemeinsamen Netzwerkordner.                                                                                                                                                                    |
| Paket `plc_treiber` (nur Python-Quellen)       | Datei direkt neben `s7.py` usw.; Dateiname **ohne** Unterstrich (Namen mit `_` gelten dort als Hilfsmodule, z. B. `s7_browser.py`).                                                                                                                                        |

Dateien, deren Name mit `_` beginnt (z. B. `_vorlage.py`), werden **nicht** geladen. Hilfsmodule eines Treibers können neben ihm im selben Ordner liegen (der Ordner wird in den Suchpfad aufgenommen). Kann ein Treiber nicht geladen werden (Syntaxfehler, fehlende Bibliothek beim Import, doppeltes Kürzel), laufen alle anderen weiter; die Fehlermeldung steht unter **Treiber › Installierte Treiber …**.

## In fünf Schritten zum eigenen Treiber

1.  **Treiber › Ordner für eigene Treiber öffnen …** – der Ordner enthält danach die Vorlage `_vorlage.py`.
2.  Die Vorlage kopieren, z. B. nach `meine_sps.py` (ohne `_` am Anfang). Unverändert ist sie bereits ein funktionierender Treiber „Simulation“, der Sinus-, Rampen-, Rechteck- und Zufallswerte liefert (Adressen `sinus:20`, `rampe:10`, `rechteck:4`, `zufall:50`).
3.  Kürzel `id` (eindeutig, steht in der Konfigurationsdatei), `name`, `params` und `types` anpassen.
4.  In der Reader-Klasse `connect()`, `read()` und `close()` mit dem Protokoll der Steuerung füllen.
5.  Konfigurationsprogramm neu starten – der Treiber erscheint in der Auswahl *Treiber* der Steuerungstabelle.

## Minimaler Treiber

``` python
from plc_treiber.base import NAN, Driver, Param, Reader

class MeinReader(Reader):
    def connect(self):
        # Verbindung aufbauen; Fehler als Ausnahme melden (z. B. ConnectionError)
        self.sock = verbinde(self.plc.params["ip"], self.plc.params["port"])
        return len(self.vars)                 # Anzahl lesbarer Variablen

    def read(self):
        # EIN Messzyklus: Werte in der Reihenfolge von self.vars, float, NaN = kein Wert
        out = []
        for v in self.vars:
            try:
                out.append(float(lies(self.sock, v.address, v.dtype)))
                self.errors.pop(v.address, None)
            except KeyError as e:             # nur diese Variable fehlt
                self.errors[v.address] = str(e)
                out.append(NAN)
        return out

    def close(self):
        self.sock.close()

class MeinTreiber(Driver):
    id = "mein"
    name = "Meine Steuerung"
    description = "Kurzbeschreibung für den Einstellungsdialog"
    params = [
        Param("ip", "IP-Adresse", "text", "192.168.0.10"),
        Param("port", "Port", "int", 5000, minimum=1, maximum=65535),
    ]
    types = ["BOOL", "INT", "DINT", "REAL"]
    address_hint = "z. B. R100"

    def create_reader(self, plc, variables):
        return MeinReader(self, plc, variables)

DRIVER = MeinTreiber()
```

## Schnittstelle

Alle Einzelheiten stehen in `src/plc_treiber/base.py`. Die wichtigsten Teile:

| Attribut                                      | Bedeutung                                                                                                                                                                                                               |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`                                          | Eindeutiges Kürzel (Kleinbuchstaben), steht als `"treiber": "…"` in der Konfigurationsdatei. Nach der Einführung nicht mehr ändern.                                                                                     |
| `name`, `description`                         | Anzeigename (Auswahlliste) und Beschreibung (Einstellungsdialog).                                                                                                                                                       |
| `params`                                      | Liste von `Param` – daraus entsteht der Einstellungsdialog; die Werte stehen in der Konfigurationsdatei und im Leser in `self.plc.params`.                                                                              |
| `types`, `block_types`, `default_type`        | Lesbare Datentypen (Auswahl aus `BOOL, BYTE, WORD, DWORD, LWORD, SINT, INT, DINT, LINT, USINT, UINT, UDINT, ULINT, REAL, LREAL, TIME, LTIME, S5TIME, CHAR, WCHAR`), Formate für Blöcke (`None` = wie `types`), Vorgabe. |
| `address_label`, `address_hint`, `block_hint` | Bezeichnung und Tooltip-Texte für Adressen und Blöcke.                                                                                                                                                                  |
| `block_uses_index`                            | `True`: Block = Array-Name + erster Index (Elemente `Name[i]`); `False`: Block = Startadresse (Elementadresse über `block_element_address`).                                                                            |
| `browse_label`                                | Text des Auswahlknopfs; leer = kein Auswahldialog.                                                                                                                                                                      |
| `library`                                     | Name der benötigten Bibliothek (für Anzeigen).                                                                                                                                                                          |

Klasse `Driver` – Attribute

| Methode                                  | Aufgabe                                                                                                                                                                                                                                                                                                                                                                                          |
|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `create_reader(plc, variables)`          | Liefert den `Reader` für eine Steuerung.                                                                                                                                                                                                                                                                                                                                                         |
| `summary(plc)`                           | Kurztext der Verbindung für Tabelle, LEDs und Meldungen.                                                                                                                                                                                                                                                                                                                                         |
| `check_params(params)`                   | Fehlertext für ungültige Parameter oder `""`.                                                                                                                                                                                                                                                                                                                                                    |
| `check_address(address, dtype)`          | Formale Prüfung einer Adresse beim Speichern; Fehlertext oder `""`.                                                                                                                                                                                                                                                                                                                              |
| `normalize_address(address, dtype)`      | Einheitliche Schreibweise (z. B. Großbuchstaben).                                                                                                                                                                                                                                                                                                                                                |
| `block_element_address(block, i)`        | Adresse des i-ten Block-Elements (`block.address`, `block.start`, `block.dtype`).                                                                                                                                                                                                                                                                                                                |
| `check_block(block)`, `type_size(dtype)` | Prüfung eines Blocks; Größe eines Typs in Bytes (für die Anzeige).                                                                                                                                                                                                                                                                                                                               |
| `check_library()`                        | Prüft die Bibliothek (`import …`); Ausnahme mit Hinweis, wenn sie fehlt. Bibliotheken möglichst erst hier bzw. in `connect()` importieren, damit der Treiber auch ohne sie geladen wird.                                                                                                                                                                                                         |
| `read_once(plc, variables)`              | Verbindungstest; Standard: `connect` + `read` + `close`.                                                                                                                                                                                                                                                                                                                                         |
| `browse(parent, ctx)`                    | Auswahldialog (Qt). `ctx`: `BrowseContext` mit `plc`, `existing` (vorhandene Adressen), `target_labels`, `default_target` und `store` (treibereigene, in der Konfiguration gespeicherte Werte). Rückgabe: `BrowseResult` mit `variables` = `[(Name, Adresse, Typ)]`, `blocks` = `[(Name, Adresse, erster Index, Anzahl, Typ)]`, `target_index` und geändertem `store` – oder `None` bei Abbruch. |

Klasse `Driver` – Methoden (alle optional außer `create_reader`)

| Teil                                   | Bedeutung                                                                                                                                                                        |
|----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `self.plc`, `self.vars`, `self.driver` | Steuerung (`plc.params`, `plc.name`), zu lesende Variablen (je `address`, `dtype`, `name`, `block`, `block_idx`), Treiber.                                                       |
| `connect()`                            | Verbindung aufbauen und prüfen; Rückgabe: Anzahl lesbarer Variablen.                                                                                                             |
| `read()`                               | Ein Messzyklus; Liste von `float` in der Reihenfolge von `self.vars`, `NAN` für nicht lesbare Werte. Möglichst wenige Anfragen (Variablen mit gleichem `block` gemeinsam lesen). |
| `close()`                              | Verbindung schließen (darf mehrfach aufgerufen werden).                                                                                                                          |
| `self.errors`                          | `{Adresse: Fehlertext}` einzelner nicht lesbarer Variablen; erscheint in Statuszeile und Testwert. Die übrigen Variablen werden weiter gelesen.                                  |

Klasse `Reader`

Regeln:

- **Verbindungsfehler** (Steuerung nicht erreichbar, Socket geschlossen) als Ausnahme aus `connect()`/`read()` melden. Der Lese-Thread zeigt die LED rot, schließt den Leser und verbindet nach kurzer Wartezeit neu.
- **Fehler einzelner Variablen** dagegen in `self.errors` eintragen und `NAN` liefern – keine Ausnahme.
- Jeder Leser läuft in **seinem eigenen Thread**; er muss nicht thread-sicher sein, darf aber keine globalen Objekte unsynchronisiert mit anderen Lesern teilen.
- `read()` sollte deutlich kürzer dauern als das Intervall der Steuerung.
- Texte für die Oberfläche können mit `from plc_i18n import tr` übersetzbar gemacht werden (`tools/extract_tr.py` nimmt Treiber im Paket mit auf).

Für fertige Beispiele lohnt ein Blick in `src/plc_treiber/modbus.py` (eigenes Protokoll über Sockets, Zusammenfassen von Anfragen, eigene Adressschreibweise) und `src/plc_treiber/s7.py` (Bibliothek, Blöcke, Auswahldialog).

## Testen ohne Oberfläche

``` python
import sys; sys.path.insert(0, r"C:\Pfad\zum\plc_datenlogger")
from plc_common import Plc, Variable
from plc_treiber import get_driver, load_errors

print(load_errors())                                  # Ladefehler?
d = get_driver("mein")
plc = Plc(name="Test", driver="mein", params=d.default_params())
werte, fehler = d.read_once(plc, [Variable("A", address="R100", dtype="INT")])
print(werte, fehler)
```

## Treiber in die `.exe` aufnehmen

Eigene Treiber im Ordner `treiber` brauchen keinen Neubau. Soll ein Treiber fest eingebaut werden, die Datei in `plc_treiber/` legen, ihr Kürzel in `BUILTIN` in `src/plc_treiber/__init__.py` eintragen (optional, legt nur die Reihenfolge fest) und benötigte Bibliotheken in `requirements.txt` sowie – falls PyInstaller sie nicht findet – als `--collect-all` in `build.bat` bzw. `build_appimage.sh` ergänzen. `build.bat` nimmt alle Module von `plc_treiber` automatisch auf (`--collect-submodules plc_treiber`).

---

← [CSV-Dateien](CSV-Dateien) · [Installationsdatei erstellen (Windows)](Installationsdatei-erstellen-Windows) →
