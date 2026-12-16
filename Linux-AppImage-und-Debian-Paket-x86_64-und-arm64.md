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

**Aktualisieren:** Ab Version 3.29.0 enthält das AppImage eine Update-Information, die auf die neueste Version auf GitHub verweist; die dazu nötige `.zsync`-Datei liegt im Release neben dem AppImage. Programme wie *AppImageUpdate* oder *Gear Lever* laden damit nur die geänderten Teile herunter (`appimageupdatetool PLCDatenlogger-…-x86_64.AppImage`). Ohne solches Programm lädt man einfach die neue Datei herunter und ersetzt die alte; die Daten in `~/PLCDatenlogger` bleiben erhalten. Softwarezentren (GNOME Software, KDE Discover) und der AppImage-Katalog zeigen über die mitgelieferten AppStream-Daten Beschreibung und Bilder an.

## Debian-Paket (.deb)

Das Paket installiert das Programm fest ins System, mit Einträgen im Startmenü (*PLC Datenlogger*, *PLC Konfiguration*, *PLC IO-Check*) und Befehlen für das Terminal. Die benötigten Systembibliotheken (Qt-Grafik) installiert `apt` gleich mit:

``` console
sudo apt install ./plc-datenlogger_3.2.1_amd64.deb   # PC (x86_64)
sudo apt install ./plc-datenlogger_3.2.1_arm64.deb   # Raspberry Pi 4/5 (64-Bit-System), arm64
plc-datenlogger                     # Logger (mit Startbild)
plc-konfiguration                   # Konfigurationsprogramm
plc-iocheck                         # IO-Check
plc-ereignisse                      # Ereignis-Viewer
plc-netzwerk                        # Netzwerk-Panel für einen Touchscreen (Raspberry Pi)
plc-datenlogger --headless anlage.json   # nur Aufzeichnung (z. B. als Dienst)
sudo apt remove plc-datenlogger     # entfernen (die Daten in ~/PLCDatenlogger bleiben)
```

Das Programm liegt unter `/usr/lib/PLCDatenlogger`, die Anleitung unter `/usr/share/doc/PLCDatenlogger`. Die Daten liegen wie beim AppImage in `~/PLCDatenlogger` (je Benutzer). Ein Update installiert man genauso mit der neueren `.deb`-Datei.

Welche Systeme passen? Wie beim AppImage braucht das Programm mindestens die glibc des Build-Systems; `apt` prüft das und lehnt das Paket auf zu alten Systemen ab:

- **amd64** (aus dem GitHub-Release): Ubuntu 22.04 und neuer, Debian 12 und neuer, Linux Mint 21 und neuer.
- **arm64** (aus dem GitHub-Release): Raspberry Pi OS Bookworm und Trixie (64 Bit), Ubuntu 22.04 und neuer, Debian 12 und neuer. Ein 32-Bit-Raspberry-Pi-OS wird nicht unterstützt (`dpkg --print-architecture` muss `arm64` zeigen). Bis Version 3.4.0 brauchte das arm64-Paket Ubuntu 24.04 bzw. Raspberry Pi OS Trixie.

**Erprobt:** Raspberry Pi mit Ubuntu 24.04 (arm64, `.deb` aus Version 3.4.0) – Steuerungen mit den Treibern `s7` und `clx` gleichzeitig, mit Webserver, mit Oberfläche und im Headless-Betrieb.

## Raspberry Pi als Datenlogger einrichten

Schritt für Schritt vom leeren Raspberry Pi 4 (oder 5) zum Dauerbetrieb: Logger ohne Oberfläche als Dienst, Werte in VictoriaMetrics, Anzeige im Browser (Webserver des Loggers, Grafana). Alles liegt auf einer **SSD am USB-3-Anschluss** – sie hält das ständige Schreiben viel besser aus als eine SD-Karte.

