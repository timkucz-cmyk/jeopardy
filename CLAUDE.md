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

## Landkarte

Die Datei ist ~6.800 Zeilen. **Nie komplett einlesen** — das kostet rund zwei
Drittel eines Kontextfensters. Stattdessen nach den Banner-Kommentaren greppen;
Zeilennummern driften bei jedem Edit, die Banner nicht.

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
MATHE-MEMORY, MATHE-DOMINO, SPEEDRECHNEN   zu zweit an einem Tablet (siehe unten)
STARTSEITE               Registry SPIELE, Kacheln, Thumbnails
STARTSEITE: Stufe > Fach > Spiel   ST_STUFEN, stSaetze(), stRender(), stStarte()
SEITENWECHSEL            SEITEN, zeigeSeite()
```

Im `<body>` gibt es 18 `<section>`. Je Zwei-Personen-Spiel eine Einstellungs- und
eine Spielansicht (`mmSetup`/`mmGame`, `dominoSetup`/`dominoGame`,
`srSetup`/`srGame`), dazu: `startseite`, `setup`, `bingoSetup`,
`game`, `bingoGame`, `fehlerSetup`, `fehlerGame`, `quizSetup`, `quizGame`,
`quizHandy`, `diagSetup`, `diagGame`. `quizHandy` ist die Tablet-Ansicht für
Live-Quiz, Fehlerjagd und Diagnose: `zeigeSeite()` setzt dafür
`body.handy`, das blendet die Kopfzeile aus. Für die Startseite setzt es
`body.start`: Kopfzeile aus, volle Breite, eigener dunkler Kopf.

**Startseite** im gemeinsamen Design der LMG-Plattformen (Vorgabe:
`Simulationen/AUSWAHLSEITE.md`, CSS-Klassen `st-*` 1:1 aus
`Simulationen/assets/lmg.css`): Schritt 1 Klassenstufe, Schritt 2 Fach,
Schritt 3 die Spielkacheln mit der Anzahl passender Sätze. Alle Zahlen
entstehen aus `KATALOGE`, `B_SAETZE`, `F_SAETZE`, `Q_SAETZE` (`stSaetze`,
Jeopardy-Stufe „E-Phase“ zählt als „E“). Ein Klick auf ein Spiel wählt in
dessen Einstellungen den ersten passenden Satz vor (`stStarte`); beim Jeopardy
nur, wenn kein Spielstand gespeichert ist. Die Wahl steht in `?stufe=…&fach=…`
und im localStorage (`spiele_start_v1`).

**Einstellungsseiten** (`setup`, `bingoSetup`, `fehlerSetup`, `quizSetup`) im
selben Stil: `zeigeSeite()` setzt `body.einstellung`, dann wird die Kopfzeile
(`.ek-kopf` mit Leiste und `.topbar`) zum dunklen Verlaufskopf, die Schritte
sind `st-schritt`-Zeitleisten, der Start-Knopf steht in `.ek-start`, Hinweise
auf angefangene Runden in `.ek-hinweis`, die Spielregeln eingeklappt in
`details.ek-regeln`. Das Jeopardy wechselt zwischen `setup` und `game` ohne
`zeigeSeite()` (`showGame`, `backToSetupBtn`) und setzt die Klasse dort selbst.
Texte auf diesen Seiten kurz halten. Dazu Overlays (`qOverlay`,
`podestOverlay`, `bCheckOverlay`, `confirmOverlay`) außerhalb von `.app`.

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
| Domino | `dmst` | `domino_v1` (auch im sessionStorage) |
| Speedrechnen | `srstate`, `srlauf` (nur für den Moment) | `speed_v1` (dazu `speed_sitzung` im sessionStorage) |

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

## Rezept: neues Spiel ergänzen

1. `<section id="xySetup">` und `<section id="xyGame">` in `.app` anlegen,
   beide mit `style="display:none"`, aufgebaut aus `.card`-Blöcken mit
   `Schritt 1`/`Schritt 2`-Labels wie beim Bingo.
2. Banner-Kommentar `XY` im Skript, darunter Daten, Zustand, Ablauf, Bedienung —
   in derselben Reihenfolge wie beim Bingo.
3. Eigenes `xystate`-Objekt und eigener `XY_KEY` für localStorage.
4. Beide Section-IDs in das Array `SEITEN` eintragen, sonst blendet
   `zeigeSeite()` sie nie aus.
5. Kopfzeilen-Zweig in `zeigeSeite()` ergänzen (`el("kopfTitel").textContent`).
6. Thumbnail-Funktion `thumbXy()` schreiben, die ein `<svg>` zurückgibt —
   Vorbilder sind `thumbJeopardy` und `thumbBingo` direkt über `SPIELE`.
7. Eintrag in `SPIELE` anhängen: `id`, `name`, `icon`, `bild`, `text`,
   `badge` (zeigt „Angefangene Runde", wenn gespeicherter Stand existiert),
   `start`.
8. In `stSaetze()` die Satzliste des Spiels ergänzen, in `stStarte()` die
   Vorauswahl und in `ST_EINHEIT` das Zählwort — sonst steht die Kachel auf
   der Startseite immer auf „noch nichts da“.

Fehlt Schritt 4, 7 oder 8, ist das Spiel unerreichbar, ohne dass ein Fehler auftritt.

## Rezept: Inhalte ergänzen

**Bingo-Aufgabensatz.** Objekt mit `stufe`, `titel`, `unter`, `pool`, `aufgaben`
und **hinten** an `B_SAETZE` anhängen. `pool` braucht **genau 16** Ergebnisse,
`aufgaben` **genau zwei** je Poolzahl (`{e:Poolschlüssel, q:Term als HTML, s:Rechenweg}`).
Brüche im Pool als `{k:Schlüssel, h:HTML}` über die Helfer `f(z,n)` und `nf(z,n)`.
Variablen heißen immer `x`, bei zweien `x` und `y`, bei dreien `x`, `y`, `z` —
sonst schließt die Klasse Poolterme schon am Buchstaben aus. Produkte alphabetisch
(`5xy`, nicht `5yx`). Optional trägt eine Aufgabe `auftrag` („klammere aus“), das ersetzt „berechne“
über dem Term. Sind Poolterme länger als 10 Zeichen, schaltet `blang()` den Pool
auf kleinere Schrift; über ~14 Zeichen bricht es im schmalen Pool trotzdem um,
dann lieber einen kürzeren Term wählen. Poolterme dürfen nicht gleichwertig sein
(etwa `6x + 12` und `6(x + 2)`), sonst passt eine Aufgabe auf zwei Kästchen.
Die Einstellungsseite baut die Stufen-Dropdowns automatisch aus dem Feld `stufe`.

**Fehlerjagd-Aufgabensatz.** Objekt mit `fach`, `stufe`, `titel`, `unter`,
`aufgaben` und an `F_SAETZE` anhängen. `fach` ist „Mathematik" oder „Physik"
(fehlt es, gilt Mathematik), `stufe` ist `"5"` bis `"10"`, `"E"`, `"Q1"` oder
`"Q2"`; die Einstellungsseite baut daraus die Kaskade Fach → Stufe → Satz und
sortiert die Oberstufe hinter Klasse 10. Jede Aufgabe braucht `auftrag`, `zeilen`, `fehler`
(Zeilennummer, 1-basiert), `art`, `richtig` und `s`; `start` ist optional und
bleibt leer, wenn schon die erste nummerierte Zeile die gegebene Gleichung ist.
Zeilen sind Strings oder `{t:Zeile, op:Umformung am Rand}`. Optional trägt eine
Aufgabe `bild`: ein Inline-SVG mit `class="fbild"`, das zwischen Aufgabenstellung
und Zeilen steht und in der Auflösung verkleinert wiederkehrt. Solche SVGs
entstehen außerhalb des Repos mit dem Bildskript der Fehlerjagd-Routine
(matplotlib → SVG, Farben als CSS-Variablen, kein Zeilenumbruch in der
Zeichenkette) — nicht von Hand schreiben. **Alles unterhalb
der Fehlerzeile muss aus der falschen Zeile sauber weitergerechnet sein**, sonst
ist „die erste falsche Zeile“ nicht mehr eindeutig — das ist die eigentliche
Sorgfaltsstelle beim Schreiben neuer Sätze.

**Live-Quiz-Fragensatz.** Objekt mit `fach`, `stufe`, `titel`, `unter`,
`sekunden` (Standardzeit) und `fragen`, **hinten** an `Q_SAETZE` anhängen. Jede
Frage: `q` (HTML), `a` (zwei bis vier Antworten), `r` (Index der richtigen),
`s` (Erklärung), optional `zeit` und `fest` (Antworten nicht mischen).
`sekunden` und `zeit` greifen seit Oktober 2026 nur noch bei alten
Offline-Codes: Die Zeit je Frage stellt die Lehrkraft frei in Sekunden ein
(`qZeit`, `qZeitSek()`), ein leeres Feld gibt 300 s (`Q_ZEIT_STANDARD`),
höchstens 1023 s. Ab einer Minute zeigen die Uhren `m:ss`. Antworten
kurz halten, sie stehen auch auf dem Tablet; dort filtert `qSauber()` alles
außer `span`, `i`, `b`, `sub`, `sup` heraus, `M()` und `f()` passen also.
Falsche Antworten aus typischen Fehlern bauen, die Auswertung nach der Runde
nennt den häufigsten. `qSatzInfo` warnt bei ungültigem `r` oder fehlender
Erklärung. Bewegungsdiagramme (t-s, t-v) zeichnet `kDia()` direkt über
`QE_KINEMATIK`: Streckenzüge, Farben als CSS-Variablen, Klasse `qbild kdia`
(am Beamer höchstens `min(600px, 54vh)` breit, damit vier Antworten noch auf
1080p passen). Das SVG steht am Ende von `q` und kommt mit der Frage auch auf
das Tablet der Offline-Runde. Zahlengeraden für Ungleichungen zeichnet
`zgDia(grenze, voll, rechts)` direkt über `Q8_TERME` (−5 bis 5, voller oder
leerer Punkt, Strahl nach rechts oder links), ebenfalls als `qbild kdia`.
Für die Analytische Geometrie (Q1) stehen direkt über `Q1_EBENEN` die Helfer
`agM()` (wie `eM()`, setzt x1–x3 und S1–S3 tief, Formel bricht nicht um),
`agV(a, b, c)` (Spaltenvektor, CSS `.agv`), `agP("n")` (Vektorpfeil, `.agp`) und
`agNF(n, p)` (Normalenform); alle nutzen nur `span` mit Klasse und gehen
deshalb auch durch `qSauber()` auf das Tablet. `agDia({eb:[a, b, c, d]})`
zeichnet das Schrägbild (x₁ nach vorn, Verkürzung ½√2) mit dem Stück der
Ebene im Kasten [0, box]³, `agBild()` setzt es unter die Frage (`.agdia`),
`agAuswahl([o1, …, o4])` zeigt vier Bilder A–D (`.agraster`, am Beamer
nebeneinander, am Tablet 2 × 2) für Antworten „Bild A“ … „Bild D“ mit `fest`.
Für Ableitungen gibt es `aM()` (direkt über `F7_FUNKTIONEN`, genutzt in `FE_KURVE`
und `QE_KURVE`): wie `eM()`, dazu Abstand vor dem Ableitungsstrich und hinter
einem einzelnen Buchstaben am Ende. `eDia({vorn:1, …})` setzt die Achsenzahlen
mit hellem Rand über die Kurve.

Optional teilt `bereiche` (Liste von Namen) einen Satz in Bereiche, jede Frage
trägt dann `b` (Index). Am Beamer stehen die Bereiche als Häkchen unter der
Satzwahl, gezogen wird nur aus den angehakten (`qIndizes(satz, maske)`, Maske
als Bitfeld, 0 = alle). Mindestens ein Häkchen bleibt immer gesetzt; die Wahl
merkt sich der Beamer je Satz in `quiz_bereiche_v1`. Höchstens 7 Bereiche, mehr
passen nicht in den Offline-Code. Ohne gespeicherte Wahl ist nur der erste
Bereich angehakt; `alleBereiche:true` am Satz hakt dann alle an (etwa beim
Trainingssatz einer Einheit).

**Basale Kompetenzen aus dem Mathe-Trainer.** `Q7_BASAL` ist kein
handgeschriebener Satz, sondern ein Export aus dem Trainingsprogramm
(`Schule\Claude_Code\trainer`, Skript `export_livequiz.py`): Bereich 0 sind die
Grundlagen bis zum Vorjahr, danach die Einheiten der Klassenstufe wie im
Trainer. Das Skript übersetzt das LaTeX in `M()`/`f()`-HTML, ersetzt die
Buchstaben in den Distraktor-Erläuterungen durch die Antworttexte, lässt
Fragen mit Antworten über 45 Zeichen weg und schreibt den Block zwischen
die Marker `/* BASAL-EXPORT Q7_BASAL … */` und `/* ENDE BASAL-EXPORT … */`.
Diesen Block nie von Hand ändern, sondern im Skript (Liste `KORREKTUR`:
falsche Lösungsschlüssel, Fragen mit mehreren richtigen Antworten, wirre
Erläuterungen) und neu exportieren: `python export_livequiz.py 7`. Für eine
weitere Klassenstufe exportiert `python export_livequiz.py 8` einen Satz
`Q8_BASAL`, der dann noch hinten an `Q_SAETZE` muss; vorher mit `--check`
alle Fragen lesen, der Trainer-Pool hat Fehler.

**Jeopardy-Katalog.** Kategorien-Array anlegen, dann Eintrag in `KATALOGE` mit
`id`, `titel`, `fach`, `stufe`, `inhalt`, `unter`, `hinweis`, `bezug`,
optional `farben`. Die Kaskade Fach → Stufe → Inhalt entsteht daraus von selbst.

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

### Fehlerjagd mit Tablets

„Mit Tablets spielen“ in `fehlerSetup` braucht keinen Server, gebaut wie die
Offline-Runde des Live-Quiz. Der Beamer zeigt einen vierstelligen Code
(`#fehler=CODE`: Satz 9 Bit, also höchstens 512 Sätze, Anzahl, Keim). Jede Gruppe bearbeitet am Tablet die
Aufgaben im eigenen Tempo (eigene Reihenfolge), tippt die erste falsche Zeile
an und begründet in höchstens 80 Zeichen. Das Tablet zeigt keine Lösungen.
Nach „Abgeben“ zeigt die Endkarte die Antworten als QR-Codes
`F1|CODE|KENNUNG|TEIL/VON|NAME|K.Z.TEXT|…`, auf Teile zu höchstens 213 Byte (Version 10)
verteilt, die im Wechsel erscheinen. „Endkarten einsammeln“ setzt die Teile
je Kennung zusammen. „Besprechung starten“ macht daraus eine gewöhnliche
Runde (`fRundeAnfangen`) mit Gruppennamen und Antworten: vor dem Auflösen die
Verteilung der gewählten Zeilen, danach die Antworten jeder Gruppe. Den
Zeilenpunkt vergibt `fAufloesen` selbst, die Begründung hakt die Lehrkraft ab.

