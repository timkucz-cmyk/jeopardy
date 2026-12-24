# Spielesammlung — index.html

Eine einzelne, eigenständige HTML-Datei mit mehreren Lernspielen für Mathematik
und Physik am Beamer (Gymnasium Schleswig-Holstein). Läuft ohne Build, ohne
Server, ohne Internet — direkt per Doppelklick, auch vom USB-Stick.

Die ganze Sammlung steckt in `index.html`. Der Name kommt daher, dass GitHub
Pages genau diese Datei aus dem Repo-Root ausliefert (siehe *Veröffentlichung*),
und er ist zugleich der Grund, warum es nur eine einzige Quelle gibt. Historisch
hieß sie `Jeopardy_main.html` und enthielt nur das Jeopardy — beim Erweitern
also nicht vom Namen „Jeopardy" im Repo oder in alten Links irreleiten lassen.

## Grundregeln

- **Single-File bleibt.** Kein Aufteilen in Module, kein Bundler, kein npm.
  Das ist Absicht: fremder Rechner, kein Netz, kein Build.
- **Keine externen Libraries.** Einzige Ausnahme sind die Google Fonts im `<head>`.
  Ohne Netz greifen die Fallbacks, das Spiel funktioniert trotzdem.
- **Ausnahme Live-Quiz und Diagnose:** Nur diese beiden brauchen Internet (Tablets
  ↔ Beamer über einen öffentlichen MQTT-Server). MQTT, Verschlüsselung und
  QR-Code sind trotzdem von Hand im Skript geschrieben, ohne Bibliothek. Alle
  anderen Spiele bleiben offline.
- **ES5-Stil**, wie im Bestand: `var`, `function(){}`, kein `const`/Arrow/Template-String.
  Alles steckt in einer IIFE mit `"use strict"`.
- **Deutsche Bezeichner** für Fachliches (`bsatz`, `zeigeSeite`, `aufgaben`, `ziel`),
  englische nur für Technisches (`state`, `save`, `timer`).
- **JS- und CSS-Kommentare ohne Umlaute** (`Schluessel`, `Aufloesung`, `Laengenschaetzung`).
  Sichtbare Texte für die Klasse dagegen mit korrekten Umlauten und „…" -Anführungszeichen.
- **Farben nur über CSS-Variablen** aus `:root` (`--mathe`, `--fg-2`, `--line-1`, …),
  nie direkte Hexwerte im Markup.

## Doku nach Bedarf

Nur die Datei lesen, um die es gerade geht:

| Aufgabe | Datei |
|---|---|
| neues Spiel, neuer Aufgabensatz (Bingo, Fehlerjagd, Live-Quiz, Jeopardy) | `doku/inhalte.md` |
| Fehlerjagd mit Tablets, Live-Quiz, Diagnose: Ablauf, Verbindung, Tests | `doku/tablet_runden.md` |
| Memory, Domino, Speedrechnen, Kreuzworträtsel: Aufbau, Sätze, Tests | `doku/zu_zweit.md` |
| Stirnraten (Gruppe, Tablet an der Stirn) | `doku/stirnraten.md` |
| Buchstabenrunde (Teams am Beamer) | `doku/buchstabenrunde.md` |
| Startseite, Einstellungsseiten, Seitenklassen | `doku/startseite.md` |

Neue Regeln zu einem Spiel kommen in seine Datei in `doku/`, nicht hierher.
`CLAUDE.md` ist die gleiche Datei für Claude Code; Änderungen hier dort nachziehen.

## Landkarte

Die Datei hat rund 27.000 Zeilen (1,7 MB). **Nie komplett einlesen**, sie ist größer
als jedes Kontextfenster. Gezielt lesen mit dem Werkzeug im Nachbarordner:

```
python ../_werkzeug/codemap.py index.html "== "              Banner mit Zeilen
python ../_werkzeug/codemap.py index.html memory             passende Funktionen
python ../_werkzeug/codemap.py index.html --zeig zeigeSeite  genau eine Funktion
```

Ohne das Werkzeug nach den Banner-Kommentaren greppen, dabei immer `cut -c1-300`
(manche Zeilen sind sehr lang). Zeilennummern driften bei jedem Edit, die Banner nicht.
Bei neuen Aufgabensätzen einen einzigen vorhandenen Satz als Muster ansehen.

