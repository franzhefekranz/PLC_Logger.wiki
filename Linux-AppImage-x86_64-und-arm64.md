# Linux: AppImage (x86_64 und arm64)

Für Linux gibt es das Programm als **AppImage**: eine einzelne Datei, die ohne Installation läuft. Sie enthält Logger, Konfigurationsprogramm und Ereignis-Viewer.

## Benutzen

``` console
chmod +x PLCDatenlogger-3.0.0-x86_64.AppImage        # einmalig: ausführbar machen
./PLCDatenlogger-3.0.0-x86_64.AppImage               # Logger (mit Startbild)
./PLCDatenlogger-3.0.0-x86_64.AppImage --konfig      # Konfigurationsprogramm
./PLCDatenlogger-3.0.0-x86_64.AppImage --ereignisse  # Ereignis-Viewer
./PLCDatenlogger-3.0.0-x86_64.AppImage --headless anlage.json   # nur Aufzeichnung (z. B. als Dienst)
```

Auf Raspberry Pi (64-Bit-System) und anderen arm64-Rechnern entsprechend die Datei `…-aarch64.AppImage`. Die Daten (Konfiguration, CSV, Archiv, Ereignisse, Sprachdateien) liegen in `~/PLCDatenlogger`; liegt neben dem AppImage eine Datei `portable.txt`, bleiben sie im Ordner des AppImage. Manche Systeme brauchen für AppImages das Paket `libfuse2` (Ubuntu 22.04: `sudo apt install libfuse2`, Ubuntu 24.04: `libfuse2t64`); ohne FUSE startet es auch mit `--appimage-extract-and-run`.

Die Bibliothek **libplctag** (`libplctag.so`) wird beim Bauen aus dem Quelltext übersetzt und ist im AppImage enthalten.

## Bauen

`build_appimage.sh` im Programmordner baut das AppImage für die Architektur des Rechners, auf dem es läuft:

``` console
sudo apt install python3-venv cmake build-essential file libxkbcommon-x11-0 libxcb-cursor0 \
     libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 libegl1 libfontconfig1 libdbus-1-3
./build_appimage.sh
# Ergebnis: dist/PLCDatenlogger-3.0.0-x86_64.AppImage (bzw. -aarch64)
```

- **x86_64** auf einem x86_64-Rechner bauen, **arm64** auf einem arm64-Rechner (Raspberry Pi 4/5 mit 64-Bit-System, Ubuntu arm64 …). PyInstaller kann nicht für eine andere Architektur übersetzen.
- Ohne arm64-Rechner: `./build_appimage.sh --docker arm64` baut in einem Docker-Container per QEMU-Emulation (langsam, aber auf jedem x86_64-PC mit Docker möglich).
- Das AppImage läuft auf Systemen mit **gleicher oder neuerer** glibc als das Build-System. Für möglichst viele Zielsysteme auf einem älteren System bauen (z. B. Ubuntu 22.04).
- Gibt es für PySide6 auf einem älteren arm64-System kein passendes Paket, die Qt-Pakete des Systems verwenden: `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtsvg` und `VENV_SYSTEM=1 ./build_appimage.sh`.
- **GitHub Actions**: Der Workflow `.github/workflows/appimage.yml` baut die AppImages für x86_64 und arm64 automatisch, wenn das Projekt in einem GitHub-Repository liegt (Actions › AppImages › Run workflow, oder bei einem Tag `v*`).

---

← [Installationsdatei erstellen (Windows)](Installationsdatei-erstellen-Windows) · [Hilfe und Kontexthilfe (F1)](Hilfe-und-Kontexthilfe-F1) →