Zum Testen: Tablet-Tab mit `#fehler=CODE` durchspielen, die SVGs aus `#ftQr`
einsammeln (mehrere Teile wechseln alle 1,6 s) und im Beamer-Tab
`getUserMedia` durch einen `canvas.captureStream()` ersetzen, auf den die
Codes im Wechsel gemalt werden. Für eine zweite Gruppe im selben Browser
`fehlerjagd_tablet_v1` löschen.

### Live-Quiz

Der Browser-Durchlauf zeigt nur die Beamer-Seite. Das Tablet ist dieselbe
Datei mit `#quiz=CODE&s=0` in der Adresse, also in einem zweiten Tab öffnen.
Die Tablets holen die Seite immer von GitHub Pages (`Q_ONLINE`), auch wenn der
Beamer lokal läuft. Neue Fragensätze wirken deshalb auf den Tablets erst nach
dem Push; die Antworttexte kommen aber ohnehin vom Beamer.

**Offline-Runde.** Der Knopf neben „Raum öffnen“ braucht keinen Server: Der
Beamer zeigt nur einen siebenstelligen Code (`#solo=CODE`), jedes Tablet spielt
die Fragen allein und endet mit einer Endkarte (Name, Punkte, Code). Der Code
trägt Satzindex, Bereichsmaske, Anzahl, Zeit in Sekunden (10 Bit), Mischen und
einen Zufallskeim (8 Bit) — deshalb müssen die Optionen in `qAnzahl` zu
`Q_OFF_ANZAHL` passen, und mehr als 128 Sätze passen nicht hinein. Alte
sechsstellige Codes (Zeit als Index in `Q_OFF_ZEIT`) liest `qOffLesen` weiter.
Beamer und Tablets müssen denselben Stand haben, ein lokal geänderter Beamer
braucht den Push. Live-Codes haben fünf Zeichen, Fehlerjagd-Codes vier,
Diagnose-Codes ohne Server acht, daran unterscheidet das Tablet-Formular. Ein
Live-Code mit leerem Namensfeld sucht den Raum trotzdem: Ist es ein
Diagnose-Raum, geht es anonym hinein, ist es ein Quiz, fragt `hZustand` nach
dem Spitznamen. Zum Testen reicht ein Tab mit `#solo=CODE`.