**Welches System?** Empfohlen: **Ubuntu Server 24.04 LTS (64 Bit)** – darauf ist der Logger erprobt, Updates gibt es bis 2029. Der Pi startet **ohne Desktop**; ein Desktop (XFCE) läuft nur bei Bedarf über **Remotedesktop (xrdp)**. Auf einem angeschlossenen **Touchscreen** zeigt das **Netzwerk-Panel** die IP-Adressen und stellt Ethernet und WLAN ein (Schritt 7). Alternativen: Raspberry Pi OS Lite (64 Bit, bringt NetworkManager schon mit) oder DietPi (sehr schlank) – das `.deb` passt zu beiden, dort ist der Logger aber noch nicht erprobt.

**Hardware:** Raspberry Pi 4 mit mindestens 4 GB (2 GB genügen ohne Remotedesktop und Grafana), Netzteil 5,1 V/3 A, Kühlkörper oder Lüfter, SSD im USB-3-Gehäuse an einem **blauen** USB-Anschluss, optional ein Touchscreen (z. B. Waveshare, HDMI mit USB-Touch oder DSI).

**1. System direkt auf die SSD schreiben** (am PC, mit dem *Raspberry Pi Imager*):

1.  Gerät *Raspberry Pi 4*, Betriebssystem *Other general-purpose OS › Ubuntu › Ubuntu Server 24.04.x LTS (64-bit)*, Speicher: die **SSD** (per USB am PC).
2.  In den Einstellungen des Imagers: Rechnername (z. B. `logger-kessel`), Benutzer und Passwort, Zeitzone *Europe/Berlin*, Tastatur *de*, **SSH einschalten**, bei Bedarf WLAN.
3.  Schreiben, SSD an den Pi, **ohne SD-Karte** einschalten. Ein Pi 4 mit Bootloader ab September 2020 startet dann von USB. Startet er nicht: einmal Raspberry Pi OS von einer SD-Karte starten und `sudo rpi-eeprom-update -a` sowie in `sudo raspi-config` unter *Advanced Options › Boot Order* „USB Boot“ wählen.
4.  Anmelden: `ssh benutzer@logger-kessel` (oder die IP-Adresse aus dem Router). Prüfen: `findmnt -n -o SOURCE /` zeigt `/dev/sda2` – das System läuft von der SSD.

*Variante: System auf SD-Karte, Daten auf der SSD.* Dann die SSD beim Start einhängen (Achtung: `mkfs` löscht die SSD):

``` console
lsblk                                        # SSD finden, z. B. /dev/sda1
sudo mkfs.ext4 -L daten /dev/sda1            # nur bei einer neuen, leeren SSD
sudo mkdir -p /data
echo 'LABEL=daten /data ext4 defaults,noatime,nofail,x-systemd.device-timeout=30 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a && df -h /data
sudo mkdir -p /data/PLCDatenlogger && sudo chown $USER: /data/PLCDatenlogger
ln -s /data/PLCDatenlogger ~/PLCDatenlogger      # gibt es ~/PLCDatenlogger schon: siehe unten
ls -l ~/PLCDatenlogger                           # zeigt -> /data/PLCDatenlogger
```

`nofail` sorgt dafür, dass der Pi auch ohne SSD startet. Der Link legt Konfiguration, CSV-Dateien, Archiv und Logdatei des Loggers auf die SSD (die SD-Karte nutzt sich sonst ab); die Daten von VictoriaMetrics kommen in Schritt 6 dazu. Gibt es `~/PLCDatenlogger` schon (Logger lief bereits), zuerst den Logger beenden und den Ordner umziehen:

``` console
sudo systemctl stop plc-datenlogger              # bzw. Headless-Logger im Konfigurationsprogramm beenden
cp -a ~/PLCDatenlogger/. /data/PLCDatenlogger/
mv ~/PLCDatenlogger ~/PLCDatenlogger.alt
ln -s /data/PLCDatenlogger ~/PLCDatenlogger
sudo systemctl start plc-datenlogger
rm -r ~/PLCDatenlogger.alt                       # erst wenn alles läuft
```

Der Pfad `~/PLCDatenlogger/…` bleibt dabei gleich – Dienste und Starter brauchen keine Änderung, nur im Dienst des Loggers (Schritt 5) die Zeile `RequiresMountsFor=/data`.

**2. Grundeinrichtung:**

``` console
sudo apt update && sudo apt full-upgrade -y && sudo reboot
timedatectl                                  # Zeitzone und „System clock synchronized: yes“?
```

