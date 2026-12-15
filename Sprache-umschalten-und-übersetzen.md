# Sprache umschalten und übersetzen

Die Oberfläche ist auf Deutsch geschrieben und lässt sich über **Sprachdateien** in andere Sprachen übersetzen. Mitgeliefert werden **Deutsch** und **Englisch**.

## Umschalten

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/sprache_menue.png" style="width:50.0%" alt="images/sprache_menue.png" />
<figcaption>Menü Sprache.</figcaption>
</figure>

Menü **Sprache** (im Logger und im Konfigurationsprogramm): Sprache wählen und die Frage nach dem Neustart bestätigen. Die Wahl gilt für beide Programme und den Ereignis-Viewer und wird in der Datei `plc_einstellungen.json` im Datenordner gespeichert. Auch die Standardtexte von Qt (Ja/Nein/Abbrechen, Dateidialoge) folgen der gewählten Sprache, und **Hilfe › Bedienungsanleitung** (F1) öffnet die Anleitung in der gewählten Sprache (für alle Sprachen außer Deutsch die englische Fassung *User Manual*).

**Farbschema:** Im selben Menü unter **Farbschema** wählen Sie *Wie das System*, *Hell* oder *Dunkel*. Die Wahl wirkt sofort und gilt für alle Programme (Logger, Konfiguration, IO-Check, Ereignis-Viewer, Netzwerk-Panel). Ist am Rechner der dunkle Modus eingestellt, das Programm soll aber hell erscheinen (oder umgekehrt), ist das der Weg. Die Diagramme des Loggers haben unabhängig davon ihren eigenen dunklen Hintergrund (Screenshots wahlweise hell).

Nicht übersetzt werden Daten: Namen von Variablen, Diagrammen und Triggern, die Spalten der CSV-Dateien und des Ereignisprotokolls (`KOMMT`, `GEHT` …), die Webseite des Webservers sowie die Logdatei des Headless-Betriebs (teilweise).

## Eigene Übersetzung erstellen

1.  Menü **Sprache → Ordner mit Sprachdateien öffnen …**. Der Ordner `sprachen` im Datenordner öffnet sich; die Vorlage `de.txt` wird dabei hineinkopiert.

2.  `de.txt` kopieren und nach dem **Sprachkürzel** benennen, z. B. `fr.txt` (Französisch), `it.txt`, `es.txt`, `nl.txt`, `pl.txt`, `cs.txt`.

3.  Die Datei mit einem Texteditor öffnen (UTF-8), oben hinter `# Sprache:` den Namen eintragen (z. B. `Français`) und hinter jedem `>` die Übersetzung schreiben:

    ``` text
    # Sprache: Français

    @ Konfiguration laden
    > Charger la configuration

    @ {0} offene Ereignisse quittieren?
    > Acquitter {0} événements ouverts ?
    ```

4.  Speichern – die Sprache erscheint sofort im Menü **Sprache** (nach Neustart aktiv).

Regeln:

- `@` = deutscher Originaltext (nicht ändern), `>` = Übersetzung. Leer gelassene Übersetzungen zeigen den deutschen Text – man kann also schrittweise übersetzen.
- `\n` steht für einen Zeilenumbruch.
- **Platzhalter** wie `{0}`, `{1}` oder `{2:.1f}` müssen erhalten bleiben (die Reihenfolge im Satz ist frei). Fehlt einer, wird für diesen Text das Original verwendet.
- `&` vor einem Buchstaben markiert das Tastenkürzel im Menü (Alt + Buchstabe); `&&` ergibt ein einzelnes `&`.
- HTML-Auszeichnungen wie `<b>…</b>` oder `<code>…</code>` unverändert lassen.
- Die englische Datei `en.txt` kann als Beispiel dienen.

Gesucht wird zuerst im Ordner `sprachen` des Datenordners (eigene Dateien, bleiben bei Updates erhalten), dann im Programmordner (mitgelieferte Dateien). Eine eigene `en.txt` im Datenordner ersetzt also die mitgelieferte.

Für Entwickler: Texte im Programm stehen als `tr("…")` bzw. `tr("… {0} …").format(wert)` (Modul `plc_i18n.py`). Nach Programmänderungen bringt `python tools/extract_tr.py plc .` alle Sprachdateien auf den neuesten Stand (neue Texte mit leerer Übersetzung, vorhandene Übersetzungen bleiben).

---

← [Steuertabelle (Werte schreiben)](Steuertabelle-Werte-schreiben) · [CSV-Dateien](CSV-Dateien) →