Die Endkarte trägt einen QR-Code `Q1|CODE|KENNUNG|PUNKTE|ANTWORTEN|NAME`,
den „Ergebnisse einsammeln“ am Beamer mit der Kamera liest und daraus Podest
und Auswertung baut (`qOffAuswerten` füllt dafür `qstate` wie am Ende eines
Live-Quiz). Gelesen wird mit `BarcodeDetector`, wo der Browser ihn hat, sonst
mit dem eigenen Leser `qrLesen` — der kann nur, was der Encoder schreibt
(Stufe M, Version 1–10, Byte-Modus). Wer am Encoder etwas ändert, muss den
Leser mitziehen; beide teilen sich `qrGeruest()`. Testen ohne Kamera: im
Beamer-Tab `navigator.mediaDevices.getUserMedia` durch einen Stream aus
`canvas.captureStream()` ersetzen, auf den Canvas die Endkarten-QR-Codes malen.

Nach der Siegerehrung hat jede Zeile der Auswertung „Besprechen“: Phase
`bespr` zeigt die Frage in der Frage-Ansicht, erst ohne, dann mit Verteilung
und Erklärung (`qbespr`, `qBesprRender`). Die Tablets sehen dabei weiter die
Siegerehrung.

Welcher MQTT-Server im Schulnetz durchkommt, zeigt „Verbindung testen“ in
Schritt 3; „Raum öffnen“ fährt denselben Test und weicht selbst auf einen
funktionierenden Server aus. Der Test prüft nicht nur die Verbindung, sondern
dass der Server behaltene Nachrichten ausliefert. Daran scheitert HiveMQ:
verbindet, liefert den Raum aber nicht aus. Neue Server in `Q_SERVER` also
immer erst mit dem Test prüfen. Kommt keiner durch, lässt sich unter „Eigener
Server …“ eine `wss://`-Adresse eintragen; sie wandert im QR-Link mit.