- **Uhrzeit:** Der Pi 4 hat keine batteriegepufferte Uhr. Ohne Zeitserver stimmt die Zeit nach einem Stromausfall nicht – und damit die Zeitstempel. Im Anlagennetz ohne Internet einen erreichbaren Zeitserver eintragen (`/etc/systemd/timesyncd.conf`, Zeile `NTP=192.168.0.1`, dann `sudo systemctl restart systemd-timesyncd`) oder ein RTC-Modul verwenden.

- **Netzwerk über NetworkManager:** Das Netzwerk-Panel (Schritt 7) und `nmcli` stellen Ethernet und WLAN ein. Ubuntu Server nutzt dafür zunächst systemd-networkd; umstellen (am besten mit Tastatur und Bildschirm am Pi, die SSH-Verbindung kann dabei abbrechen):

  ``` console
  sudo apt install -y network-manager
  echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
  printf 'network:\n  version: 2\n  renderer: NetworkManager\n' | sudo tee /etc/netplan/01-network-manager.yaml
  sudo rm -f /etc/netplan/50-cloud-init.yaml
  sudo touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf
  sudo chmod 600 /etc/netplan/*.yaml && sudo netplan apply && sudo reboot
  ```

  Danach bezieht Ethernet die Adresse per DHCP; eine feste Adresse im Steuerungsnetz stellt man im Panel ein oder mit `nmcli` (WLAN aus dem Imager im Panel neu verbinden):

  ``` console
  nmcli device                                 # Schnittstellen und Verbindungen
  sudo nmcli connection modify "Wired connection 1" ipv4.method manual \
       ipv4.addresses 192.168.0.50/24 ipv4.gateway 192.168.0.1 ipv4.dns 192.168.0.1
  sudo nmcli connection up "Wired connection 1"
  ```

**3. Remotedesktop (XFCE und xrdp)** – ein Desktop nur bei Bedarf: Der Pi startet weiter ohne Oberfläche (auf dem Display läuft das Netzwerk-Panel), am PC öffnet eine Remotedesktopverbindung eine XFCE-Sitzung auf dem Pi.

*a) Pakete installieren* – mit `--no-install-recommends`, sonst holt `xfce4` den Anmeldebildschirm `lightdm` mit, der beim Start den Desktop auf dem Display des Pi öffnen würde. `xorgxrdp` ist der Grafikteil von xrdp und muss deshalb ausdrücklich dabei sein:

``` console
sudo apt update
sudo apt install -y --no-install-recommends xfce4 xfce4-terminal xfce4-taskmanager \
     thunar mousepad dbus-x11 xrdp xorgxrdp fonts-dejavu adwaita-icon-theme
sudo snap install firefox                        # Browser für Grafana (optional)
```

*b) Beim Start keinen Desktop* – der Pi bleibt im Textmodus, auch wenn später doch ein Anmeldebildschirm installiert wird:

``` console
sudo systemctl set-default multi-user.target
systemctl get-default                            # muss multi-user.target zeigen
```

*c) xrdp einrichten* – XFCE als Sitzung für den Benutzer, Zugriff auf das Zertifikat, Dienst einschalten:

``` console
echo xfce4-session > ~/.xsession                 # für jeden Benutzer, der sich anmeldet
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
systemctl status xrdp                            # active (running)
```

*d) Rückfrage „Authentifizierung erforderlich“ abstellen* – ohne diese Regel fragt XFCE in der Remotesitzung nach jedem Anmelden nach dem Passwort für ein „farbverwaltetes Gerät“ (colord). Datei `/etc/polkit-1/rules.d/45-xrdp-colord.rules`:

``` javascript
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.color-manager.") == 0 && subject.isInGroup("sudo")) {
        return polkit.Result.YES;
    }
});
```

*e) Verbinden:* Am PC mit *Remotedesktopverbindung* (Windows: `mstsc`, Linux: Remmina, macOS: *Windows App*) zu `logger-kessel` (Port 3389) verbinden, Sitzung *Xorg*, Benutzer und Passwort des Pi. Die folgenden Schritte lassen sich dann bequem im Terminal der Sitzung erledigen; anschließend laufen dort Konfigurationsprogramm, Logger-Oberfläche, IO-Check und Grafana im Browser (Starter aus Schritt 6); **Datei › Headless-Logger anzeigen/beenden …** sieht den Logger-Dienst, weil er unter demselben Benutzer läuft. Abmelden über das XFCE-Menü beendet die Sitzung; nur das Fenster zu schließen lässt sie weiterlaufen (beim nächsten Verbinden geht es dort weiter).

