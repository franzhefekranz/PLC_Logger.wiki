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

**Updating:** from version 3.29.0 the AppImage contains update information pointing to the latest version on GitHub; the `.zsync` file needed for it is attached to the release next to the AppImage. Programs such as *AppImageUpdate* or *Gear Lever* then download only the changed parts (`appimageupdatetool PLCDatenlogger-…-x86_64.AppImage`). Without such a program, simply download the new file and replace the old one; the data in `~/PLCDatenlogger` is kept. Software centres (GNOME Software, KDE Discover) and the AppImage catalogue show description and pictures from the included AppStream data.

## Debian package (.deb)

The package installs the program permanently into the system, with start menu entries (*PLC Datenlogger*, *PLC Configuration*, *PLC IO check*) and terminal commands. `apt` installs the required system libraries (Qt graphics) along with it:

``` console
sudo apt install ./plc-datenlogger_3.2.1_amd64.deb   # PC (x86_64)
sudo apt install ./plc-datenlogger_3.2.1_arm64.deb   # Raspberry Pi 4/5 (64-bit system), arm64
plc-datenlogger                     # logger (with start screen)
plc-konfiguration                   # configuration program
plc-iocheck                         # IO check
plc-ereignisse                      # event viewer
plc-netzwerk                        # network panel for a touchscreen (Raspberry Pi)
plc-datenlogger --headless plant.json    # recording only (e.g. as service)
sudo apt remove plc-datenlogger     # remove (the data in ~/PLCDatenlogger is kept)
```

The program is installed in `/usr/lib/PLCDatenlogger`, the manual in `/usr/share/doc/PLCDatenlogger`. As with the AppImage, the data is stored in `~/PLCDatenlogger` (per user). An update is installed the same way with the newer `.deb` file.

Which systems are suitable? As with the AppImage, the program needs at least the glibc of the build system; `apt` checks this and refuses the package on systems that are too old:

- **amd64** (from the GitHub release): Ubuntu 22.04 and newer, Debian 12 and newer, Linux Mint 21 and newer.
- **arm64** (from the GitHub release): Raspberry Pi OS Bookworm and Trixie (64-bit), Ubuntu 22.04 and newer, Debian 12 and newer. A 32-bit Raspberry Pi OS is not supported (`dpkg --print-architecture` must show `arm64`). Up to version 3.4.0 the arm64 package needed Ubuntu 24.04 or Raspberry Pi OS Trixie.

**Tried:** Raspberry Pi with Ubuntu 24.04 (arm64, `.deb` from version 3.4.0) – controllers with the drivers `s7` and `clx` at the same time, with web server, with user interface and in headless operation.

## Setting up a Raspberry Pi as data logger