### Diagnose

Kein Spiel mit Sätzen, sondern ein Werkzeug für jede Stunde: Die Kachel steht
deshalb bei jeder Stufe und jedem Fach (`stSaetze` gibt immer `[0]`, `anz` in
`SPIELE` ersetzt die Satzzahl). Drei Arten: Fragen zur Stunde mit
Satzanfängen (Question Shells aus `D_HILFEN`, dazu eigene der Lehrkraft),
Skala und Abstimmung mit eingetippten Antworten. Alles anonym. Ein Raum
bleibt offen, während nacheinander mehrere Aufgaben gestellt werden („Neue
Aufgabe“ führt zurück in die Vorbereitung, der Start-Knopf heißt dann „Im
offenen Raum stellen“). Ergebnisse sind verdeckt, bis die Lehrkraft sie
zeigt; „Kopieren“ und „Herunterladen“ geben alle Aufgaben der Stunde als Text
aus. Protokoll und Code-Aufbau stehen im Kopfkommentar `DIAGNOSE`.

`D_HILFEN` nur hinten erweitern, höchstens 24 Einträge: Die Stellen stehen im
Code ohne Server (24-Bit-Maske) und in gespeicherten Ergebnissen.

Ohne Server gehen nur Fragen, nur mit Satzanfängen aus `D_HILFEN`, ohne
Thema. Die Endkarte `D1|CODE|KENNUNG|TEIL/VON|S.TEXT|…` wird wie bei der
Fehlerjagd in Teilen gezeigt und mit `DG_SCAN` eingesammelt.

