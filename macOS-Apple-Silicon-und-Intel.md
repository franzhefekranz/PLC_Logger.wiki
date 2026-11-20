# macOS (Apple Silicon und Intel)

Für macOS gibt es das Programm als **App** in einer `.dmg`-Datei: `PLCDatenlogger-<Version>-macos-arm64.dmg` für Macs mit Apple Silicon (M1, M2 …) und `…-macos-x86_64.dmg` für Intel-Macs; beide ab macOS 12. Die App enthält Logger, Konfigurationsprogramm, IO-Check und Ereignis-Viewer, dazu die Anleitung und die SPS-Vorlagen.

> [!NOTE]
> Die macOS-Fassung wird automatisch gebaut und getestet; auf einem Mac Neo (Apple Silicon) wurde sie mit einer ControlLogix erfolgreich erprobt. Weitere Rückmeldungen (z. B. über GitHub) sind willkommen.

**Installieren:** DMG öffnen und **PLC Datenlogger** auf **Programme** ziehen. Die App ist nicht bei Apple signiert und notarisiert; macOS blockiert sie deshalb beim ersten Start. Einmal im Finder mit **Rechtsklick › Öffnen** starten und bestätigen (neuere macOS-Versionen: *Systemeinstellungen › Datenschutz & Sicherheit › Dennoch öffnen*) oder im Terminal:

``` console
xattr -dr com.apple.quarantine "/Applications/PLC Datenlogger.app"
```

**Benutzen:** Die App startet den Logger mit Startbild. Das Konfigurationsprogramm öffnet sich aus dem Logger (Konfig-Editor); Parameter wie unter Linux:

``` console
"/Applications/PLC Datenlogger.app/Contents/MacOS/PLC Datenlogger" --konfig
"/Applications/PLC Datenlogger.app/Contents/MacOS/PLC Datenlogger" --headless anlage.json
```

Die Daten liegen in `~/PLCDatenlogger`. Die Menüleiste steht wie bei Mac-Programmen oben am Bildschirm; Tastenkürzel mit `Strg` gelten auf dem Mac mit `⌘`. libplctag (Treiber `clx`) ist enthalten.

**Bauen:** `build_macos.sh` baut auf einem Mac die App für dessen Architektur (benötigt Python 3.10+, die Xcode Command Line Tools und für libplctag `cmake`, z. B. `brew install cmake`); Ergebnis `dist/PLC Datenlogger.app` und die `.dmg`. Der Workflow `.github/workflows/macos.yml` baut beide Fassungen auf GitHub (Actions › macOS › Run workflow, oder bei einem Tag `v*`) und hängt die `.dmg` ans Release. Mit einem Apple-Entwicklerkonto signiert das Skript mit `MACOS_SIGN_ID="Developer ID Application: …"`; die Notarisierung folgt dann mit `xcrun notarytool`.

---

← [Linux: AppImage und Debian-Paket (x86_64 und arm64)](Linux-AppImage-und-Debian-Paket-x86_64-und-arm64) · [Referenz: alle Menüs, Fenster und Bedienelemente](Referenz-alle-Menüs-Fenster-und-Bedienelemente) →