Step by step from an empty Raspberry Pi 4 (or 5) to continuous operation: logger without user interface as a service, values in VictoriaMetrics, display in the browser (the logger's web server, Grafana). Everything is on an **SSD on the USB 3 port** – it copes with constant writing much better than an SD card.

**Which system?** Recommended: **Ubuntu Server 24.04 LTS (64 bit)** – the logger has been tried on it, updates are available until 2029. The Pi boots **without desktop**; a desktop (XFCE) only runs when needed via **remote desktop (xrdp)**. On a connected **touchscreen** the **network panel** shows the IP addresses and sets up Ethernet and WLAN (step 7). Alternatives: Raspberry Pi OS Lite (64 bit, already includes NetworkManager) or DietPi (very lean) – the `.deb` fits both, but the logger has not been tried there yet.

**Hardware:** Raspberry Pi 4 with at least 4 GB (2 GB are enough without remote desktop and Grafana), power supply 5.1 V/3 A, heat sink or fan, SSD in a USB 3 enclosure on a **blue** USB port, optionally a touchscreen (e.g. Waveshare, HDMI with USB touch or DSI).

**1. Write the system directly to the SSD** (on the PC, with the *Raspberry Pi Imager*):

1.  Device *Raspberry Pi 4*, operating system *Other general-purpose OS › Ubuntu › Ubuntu Server 24.04.x LTS (64-bit)*, storage: the **SSD** (connected to the PC via USB).
2.  In the imager's settings: host name (e.g. `logger-kessel`), user and password, time zone, keyboard, **enable SSH**, WLAN if needed.
3.  Write, connect the SSD to the Pi, power on **without SD card**. A Pi 4 with a bootloader from September 2020 or later then boots from USB. If it does not: boot Raspberry Pi OS from an SD card once and run `sudo rpi-eeprom-update -a`, and in `sudo raspi-config` under *Advanced Options › Boot Order* choose "USB Boot".
4.  Log in: `ssh user@logger-kessel` (or the IP address from the router). Check: `findmnt -n -o SOURCE /` shows `/dev/sda2` – the system runs from the SSD.

*Variant: system on SD card, data on the SSD.* Then mount the SSD at boot (caution: `mkfs` erases the SSD):

``` console
lsblk                                        # find the SSD, e.g. /dev/sda1
sudo mkfs.ext4 -L daten /dev/sda1            # only for a new, empty SSD
sudo mkdir -p /data
echo 'LABEL=daten /data ext4 defaults,noatime,nofail,x-systemd.device-timeout=30 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a && df -h /data
sudo mkdir -p /data/PLCDatenlogger && sudo chown $USER: /data/PLCDatenlogger
ln -s /data/PLCDatenlogger ~/PLCDatenlogger      # if ~/PLCDatenlogger exists already: see below
ls -l ~/PLCDatenlogger                           # shows -> /data/PLCDatenlogger
```

`nofail` makes sure the Pi also boots without SSD. The link puts the logger's configuration, CSV files, archive and log file on the SSD (the SD card wears out otherwise); the VictoriaMetrics data follow in step 6. If `~/PLCDatenlogger` exists already (the logger has run before), stop the logger first and move the folder:

``` console
sudo systemctl stop plc-datenlogger              # or stop the headless logger in the configuration program
cp -a ~/PLCDatenlogger/. /data/PLCDatenlogger/
mv ~/PLCDatenlogger ~/PLCDatenlogger.alt
ln -s /data/PLCDatenlogger ~/PLCDatenlogger
sudo systemctl start plc-datenlogger
rm -r ~/PLCDatenlogger.alt                       # only once everything runs
```

The path `~/PLCDatenlogger/…` stays the same – services and launchers need no change, only the line `RequiresMountsFor=/data` in the logger's service (step 5).

**2. Basic setup:**

``` console
sudo apt update && sudo apt full-upgrade -y && sudo reboot
timedatectl                                  # time zone and "System clock synchronized: yes"?
```

- **Time:** the Pi 4 has no battery-backed clock. Without a time server the time is wrong after a power failure – and with it the time stamps. In a plant network without internet, enter a reachable time server (`/etc/systemd/timesyncd.conf`, line `NTP=192.168.0.1`, then `sudo systemctl restart systemd-timesyncd`) or use an RTC module.

- **Network via NetworkManager:** the network panel (step 7) and `nmcli` set up Ethernet and WLAN. Ubuntu Server uses systemd-networkd at first; switch over (preferably with keyboard and screen on the Pi, the SSH connection may drop):

  ``` console
  sudo apt install -y network-manager
  echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
  printf 'network:\n  version: 2\n  renderer: NetworkManager\n' | sudo tee /etc/netplan/01-network-manager.yaml
  sudo rm -f /etc/netplan/50-cloud-init.yaml
  sudo touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf
  sudo chmod 600 /etc/netplan/*.yaml && sudo netplan apply && sudo reboot
  ```

  Afterwards Ethernet gets its address via DHCP; a fixed address in the controller network is set in the panel or with `nmcli` (reconnect the WLAN from the imager in the panel):

  ``` console
  nmcli device                                 # interfaces and connections
  sudo nmcli connection modify "Wired connection 1" ipv4.method manual \
       ipv4.addresses 192.168.0.50/24 ipv4.gateway 192.168.0.1 ipv4.dns 192.168.0.1
  sudo nmcli connection up "Wired connection 1"
  ```

**3. Remote desktop (XFCE and xrdp)** – a desktop only when needed: the Pi keeps booting without user interface (the network panel runs on the display), and a remote desktop connection from the PC opens an XFCE session on the Pi.

*a) Install the packages* – with `--no-install-recommends`, otherwise `xfce4` pulls in the login screen `lightdm`, which would open the desktop on the Pi's display at boot. `xorgxrdp` is the graphics part of xrdp and therefore has to be listed explicitly:

``` console
sudo apt update
sudo apt install -y --no-install-recommends xfce4 xfce4-terminal xfce4-taskmanager \
     thunar mousepad dbus-x11 xrdp xorgxrdp fonts-dejavu adwaita-icon-theme
sudo snap install firefox                        # browser for Grafana (optional)
```

*b) No desktop at boot* – the Pi stays in text mode, even if a login screen gets installed later:

``` console
sudo systemctl set-default multi-user.target
systemctl get-default                            # must show multi-user.target
```

*c) Set up xrdp* – XFCE as the user's session, access to the certificate, enable the service:

``` console
echo xfce4-session > ~/.xsession                 # for every user who logs in
sudo adduser xrdp ssl-cert
sudo systemctl enable --now xrdp
systemctl status xrdp                            # active (running)
```

*d) Stop the “Authentication required” prompt* – without this rule XFCE asks in the remote session after every login for the password for a “color managed device” (colord). File `/etc/polkit-1/rules.d/45-xrdp-colord.rules`:

``` javascript
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.color-manager.") == 0 && subject.isInGroup("sudo")) {
        return polkit.Result.YES;
    }
});
```

*e) Connect:* on the PC connect to `logger-kessel` (port 3389) with *Remote Desktop Connection* (Windows: `mstsc`, Linux: Remmina, macOS: *Windows App*), session *Xorg*, user and password of the Pi. The following steps can then be done comfortably in the session's terminal; afterwards the configuration program, the logger's user interface, the IO check and Grafana in the browser (launchers from step 6) run there; **File › Show/stop headless loggers …** sees the logger service because it runs under the same user. Logging out via the XFCE menu ends the session; just closing the window keeps it running (the next connection continues there).

If the window stays black after login or closes immediately: check `~/.xsession` and look at the messages (`cat ~/.xsession-errors`, `sudo journalctl -u xrdp-sesman`). The same user must not be logged in graphically on the Pi's display at the same time – which is not the case here anyway because of `multi-user.target`.

*Alternative Lubuntu (LXQt):* looks like the logger's programs (also Qt) but is much larger (many additional programs, its own login screen `sddm`, which stays unused because of `multi-user.target`); XFCE runs most reliably with xrdp. Instead of a) and the first line of c):

``` console
sudo apt install -y lubuntu-desktop xrdp xorgxrdp
echo startlxqt > ~/.xsession
```

**4. Install the logger** (adjust the version number):

``` console
VER=3.29.0
wget https://github.com/franzhefekranz/PLC_Logger/releases/download/v$VER/plc-datenlogger_${VER}_arm64.deb
sudo apt install ./plc-datenlogger_${VER}_arm64.deb
```

Create the configuration on the PC with the configuration program (controllers, variables, tab *Web server & headless*: web server on, *Headless mode* on, tab *Database*: VictoriaMetrics, server `127.0.0.1`, port 8428) and copy it to the Pi:

``` console
scp anlage.json user@logger-kessel:~/PLCDatenlogger/       # on the PC
plc-datenlogger ~/PLCDatenlogger/anlage.json     # on the Pi via SSH: test run, Ctrl+C stops
```

Whether the logger runs with or without user interface is decided by the option *Headless mode* in the configuration. Without a graphical session (service, SSH) it always runs headless; in the remote desktop (step 3) `plc-datenlogger` opens the user interface if the option is off – stop the service first, otherwise two loggers read the same controllers.

**5. Logger as a service** – starts at power-on and again after a crash. File `/etc/systemd/system/plc-datenlogger.service` (adjust the user name):