Zum Testen ohne erreichbaren MQTT-Server (der Browser-Pane kommt nicht durch):
in Beamer- und Tablet-Tab vor dem Verbinden `window.WebSocket` durch einen
kleinen Nachbau ersetzen, der CONNECT, SUBSCRIBE, PUBLISH (mit behaltenen
Nachrichten im localStorage) und PING beantwortet und PUBLISH über einen
`BroadcastChannel` an den anderen Tab weiterreicht. Das Tablet dann über
„Am Tablet mitspielen“ mit dem Code und leerem Namen beitreten lassen, weil
ein Link mit `#diag=` schon beim Laden verbindet.

## Spiele zu zweit an einem Tablet

Zwei Personen („Blau“ und „Orange“) an einem iPad, ohne Server, Direktstart über
QR-Code von der Einstellungsseite.

### Memory

Landkarte: `MATHE-MEMORY` (Kopfkommentar mit Satz-Aufbau, `mmGraph`, `mmTab`, `MM7_FUNKTIONEN`, `MM_SAETZE`), danach `MATHE-MEMORY: Zustand, Ablauf, Anzeige, Vorbereitung, Bedienung`. Sections `mmSetup` und `mmGame` (füllt den Schirm, `body.handy`). Läuft ohne Internet, zu zweit an einem Tablet.

**Regeln.** Blau und Orange decken abwechselnd zwei Karten auf. Paar: behalten und noch einmal, sonst Wechsel. Offene Karten bleiben liegen, bis jemand auf „Weiter“ oder das Feld tippt (700 ms Sperre gegen Doppeltipp, nach dem Weiterschalten 400 ms Ruhe für Feld und Endbild). Nach einem Paar steht die Begründung `w` da. Die offenen Karten stehen klein auf dem Feld und groß daneben. 6, 8, 10 oder 12 Paare, reihum aus allen `arten` gezogen, „Nochmal“ nimmt zuerst Paare, die in der letzten Partie nicht dabei waren.

**Kartensatz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `arten`, `paare` an `MM_SAETZE` anhängen, 20–24 Paare. Paar: `art`, zwei Karten `a`/`b` mit Typ `t` und HTML `h` (`bild:1` bei SVG), Begründung `w`. Graphen mit `mmGraph`, Wertetabellen mit `mmTab`. Lange Wörter mit `&shy;` trennbar machen, sonst wird die kleine Karte unlesbar.

**Eindeutigkeit** ist die Sorgfaltsstelle: Jede große Karte nennt ihren Typ und den gesuchten Partnertyp. Alle Paare mit denselben zwei Typen (etwa „Falsche Rechnung“ und „Fehler“) gegeneinander prüfen; keine Karte darf fachlich zu zwei Partnern passen, auch nicht über Partien hinweg. Rechenwege mit gleichem Ergebnis vermeiden (12 · 4 : 6 und 12 : 6 · 4). `mmSatzInfo` findet nur fehlende Felder und wörtlich doppelte Karten.

**Link.** `#memory=KURZ-ANZAHL`, z. B. `#memory=funktionen7-8`; QR-Code in Schritt 3 der Einstellungen. Neuladen im selben Tab setzt die Partie fort, ein neuer Scan bei liegen gebliebener Partie fragt „Neue Partie“ oder „Fortsetzen“.

**Fallen.** `kurz` nie ändern und `paare` nur hinten ergänzen (Spielstand und Links). Aufdecken läuft über `pointerdown`, Weiterschalten über `click`; nicht zusammenlegen, sonst löst ein Tipp beides aus.

**Testen.** `index.html#memory=funktionen7-12` öffnen, `localStorage.memory_v1` zeigt in `karten` die Lage (Paar = Wert >> 1).

**Helfer.**

Block `MATHE-MEMORY: Bilder und Formeln fuer die Kurssaetze`, direkt hinter `MM7_FUNKTIONEN`.