```
ICONS (Lucide-Stil)      ic() und die Pfad-Sammlung ICONS
ABBILDUNGEN              plot(), Geometrie- und Diagramm-SVGs
AUFGABEN                 Jeopardy-Fragen, Katalog 1
FRAGENKATALOG 2 … 10     weitere Jeopardy-Kataloge (10: Physik Q2 Quanten, dort auch mi() und zp())
FRAGENKATALOGE           Registry KATALOGE (Fach/Stufe/Inhalt)
ZUSTAND                  state, STORAGE_KEY, el()
ORDNER LADEN             Klassenordner „classes" vom Namenstrainer
FRAGENKATALOG            Kaskade Fach → Stufe → Inhalt
GRUPPEN / ANWESENHEIT    Auslosen, Fehlende, Nachtragen
SPIEL / BETRIEBSART      Jeopardy-Board
TIMER                    fmt(), beep()
FRAGE / WERTUNG          Overlay und Punktvergabe
SIEGERPODEST             Endanimation
RESET UND SPEICHERN      save(), loadSaved(), askConfirm()
BINGO                    Kopfkommentar mit Satz-Aufbau, dann die Aufgabensaetze
BINGO: Laengenschaetzung B_PK, Binomialverteilung
BINGO: Zustand …         bstate, Timer, Anzeige, Ablauf, Auswertung, Vorbereitung
FEHLERJAGD               Kopfkommentar mit Satz-Aufbau, dann die Aufgabensaetze
FEHLERJAGD: Zustand …    fstate, Anzeige, Ablauf, Speichern, Vorbereitung
LIVE-QUIZ                Kopfkommentar mit Protokoll und Satz-Aufbau, Q_SAETZE
LIVE-QUIZ: QR-Code …     qrGeruest(), qrSvg(), QR-Leser (qrLesen),
                         Verbindung (mqttNeu), Verschluesselung,
                         Zustand am Beamer (qstate), Ablauf, Anzeige, Speichern,
                         Vorbereitung, Bedienung, Offline-Runde (sstate),
                         Tablet (hstate)
FEHLERJAGD: Tablet-Runde Code, Endkarte in Teilen, Einsammeln (fScan…),
                         Tablet (tstate, ftRender)
DIAGNOSE                 Kopfkommentar mit Protokoll, D_HILFEN, D_SKALEN,
                         Zustand am Beamer (dstate, dgwahl), Raum, Ablauf,
                         Anzeige, Ausgabe als Text, Einsammeln ohne Server,
                         Vorbereitung, Bedienung, Tablet (dtstate)
MATHE-MEMORY, MATHE-DOMINO, SPEEDRECHNEN   zu zweit an einem Tablet (doku/zu_zweit.md)
KREUZWORTRAETSEL         KW_SAETZE, Gitter (kwLegen), Zustand, Ablauf, Anzeige, …
STIRNRATEN               SN_SAETZE, Zustand, Ablauf mit Lagesensor, Anzeige, … (doku/stirnraten.md)
BUCHSTABENRUNDE          BR_MATHE, BR_PHYSIK, Zustand, Ablauf, Anzeige, … (doku/buchstabenrunde.md)
STARTSEITE               Registry SPIELE, Kacheln, Thumbnails
STARTSEITE: Stufe > Fach > Spiel   ST_STUFEN, stSaetze(), stRender(), stStarte()
SEITENWECHSEL            SEITEN, zeigeSeite()
```

Im `<body>` gibt es 23 `<section>` (Stirnraten: `snSetup`/`snGame`). Je Zwei-Personen-Spiel eine Einstellungs- und
eine Spielansicht (`mmSetup`/`mmGame`, `dominoSetup`/`dominoGame`,
`srSetup`/`srGame`, `kwSetup`/`kwGame`, beim Speedrechnen-Turnier dazu `srPass`), dazu: `startseite`, `setup`, `bingoSetup`,
`game`, `bingoGame`, `fehlerSetup`, `fehlerGame`, `quizSetup`, `quizGame`,
`quizHandy`, `diagSetup`, `diagGame`. `quizHandy` ist die Tablet-Ansicht für
Live-Quiz, Fehlerjagd und Diagnose: `zeigeSeite()` setzt dafür
`body.handy`, das blendet die Kopfzeile aus. Für die Startseite setzt es
`body.start`: Kopfzeile aus, volle Breite, eigener dunkler Kopf.

## Geteilte Infrastruktur