``` ini
[Unit]
Description=PLC Datenlogger (headless)
After=network-online.target docker.service
Wants=network-online.target
# RequiresMountsFor=/data          # only with data on the SSD (step 1): start once it is mounted

[Service]
User=user
ExecStart=/usr/bin/plc-datenlogger /home/user/PLCDatenlogger/anlage.json
Restart=on-failure
RestartSec=10
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

``` console
sudo systemctl daemon-reload
sudo systemctl enable --now plc-datenlogger
systemctl status plc-datenlogger                 # running?
tail -f ~/PLCDatenlogger/plc_logger.log          # messages
sudo systemctl stop plc-datenlogger              # stop (the CSV file is closed cleanly)
```

`Restart=on-failure` only restarts after a crash – if the logger is stopped in the configuration program ([Headless operation](en-Headless-operation-recording-only)) or with `systemctl stop`, it stays off.

**6. VictoriaMetrics and Grafana** (Docker). VictoriaMetrics runs permanently and starts again after every reboot; **Grafana only when needed** – the logger's web server is there for the live display (`http://logger-kessel:8080`):

``` console
sudo apt install -y docker.io docker-compose-v2 git curl
sudo usermod -aG docker $USER  # then log out and in again (ssh)
git clone --depth 1 https://github.com/franzhefekranz/PLC_Logger.git ~/plc-docker
cd ~/plc-docker/docker && cp .env.example .env
nano .env                     # set GRAFANA_PASSWORD, VM_RETENTION (e.g. 1y)
cp grafana-bei-bedarf.yml docker-compose.override.yml   # do not start Grafana automatically
docker compose up -d --no-deps victoriametrics
docker compose ps
```

`--no-deps` only starts VictoriaMetrics (without the other databases of the test environment).

*System on SD card, data on the SSD* (variant from step 1): otherwise VictoriaMetrics stores its data in a Docker volume on the SD card. This moves the data to `/data`:

1.  **Let Docker wait for the SSD** – otherwise VictoriaMetrics may start after booting before the SSD is mounted and silently write to the SD card. `sudo systemctl edit docker` and enter between the comment lines:

    ``` ini
    [Unit]
    RequiresMountsFor=/data
    ```

2.  **Folder instead of volume:** add to `~/plc-docker/docker/docker-compose.override.yml` (created above from `grafana-bei-bedarf.yml`; `docker-compose.yml` stays unchanged, `git pull` keeps working):

    ``` yaml
    services:
      grafana:
        restart: "no"
      victoriametrics:
        volumes:
          - /data/victoriametrics:/storage
    ```

3.  **Take existing data along** (only if something has been recorded already) and restart:

    ``` console
    docker compose stop victoriametrics
    docker volume ls | grep victoria             # name, usually docker_victoriametrics-data
    sudo mkdir -p /data/victoriametrics
    sudo cp -a /var/lib/docker/volumes/docker_victoriametrics-data/_data/. /data/victoriametrics/
    docker compose up -d --no-deps victoriametrics
    docker inspect plc-victoriametrics --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'
    ```

    The last line must show `/data/victoriametrics -> /storage`. **Storage …** in the configuration program shows whether the recordings are there; then delete the old volume: `docker volume rm docker_victoriametrics-data`.

Alternatively `{"data-root": "/data/docker"}` in `/etc/docker/daemon.json` moves Docker completely to the SSD (with Grafana and the images; `RequiresMountsFor` is needed then as well).

Start and stop **Grafana**:

``` console
~/plc-docker/docker/grafana.sh start     # starts, waits until ready, opens the browser on the desktop
~/plc-docker/docker/grafana.sh stop      # stop (VictoriaMetrics keeps running)
~/plc-docker/docker/desktop-starter.sh   # once in the remote desktop: launchers "Grafana starten/beenden"
```

The launchers are then on the desktop and in the application menu of the remote desktop session (step 3); without desktop, `grafana.sh start` via SSH and the browser on the PC are enough. Grafana: `http://logger-kessel:3000`, the data source *VictoriaMetrics* is already set up; upload the dashboard from **File › Export Grafana dashboard …** via *Dashboards › New › Import*. After a reboot of the Pi, Grafana is off.

**Accessing the database from the PC:** VictoriaMetrics can be reached from the whole network (Docker publishes port 8428 on all interfaces of the Pi).

