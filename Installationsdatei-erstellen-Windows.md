# Installationsdatei erstellen (Windows)

Aus den Python-Dateien lassen sich drei eigenständige Programme (`PLCLogger.exe`, `PLCKonfiguration.exe` und `PLCIOCheck.exe`) und eine Setup-Datei erzeugen. Dazu dienen:

| Datei                | Aufgabe                                                                                                                                           |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `build.bat`          | Baut mit **PyInstaller** beide Programme in *einen* gemeinsamen Ordner (`dist\PLCDatenlogger`) und anschließend mit **Inno Setup** den Installer. |
| `installer.iss`      | Inno-Setup-Skript (Programmordner, Startmenü, optionale Desktop-Symbole, Deinstallation, Anleitung).                                              |
| `tools/make_icon.py` | Erzeugt fehlende Symboldateien (`app.ico` aus dem Standard-Symbol, `app.png` für das AppImage aus `app.ico`); vorhandene bleiben unverändert.     |
| `requirements.txt`   | Benötigte Python-Pakete (inkl. PyInstaller und docutils für den Build).                                                                           |

**Voraussetzungen:** Python 3.9 oder neuer (64 Bit), Internetzugang beim ersten Lauf (pip) und für den Installer **Inno Setup 7 oder 6** (`https://jrsoftware.org/isinfo.php`).

**Ablauf:**

1.  Die Ordnerstruktur des Projekts bleibt erhalten (Programmdateien in `src`, Anleitung in `doc`, Build-Dateien im Projektordner; siehe Überblick).

2.  Im Projektordner `build.bat` starten (Doppelklick oder Eingabeaufforderung).

    ``` console
    build.bat              alles: Umgebung, Programme, Installer
    build.bat exe          nur die Programme (dist\PLCDatenlogger)
    build.bat installer    nur den Installer (benötigt vorhandenes dist\)
    build.bat doc          nur die Anleitung (HTML und PDF, deutsch und englisch)
    ```

3.  Ergebnis: `dist\PLCDatenlogger` (lauffähig ohne Installation) und `installer\PLCDatenlogger_Setup_<Version>.exe`.

Das Skript legt eine virtuelle Umgebung `.venv` an, installiert die Pakete, erzeugt bei Bedarf das Icon und baut beide Programme. Dabei entstehen auch die deutsche (`bedienungsanleitung.html`) und die englische Anleitung (`user_manual.html`). Die Versionsnummer wird oben in `build.bat` bei `VERSION` eingestellt. Icon und Logo sind die Dateien `app.ico` und `logo.png` im Projektordner; zum Austauschen einfach ersetzen (Icon am besten mit 256×256 Pixeln, für ein scharfes Symbol in Explorer und Taskleiste).

**Speicherort der Daten:** Die installierten Programme schreiben Konfiguration (`plc_config.json`), CSV-Dateien und Archiv **nicht** in den Programmordner (dieser ist meist schreibgeschützt), sondern nach `%APPDATA%\\PLCDatenlogger`. Die Daten bleiben beim Deinstallieren und bei Updates erhalten. Soll alles neben den Programmen liegen (portabler Betrieb auf einem USB-Stick), legen Sie eine leere Datei `portable.txt` neben die `.exe`-Dateien.

**Hinweise:**

- Die `.exe`-Dateien enthalten Python und alle Bibliotheken (die `plctag.dll` sowie die Bibliotheken aller eingebauten Treiber – python-snap7, s7commplus, pycomm3, cryptography – werden mitgenommen; fehlt `plctag.dll` neben `build.bat`, lädt das Skript sie einmalig aus dem GitHub-Release von libplctag); auf dem Zielrechner muss nichts installiert werden.
- Der Logger startet die Konfiguration über **Konfig-Editor** in der Werkzeugleiste (`PLCKonfiguration.exe` im selben Ordner); `PLCIOCheck.exe` ist der IO-Check als eigenes Programm (Startmenü *PLC IO-Check*).
- Schlägt der Build fehl, steht die Ursache in den Meldungen des Fensters (häufig: kein Internet für pip, Python nicht im PATH, Virenscanner sperrt `dist`). Mit `build.bat exe` bzw. `build.bat installer` lassen sich die Schritte getrennt wiederholen.

## Portable Version (ohne Installation)

Statt des Installers lässt sich ein ZIP-Paket erzeugen, das nur entpackt wird – z. B. auf einen USB-Stick oder in einen beliebigen Ordner:

``` console
build.bat portable
```

Ergebnis: `dist\PLCDatenlogger_portable_<Version>.zip` (`build.bat` ohne Parameter erzeugt das ZIP zusätzlich zum Installer). Benutzung:

1.  ZIP entpacken (Rechtsklick › *Alle extrahieren*).
2.  `PLCKonfiguration.exe` bzw. `PLCLogger.exe` im entpackten Ordner starten. Eine Installation oder Administratorrechte sind nicht nötig.

Im Paket liegt die Datei `portable.txt`. Sie schaltet den portablen Betrieb ein: Konfiguration, CSV-Dateien, Archiv und Logdatei liegen dann **im entpackten Ordner** statt unter `%APPDATA%`. Der Ordner muss deshalb beschreibbar sein (also nicht unter `C:\Program Files` entpacken). Zum Entfernen genügt es, den Ordner zu löschen. Für ein Update die neuen Programmdateien über den alten Ordner entpacken; Konfiguration und Aufzeichnungen bleiben erhalten.