- `mmBild(svg)`: Rahmen 300 × 210 für freie Zeichnungen (Klasse `mm-bild`). Auf der kleinen Karte ohne Text, Linien mit Klasse `mm-l` dicker. `mmGraph` bleibt für den ersten Quadranten.
- `mmWeg`, `mmPfeil`, `mmTxt`: Linie, Pfeil mit Spitze, Beschriftung. Farben `MM_ROT`, `MM_BLAU`, `MM_DUNKEL`, `MM_GRAU`.
- `mmKoord(o)`: Achsenkreuz mit negativen Werten, mehreren Graphen, Punkten, Asymptote (Optionen im Kopfkommentar).
- `mmF("*a* · sin α")`: Formel mit aufrechtem Text, `*…*` kursiv, `_E` tief. Dazu `mmStrich(M("f′(x)"))` (Abstand vor dem Strich), `mmWurzel`, `mmE` (kein Umbruch), `mmKette` (Energieumwandlung).
- `mmArten([...])`: fünf Arten mit den festen Kennungen begriff, darst, erkl, verf, fehler und freien Namen. `MM_ARTEN_MA`, `MM_ARTEN_PH`.
- Formeln brechen nicht um. Lange Gleichungen deshalb in zwei Formeln mit Leerzeichen teilen, sonst wird die kleine Karte unter 11 px klein.
- Spaltenvektoren und Vektorpfeile: `agV`, `agP` aus dem Live-Quiz, mit eigenen Abständen im Memory-CSS.

Sätze: `vierecke8`, `expo10`, `ekurve`, `vektorenq1`, `energie10`, `newtone`, `magnetq1`, `abiq2`, `atomq2` (Atommodell, eigener Satz, weil erst in Q2.2 dran). Kurve ohne Zahlen: `mmQ2Kurve`.

### Domino

Zwei Personen an einem Tablet, offline. Sections `dominoSetup` und
`dominoGame`, Präfix `dm`, Banner `MATHE-DOMINO` (Satz-Aufbau im
Kopfkommentar). Ein Stein hat eine graue Hälfte (Lösung des Vorgängers) und
eine weiße (nächste Aufgabe). Die Schlange wächst nur am Ende mit der offenen
Aufgabe.

**Regeln.** „Gegeneinander“: nach jedem Versuch ist die andere Person dran,
ein passender Stein gibt einen Punkt, ein falscher geht mit Hinweis zurück und
ist für diese Aufgabe gesperrt. „Gemeinsam“ zählt nur die Fehlversuche.
Stein antippen wählt, nochmal antippen oder „Drehen“ dreht um 90°, Tipp auf
das gestrichelte Feld oder Ziehen legt. Tipp auf Vorschau oder liegenden Stein
vergrößert ihn.

**Brett.** Ein Stein setzt die Schlange in seiner Richtung fort, das offene
Ende wandert immer um zwei Felder. Die Schlange bleibt in 9 × 7 Feldern, deren
Lage frei ist; der Ausschnitt zoomt mit. `dmPruefe` erlaubt eine Richtung nur,
wenn danach noch alle restlichen Steine passen. Deshalb keine Sackgasse, aber
gegen Ende oft nur noch eine mögliche Richtung.

**Vorrat.** Acht Steine liegen offen. Alle Steine zur offenen und zur nächsten
Aufgabe liegen immer schon da, damit sich der passende nicht durch sein
Erscheinen verrät. `weit` begrenzt, wie weit der Vorrat vorausschaut (klein,
wenn spätere Lösungen frühere verraten). Alte Blindsteine bleiben als Füllung,
zuerst geht der mit der frühesten Aufgabe auf der weißen Hälfte.

**Weiße Hälfte.** `dmWeiss` legt sie fest, immer gleich je Stein. Der erste
Blindstein zeigt die Folgeaufgabe des richtigen Steins, der zweite eine um
`streu` Schritte spätere. Dadurch zeigt fast kein Stein im Vorrat eine schon
gelegte Aufgabe. `streu:0` zeigt überall die Folgeaufgabe: sinnvoll, wenn die
Form der Lösung die Aufgabe ohnehin verrät und die Reihenfolge bekannt ist.

**Dominosatz.** Objekt mit `id`, `fach`, `stufe`, `titel`, `unter`, `kopf`,
`start`, `weit`, `streu`, optional `traegt`, und `schritte` an `DM_SAETZE` anhängen.
Höchstens 16 Schritte und eine gerade Anzahl (sonst gewinnt beim fehlerfreien
Spiel immer, wer beginnt), je zwei Blindsteine aus typischen Fehlern. Auf
jede Aufgabe darf im ganzen Satz genau eine Lösung passen, auch kein
Blindstein einer anderen Aufgabe. `dmSatzInfo` meldet wörtlich doppelte
Lösungen, Lücken, ungerade und zu lange Ketten. Gleichwertige Lösungen in anderer
Schreibweise findet es nicht, die von Hand oder mit sympy prüfen. Passt
die Lösung nur klein auf den Stein, kommt die lange Schreibweise für das Ende
in `l` (Grenzverhalten: `dmEnden` auf dem Stein, `dmLims` am Ende). Helfer: `dmM` (Formel),
`dmN` (bricht nicht um), `dmT` (bricht nur vor Rechenzeichen um), `dmF`
(Funktion am Anfang einer Aufgabe), `dmA` („a = …“), `dmLims`, `dmGraph`.

