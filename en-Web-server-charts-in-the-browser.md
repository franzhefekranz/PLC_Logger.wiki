# Web server (charts in the browser)

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_tablet.png" class="align-center" style="width:90.0%" alt="images/en/web_tablet.png" />
<figcaption>The charts in the browser of a tablet.</figcaption>
</figure>

With the option **Start web server** (tab *Web server & headless*) the logger provides the charts as a web page. It can be opened with any browser in the network, e.g. on a tablet or smartphone – also in headless operation.

- **Address:** `http://<IP address of the computer>:<port>/` (default port 8080). The logger shows the address under **File › Web server address …**; it is also written to the log at startup. The firewall may have to allow the port.
- **Access code:** If a code is entered in the tab, the page is opened with `http://…:8080/?token=CODE`. Without code and without login anybody in the network can watch; the page is read-only, there is no control function.
- **HTTPS and login:** see below.
- **Display:** The page shows the charts per page (tab) with Chart.js, with several Y axes, BOOL signals as step lines and status LEDs of the controllers. The display adapts to the screen size.
- **Operation:** *Live* shows the latest time window; **◀ ▶** pages back in time (history), **Pause** stops the display. Tapping a legend entry highlights a curve, a long press or double-click hides it.
- **Full screen:** The button at the top right of a chart (or a double-click into the chart) enlarges it to the whole window; the header with time window, **◀ ▶**, *Live* and *Pause* stays visible and usable. Where the browser allows it, it also switches to real full screen (without address bar). Back to the normal display: the same button, double-click, `Esc` or the browser's back button or gesture. In full screen more points are loaded (to match the width).
- **Chart.js:** The library is served from `web_static/chart.umd.js` (the installer contains it). If the file is missing, the browser loads it from the internet instead (jsdelivr); in a closed network put the file `chart.umd.js` (Chart.js 4) into the folder `web_static` manually.

The server transfers only the visible data, reduced to the screen width (minimum and maximum per section are kept), and compresses it.

## HTTPS and login

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_anmeldung.png" class="align-center" style="width:45.0%" alt="images/en/web_anmeldung.png" />
<figcaption>Login page of the web server (smartphone).</figcaption>
</figure>

**HTTPS** (tab *Web server & headless*, *HTTPS (encrypted)*): the page is then reachable at `https://<IP>:<port>/`. Without a certificate of your own, the logger creates a **self-signed** one at the first start (RSA 2048, valid for ten years, for computer name, IP address and `localhost`; folder `web_tls` in the data folder). The browser warns on the first visit because it does not know the issuer: compare the fingerprint and confirm the exception. The **SHA-256 fingerprint** is shown under **File › Web server address …** (in headless operation it is in the log file). With a certificate of the company CA (enter PEM files for certificate and key) there is no warning. Requires the package `cryptography` (included in the installation).

<figure>
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/web_benutzer.png" class="align-center" style="width:60.0%" alt="images/en/web_benutzer.png" />
<figcaption>Creating web server users (configuration program, tab Web server &amp; headless).</figcaption>
</figure>

**Login:** Create users with **Users …** (name and password, at least 8 characters); only a hash of the password (PBKDF2-SHA256) is stored, not the password itself. If at least one user is configured, the browser first shows a login page; the login is valid for 12 hours or until **⎋ Log out** (top right of the page). After five failed attempts the address is blocked for one minute. An additionally configured access code still allows access without login (`?token=CODE`, e.g. for a permanently installed display).

<div class="note">

<div class="title">

Note

</div>

Without HTTPS, passwords and measurements are transmitted unencrypted. Therefore use login together with HTTPS. For access from the internet, the server should also be behind a VPN or a reverse proxy.

</div>

---

← [Demo mode](en-Demo-mode) · [Headless operation (recording only)](en-Headless-operation-recording-only) →