Bleibt das Fenster nach der Anmeldung schwarz oder schließt sich sofort: `~/.xsession` prüfen und die Meldungen ansehen (`cat ~/.xsession-errors`, `sudo journalctl -u xrdp-sesman`). Derselbe Benutzer darf nicht gleichzeitig am Display des Pi grafisch angemeldet sein – das ist hier wegen `multi-user.target` ohnehin nicht der Fall.

*Alternative Lubuntu (LXQt):* sieht wie die Programme des Loggers aus (ebenfalls Qt), ist aber deutlich größer (viele Zusatzprogramme, eigener Anmeldebildschirm `sddm`, der wegen `multi-user.target` ungenutzt bleibt); XFCE läuft mit xrdp am zuverlässigsten. Statt a) und der ersten Zeile von c):

``` console
sudo apt install -y lubuntu-desktop xrdp xorgxrdp
echo startlxqt > ~/.xsession
```

**4. Logger installieren** (Versionsnummer anpassen):

``` console
VER=3.30.0
wget https://github.com/franzhefekranz/PLC_Logger/releases/download/v$VER/plc-datenlogger_${VER}_arm64.deb
sudo apt install ./plc-datenlogger_${VER}_arm64.deb
```

Die Konfiguration am PC mit dem Konfigurationsprogramm erstellen (Steuerungen, Variablen, Reiter *Webserver & Headless*: Webserver an, *Headless-Modus* an, Reiter *Datenbank*: VictoriaMetrics, Server `127.0.0.1`, Port 8428) und auf den Pi kopieren:

``` console
scp anlage.json benutzer@logger-kessel:~/PLCDatenlogger/   # am PC
plc-datenlogger ~/PLCDatenlogger/anlage.json     # am Pi per SSH: Probelauf, Strg+C beendet
```

Ob der Logger mit oder ohne Oberfläche läuft, bestimmt der Schalter *Headless-Modus* in der Konfiguration. Ohne grafische Sitzung (Dienst, SSH) läuft er immer headless; im Remotedesktop (Schritt 3) öffnet `plc-datenlogger` mit ausgeschaltetem Schalter die Oberfläche – dann vorher den Dienst beenden, sonst lesen zwei Logger dieselben Steuerungen.

**5. Logger als Dienst** – startet beim Einschalten und nach einem Absturz neu. Datei `/etc/systemd/system/plc-datenlogger.service` (Benutzername anpassen):

``` ini
[Unit]
Description=PLC Datenlogger (headless)
After=network-online.target docker.service
Wants=network-online.target
# RequiresMountsFor=/data          # nur bei Daten auf der SSD (Schritt 1): erst starten, wenn sie eingehängt ist

[Service]
User=benutzer
ExecStart=/usr/bin/plc-datenlogger /home/benutzer/PLCDatenlogger/anlage.json
Restart=on-failure
RestartSec=10
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

``` console
sudo systemctl daemon-reload
sudo systemctl enable --now plc-datenlogger
systemctl status plc-datenlogger                 # läuft?
tail -f ~/PLCDatenlogger/plc_logger.log          # Meldungen
sudo systemctl stop plc-datenlogger              # beenden (CSV wird sauber geschlossen)
```

`Restart=on-failure` startet nur nach einem Absturz neu – wird der Logger im Konfigurationsprogramm ([Headless-Betrieb](Headless-Betrieb-nur-Aufzeichnung)) oder mit `systemctl stop` beendet, bleibt er aus.

**6. VictoriaMetrics und Grafana** (Docker). VictoriaMetrics läuft dauerhaft und startet nach jedem Neustart wieder; **Grafana nur bei Bedarf** – für die laufende Anzeige gibt es den Webserver des Loggers (`http://logger-kessel:8080`):

