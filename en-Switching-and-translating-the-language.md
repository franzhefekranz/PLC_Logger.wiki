# Switching and translating the language

The user interface is written in German and can be translated into other languages via **language files**. **German** and **English** are supplied.

## Switching

<figure class="align-center">
<img src="https://raw.githubusercontent.com/wiki/franzhefekranz/PLC_Logger/images/en/sprache_menue.png" style="width:50.0%" alt="images/en/sprache_menue.png" />
<figcaption>Menu Language.</figcaption>
</figure>

Menu **Language** (in the logger and in the configuration program): choose the language and confirm the restart question. The choice applies to both programs and the event viewer and is stored in the file `plc_einstellungen.json` in the data folder. The standard texts of Qt (Yes/No/Cancel, file dialogs) also follow the chosen language, and **Help › User manual** (F1) opens the manual in the chosen language (English manual for all languages except German).

**Colour scheme:** In the same menu under **Colour scheme** choose *Like the system*, *Light* or *Dark*. The choice takes effect immediately and applies to all programs (logger, configuration, IO check, event viewer, network panel). This is the way if the computer is set to dark mode but the program should appear light (or vice versa). Independently of this, the charts of the logger have their own dark background (screenshots optionally light).

Data is not translated: names of variables, charts and triggers, the columns of the CSV files and of the event log (`KOMMT`, `GEHT` …), the keys of the configuration file, the web page of the web server and (partly) the log file of headless operation.

## Creating your own translation

1.  Menu **Language → Open folder with language files …**. The folder `sprachen` in the data folder opens; the template `de.txt` is copied into it.

2.  Copy `de.txt` and name it after the **language code**, e.g. `fr.txt` (French), `it.txt`, `es.txt`, `nl.txt`, `pl.txt`, `cs.txt`.

3.  Open the file with a text editor (UTF-8), enter the name after `# Sprache:` at the top (e.g. `Français`) and write the translation after each `>`:

    ``` text
    # Sprache: Français

    @ Konfiguration laden
    > Charger la configuration

    @ {0} offene Ereignisse quittieren?
    > Acquitter {0} événements ouverts ?
    ```

4.  Save – the language appears immediately in the **Language** menu (active after a restart).

Rules:

- `@` = German original text (do not change), `>` = translation. Translations left empty show the German text – so you can translate step by step.
- `\n` stands for a line break.
- **Placeholders** such as `{0}`, `{1}` or `{2:.1f}` must be kept (the order in the sentence is free). If one is missing, the original is used for this text.
- `&` in front of a letter marks the menu shortcut (Alt + letter); `&&` gives a single `&`.
- Leave HTML markup such as `<b>…</b>` or `<code>…</code>` unchanged.
- The English file `en.txt` can serve as an example.

The program first looks in the folder `sprachen` of the data folder (own files, kept during updates), then in the program folder (supplied files). An own `en.txt` in the data folder therefore replaces the supplied one.

For developers: texts in the program are written as `tr("…")` or `tr("… {0} …").format(value)` (module `plc_i18n.py`). After program changes `python tools/extract_tr.py plc .` brings all language files up to date (new texts with empty translation, existing translations are kept).

---

← [Control table (writing values)](en-Control-table-writing-values) · [CSV files](en-CSV-files) →