| Helfer | Zweck |
|---|---|
| `el(id)` | `document.getElementById`, überall statt des langen Aufrufs |
| `ic(name, size)` | Inline-SVG-Icon aus `ICONS`, erbt `currentColor` |
| `M(s)` | Formelsatz, Variablen kursiv in Cambria Math |
| `plot(...)` | Funktionsgraph als SVG |
| `fmt(ms)` | Millisekunden → `m:ss` |
| `beep()` | Ton bei Timer-Ende, per WebAudio |
| `askConfirm(titel, text, fn, ja)` | Bestätigungsdialog statt `confirm()`, `ja` beschriftet den Knopf (sonst „Zurücksetzen“) |
| `zeigeSeite(name)` | Blendet genau eine Section ein, setzt Kopfzeile und Titel |

CSS-Bausteine, die jedes Spiel nutzt: `.card`, `.label`, `.sub`, `.note`, `.row`,
`.btn` (`.btn-primary`, `.btn-quiet`, `.btn-icon`), `.katalogwahl` + `.feld` für
Dropdown-Reihen, `.timerbox`, `.overlay` + `.dialog`, `.sep`.

Jedes Spiel hat seinen **eigenen** Zustand und localStorage-Key:

| Spiel | Zustand | Key |
|---|---|---|
| Jeopardy | `state` | `jeopardy_q1_wdh_e_v1` |
| Bingo | `bstate` | `bingo_klasse7_v2` |
| Fehlerjagd (auch Tablet-Runde am Beamer) | `fstate` | `fehlerjagd_v1` |
| Fehlerjagd (Tablet) | `tstate` | `fehlerjagd_tablet_v1` |
| Live-Quiz (Beamer) | `qstate` | `quiz_v1` |
| Live-Quiz (Tablet) | `hstate` | `quiz_tablet_v1` |
| Live-Quiz (offline, Tablet) | `sstate` | `quiz_solo_v1` |
| Live-Quiz (offline, Beamer) | `qoff` | `quiz_offline_v1` |
| Live-Quiz (angehakte Bereiche je Satz) | – | `quiz_bereiche_v1` |
| Diagnose (Beamer: Raum oder Runde ohne Server) | `dstate` | `diagnose_v1` |
| Diagnose (Vorbereitung: Satzanfänge, Skala, Antworten, Server) | `dgwahl` | `diagnose_wahl_v1` |
| Diagnose (Tablet) | `dtstate` | `diagnose_tablet_v1` |
| Memory | `mmstate` | `memory_v1` (dazu `memory_sitzung` im sessionStorage) |
| Stirnraten | `snst`, `snui` (nur laufende Runde) | `stirnraten_v1` (dazu `stirnraten_sitzung` im sessionStorage) |
| Domino | `dmst` | `domino_v1` (auch im sessionStorage) |
| Speedrechnen | `srstate`, `srlauf` (nur für den Moment) | `speed_v1` (dazu `speed_sitzung` im sessionStorage) |
| Speedrechnen-Turnier (Spielerpass am Schülertablet / Turnier-ID am Lehrergerät) | `ptstate`, `srtur` | `speed_turnier_v1` / `speed_turnier_lehrer_v1` |

Die Uhr ist die Ausnahme: `bTimerStart(sek, label, prefix)` steuert seine
Timerbox über das ID-Präfix und ist damit ohnehin allgemein. Die Fehlerjagd
hängt sich als dritte Box mit `"fTimer"` daran, statt eine eigene Uhr zu bauen,
in der Tablet-Runde als vierte mit `"fTTimer"`.

Kamera und QR-Leser sind ebenfalls geteilt: `qKameraStarten()` liest Ziel-IDs,
Aktiv-Prüfung und Empfänger aus `qoff.ziel` (`Q_SCAN_QUIZ` beim Live-Quiz,
`F_SCAN` bei der Fehlerjagd, `DG_SCAN` bei der Diagnose). Wer scannen will,
setzt vorher `qoff.ziel`.

Auch die Verbindung ist geteilt: Die Diagnose nimmt `mqttNeu`,
`qRaumSchluessel`, `qVerpacken`/`qAuspacken`, `Q_SERVER` und `qEinzeltest` vom
Live-Quiz. Am Tablet läuft sie über `hstate` (Kennung, Verbindung, Nachhaken);
`hZustand` und `hNachhaken` reichen einen Zustand mit `d:1` an `dtZustand`
und `dtNachhaken` weiter.

## Fallen