- **Logger on the PC (read mode):** in the configuration, tab *Database*, enter the name or IP address of the Pi as server (`logger-kessel` or `192.168.0.50`) instead of `127.0.0.1`; project and table as on the Pi. Then in the logger **File › Load from database …** ([read mode](en-Database-recording#read-mode-displaying-recordings-from-the-database)). Simplest: the Pi's name is already in the configuration running on the Pi – the logger there reaches itself that way too, and PC and Pi use the same file.
- **Storage …** in the configuration program shows the database usage on the Pi.
- **VictoriaMetrics web interface:** `http://logger-kessel:8428/vmui`.
- **Grafana on the PC** instead of on the Pi: data source of type *Prometheus* with the URL `http://logger-kessel:8428`, then import the exported dashboard.

**Securing it:** VictoriaMetrics has no login – anyone in the network can read data, but also write and delete. In an isolated control network this is usually fine, otherwise use one of the two options (then `docker compose up -d --no-deps victoriametrics`):

- **Password:** in `~/plc-docker/docker/docker-compose.yml` add to the service `victoriametrics` under `command:`

  ``` yaml
  - -httpAuth.username=logger
  - -httpAuth.password=secret
  ```

  and enter user and password in the configuration program (tab *Database*) – on the Pi and on the PC; the logger then logs in with HTTP Basic. In Grafana switch on *Basic auth* for the data source (on the Pi under *Connections › Data sources › VictoriaMetrics*).

- **Publish to one network only:** under `ports:` prefix the Pi's address in the desired network, e.g. `"192.168.0.50:8428:8428"` instead of `"8428:8428"` (the logger on the Pi then also uses this address instead of `127.0.0.1`).

A firewall such as `ufw` does not help here: Docker adds published ports to the rules itself and bypasses it.

**7. Network panel on the touchscreen** (`plc-netzwerk`): full screen, without desktop. It shows host name, time, Ethernet and WLAN with IP addresses, the state of the logger service and the address of the web server with a QR code (to open it on a tablet). The buttons **Ethernet** and **WLAN** set DHCP or a fixed address (IP/prefix, gateway, DNS), search for WLANs and connect with a password – input via the on-screen keyboard. The settings are kept after a reboot. Next to the host name at the top the installed version is shown. **⏻** opens the page *Power off* with **Restart** and **Shut down** (the logger service is stopped properly); only unplug once the green LED has stopped blinking.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/netzpanel.png" style="width:60.0%" alt="images/en/netzpanel.png" />
<figcaption>Network panel (800 × 480): overview with IP addresses, logger service and web server; at the top host name, installed version and time.</figcaption>
</figure>

**Logger** lists the configuration files in the folder `PLCDatenlogger` (in the users' home folders and next to the file given at start) with their project name. Choose one and **Start (headless)** – a logger that is already running is stopped first. If the service `plc-datenlogger` (step 5) is set up, the panel switches it to the chosen file (drop-in `/etc/systemd/system/plc-datenlogger.service.d/konfig.conf`), enables and restarts it – the file then also starts after booting. Without the service the panel starts the logger directly under the file's owner, until the next reboot. **Stop** stops the logger and disables the service. The web server address and the controller for the time then follow the chosen configuration.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/netzpanel_logger.png" style="width:60.0%" alt="images/en/netzpanel_logger.png" />
<figcaption>Page Logger: choose a configuration, start or stop it headless.</figcaption>
</figure>

**Display** dims the screen after an adjustable time without touch (default 5 minutes, 0 = never); the first touch switches it on again without triggering a button and shows the overview. Brightness in operation and in the dimmed state can also be set (0 % = backlight off). This needs an adjustable backlight under `/sys/class/backlight` (present for DSI displays with the `dtoverlay` according to the wiki, e.g. `10-0045`); without it the picture only turns black.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/netzpanel_display.png" style="width:60.0%" alt="images/en/netzpanel_display.png" />
<figcaption>Page Display: time until dimming, brightness in operation and dimmed.</figcaption>
</figure>

**Time** sets date and time – important because the Raspberry Pi 4 has no battery-backed clock and, without internet, starts with a wrong time after a reboot (the time stamps of the recording come from the Pi):

- **Manually:** choose day, month, year, hour and minute with ▲/▼, **Set clock**. Internet time is switched off; **Internet time (NTP)** switches it on again. **Time zone** chooses the time zone from a list (e.g. `Europe/Berlin`).
- **From the controller:** the row below appears when the configuration contains an active controller with the driver `s7`, `clx` or `opcua` (with several, tapping the name selects the next one). **Read** shows the controller's time and the difference to the Pi, **Take over** then sets the Pi. `clx` (system clock) and `opcua` (server time) deliver UTC; the panel converts to the Pi's time zone. With `s7` the CPU time is taken as local time; if the CPU clock runs in UTC (common with S7-1200/1500 – recognisable by a difference of whole hours), switch on **UTC**. `tia` cannot read the time; if PUT/GET is enabled in the CPU, an additional controller with the driver `s7` (same IP address) without variables is sufficient.
- **Automatic:** takes over the controller's time when the panel starts and then every hour, as long as no internet time is synchronised and the difference is larger than 2 s (message on the overview). The panel's settings are stored in `plc_netzwerk.json` in root's data folder.

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/netzpanel_uhrzeit.png" style="width:60.0%" alt="images/en/netzpanel_uhrzeit.png" />
<figcaption>Date and time: set manually or take over the time read from the controller.</figcaption>
</figure>

- **Display:** for Waveshare HDMI displays enter the lines for the respective model from the Waveshare wiki in `/boot/firmware/config.txt` (resolution); touch works via USB without driver. DSI displays need the `dtoverlay` according to the wiki.

- **Service** `/etc/systemd/system/plc-netzwerk.service` (runs as root because it changes the network; the configuration file only provides the web server address):

  ``` ini
  [Unit]
  Description=PLC Datenlogger – Netzwerk-Panel (Touchscreen)
  After=NetworkManager.service
  Conflicts=getty@tty1.service

  [Service]
  ExecStart=/usr/bin/plc-netzwerk /home/user/PLCDatenlogger/anlage.json
  Restart=always
  RestartSec=5

  [Install]
  WantedBy=multi-user.target
  ```

  ``` console
  sudo systemctl daemon-reload && sudo systemctl enable --now plc-netzwerk
  ```

- **"System policy prevents Wi-Fi scans"** or *no permission*: the panel runs without root – e.g. started by hand without `sudo` or via the desktop or xrdp. Best start it as a service (above) or with `sudo plc-netzwerk --fenster`. If it is to run as a normal user, a polkit rule allows the members of the group `netdev` to set network and time (file `/etc/polkit-1/rules.d/50-plc-netzwerk.rules`):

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
  sudo usermod -aG netdev benutzer          # then log out and in again
  ```

  This also allows **Restart** and **Shut down**. Switching the logger service (page *Logger*) still needs root.

- Rotate the picture by 180°: add `Environment=QT_QPA_EGLFS_ROTATION=180`. If the panel does not start (`journalctl -u plc-netzwerk`), add `Environment=QT_QPA_PLATFORM=linuxfb`. Without a graphics driver (no `/dev/dri/card…`) the panel uses `linuxfb` by itself, likewise if the libraries for `eglfs` are missing (message “Failed to load EGL device integration eglfs_kms” or “Could not open display” with older versions; better: `sudo apt install libgbm1 libdrm2 libegl1`). By hand (without service): `sudo plc-netzwerk` – on the text console, via SSH or from a terminal in the remote desktop, the panel always appears full screen on the Pi's display (`sudo timeout 600 plc-netzwerk` ends it after 10 minutes by itself). As a window in the remote desktop: `sudo plc-netzwerk --fenster`.

- **Touch does not respond or fails intermittently** (the picture is there): usually the **power supply** is too weak – the voltage drops and the touch controller is the first to fail; a cold start (disconnect the power supply for 30 s) then only helps temporarily. Remedy: power supply with 5.1 V and at least 3 A (official Pi power supply), short, sturdy USB-C cable, do not additionally power display and SSD from a weak USB port. Check with `vcgencmd get_throttled`: `throttled=0x0` = no undervoltage since start, any other value (e.g. `0x50005`) = the voltage has dropped.

**8. Operation:**

- Updates: `sudo apt update && sudo apt full-upgrade`, a new logger with the newer `.deb` file, Docker: `docker compose pull && docker compose up -d --no-deps victoriametrics` (Grafana uses the new version at the next `grafana.sh start`).
- Check the space needed after a few hours with **Storage …** (tab *Database*).
- Backup: `~/PLCDatenlogger` (configuration, CSV) and the data folder of VictoriaMetrics (`docker compose stop victoriametrics`, copy the volume, start again).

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
