# Linux: AppImage und Debian-Paket (x86_64 und arm64)

Für Linux gibt es das Programm als **AppImage**: eine einzelne Datei, die ohne Installation läuft. Sie enthält Logger, Konfigurationsprogramm, IO-Check und Ereignis-Viewer. Alternativ gibt es dasselbe Programm als **Debian-Paket** (`.deb`) für Debian, Ubuntu, Linux Mint und Raspberry Pi OS, siehe [Debian-Paket](#debian-paket-deb).

## Benutzen

``` console
chmod +x PLCDatenlogger-3.0.0-x86_64.AppImage        # einmalig: ausführbar machen
./PLCDatenlogger-3.0.0-x86_64.AppImage               # Logger (mit Startbild)
./PLCDatenlogger-3.0.0-x86_64.AppImage --konfig      # Konfigurationsprogramm
./PLCDatenlogger-3.0.0-x86_64.AppImage --ereignisse  # Ereignis-Viewer
./PLCDatenlogger-3.0.0-x86_64.AppImage --headless anlage.json   # nur Aufzeichnung (z. B. als Dienst)
```

Auf Raspberry Pi (64-Bit-System) und anderen arm64-Rechnern entsprechend die Datei `…-aarch64.AppImage`. Die Daten (Konfiguration, CSV, Archiv, Ereignisse, Sprachdateien) liegen in `~/PLCDatenlogger`; liegt neben dem AppImage eine Datei `portable.txt`, bleiben sie im Ordner des AppImage. Manche Systeme brauchen für AppImages das Paket `libfuse2` (Ubuntu 22.04: `sudo apt install libfuse2`, Ubuntu 24.04: `libfuse2t64`); ohne FUSE startet es auch mit `--appimage-extract-and-run`.

**Wayland:** Auf Arbeitsoberflächen mit Wayland (z. B. Ubuntu, Fedora, KDE Plasma) starten alle Programme über **XWayland**. Unter reinem Wayland stürzte Qt beim Ziehen eines Diagramm- oder Wertefensters (Dock) ab; über XWayland lassen sich die Fenster zudem frei verschieben und abtrennen. Ein eigenes `QT_QPA_PLATFORM` gilt weiter; mit `PLC_WAYLAND=1` läuft das Programm unter Wayland, dann lassen sich die Docks nicht ziehen (Anordnung über das Menü *Ansicht*). Fehlt XWayland, gilt dasselbe automatisch.

Die Bibliothek **libplctag** (`libplctag.so`) wird beim Bauen aus dem Quelltext übersetzt und ist im AppImage enthalten.

## Debian-Paket (.deb)

Das Paket installiert das Programm fest ins System, mit Einträgen im Startmenü (*PLC Datenlogger*, *PLC Konfiguration*, *PLC IO-Check*) und Befehlen für das Terminal. Die benötigten Systembibliotheken (Qt-Grafik) installiert `apt` gleich mit:

``` console
sudo apt install ./plc-datenlogger_3.2.1_amd64.deb   # PC (x86_64)
sudo apt install ./plc-datenlogger_3.2.1_arm64.deb   # Raspberry Pi 4/5 (64-Bit-System), arm64
plc-datenlogger                     # Logger (mit Startbild)
plc-konfiguration                   # Konfigurationsprogramm
plc-iocheck                         # IO-Check
plc-ereignisse                      # Ereignis-Viewer
plc-datenlogger --headless anlage.json   # nur Aufzeichnung (z. B. als Dienst)
sudo apt remove plc-datenlogger     # entfernen (die Daten in ~/PLCDatenlogger bleiben)
```

Das Programm liegt unter `/usr/lib/PLCDatenlogger`, die Anleitung unter `/usr/share/doc/PLCDatenlogger`. Die Daten liegen wie beim AppImage in `~/PLCDatenlogger` (je Benutzer). Ein Update installiert man genauso mit der neueren `.deb`-Datei.

Welche Systeme passen? Wie beim AppImage braucht das Programm mindestens die glibc des Build-Systems; `apt` prüft das und lehnt das Paket auf zu alten Systemen ab:

- **amd64** (aus dem GitHub-Release): Ubuntu 22.04 und neuer, Debian 12 und neuer, Linux Mint 21 und neuer.
- **arm64** (aus dem GitHub-Release): Raspberry Pi OS Bookworm und Trixie (64 Bit), Ubuntu 22.04 und neuer, Debian 12 und neuer. Ein 32-Bit-Raspberry-Pi-OS wird nicht unterstützt (`dpkg --print-architecture` muss `arm64` zeigen). Bis Version 3.4.0 brauchte das arm64-Paket Ubuntu 24.04 bzw. Raspberry Pi OS Trixie.

**Erprobt:** Raspberry Pi mit Ubuntu 24.04 (arm64, `.deb` aus Version 3.4.0) – Steuerungen mit den Treibern `s7` und `clx` gleichzeitig, mit Webserver, mit Oberfläche und im Headless-Betrieb.

## Bauen

`build_appimage.sh` im Programmordner baut das AppImage für die Architektur des Rechners, auf dem es läuft:

``` console
sudo apt install python3-venv cmake build-essential file libxkbcommon-x11-0 libxcb-cursor0 \
     libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 libegl1 libfontconfig1 libdbus-1-3
./build_appimage.sh
# Ergebnis: dist/PLCDatenlogger-3.0.0-x86_64.AppImage (bzw. -aarch64)
#      und dist/plc-datenlogger_3.0.0_amd64.deb (bzw. _arm64)
```

- **x86_64** auf einem x86_64-Rechner bauen, **arm64** auf einem arm64-Rechner (Raspberry Pi 4/5 mit 64-Bit-System, Ubuntu arm64 …). PyInstaller kann nicht für eine andere Architektur übersetzen.
- Ohne arm64-Rechner: `./build_appimage.sh --docker arm64` baut in einem Docker-Container per QEMU-Emulation (langsam, aber auf jedem x86_64-PC mit Docker möglich).
- Das AppImage läuft auf Systemen mit **gleicher oder neuerer** glibc als das Build-System. Für möglichst viele Zielsysteme auf einem älteren System bauen (z. B. Ubuntu 22.04).
- Gibt es für PySide6 auf einem älteren arm64-System kein passendes Paket, die Qt-Pakete des Systems verwenden: `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtsvg` und `VENV_SYSTEM=1 ./build_appimage.sh`.
- Das `.deb`-Paket entsteht im selben Lauf aus denselben Programmdateien (benötigt `dpkg-deb`, auf Debian/Ubuntu immer vorhanden); `SKIP_DEB=1` schaltet es ab.
- **GitHub Actions**: Der Workflow `.github/workflows/appimage.yml` baut die AppImages und `.deb`-Pakete für x86_64 und arm64 automatisch, wenn das Projekt in einem GitHub-Repository liegt (Actions › AppImages › Run workflow, oder bei einem Tag `v*`).

---

← [Installationsdatei erstellen (Windows)](Installationsdatei-erstellen-Windows) · [macOS (Apple Silicon und Intel)](macOS-Apple-Silicon-und-Intel) →