- **Gespeicherte Indizes.** `state.katalog`, `bstate.satz` und `fstate.satz`
  landen als *Zahl* im localStorage. Neue Einträge deshalb immer **ans Ende**
  von `KATALOGE`, `B_SAETZE` bzw. `F_SAETZE`, sonst zeigt eine unterbrochene
  Runde nach dem Update auf den falschen Satz. Die Anzeigereihenfolge entsteht ohnehin erst beim Aufbau der
  Dropdowns.
- **`B_PK` gilt nur für 16er-Pools.** Die Tabelle zur Längenschätzung ist für
  Pool 16 und 3×3-Karte exakt vorberechnet. Ein Satz mit anderer Poolgröße
  macht die Zeitschätzung still falsch.
- **Storage-Keys nicht umbenennen** ohne Grund — das verwirft laufende Runden
  auf dem Lehrerrechner. `bingo_klasse7_v2` heißt trotz Klasse-5-Sätzen weiter so.
- **Umlaute in Poolschlüsseln vermeiden.** Der Schlüssel ist zugleich
  Vergleichswert; Minuszeichen sind typografisch (`−`, U+2212), nicht ASCII.

## Testen

Kein Testframework. Stattdessen `index.html` aus diesem Repo-Ordner im
Browser-Pane öffnen — als `file:///`-URL mit dem Pfad des jeweiligen Rechners,
der Ordner liegt auf Arbeits- und Heimrechner unter verschiedenen Benutzernamen.
Dann per `javascript_tool` durchklicken: Spielkachel, Einstellungen, Runde
starten, durchspielen bis zur Auflösung. Danach `read_console_messages` auf
Fehler prüfen.

Die Bingo-Einstellungsseite hat eine **eingebaute Selbstkontrolle**: `bSatzInfo`
meldet „16 Ergebnisse, 32 Aufgaben" und warnt bei Aufgaben ohne Poolzahl oder
Poolzahlen ohne Aufgabe. Nach jedem neuen Satz einmal alle Stufen durchschalten
und diese Zeile lesen. Die Fehlerjagd hat dieselbe Zeile als `fSatzInfo`; sie
warnt, wenn eine Fehlerzeile außerhalb des Lösungswegs zeigt oder Fehlerart,
Korrektur oder Erläuterung fehlen.

Bei neuen Rechenaufgaben zusätzlich die Terme maschinell nachrechnen, statt sie
nur zu überfliegen — die Terme sind gültiges JS, wenn man `·`→`*`, `:`→`/`
und `−`→`-` ersetzt.

## Veröffentlichung

Die Sammlung läuft doppelt: lokal aus OneDrive am Beamer und online für
Kolleg:innen unter <https://timkucz-cmyk.github.io/jeopardy/>. GitHub Pages
liefert dabei `index.html` aus dem Repo-Root aus.

Dieser Ordner **ist** das Repository, es gibt also bewusst keine zweite Kopie.
Eine Änderung hier ist nach dem Push zugleich die Version, die die Kolleg:innen
sehen. Beides soll denselben Stand haben.

Seit 30.09.2026 liegt der Ordner unter `Schule\Vorlagen\KI_Tools\Spielesammlung`
(vorher direkt unter `Vorlagen`). Neben ihm liegt die Lerntheke — ein eigenes
Repository (`timkucz-cmyk/lerntheke`), das mit diesem hier nichts zu tun hat.
`KI_Tools` selbst ist kein Repository. Das GitHub-Repo heißt weiter `jeopardy`:
Ein Umbenennen würde die Pages-Adresse ändern, und die steckt in `Q_ONLINE`,
in den QR-Codes am Beamer und in den Links der Kolleg:innen.

Der Stop-Hook in `.Codex/settings.local.json` pusht nach jeder Sitzung offene
Commits. Er nimmt den Pfad aus `CLAUDE_PROJECT_DIR`, funktioniert also auf
beiden Rechnern und nach einem Umzug ohne Anpassung.

Deshalb: **nach einer abgeschlossenen Änderung committen und pushen**, nicht nach
jedem einzelnen Edit — ein halbfertiger Zwischenstand wäre sonst sofort online.
Vorher immer die Testrunde aus dem Abschnitt oben durchspielen.

Zugangsdaten gibt Codex nicht ein. Ist der Push nicht authentifiziert, meldet
git das; dann übernimmt die Anmeldung der Nutzer selbst.
