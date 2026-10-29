# Fehlersuche

<table>
<colgroup>
<col style="width: 35%" />
<col style="width: 65%" />
</colgroup>
<thead>
<tr class="header">
<th>Problem</th>
<th>Mögliche Ursache und Abhilfe</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>„Verbindung fehlgeschlagen“ / LED rot</td>
<td>Verbindungsparameter (<strong>…</strong> in der Steuerungstabelle) und Netzwerk der betroffenen Steuerung prüfen, Firewall (<code>s7</code>/<code>tia</code>/<code>logo</code> TCP 102, <code>clx</code>/<code>pccc</code> TCP 44818, <code>modbus</code> TCP 502, <code>fins</code> UDP/TCP 9600, <code>ads</code> TCP 48898). Die übrigen Steuerungen laufen unabhängig weiter.</td>
</tr>
<tr class="even">
<td>„Bibliothek fehlt“ im Einstellungsdialog bzw. unter <em>Installierte Treiber</em></td>
<td>Bibliothek des Treibers installieren: <code>pip install python-snap7</code> (<code>s7</code>, <code>logo</code>), <code>pip install s7commplus</code> (<code>tia</code>), <code>pip install pycomm3</code> (<code>pccc</code>; <code>clx</code> zusätzlich <code>plctag.dll</code>). <code>fins</code> und <code>ads</code> brauchen keine Bibliothek.</td>
</tr>
<tr class="odd">
<td>Treiber fehlt in der Auswahl / „(Treiber fehlt)“</td>
<td>Eigener Treiber nicht geladen: <strong>Treiber › Installierte Treiber …</strong> zeigt die Fehlermeldung. Dateiname darf nicht mit <code>_</code> beginnen; Datei liegt im richtigen Ordner? Steuerungen mit fehlendem Treiber bleiben in der Konfiguration erhalten, werden aber nicht gelesen.</td>
</tr>
<tr class="even">
<td><code>s7</code>: „Address out of range“ / Werte falsch</td>
<td>DB zu kurz oder <strong>optimierter</strong> Baustein (Offsets stimmen nicht) – Baustein ohne „Optimierten Bausteinzugriff“ anlegen oder Treiber <code>tia</code> verwenden. Bei S7-1200/1500 PUT/GET erlauben.</td>
</tr>
<tr class="odd">
<td><code>tia</code>: Verbindung abgelehnt</td>
<td>TLS-Einstellung (<em>An</em> bzw. <em>Aus</em> probieren), Passwort der Zugriffsstufe, Zahl freier HMI-Verbindungen der CPU.</td>
</tr>
<tr class="even">
<td><code>tia</code> mit TLS und Passwort: Programm bricht ab mit „OPENSSL_Uplink: no OPENSSL_Applink“ (Windows)</td>
<td>Selbst gebautes Programm mit Python 3.14 (z. B. WinPython 3.14, OpenSSL 3.5): Mit den Release-Dateien arbeiten oder mit Python 3.12 bauen (<code>.venv</code> löschen, <code>BUILD_PYTHON</code> auf dessen <code>python.exe</code> setzen); <code>build.bat</code> weist darauf hin. Ohne Passwort tritt der Fehler nicht auf.</td>
</tr>
<tr class="odd">
<td><code>logo</code>: keine Verbindung</td>
<td>In LOGO!Soft Comfort eine Verbindung als <strong>Server</strong> mit passendem TSAP einrichten (Vorgabe TSAP der LOGO! <code>02.00</code>, des Loggers <code>01.00</code>) und das Programm in die LOGO! laden. Es sind nur wenige Verbindungen gleichzeitig möglich.</td>
</tr>
<tr class="even">
<td><code>clx</code>: „libplctag wurde nicht gefunden“</td>
<td><code>plctag.dll</code> (64 Bit) neben die Programmdateien legen bzw. Pfad in <code>CLX_PLCTAG_LIB</code> angeben. 32-Bit-Python kann die 64-Bit-DLL nicht laden.</td>
</tr>
<tr class="odd">
<td><code>clx</code>: „PLCTAG_ERR_NOT_FOUND“ bzw. „…BAD_PARAM“</td>
<td>Den Tag gibt es nicht (Schreibweise, Präfix <code>Program:Name.</code>) oder <em>External Access</em> ist <em>None</em>. Nur dieser Tag bleibt ohne Wert.</td>
</tr>
<tr class="even">
<td><code>pccc</code>: Datei nicht gefunden / kein Wert</td>
<td>Datendatei gibt es in der Steuerung nicht oder sie ist zu kurz (z. B. <code>N7:120</code> bei nur 100 Elementen). Datentabelle des Projekts prüfen.</td>
</tr>
<tr class="odd">
<td><code>modbus</code>: „ungültige Adresse“ (Ausnahme 2)</td>
<td>Register im Gerät nicht vorhanden. Zählweise prüfen (<code>40001</code> = <code>HR0</code>; „Register 100“ im Handbuch ist oft <code>HR100</code>). Einzelne Lücken in einem zusammengefassten Bereich: <em>Lücke zusammenfassen bis</em> auf <code>0</code> stellen.</td>
</tr>
<tr class="even">
<td><code>modbus_rtu</code>: „Gerät … antwortet nicht“</td>
<td>Geräteadresse, Baudrate, Parität, Stoppbits prüfen; A/B-Leitung vertauscht? Busabschluss vorhanden? Zeitlimit erhöhen.</td>
</tr>
<tr class="odd">
<td><code>opcua</code>: „BadSecurityChecksFailed“, „BadCertificate…“ oder Abweisung</td>
<td>Client-Zertifikat im Server als vertrauenswürdig freigeben; Sicherheit so wählen, wie der Server sie anbietet.</td>
</tr>
<tr class="even">
<td><code>opcua</code>: „BadNodeIdUnknown“</td>
<td>NodeId falsch geschrieben (Namensraum <code>ns=</code>, Anführungszeichen bei S7-1500) – am besten aus dem Auswahldialog übernehmen.</td>
</tr>
<tr class="odd">
<td><code>ads</code>: keine Verbindung / Zeitüberschreitung</td>
<td>In der TwinCAT-Steuerung muss eine <strong>Route</strong> für den Logger-PC (AMS-Net-ID und IP-Adresse) eingetragen sein; AMS-Net-ID und Port (TwinCAT 3: 851, TwinCAT 2:
<ol start="801" type="1">
<li>des Ziels prüfen.</li>
</ol></td>
</tr>
<tr class="even">
<td><code>fins</code>: „FINS-Fehler …“ bzw. keine Antwort</td>
<td>Knotennummern (Netz/Knoten/Einheit) und UDP/TCP prüfen; bei UDP darf die eigene Knotennummer nicht von einem anderen Gerät belegt sein.</td>
</tr>
<tr class="odd">
<td><code>slmp</code>: „SLMP-Fehler 0xC059“ bzw. keine Verbindung</td>
<td>Verbindung in GX Works als <strong>binär</strong> einrichten; Serie (Q/L bzw. iQ-R), Port und TCP/UDP prüfen.</td>
</tr>
<tr class="even">
<td><code>kvhostlink</code>: „KV-Fehler E0“</td>
<td>Gerätenummer außerhalb des Bereichs der CPU.</td>
</tr>
<tr class="odd">
<td><code>toyopuc</code>: „TOYOPUC-Fehler 0x40/0x42“</td>
<td>Adresse außerhalb des Bereichs; obere Nummernbereiche mit <code>P1-…</code> adressieren.</td>
</tr>
<tr class="even">
<td><code>s5as511</code>: „Keine Antwort von der S5“</td>
<td>Adapter, Schnittstelle, Parität (gerade) und Verkabelung prüfen; STEP 5 darf nicht gleichzeitig verbunden sein.</td>
</tr>
<tr class="odd">
<td><code>modbus</code>: Werte unsinnig groß/klein</td>
<td>Byte-/Wortfolge falsch (meist <code>CDAB</code> statt <code>ABCD</code>) oder falscher Typ (<code>REAL</code> statt <code>DINT</code>). Mit <strong>Verbindung testen</strong> die Einstellungen durchprobieren.</td>
</tr>
<tr class="even">
<td>Auswahldialog lässt sich nicht laden</td>
<td>Bibliothek des Treibers fehlt (siehe oben), Verbindung prüfen. <code>clx</code>: bei sehr großen Projekten <em>Programm-Tags</em> abschalten. <code>s7</code>: DB-Quellen müssen am gespeicherten Pfad liegen.</td>
</tr>
<tr class="odd">
<td>LED „Datenbank“ rot</td>
<td>Server, Port, Datenbankname und Zugangsdaten mit <strong>Datenbank testen</strong> prüfen. Die Datenbank muss existieren (<code>CREATE DATABASE datenlogger;</code>), der Benutzer braucht CREATE- und INSERT-Rechte. „Treiber fehlt“: <code>pip install PyMySQL</code> bzw. <code>pip install "psycopg[binary]"</code>. Die Werte werden bis zur Verbindung gepuffert.</td>
</tr>
<tr class="even">
<td>Webseite nicht erreichbar</td>
<td>Webserver in der Konfiguration eingeschaltet? Port von der Firewall frei? Host <code>0.0.0.0</code> (nicht <code>127.0.0.1</code>) für Zugriffe von anderen Geräten. Mit Zugriffscode: <code>/?token=CODE</code> anhängen. Bei eingeschaltetem HTTPS <code>https://</code> verwenden.</td>
</tr>
<tr class="odd">
<td>Browser warnt vor dem Zertifikat</td>
<td>Beim selbst signierten Zertifikat normal: Fingerabdruck vergleichen (<strong>Datei › Webserver-Adresse …</strong>) und die Ausnahme bestätigen, oder ein Zertifikat der Firmen-CA verwenden.</td>
</tr>
<tr class="even">
<td>Logger startet ohne Fenster</td>
<td>In der Konfiguration ist <em>Headless-Modus</em> aktiv. Mit <code>--gui</code> starten oder die Option abschalten.</td>
</tr>
<tr class="odd">
<td>Werte sind offensichtlich falsch</td>
<td>Der eingestellte Typ passt nicht zur Variable (z. B. <code>INT</code> statt <code>REAL</code>). Mit <strong>Verbindung testen</strong> gegenprüfen oder die Variable aus dem Auswahldialog übernehmen (Typ kommt dann aus der Steuerung).</td>
</tr>
<tr class="even">
<td>„Keine Variablen“ beim Start</td>
<td>Zuerst im Konfigurationsprogramm Variablen anlegen und speichern, oder den Demo-Modus verwenden.</td>
</tr>
<tr class="odd">
<td>Es wird keine CSV-Datei geschrieben</td>
<td>Bei <em>Aufzeichnung: Per Trigger mit Vor- und Nachlauf</em> entstehen Dateien nur, während die Startbedingung erfüllt ist (Statusleiste <em>⏸ wartet auf Trigger</em>).</td>
</tr>
<tr class="even">
<td>Änderungen der Konfiguration wirken nicht</td>
<td>Der Logger lädt die Konfiguration beim Start. <strong>■ Stop</strong> und erneut <strong>▶ Start</strong> drücken.</td>
</tr>
<tr class="odd">
<td>Diagramm ist leer</td>
<td>Aufzeichnung läuft nicht, oder die Variable ist über das Häkchen in der Wertetabelle ausgeblendet. Im Menü <em>Ansicht › Seiten / Diagramme</em> prüfen, ob das Diagramm eingeblendet ist.</td>
</tr>
<tr class="even">
<td>Kurve einer Y-Achse ist nicht sichtbar</td>
<td>Feste Achsengrenzen liegen außerhalb der Werte. <strong>Y-Auto</strong> aktivieren oder die Grenzen in der Konfiguration anpassen.</td>
</tr>
<tr class="odd">
<td>„⚠ Archivierung … fehlgeschlagen“</td>
<td>Archiv-Ordner nicht beschreibbar oder Datenträger voll. Die CSV-Datei bleibt im CSV-Ordner erhalten.</td>
</tr>
<tr class="even">
<td>Block lässt sich nicht lesen</td>
<td>Der Bereich (Start + Anzahl) ist in der Steuerung nicht vollständig vorhanden, oder das Format passt nicht. Größe, Index und Format prüfen.</td>
</tr>
<tr class="odd">
<td>Berechnete Variable zeigt keine Werte</td>
<td>Formel prüfen (Editor: <strong>Prüfen / Berechnen</strong>). Nicht berechenbare Werte ergeben Lücken. Beim Start meldet der Logger Formelfehler.</td>
</tr>
<tr class="even">
<td>Logo oder Icon erscheint nicht</td>
<td>Pfad in der Konfiguration prüfen (relative Pfade gelten vom Programmordner). Ersatzweise PNG statt SVG verwenden (im PDF gehen nur PNG und JPG). Ein leeres Logo-Feld zeigt das Herstellerlogo, „-“ bedeutet „kein Logo“.</td>
</tr>
<tr class="odd">
<td>Installierte Version findet die Konfiguration nicht</td>
<td>Die Daten liegen unter <code>%APPDATA%\\PLCDatenlogger</code> (nicht im Programmordner). Mit <code>portable.txt</code> neben der <code>.exe</code> wird der Programmordner verwendet.</td>
</tr>
<tr class="even">
<td>Einzelprogramm kann die Datei nicht mehr lesen</td>
<td>Nach dem Speichern im PLC Datenlogger hat die Datei das neue Format (siehe <a href="#uebernahme">Übernahme von Konfigurationen der Einzelprogramme</a>). Alte Datei vorher mit <strong>Speichern unter…</strong> sichern.</td>
</tr>
<tr class="odd">
<td>Keine Millisekunden in Excel</td>
<td>Zellformat anpassen (siehe Hinweis im Abschnitt <em>CSV-Dateien</em>).</td>
</tr>
</tbody>
</table>

---

← [Hilfe und Kontexthilfe (F1)](Hilfe-und-Kontexthilfe-F1) · [Bekannte Einschränkungen](Bekannte-Einschränkungen) →
