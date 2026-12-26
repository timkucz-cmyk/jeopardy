# Neue Spiele und neue Inhalte

Ausgelagert aus CLAUDE.md (08.12.2026), Wortlaut unverändert.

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
   der Startseite immer auf „noch leer“.

Fehlt Schritt 4, 7 oder 8, ist das Spiel unerreichbar, ohne dass ein Fehler auftritt.

## Rezept: Inhalte ergänzen

**Erhöhtes Niveau kennzeichnen (Q1 und Q2, Entscheidung vom 26.12.2026).** Jede
Aufgabe, die nur zum erhöhten Niveau gehört, trägt einzeln die Marke „(eA)“, wie
die Kategorien in Jeopardy und die Bereiche im Quiz. Die Marke darf nichts verraten:

| Spiel | Platz der Marke |
|---|---|
| Fehlerjagd, Domino | am Ende des Auftrags, nie auf dem Stein |
| Memory | `ea:1` am Paar, angezeigt nur an der ersten Karte, nicht bei „gesucht“ |
| Kreuzworträtsel, Stirnraten, Buchstabenrunde | am Ende von Hinweis, Erklärung oder Beispielaufgabe |
| Speedrechnen, Quiz | im Namen eines eigenen, abwählbaren Bereichs |
| Bingo | am Ende des Auftrags, nicht am Ergebnis |

Zuordnung Physik nach Fachanforderungen und Checklisten: eA sind Hall-Effekt,
Flussdichte einer Spule berechnen, Wirbelströme, Selbstinduktion, harmonische
Bedingung, Dämpfung, Resonanz, Schwingkreis, Einzelspalt, Interferometer,
Wellenfunktion und |ψ|², Koinzidenz, Potenzialtopf, Pauli-Prinzip und
Periodensystem. Röntgenstrahlung ist ganz eA: ein „Nur eA“ im Untertitel statt
einzelner Marken. Sätze mit „gN“ im Untertitel bleiben ohne Marke.

In `klPaket` genügt „ (eA)“ am Textende, beim Memory hinter der Art der ersten
Karte (`"Begriff (eA) # …"`). Zuordnung Mathematik nach den Fachanforderungen:
Scharen, Ortskurven, Integralfunktion und Sigma-Regeln sind gA. eA sind ln- und
Umkehrfunktion, uneigentliche Integrale, Rotationsvolumen, Abstände, Lotfußpunkt,
Spiegelpunkt, Schnittgerade zweier Ebenen, Spatvolumen, stetige Verteilung,
Normalverteilung, Schätzen und Testen. Dazu in Q1 und Q2 (nicht in Klasse 10)
Exponentialgleichungen, Logarithmengesetze und die Stammfunktion von e^(kx), auch
als nötiger Schritt einer Aufgabe, etwa bei der Halbwertszeit. Allgemeine
Wörter (Abstand, Stichprobe, Varianz) bleiben ohne Marke. Begriffe der
Buchstabenrunde, die schon in der Mittelstufe vorkommen, ebenfalls.

**Handregel (Tim, 26.12.2026).** Durchgehend die linke Hand mit Bewegungsrichtung der
Elektronen: Feld um Leiter und Spule (linke Faust), Kraft auf den Leiter, Lorentzkraft,
Induktion. Positive Ladung: ebenfalls linke Hand, Daumen entgegen der Bewegung. In Bildern
stehen Punkt, Kreuz und Pfeile für die Elektronen („e⁻“). „Technische Stromrichtung“ nur
als eigener Begriff, nicht für Handregeln.