``` console
sudo apt install -y docker.io docker-compose-v2 git curl
sudo usermod -aG docker $USER  # danach ab- und wieder anmelden (ssh)
git clone --depth 1 https://github.com/franzhefekranz/PLC_Logger.git ~/plc-docker
cd ~/plc-docker/docker && cp .env.example .env
nano .env                     # GRAFANA_PASSWORD setzen, VM_RETENTION (z. B. 1y)
cp grafana-bei-bedarf.yml docker-compose.override.yml   # Grafana nicht automatisch starten
docker compose up -d --no-deps victoriametrics
docker compose ps
```

`--no-deps` startet nur VictoriaMetrics (ohne die übrigen Datenbanken der Testumgebung).

*System auf SD-Karte, Daten auf der SSD* (Variante aus Schritt 1): VictoriaMetrics speichert sonst in einem Docker-Volume auf der SD-Karte. So kommen die Daten nach `/data`:

1.  **Docker auf die SSD warten lassen** – sonst startet VictoriaMetrics nach dem Booten eventuell, bevor die SSD eingehängt ist, und schreibt unbemerkt auf die SD-Karte. `sudo systemctl edit docker` und zwischen den Kommentarzeilen eintragen:

    ``` ini
    [Unit]
    RequiresMountsFor=/data
    ```

2.  **Ordner statt Volume:** in `~/plc-docker/docker/docker-compose.override.yml` (oben aus `grafana-bei-bedarf.yml` angelegt; `docker-compose.yml` bleibt unverändert, `git pull` geht weiter) ergänzen:

    ``` yaml
    services:
      grafana:
        restart: "no"
      victoriametrics:
        volumes:
          - /data/victoriametrics:/storage
    ```

3.  **Vorhandene Daten mitnehmen** (nur wenn schon aufgezeichnet wurde) und neu starten:

    ``` console
    docker compose stop victoriametrics
    docker volume ls | grep victoria             # Name, meist docker_victoriametrics-data
    sudo mkdir -p /data/victoriametrics
    sudo cp -a /var/lib/docker/volumes/docker_victoriametrics-data/_data/. /data/victoriametrics/
    docker compose up -d --no-deps victoriametrics
    docker inspect plc-victoriametrics --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'
    ```

    Die letzte Zeile muss `/data/victoriametrics -> /storage` zeigen. **Speicherplatz …** im Konfigurationsprogramm zeigt, ob die Aufzeichnungen da sind; danach das alte Volume löschen: `docker volume rm docker_victoriametrics-data`.

Alternativ zieht `{"data-root": "/data/docker"}` in `/etc/docker/daemon.json` Docker komplett auf die SSD (mit Grafana und den Images; `RequiresMountsFor` ist auch dann nötig).

**Grafana** starten und beenden:

``` console
~/plc-docker/docker/grafana.sh start     # startet, wartet bis bereit, öffnet im Desktop den Browser
~/plc-docker/docker/grafana.sh stop      # beenden (VictoriaMetrics läuft weiter)
~/plc-docker/docker/desktop-starter.sh   # einmal im Remotedesktop: Starter „Grafana starten/beenden“
```

Die Starter liegen danach auf dem Desktop und im Anwendungsmenü der Remotedesktop-Sitzung (Schritt 3); ohne Desktop genügt `grafana.sh start` per SSH und der Browser am PC. Grafana: `http://logger-kessel:3000`, die Datenquelle *VictoriaMetrics* ist schon eingerichtet; das Dashboard aus **Datei › Grafana-Dashboard exportieren …** über *Dashboards › New › Import* hochladen. Nach einem Neustart des Pi ist Grafana aus.

**Vom PC auf die Datenbank zugreifen:** VictoriaMetrics ist im ganzen Netzwerk erreichbar (Docker gibt Port 8428 auf allen Schnittstellen des Pi frei).