**Zustand.** `dmst`, Key `domino_v1` (Satz als `id`, nicht als Index). Im
sessionStorage steht unter demselben Key, ob der Tab schon spielt: Neuladen
setzt dann ohne Nachfrage fort, ein neuer Scan zeigt die Startkarte mit „Neue
Partie“ und „Partie fortsetzen“.

`dmLaden` verwirft jeden Stand, der nicht regelgerecht oder nicht lösbar ist.

**Link.** `#domino=SATZ.MODUS`, Modus `d` (gegeneinander) oder `g`
(gemeinsam), z. B. `#domino=ekurve.d`. `dmHashStart()` läuft ganz am Ende des
Skripts. Satz-`id` nie umbenennen. Die Tablets laden die Seite von GitHub
Pages, neue Sätze wirken dort erst nach dem Push.

**Testen.** Im Spielstand steht der passende Stein als `SCHRITT.0` (Schritte ab
0), im Vorrat als `data-t`. Blindsteine sind `SCHRITT.1` und `SCHRITT.2`.

**Fallen.**
- 0,4 s nach jedem Ansichtswechsel (`dmui.neu`) zählen Tipps nicht, gegen
  Doppeltipps. Automatische Tests müssen so lange warten.
- Der Vorrat darf beim Auswählen nicht neu gebaut werden (`dmWahlRender` statt
  `dmRender`), sonst verliert eine laufende Berührung ihr Ziel.
- Schriftgrößen in den Hälften misst `dmAnteil` einmal je Inhalt bei 100 px.
  Text auf der weißen Hälfte (`k`) kurz halten, die ganze Aufgabe steht oben.
- `SEITEN`, `ST_EINHEIT` und die Body-Klassen in `zeigeSeite()` ergänzt das
  Domino mit eigenen Zeilen.

**Helfer.**

- `dmG("B", "12 mT")`: Größe mit Einheit. Auf dem Stein steht der Wert immer in der zweiten Zeile (`.dmzeile`), oben über dem Brett in einer Zeile.
- `dmU(html)`: Text oder Einheit, bricht nicht um (wie `dmN`, aber ohne Formelsatz).
- `dmX("70")`: „x = 70°“ für die Winkelkette. `dmLog(basis, zahl)`: Logarithmus mit tiefgestellter Basis. `dmGer(p, u)`: Parameterform p + r · u aus Vektoren mit Pfeil.
- Vektoren über `agV` und `agP` aus der Analytischen Geometrie; `.agp` hat im Domino Abstand nach oben, damit der Pfeil nicht in die Zeile darüber ragt.
- Sätze: `dreisatz7`, `winkel8`, `abkuehlung10`, `vektorenq1`, `strom10`, `kapsele`, `spuleq1`, `elektronq2`.
- Falle: „Cambria Math“ läuft bei kleiner Schrift breiter als in `dmAnteil` gemessen. Lösungen im Formelsatz höchstens etwa 8 Zeichen in einer Zeile.

### Speedrechnen

Landkarte: `SPEEDRECHNEN` (Kopfkommentar mit Satz-Aufbau, Polynom-Helfer, Generatoren, `SRE_ABLEITEN`, `SR_SAETZE`), danach `SPEEDRECHNEN: Zustand, Ablauf, Anzeige, Vorbereitung, Bedienung`. Sections `srSetup` und `srGame` (füllt den Schirm, `body.handy`). Läuft ohne Internet, zu zweit an einem Tablet, das flach zwischen beiden liegt.

**Regeln.** Beide sehen dieselbe Aufgabe, Antworten je Seite eigens gemischt. Wer zuerst richtig tippt, bekommt den Punkt. Liegen zwei richtige Tipps höchstens 25 ms auseinander (`SR_GLEICH`), bekommen ihn beide. Falsch: für diese Aufgabe gesperrt. Lösung ohne Punkt, wenn beide falsch lagen, beide überspringen (oder gesperrt sind) oder die Zeit um ist. Lösung steht 2 s, nach einem Fehler 5 s mit Hinweis zur eigenen falschen Antwort. Start, Pause und „Nochmal“ brauchen beide Seiten. Pause und Neuladen heben keine Sperre auf.

**Satz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `bereiche` (optional `standard` als Bitmaske) an `SR_SAETZE` anhängen. Ein Bereich hat `name` und entweder `neu` (Generator) oder `fragen` (feste Liste). Aufgabe in beiden Fällen: `auftrag`, `q`, `a` (vier Antworten, **die richtige zuerst**), `w` (vier Fehlerhinweise, der erste leer, darf fehlen), `s` (Begründung, höchstens eine Zeile). Aufgaben müssen in wenigen Sekunden im Kopf lösbar sein. Für Polynome baut `srAufgabe()` alles zusammen, wirft gleichwertige Antworten weg und nimmt zwei Fehler, die sich nicht in die Quere kommen, plus beide zusammen (`srBeide()`), damit die richtige nicht als „Mehrheitsantwort“ auffällt. Dafür müssen `r` und die falschen Polynome Summand für Summand an derselben Stelle der Liste stehen. Es liefert `null`, wenn keine drei falschen übrig bleiben; dann wird neu gezogen. `srSatzInfo` prüft feste Fragen und je 100 Proben der Generatoren, aber nur auf gleichen Text.

