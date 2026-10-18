# Linux: AppImage (x86_64 and arm64)

For Linux the program is available as **AppImage**: a single file that runs without installation. It contains the logger, the configuration program and the event viewer.

## Usage

``` console
chmod +x PLCDatenlogger-3.0.0-x86_64.AppImage        # once: make executable
./PLCDatenlogger-3.0.0-x86_64.AppImage               # logger (with start screen)
./PLCDatenlogger-3.0.0-x86_64.AppImage --konfig      # configuration program
./PLCDatenlogger-3.0.0-x86_64.AppImage --ereignisse  # event viewer
./PLCDatenlogger-3.0.0-x86_64.AppImage --headless plant.json   # recording only (e.g. as service)
```

On Raspberry Pi (64-bit system) and other arm64 computers use the file `…-aarch64.AppImage` accordingly. The data (configuration, CSV, archive, events, language files) is stored in `~/PLCDatenlogger`; if a file `portable.txt` is next to the AppImage, it stays in the folder of the AppImage. Some systems need the package `libfuse2` for AppImages (Ubuntu 22.04: `sudo apt install libfuse2`, Ubuntu 24.04: `libfuse2t64`); without FUSE it also starts with `--appimage-extract-and-run`.

The library **libplctag** (`libplctag.so`) is compiled from source during the build and is contained in the AppImage.

## Building

`build_appimage.sh` in the program folder builds the AppImage for the architecture of the computer it runs on:

``` console
sudo apt install python3-venv cmake build-essential file libxkbcommon-x11-0 libxcb-cursor0 \
     libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 libegl1 libfontconfig1 libdbus-1-3
./build_appimage.sh
# result: dist/PLCDatenlogger-3.0.0-x86_64.AppImage (or -aarch64)
```

- Build **x86_64** on an x86_64 computer, **arm64** on an arm64 computer (Raspberry Pi 4/5 with 64-bit system, Ubuntu arm64 …). PyInstaller cannot compile for another architecture.
- Without an arm64 computer: `./build_appimage.sh --docker arm64` builds in a Docker container via QEMU emulation (slow, but possible on any x86_64 PC with Docker).
- The AppImage runs on systems with the **same or a newer** glibc than the build system. For as many target systems as possible, build on an older system (e.g. Ubuntu 22.04).
- If there is no suitable PySide6 package for an older arm64 system, use the Qt packages of the system: `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtsvg` and `VENV_SYSTEM=1 ./build_appimage.sh`.
- **GitHub Actions**: The workflow `.github/workflows/appimage.yml` builds the AppImages for x86_64 and arm64 automatically if the project is in a GitHub repository (Actions › AppImages › Run workflow, or with a tag `v*`).

---

← [Creating the setup file (Windows)](en-Creating-the-setup-file-Windows) · [Help and context help (F1)](en-Help-and-context-help-F1) →
