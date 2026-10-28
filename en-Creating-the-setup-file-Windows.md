# Creating the setup file (Windows)

Three standalone programs (`PLCLogger.exe`, `PLCKonfiguration.exe` and `PLCIOCheck.exe`) and a setup file can be created from the Python files. The following files are used:

| File                 | Task                                                                                                                                    |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `build.bat`          | Builds both programs with **PyInstaller** into *one* common folder (`dist\PLCDatenlogger`) and then the installer with **Inno Setup**.  |
| `installer.iss`      | Inno Setup script (program folder, start menu, optional desktop icons, uninstallation, manual).                                         |
| `tools/make_icon.py` | Creates missing icon files (`app.ico` from the standard icon, `app.png` for the AppImage from `app.ico`); existing ones stay unchanged. |
| `requirements.txt`   | Required Python packages (incl. PyInstaller and docutils for the build).                                                                |

**Requirements:** Python 3.9 or newer (64 bit), internet access on the first run (pip) and, for the installer, **Inno Setup 7 or 6** (`https://jrsoftware.org/isinfo.php`).

**Procedure:**

1.  The folder structure of the project is kept (program files in `src`, manual in `doc`, build files in the project folder; see overview).

2.  Start `build.bat` in the project folder (double-click or command prompt).

    ``` console
    build.bat              everything: environment, programs, installer
    build.bat exe          only the programs (dist\PLCDatenlogger)
    build.bat installer    only the installer (requires an existing dist\)
    build.bat doc          only the manual (HTML and PDF, German and English)
    ```

3.  Result: `dist\PLCDatenlogger` (runs without installation) and `installer\PLCDatenlogger_Setup_<version>.exe`.

The script creates a virtual environment `.venv`, installs the packages, creates the icon if needed and builds both programs. The German manual (`bedienungsanleitung.html`) and the English one (`user_manual.html`) are generated as well. The version number is set at the top of `build.bat` under `VERSION`. Icon and logo are the files `app.ico` and `logo.png` in the project folder; simply replace them to change them (icon preferably with 256×256 pixels for a sharp symbol in Explorer and taskbar).

**Data location:** The installed programs do **not** write the configuration (`plc_config.json`), CSV files and archive to the program folder (which is usually write-protected), but to `%APPDATA%\\PLCDatenlogger`. The data is kept when uninstalling and during updates. If everything is to be stored next to the programs (portable operation on a USB stick), put an empty file `portable.txt` next to the `.exe` files.

**Notes:**

- The `.exe` files contain Python and all libraries (`plctag.dll` and the libraries of all built-in drivers – python-snap7, s7commplus, pycomm3, cryptography – are included; if `plctag.dll` is missing next to `build.bat`, the script downloads it once from the GitHub release of libplctag); nothing has to be installed on the target computer.
- The logger starts the configuration via **Config editor** in the toolbar (`PLCKonfiguration.exe` in the same folder); `PLCIOCheck.exe` is the IO check as a program of its own (start menu *PLC IO-Check*).
- If the build fails, the cause is in the messages of the window (frequently: no internet for pip, Python not in PATH, virus scanner locks `dist`). With `build.bat exe` the steps can be repeated separately.

## Portable version (without installation)

Instead of the installer, a ZIP package can be created that is only unpacked – e.g. onto a USB stick or into any folder:

``` console
build.bat portable
```

Result: `dist\PLCDatenlogger_portable_<version>.zip` (`build.bat` without parameter creates the ZIP in addition to the installer). Usage:

1.  Unpack the ZIP (right-click › *Extract all*).
2.  Start `PLCKonfiguration.exe` or `PLCLogger.exe` in the unpacked folder. Neither an installation nor administrator rights are required.

The package contains the file `portable.txt`. It switches on portable operation: configuration, CSV files, archive and log file are then stored **in the unpacked folder** instead of under `%APPDATA%`. The folder must therefore be writable (so do not unpack it under `C:\Program Files`). To remove the program, simply delete the folder. For an update, unpack the new program files over the old folder; configuration and recordings are kept.