**Winkel mit drei Punkten (Tim, 26.12.2026).** Gelesen wird gegen den Uhrzeigersinn: Winkel
ABC hat den Scheitel B und geht von BA gegen den Uhrzeigersinn nach BC. CBA ist also der
Rest zu 360°. In einem Vieleck, das gegen den Uhrzeigersinn beschriftet ist, heißt der
Innenwinkel bei C damit DCB, nicht BCD.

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
mit hellem Rand über die Kurve. Physikformeln setzt `phM()` (über `QQ1_SCHWINGUNGEN`,
auch in Memory und Speedrechnen): Buchstaben kursiv, `_R` tief, `[12 kg]` aufrecht,
`√{l : g}` mit Wurzelstrich. `phDia(html)` verkleinert ein Diagramm am Tablet (`.phdia`).

Optional teilt `bereiche` (Liste von Namen) einen Satz in Bereiche, jede Frage
trägt dann `b` (Index). Am Beamer stehen die Bereiche als Häkchen unter der
Satzwahl, gezogen wird nur aus den angehakten (`qIndizes(satz, maske)`, Maske
als Bitfeld, 0 = alle). Mindestens ein Häkchen bleibt immer gesetzt; die Wahl
merkt sich der Beamer je Satz in `quiz_bereiche_v1`. Höchstens 7 Bereiche, mehr
passen nicht in den Offline-Code. Ohne gespeicherte Wahl ist nur der erste
Bereich angehakt; `standard` (Bitmaske, wie beim Speedrechnen) hakt die
Bereiche an, die zuerst dran sind, `alleBereiche:true` am Satz hakt alle an (etwa beim
Trainingssatz einer Einheit). `standard` geht vor `alleBereiche` (09.12.2026).

**Sätze vom 09.12.2026 (Januar-Themen).** `Q7_PROZENT` (7, Prozent- und Zinsrechnung),
`Q10_AEHNLICH` (10, Ähnlichkeit und Trigonometrie), `Q10_ENERGIEFORMELN` (10 Physik,
Höhen-, kinetische, Spannenergie, thermische Energie), `Q2_ATOM` (Q2, quantenmechanisches
Atommodell), `QE_VEKTOREN` (E, Vektoren und Geraden); Bingo `B7_PROZENT`. Helfer:
`aeDia(o)` Geometrie-SVG aus Einheitenkoordinaten (`fl` Flächen, `li` Linien, `pk` Punkte,
`rw` rechte Winkel, `bo` Winkelbögen, `t` Beschriftungen), `aeS(s)` Strecke mit Überstrich,
`aeM(s)` wie `aM` mit aufrechtem sin/cos/tan, `aeBr(z, n)` Bruch, `q10Rw(...)` rechtwinkliges
Dreieck; `qeP(name, a, b, c)` Punkt, `qeEb(k)` Koordinatenebene, `qeGer(name, p, t, u)` Gerade.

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

**Pakete im Kompaktformat (seit 26.12.2026).** Neue Jeopardy-Kataloge und Live-Quiz-Sätze
stehen zwischen den Marken `== JEOPARDY-PAKETE ==` und `== QUIZ-PAKETE ==` und hängen sich mit
`KATALOGE.push({…})` bzw. `Q_SAETZE.push({…})` an. Neue Sätze deshalb **hinter das letzte Paket**,
nicht mehr in die Listen-Literale davor, sonst verschieben sich die gespeicherten Indizes.
`jK(name, fragen)` baut eine Kategorie aus `[AFB, Operator, Kompetenz, Minuten, Bezug, Frage,
[Lösungsschritte], Bild]` (100 bis 500 Punkte der Reihe nach), `jQ(fragen)` Quizfragen aus
`[Bereich, Frage, [richtige Antwort, falsche …], Erklärung, Bild, {fest:1, r:n}]`. Formeln
stehen in `$…$`: `^{}` hoch, `_{}` tief, `~{z|n}` Bruch, `√{}` Wurzel, `>{n}` Vektorpfeil,
`#{1|2|3}` Spaltenvektor, `!{AB}` Strecke, `[km/h]` aufrecht, `[0;4]` (mit Strichpunkt) Intervall. `**Wort**` wird fett.
Der Offline-Code des Live-Quiz fasst 128 Sätze (7 Bit).