- **Logger am PC (Lesemodus):** In der Konfiguration im Reiter *Datenbank* als Server den Namen oder die IP-Adresse des Pi eintragen (`logger-kessel` bzw. `192.168.0.50`) statt `127.0.0.1`; Projekt und Tabelle wie auf dem Pi. Dann im Logger **Datei › Aus Datenbank laden …** ([Lesemodus](Datenbank-Aufzeichnung#lesemodus-aufzeichnungen-aus-der-datenbank-anzeigen)). Am einfachsten steht der Name des Pi schon in der Konfiguration, die auf dem Pi läuft – der Logger dort erreicht sich darüber ebenfalls, und PC und Pi verwenden dieselbe Datei.
- **Speicherplatz …** im Konfigurationsprogramm zeigt die Belegung der Datenbank auf dem Pi.
- **Weboberfläche von VictoriaMetrics:** `http://logger-kessel:8428/vmui`.
- **Grafana am PC** statt auf dem Pi: Datenquelle vom Typ *Prometheus* mit der URL `http://logger-kessel:8428`, dann das exportierte Dashboard importieren.

**Absichern:** VictoriaMetrics hat keine Anmeldung – jeder im Netz kann Daten lesen, aber auch schreiben und löschen. In einem abgeschotteten Steuerungsnetz ist das meist in Ordnung, sonst eine der beiden Möglichkeiten (danach `docker compose up -d --no-deps victoriametrics`):

- **Passwort:** in `~/plc-docker/docker/docker-compose.yml` beim Dienst `victoriametrics` unter `command:` ergänzen

  ``` yaml
  - -httpAuth.username=logger
  - -httpAuth.password=geheim
  ```

  und im Konfigurationsprogramm (Reiter *Datenbank*) Benutzer und Passwort eintragen – auf dem Pi und am PC; der Logger meldet sich dann mit HTTP Basic an. In Grafana bei der Datenquelle *Basic auth* einschalten (bei der Datenquelle des Pi unter *Connections › Data sources › VictoriaMetrics*).

- **Nur ein Netz freigeben:** unter `ports:` die Adresse des Pi im gewünschten Netz voranstellen, z. B. `"192.168.0.50:8428:8428"` statt `"8428:8428"` (der Logger auf dem Pi verwendet dann ebenfalls diese Adresse statt `127.0.0.1`).

Eine Firewall wie `ufw` hilft hier nicht: Docker trägt freigegebene Ports selbst in die Regeln ein und umgeht sie.

**7. Netzwerk-Panel auf dem Touchscreen** (`plc-netzwerk`): bildschirmfüllend, ohne Desktop. Es zeigt Rechnername, Uhrzeit, Ethernet und WLAN mit IP-Adressen, den Zustand des Logger-Dienstes und die Adresse des Webservers mit QR-Code (zum Öffnen am Tablet). Die Schaltflächen **Ethernet** und **WLAN** stellen DHCP oder eine feste Adresse (IP/Präfix, Gateway, DNS) ein, suchen WLANs und verbinden mit Passwort – Eingabe über die Bildschirmtastatur. Die Einstellungen bleiben nach einem Neustart erhalten. Oben neben dem Rechnernamen steht die installierte Version. **⏻** öffnet die Seite *Ausschalten* mit **Neu starten** und **Herunterfahren** (der Logger-Dienst wird dabei ordnungsgemäß beendet); erst ausstecken, wenn die grüne LED nicht mehr blinkt.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/netzpanel.png" style="width:60.0%" alt="images/netzpanel.png" />
<figcaption>Netzwerk-Panel (800 × 480): Übersicht mit IP-Adressen, Logger-Dienst und Webserver; oben Rechnername, installierte Version und Uhrzeit.</figcaption>
</figure>

**Logger** listet die Konfigurationsdateien im Ordner `PLCDatenlogger` (im Home-Ordner der Benutzer und neben der beim Start angegebenen Datei) mit ihrem Projektnamen. Eine wählen und **Starten (headless)** – ein schon laufender Logger wird vorher beendet. Ist der Dienst `plc-datenlogger` (Schritt 5) eingerichtet, stellt das Panel ihn auf die gewählte Datei um (Ergänzung `/etc/systemd/system/plc-datenlogger.service.d/konfig.conf`), schaltet ihn ein und startet ihn neu – die Datei startet dann auch nach dem Booten. Ohne Dienst startet das Panel den Logger direkt unter dem Besitzer der Datei, bis zum nächsten Neustart. **Stoppen** beendet den Logger und schaltet den Dienst aus. Webserver-Adresse und Uhrzeit-Steuerung richten sich danach nach der gewählten Konfiguration.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/netzpanel_logger.png" style="width:60.0%" alt="images/netzpanel_logger.png" />
<figcaption>Seite Logger: Konfiguration wählen, headless starten oder stoppen.</figcaption>
</figure>

**Display** dunkelt den Bildschirm nach einer einstellbaren Zeit ohne Berührung ab (Vorgabe 5 Minuten, 0 = nie); die erste Berührung schaltet ihn wieder ein, ohne einen Knopf auszulösen, und zeigt die Übersicht. Einstellbar sind außerdem die Helligkeit im Betrieb und im abgedunkelten Zustand (0 % = Hintergrundbeleuchtung aus). Dafür braucht das Panel eine einstellbare Hintergrundbeleuchtung unter `/sys/class/backlight` (bei DSI-Displays mit dem `dtoverlay` laut Wiki vorhanden, z. B. `10-0045`); ohne sie wird das Bild nur schwarz.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/netzpanel_display.png" style="width:60.0%" alt="images/netzpanel_display.png" />
<figcaption>Seite Display: Zeit bis zum Abdunkeln, Helligkeit im Betrieb und abgedunkelt.</figcaption>
</figure>

**Uhrzeit** stellt Datum und Uhrzeit ein – wichtig, weil der Raspberry Pi 4 keine batteriegepufferte Uhr hat und ohne Internet nach einem Neustart mit einer falschen Zeit startet (die Zeitstempel der Aufzeichnung kommen vom Pi):

- **Von Hand:** Tag, Monat, Jahr, Stunde und Minute mit ▲/▼ wählen, **Uhr stellen**. Die Internetzeit wird dabei ausgeschaltet; **Internetzeit (NTP)** schaltet sie wieder ein. **Zeitzone** wählt die Zeitzone aus einer Liste (z. B. `Europe/Berlin`).
- **Von der Steuerung:** Die Zeile darunter erscheint, wenn die Konfiguration eine aktive Steuerung mit dem Treiber `s7`, `clx` oder `opcua` enthält (bei mehreren wählt ein Antippen des Namens die nächste). **Lesen** zeigt die Uhrzeit der Steuerung und die Abweichung zum Pi, **Übernehmen** stellt den Pi danach. `clx` (Systemuhr) und `opcua` (Serverzeit) liefern UTC, das Panel rechnet in die Zeitzone des Pi um. Bei `s7` gilt die Uhrzeit der CPU als Ortszeit; läuft die CPU-Uhr in UTC (häufig bei S7-1200/1500 – erkennbar an einer Abweichung von ganzen Stunden), **UTC** einschalten. `tia` kann die Uhrzeit nicht lesen; ist in der CPU PUT/GET freigegeben, genügt eine zusätzliche Steuerung mit dem Treiber `s7` (gleiche IP-Adresse) ohne Variablen.
- **Automatisch:** übernimmt die Uhrzeit der Steuerung beim Start des Panels und danach stündlich, solange keine Internetzeit synchronisiert ist und die Abweichung größer als 2 s ist (Meldung in der Übersicht). Die Einstellungen des Panels stehen in `plc_netzwerk.json` im Datenordner von root.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/netzpanel_uhrzeit.png" style="width:60.0%" alt="images/netzpanel_uhrzeit.png" />
<figcaption>Datum und Uhrzeit: von Hand stellen oder die gelesene Uhrzeit der Steuerung übernehmen.</figcaption>
</figure>

- **Display:** Bei Waveshare-HDMI-Displays die Zeilen für das jeweilige Modell aus dem Waveshare-Wiki in `/boot/firmware/config.txt` eintragen (Auflösung); der Touch läuft über USB ohne Treiber. DSI-Displays brauchen das `dtoverlay` laut Wiki.

- **Dienst** `/etc/systemd/system/plc-netzwerk.service` (läuft als root, weil es das Netzwerk einstellt; die Konfigurationsdatei liefert nur die Webserver-Adresse):

  ``` ini
  [Unit]
  Description=PLC Datenlogger – Netzwerk-Panel (Touchscreen)
  After=NetworkManager.service
  Conflicts=getty@tty1.service

  [Service]
  ExecStart=/usr/bin/plc-netzwerk /home/benutzer/PLCDatenlogger/anlage.json
  Restart=always
  RestartSec=5

  [Install]
  WantedBy=multi-user.target
  ```

  ``` console
  sudo systemctl daemon-reload && sudo systemctl enable --now plc-netzwerk
  ```

- **„System policy prevents Wi-Fi scans“** bzw. *keine Berechtigung*: Das Panel läuft ohne root – etwa von Hand ohne `sudo` oder über den Desktop bzw. xrdp gestartet. Am besten als Dienst (oben) bzw. mit `sudo plc-netzwerk --fenster` starten. Soll es als normaler Benutzer laufen, erlaubt eine polkit-Regel den Mitgliedern der Gruppe `netdev` das Einstellen von Netzwerk und Uhrzeit (Datei `/etc/polkit-1/rules.d/50-plc-netzwerk.rules`):

  ``` javascript
  polkit.addRule(function(action, subject) {
      if (subject.isInGroup("netdev") &&
          (action.id.indexOf("org.freedesktop.NetworkManager.") == 0 ||
           action.id.indexOf("org.freedesktop.timedate1.") == 0 ||
           action.id.indexOf("org.freedesktop.login1.power-off") == 0 ||
           action.id.indexOf("org.freedesktop.login1.reboot") == 0)) {
          return polkit.Result.YES;
      }
  });
  ```

  ``` console
  sudo usermod -aG netdev benutzer          # danach ab- und wieder anmelden
  ```

  Damit gehen auch **Neu starten** und **Herunterfahren**. Den Logger-Dienst umstellen (Seite *Logger*) geht weiterhin nur als root.

- Bild um 180° drehen: `Environment=QT_QPA_EGLFS_ROTATION=180` ergänzen. Startet das Panel nicht (`journalctl -u plc-netzwerk`), `Environment=QT_QPA_PLATFORM=linuxfb` ergänzen. Ohne Grafiktreiber (kein `/dev/dri/card…`) nimmt das Panel `linuxfb` von selbst, ebenso wenn die Bibliotheken für `eglfs` fehlen (Meldung „Failed to load EGL device integration eglfs_kms“ bzw. „Could not open display“ bei älteren Versionen; besser: `sudo apt install libgbm1 libdrm2 libegl1`). Von Hand (ohne Dienst): `sudo plc-netzwerk` – an der Textkonsole, per SSH oder aus einem Terminal im Remotedesktop, das Panel erscheint immer bildschirmfüllend auf dem Display des Pi (mit `sudo timeout 600 plc-netzwerk` endet es nach 10 Minuten von selbst). Als Fenster im Remotedesktop: `sudo plc-netzwerk --fenster`.

- **Touch reagiert nicht oder fällt zeitweise aus** (das Bild ist da): meist ist die **Stromversorgung** zu schwach – die Spannung bricht ein, und der Touch-Controller fällt als Erstes aus; ein Kaltstart (Netzteil 30 s trennen) hilft dann nur vorübergehend. Abhilfe: Netzteil mit 5,1 V und mindestens 3 A (offizielles Pi-Netzteil), kurzes, kräftiges USB-C-Kabel, Display und SSD nicht zusätzlich aus einem schwachen USB-Port versorgen. Prüfen mit `vcgencmd get_throttled`: `throttled=0x0` = seit dem Start keine Unterspannung, jeder andere Wert (z. B. `0x50005`) = Spannung ist eingebrochen.

**8. Betrieb:**

- Updates: `sudo apt update && sudo apt full-upgrade`, neuer Logger mit der neueren `.deb`-Datei, Docker: `docker compose pull && docker compose up -d --no-deps victoriametrics` (Grafana übernimmt die neue Version beim nächsten `grafana.sh start`).
- Platzbedarf nach einigen Stunden mit **Speicherplatz …** (Reiter *Datenbank*) prüfen.
- Sichern: `~/PLCDatenlogger` (Konfiguration, CSV) und den Datenordner von VictoriaMetrics (`docker compose stop victoriametrics`, Volume kopieren, wieder starten).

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