<div class="note">

<div class="title">

Note

</div>

Beim ersten Start einer heruntergeladenen `.exe` kann Windows SmartScreen warnen (*Weitere Informationen › Trotzdem ausführen*), da die Programme nicht signiert sind. Unter *Eigenschaften › Zulassen* der ZIP-Datei lässt sich das vor dem Entpacken für alle Dateien aufheben.

</div>

## Bauen auf GitHub (ohne eigenen Windows-PC)

Liegt das Projekt in einem GitHub-Repository, baut der Workflow `.github/workflows/windows.yml` das **portable ZIP** und den **Installer** auf einem Windows-Rechner von GitHub:

- **Von Hand:** *Actions › Windows › Run workflow*. Die Dateien liegen danach in der Zusammenfassung des Laufs unter *Artifacts* (`windows-portable` und `windows-setup`).
- **Mit einem Tag** `v*` (z. B. `v3.0.0`): zusätzlich als Dateien eines GitHub-Release, zusammen mit den AppImages. Der Text des Release kommt aus `CHANGELOG.md`.

Gebaut wird mit `build.bat` wie auf dem eigenen PC. Bilder der Anleitung (Ordner `doc/images`) werden mitgenommen, wenn sie im Repository liegen.

**Versionsnummer:** Sie steht an genau einer Stelle, `APP_VERSION` in `src/plc_common.py`; `build.bat`, `build_appimage.sh`, Installer, PDF-Anleitung und der Dialog *Über …* lesen sie von dort. Die Nummer folgt dem Schema `HAUPT.NEBEN.FEHLER` (inkompatible Änderung / neue Funktionen / Fehlerbehebung); was sich geändert hat, steht in `CHANGELOG.md`. Neue Version und Release:

``` console
python tools/bump_version.py neben --tag    # z. B. 3.0.0 -> 3.1.0: Nummer, CHANGELOG, Commit, Tag
git push && git push origin v3.1.0          # Tag hochladen: GitHub baut Installer, ZIP und AppImages
```

Passt der Tag nicht zu `APP_VERSION`, bricht der Workflow ab.

**Automatische Tests:** Der Workflow `.github/workflows/tests.yml` läuft bei jedem Push unter Linux und Windows: Programmlogik, Webserver, Benachrichtigungen, OPC-UA-Server, Sprachdateien und Anleitung sowie die Oberfläche mit echtem PySide6 (ohne Bildschirm). Fehler erscheinen als Hinweise am Lauf. Lokal:

``` console
pip install pytest
python -m pytest tests
```

**Anleitung als PDF:** Diese Anleitung lässt sich mit Sphinx als PDF erzeugen – ohne LaTeX, über rinohtype:

``` console
pip install -r doc/requirements.txt
python tools/build_doc.py              # -> dist\PLC_Datenlogger_Bedienungsanleitung_<Version>.pdf
python tools/build_doc.py --lang en    # -> dist\PLC_Datenlogger_User_Manual_<Version>.pdf (englisch)
python tools/build_doc.py --html       # zusätzlich HTML-Vorschau in build\doc\html_de
```

Einfacher geht es mit `build.bat doc` (Windows) bzw. `./build_appimage.sh doc` oder `./build_macos.sh doc` (Linux, macOS): Das Skript legt bei Bedarf eine Python-Umgebung mit den Werkzeugen an und erzeugt nur die Anleitung – HTML (`doc\*.html`) und PDF deutsch und englisch (`build\doc\Bedienungsanleitung.pdf`, `User_Manual.pdf` und Kopien mit Versionsnummer in `dist`). Bei einem Fehler zeigt es die letzten Meldungen; vollständig stehen sie in `build\doc\pdf_de.log` bzw. `pdf_en.log`.

Die Einstellungen stehen in `doc/conf.py`, das Layout in `doc/pdf.rtt` (Vorlage) und `doc/pdf.rts` (Schriften, Seitenumbrüche). Die deutsche Anleitung ist `doc/bedienungsanleitung.rst`, die englische `doc/user_manual.rst` (gleiche Gliederung; Änderungen bitte in beiden vornehmen). Die Versionsnummer kommt aus `APP_VERSION` in `src/plc_common.py`. `build.bat` erzeugt beide PDFs automatisch und legt sie zusätzlich zu den HTML-Fassungen in den Installer (Startmenü-Einträge *Bedienungsanleitung (PDF)* und *User Manual (English, PDF)*) und in das portable ZIP (Ordner `Doku`). Gelingt ein PDF nicht, meldet `build.bat` einen Hinweis und baut ohne es weiter.

**Wiki:** Der Workflow `.github/workflows/wiki.yml` erzeugt bei jeder Änderung dieser Anleitung (oder der Bilder) das GitHub-Wiki neu: eine Seite je Kapitel, mit Seitenleiste und Bildern, dazu die englischen Seiten mit dem Präfix `en-` (Werkzeug `tools/make_wiki.py`, benötigt pandoc). Einmalig vorher im Repository das Wiki einschalten und die erste Seite anlegen. Die Wiki-Seiten nicht von Hand bearbeiten – sie werden beim nächsten Lauf überschrieben.

---

← [Treiber entwickeln](Treiber-entwickeln) · [Linux: AppImage und Debian-Paket (x86_64 und arm64)](Linux-AppImage-und-Debian-Paket-x86_64-und-arm64) →