**Link.** `#speed=KURZ-ZIEL-zSEKUNDEN-bMASKE`, z. B. `#speed=ableiten-p10-z30-b31` (`p10` = bis 10 Punkte, `a15` = 15 Aufgaben, `z0` = ohne Zeitgrenze). Alles nach KURZ darf fehlen.

**Fallen.** `kurz` nie ändern, `bereiche` nur hinten ergänzen (Maske im Link). In der Wertung nicht auf `isPrimary` prüfen, sonst blockiert ein liegender Finger die andere Person. `srMarken()` darf die Knöpfe nicht ersetzen, und alles außer den Antworten läuft 60 ms verzögert (Grund im Kommentar `Bedienung`). `srLage()` hält das Brett am Gerät fest, wenn sich die Anzeige dreht (bei 180° kommt nur `orientationchange`, kein `resize`); hochkant liegt es um 90° gedreht, einen Hinweis „bitte quer“ gibt es deshalb nicht.

**Testen.** `index.html#speed=ableiten-p5` öffnen; `data-sr="a-SEITE-STELLE"`, Stelle 0 ist die richtige Antwort (Seite 0 Blau, 1 Orange). Tipps in den ersten 400 ms zählen nicht. Nach Änderungen an Generatoren einige tausend Aufgaben ausgeben und unabhängig nachrechnen (z. B. sympy).

**Helfer.**

Acht neue Sätze hinter `SRE_ABLEITEN` in `SR_SAETZE`: `funktionen7`, `terme8`, `exponential10`, `vektoren`, `strom10`, `kraefte`, `magnetfeld`, `abiphysik`.

**Zahlen und Zeichen:** `srD` (Dezimalkomma, Lücke ab 10 000), `srE(zahl, einheit)`, `srSy("F_G")`, `srG("m", "3 kg")` (Angabe „m = 3 kg“), `srGes` (Abstand zwischen Angaben), `srTab` (Wertetabelle 2 × 3), `srBr(z, n)` (Bruch), `srV`/`srPunkt` (Vektor, Punkt), `srLeiter(zu, w)` (SVG: Leiter von vorn, Punkt = Elektronen auf dich zu).

**Antworten ohne verräterische Form:** Alle liefern `null`, wenn zwei Antworten gleich wären; dann wird neu gewürfelt.
- `srVier`: richtig / Fehler A / Fehler B / beide Fehler. `w[2]` darf fehlen, dann steht dort die Begründung.
- `srVorz` + `srAusgewogen`: r, −r, f, −f; r ist gleich oft positiv/negativ und größer/kleiner als f.
- `srWerte` + `srRang`: aus einer Liste typischer Fehler so gewählt, dass die richtige Zahl gleich oft die kleinste, zweite, dritte, größte ist.
- `srStellen`: vier benachbarte Zehnerpotenzen (Kommafehler).

**Fertige Generatoren:** `srGesetz` (A = B · C, jede Größe gesucht), `srUmrechnen` (Faktor 1000), `srJeDesto` (Gesetze mit Exponent), `srGruppen` (Vierergruppen Begriff/Formel, jede Antwort einmal richtig), `srMix` (würfelt unter Generatoren).

**Anzeige:** Brüche stehen in der einzeiligen Begründung als z/n (CSS), lange Formeln über `srZeilig` mit Doppelpunkt, Einheiten mit „/“ (dritter Parameter von `srGruppen`). `#srGame .m > i:last-child` hat etwas Abstand rechts, sonst klebt das kursive Formelzeichen am nächsten Wort. Einzige Änderung am Spielcode, in `srSeite`: Zeilen der Nachleseliste, die unter 15 px fielen, brechen mit 16 px um statt abgeschnitten zu werden.

**Standard:** `kraefte` ohne Wechselwirkungsprinzip (Maske 31), `magnetfeld` ohne die beiden Induktionsbereiche (Maske 15). Wenn behandelt: im Setup anhaken.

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

Der Stop-Hook in `.claude/settings.local.json` pusht nach jeder Sitzung offene
Commits. Er nimmt den Pfad aus `CLAUDE_PROJECT_DIR`, funktioniert also auf
beiden Rechnern und nach einem Umzug ohne Anpassung.

Deshalb: **nach einer abgeschlossenen Änderung committen und pushen**, nicht nach
jedem einzelnen Edit — ein halbfertiger Zwischenstand wäre sonst sofort online.
Vorher immer die Testrunde aus dem Abschnitt oben durchspielen.

Zugangsdaten gibt Claude nicht ein. Ist der Push nicht authentifiziert, meldet
git das; dann übernimmt die Anmeldung der Nutzer selbst.
