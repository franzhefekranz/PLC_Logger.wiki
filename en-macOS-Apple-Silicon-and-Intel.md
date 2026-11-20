# macOS (Apple Silicon and Intel)

For macOS the program is available as an **app** in a `.dmg` file: `PLCDatenlogger-<version>-macos-arm64.dmg` for Macs with Apple Silicon (M1, M2 …) and `…-macos-x86_64.dmg` for Intel Macs; both from macOS 12. The app contains the logger, configuration program, IO check and event viewer, plus the manual and the PLC templates.

> [!NOTE]
> The macOS version is built and tested automatically; it has been tried successfully on a Mac Neo (Apple Silicon) with a ControlLogix. Further feedback (e.g. via GitHub) is welcome.

**Installing:** open the DMG and drag **PLC Datenlogger** onto **Programme** (Applications). The app is not signed and notarized by Apple; macOS therefore blocks it at the first start. Start it once in the Finder with **right-click › Open** and confirm (newer macOS versions: *System Settings › Privacy & Security › Open Anyway*) or in the terminal:

``` console
xattr -dr com.apple.quarantine "/Applications/PLC Datenlogger.app"
```

**Usage:** the app starts the logger with the start screen. The configuration program opens from the logger (config editor); parameters as under Linux:

``` console
"/Applications/PLC Datenlogger.app/Contents/MacOS/PLC Datenlogger" --konfig
"/Applications/PLC Datenlogger.app/Contents/MacOS/PLC Datenlogger" --headless plant.json
```

The data is stored in `~/PLCDatenlogger`. As with Mac programs, the menu bar is at the top of the screen; shortcuts with `Ctrl` use `⌘` on the Mac. libplctag (driver `clx`) is included.

**Building:** `build_macos.sh` builds the app on a Mac for its architecture (needs Python 3.10+, the Xcode Command Line Tools and `cmake` for libplctag, e.g. `brew install cmake`); result `dist/PLC Datenlogger.app` and the `.dmg`. The workflow `.github/workflows/macos.yml` builds both variants on GitHub (Actions › macOS › Run workflow, or with a tag `v*`) and attaches the `.dmg` files to the release. With an Apple developer account the script signs with `MACOS_SIGN_ID="Developer ID Application: …"`; notarization then follows with `xcrun notarytool`.

---

← [Linux: AppImage and Debian package (x86_64 and arm64)](en-Linux-AppImage-and-Debian-package-x86_64-and-arm64) · [Reference: all menus, windows and controls](en-Reference-all-menus-windows-and-controls) →
