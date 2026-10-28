# Linux: AppImage and Debian package (x86_64 and arm64)

For Linux the program is available as **AppImage**: a single file that runs without installation. It contains the logger, the configuration program, the IO check and the event viewer. Alternatively the same program is available as **Debian package** (`.deb`) for Debian, Ubuntu, Linux Mint and Raspberry Pi OS, see [Debian package](#debian-package-deb).

## Usage

``` console
chmod +x PLCDatenlogger-3.0.0-x86_64.AppImage        # once: make executable
./PLCDatenlogger-3.0.0-x86_64.AppImage               # logger (with start screen)
./PLCDatenlogger-3.0.0-x86_64.AppImage --konfig      # configuration program
./PLCDatenlogger-3.0.0-x86_64.AppImage --ereignisse  # event viewer
./PLCDatenlogger-3.0.0-x86_64.AppImage --headless plant.json   # recording only (e.g. as service)
```

On Raspberry Pi (64-bit system) and other arm64 computers use the file `…-aarch64.AppImage` accordingly. The data (configuration, CSV, archive, events, language files) is stored in `~/PLCDatenlogger`; if a file `portable.txt` is next to the AppImage, it stays in the folder of the AppImage. Some systems need the package `libfuse2` for AppImages (Ubuntu 22.04: `sudo apt install libfuse2`, Ubuntu 24.04: `libfuse2t64`); without FUSE it also starts with `--appimage-extract-and-run`.

**Wayland:** On desktops with Wayland (e.g. Ubuntu, Fedora, KDE Plasma) all programs start via **XWayland**. Under pure Wayland, Qt crashed when dragging a chart or value window (dock); via XWayland the windows can also be moved and detached freely. An own `QT_QPA_PLATFORM` still applies; with `PLC_WAYLAND=1` the program runs under Wayland, then the docks cannot be dragged (arrangement via the menu *View*). If XWayland is missing, the same applies automatically.

The library **libplctag** (`libplctag.so`) is compiled from source during the build and is contained in the AppImage.

## Debian package (.deb)

The package installs the program permanently into the system, with start menu entries (*PLC Datenlogger*, *PLC Configuration*, *PLC IO check*) and terminal commands. `apt` installs the required system libraries (Qt graphics) along with it:

``` console
sudo apt install ./plc-datenlogger_3.2.1_amd64.deb   # PC (x86_64)
sudo apt install ./plc-datenlogger_3.2.1_arm64.deb   # Raspberry Pi 4/5 (64-bit system), arm64
plc-datenlogger                     # logger (with start screen)
plc-konfiguration                   # configuration program
plc-iocheck                         # IO check
plc-ereignisse                      # event viewer
plc-datenlogger --headless plant.json    # recording only (e.g. as service)
sudo apt remove plc-datenlogger     # remove (the data in ~/PLCDatenlogger is kept)
```

The program is installed in `/usr/lib/PLCDatenlogger`, the manual in `/usr/share/doc/PLCDatenlogger`. As with the AppImage, the data is stored in `~/PLCDatenlogger` (per user). An update is installed the same way with the newer `.deb` file.

Which systems are suitable? As with the AppImage, the program needs at least the glibc of the build system; `apt` checks this and refuses the package on systems that are too old:

- **amd64** (from the GitHub release): Ubuntu 22.04 and newer, Debian 12 and newer, Linux Mint 21 and newer.
- **arm64** (from the GitHub release): Raspberry Pi OS Bookworm and Trixie (64-bit), Ubuntu 22.04 and newer, Debian 12 and newer. A 32-bit Raspberry Pi OS is not supported (`dpkg --print-architecture` must show `arm64`). Up to version 3.4.0 the arm64 package needed Ubuntu 24.04 or Raspberry Pi OS Trixie.

**Tried:** Raspberry Pi with Ubuntu 24.04 (arm64, `.deb` from version 3.4.0) – controllers with the drivers `s7` and `clx` at the same time, with web server, with user interface and in headless operation.

## Building

`build_appimage.sh` in the program folder builds the AppImage for the architecture of the computer it runs on:

``` console
sudo apt install python3-venv cmake build-essential file libxkbcommon-x11-0 libxcb-cursor0 \
     libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 libegl1 libfontconfig1 libdbus-1-3
./build_appimage.sh
# result: dist/PLCDatenlogger-3.0.0-x86_64.AppImage (or -aarch64)
#     and dist/plc-datenlogger_3.0.0_amd64.deb (or _arm64)
```

- Build **x86_64** on an x86_64 computer, **arm64** on an arm64 computer (Raspberry Pi 4/5 with 64-bit system, Ubuntu arm64 …). PyInstaller cannot compile for another architecture.
- Without an arm64 computer: `./build_appimage.sh --docker arm64` builds in a Docker container via QEMU emulation (slow, but possible on any x86_64 PC with Docker).
- The AppImage runs on systems with the **same or a newer** glibc than the build system. For as many target systems as possible, build on an older system (e.g. Ubuntu 22.04).
- If there is no suitable PySide6 package for an older arm64 system, use the Qt packages of the system: `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtsvg` and `VENV_SYSTEM=1 ./build_appimage.sh`.
- The `.deb` package is created in the same run from the same program files (needs `dpkg-deb`, always present on Debian/Ubuntu); `SKIP_DEB=1` switches it off.
- **GitHub Actions**: The workflow `.github/workflows/appimage.yml` builds the AppImages and `.deb` packages for x86_64 and arm64 automatically if the project is in a GitHub repository (Actions › AppImages › Run workflow, or with a tag `v*`).

---

← [Creating the setup file (Windows)](en-Creating-the-setup-file-Windows) · [macOS (Apple Silicon and Intel)](en-macOS-Apple-Silicon-and-Intel) →