<div class="note">

<div class="title">

Note

</div>

On the first start of a downloaded `.exe` Windows SmartScreen may warn (*More info › Run anyway*), because the programs are not signed. Via *Properties › Unblock* of the ZIP file this can be lifted for all files before unpacking.

</div>

## Building on GitHub (without a Windows PC of your own)

If the project is in a GitHub repository, the workflow `.github/workflows/windows.yml` builds the **portable ZIP** and the **installer** on a Windows machine of GitHub:

- **Manually:** *Actions › Windows › Run workflow*. The files are then in the summary of the run under *Artifacts* (`windows-portable` and `windows-setup`).
- **With a tag** `v*` (e.g. `v3.0.0`): additionally as files of a GitHub release, together with the AppImages. The text of the release comes from `CHANGELOG.md`.

The build uses `build.bat` as on your own PC. Images of the manual (folder `doc/images`) are included if they are in the repository.

**Version number:** It is defined in exactly one place, `APP_VERSION` in `src/plc_common.py`; `build.bat`, `build_appimage.sh`, the installer, the PDF manual and the *About* dialog read it from there. The number follows the scheme `MAJOR.MINOR.PATCH` (incompatible change / new features / bug fixes); the changes are listed in `CHANGELOG.md` (German). New version and release:

``` console
python tools/bump_version.py minor --tag    # e.g. 3.0.0 -> 3.1.0: number, CHANGELOG, commit, tag
git push && git push origin v3.1.0          # push the tag: GitHub builds installer, ZIP and AppImages
```

If the tag does not match `APP_VERSION`, the workflow stops.

**Automatic tests:** the workflow `.github/workflows/tests.yml` runs on every push on Linux and Windows: program logic, web server, notifications, OPC UA server, language files and manual as well as the user interface with real PySide6 (without a screen). Failures appear as annotations on the run. Locally:

``` console
pip install pytest
python -m pytest tests
```

**Manual as PDF:** This manual can be created as PDF with Sphinx – without LaTeX, via rinohtype:

``` console
pip install -r doc/requirements.txt
python tools/build_doc.py              # -> dist\PLC_Datenlogger_Bedienungsanleitung_<version>.pdf
python tools/build_doc.py --lang en    # -> dist\PLC_Datenlogger_User_Manual_<version>.pdf
python tools/build_doc.py --html       # additionally HTML preview in build\doc\html
```

It is easier with `build.bat doc` (Windows) or `./build_appimage.sh doc` or `./build_macos.sh doc` (Linux, macOS): the script creates a Python environment with the tools if needed and builds only the manual – HTML (`doc\*.html`) and PDF in German and English (`build\doc\Bedienungsanleitung.pdf`, `User_Manual.pdf` and copies with version number in `dist`). On an error it shows the last messages; the complete ones are in `build\doc\pdf_de.log` or `pdf_en.log`.

The settings are in `doc/conf.py`, the layout in `doc/pdf.rtt` (template) and `doc/pdf.rts` (fonts, page breaks). The German manual is `doc/bedienungsanleitung.rst`, the English one `doc/user_manual.rst`. The version number comes from `APP_VERSION` in `src/plc_common.py`. `build.bat` creates the PDFs automatically and puts them, in addition to the HTML manuals, into the installer (start menu entries for the manual) and into the portable ZIP (folder `Doku`). If a PDF fails, `build.bat` shows a note and continues without it.

**Wiki:** The workflow `.github/workflows/wiki.yml` regenerates the GitHub wiki with every change of the manual (or of the images): one page per chapter, with sidebar and images (tool `tools/make_wiki.py`, requires pandoc). Enable the wiki in the repository once beforehand and create the first page. Do not edit the wiki pages by hand – they are overwritten on the next run.

---

← [Developing drivers](en-Developing-drivers) · [Linux: AppImage and Debian package (x86_64 and arm64)](en-Linux-AppImage-and-Debian-package-x86_64-and-arm64) →
