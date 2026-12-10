# Memory, Domino, Speedrechnen

Ausgelagert aus CLAUDE.md (08.12.2026), Wortlaut unverändert.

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

Sätze: `vierecke8`, `expo10`, `ekurve`, `vektorenq1`, `energie10`, `newtone`, `magnetq1`, `abiq2`, `atomq2` (Atommodell, eigener Satz, weil erst in Q2.2 dran), `flaeche8`, `ebenenq1`, `schwingungq1`, `impulse`, `prozent7`, `aehnlich10` (ohne Trigonometrie, Memory hat keine Bereichswahl), `vektorene` (E, bis Betrag). Hunderterfeld/Streifen: `mm7Anteil(n, teile)`, Strecke mit Überstrich `mmS`, SVG-Text `mmT`, Streckung mit Maßlinien `mm10Strahl`, Schrägbild mit Weg zum Punkt `mmEPunkt([x1, x2, x3])`. Figuren mit Höhen: `mm8Figur`, Ebene mit Spurpunkten: `mmQ1Ebene`, t-y-Diagramm: `mmSwDia`, Stoß- und Kreisbilder: `mmEStoss`, `mmEKreis`. Kurve ohne Zahlen: `mmQ2Kurve`.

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
- Sätze: `dreisatz7`, `winkel8`, `abkuehlung10`, `vektorenq1`, `strom10`, `kapsele`, `spuleq1`, `elektronq2`, `flaeche8`, `ebenenq1`, `schwingungq1`, `kistee`, `prozent7`, `energieformeln10`, `atommodellq2`, `vektorene` (E, bis Betrag; Pfeile `DM_E_AB`, `DM_E_BC`, `DM_E_AC`). `dmEbene(s1, s2, s3)` zeichnet ein Spurdreieck.
- Falle: „Cambria Math“ läuft bei kleiner Schrift breiter als in `dmAnteil` gemessen. Lösungen im Formelsatz höchstens etwa 8 Zeichen in einer Zeile.

### Speedrechnen

Landkarte: `SPEEDRECHNEN` (Kopfkommentar mit Satz-Aufbau, Polynom-Helfer, Generatoren, `SRE_ABLEITEN`, `SR_SAETZE`), danach `SPEEDRECHNEN: Zustand, Ablauf, Anzeige, Vorbereitung, Bedienung`. Sections `srSetup` und `srGame` (füllt den Schirm, `body.handy`). Läuft ohne Internet, zu zweit an einem Tablet, das flach zwischen beiden liegt.

**Regeln.** Beide sehen dieselbe Aufgabe, Antworten je Seite eigens gemischt. Wer zuerst richtig tippt, bekommt den Punkt. Liegen zwei richtige Tipps höchstens 25 ms auseinander (`SR_GLEICH`), bekommen ihn beide. Falsch: ein Punkt Abzug (Stand darf negativ werden, gegen schnelles Raten; Tim, 09.12.2026) und für diese Aufgabe gesperrt. Lösung ohne Punkt, wenn beide falsch lagen, beide überspringen (oder gesperrt sind) oder die Zeit um ist. Lösung steht 2 s, nach einem Fehler 5 s mit Hinweis zur eigenen falschen Antwort. Start, Pause und „Nochmal“ brauchen beide Seiten. Pause und Neuladen heben keine Sperre auf.

**Satz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `bereiche` (optional `standard` als Bitmaske) an `SR_SAETZE` anhängen. Ein Bereich hat `name` und entweder `neu` (Generator) oder `fragen` (feste Liste). Aufgabe in beiden Fällen: `auftrag`, `q`, `a` (vier Antworten, **die richtige zuerst**), `w` (vier Fehlerhinweise, der erste leer, darf fehlen), `s` (Begründung, höchstens eine Zeile). Aufgaben müssen in wenigen Sekunden im Kopf lösbar sein. Für Polynome baut `srAufgabe()` alles zusammen, wirft gleichwertige Antworten weg und nimmt zwei Fehler, die sich nicht in die Quere kommen, plus beide zusammen (`srBeide()`), damit die richtige nicht als „Mehrheitsantwort“ auffällt. Dafür müssen `r` und die falschen Polynome Summand für Summand an derselben Stelle der Liste stehen. Es liefert `null`, wenn keine drei falschen übrig bleiben; dann wird neu gezogen. `srSatzInfo` prüft feste Fragen und je 100 Proben der Generatoren, aber nur auf gleichen Text.

**Link.** `#speed=KURZ-ZIEL-zSEKUNDEN-bMASKE`, z. B. `#speed=ableiten-p10-z30-b31` (`p10` = bis 10 Punkte, `a15` = 15 Aufgaben, `z0` = ohne Zeitgrenze). Alles nach KURZ darf fehlen.

**Fallen.** `kurz` nie ändern, `bereiche` nur hinten ergänzen (Maske im Link). In der Wertung nicht auf `isPrimary` prüfen, sonst blockiert ein liegender Finger die andere Person. `srMarken()` darf die Knöpfe nicht ersetzen, und alles außer den Antworten läuft 60 ms verzögert (Grund im Kommentar `Bedienung`). `srLage()` hält das Brett am Gerät fest, wenn sich die Anzeige dreht (bei 180° kommt nur `orientationchange`, kein `resize`); hochkant liegt es um 90° gedreht, einen Hinweis „bitte quer“ gibt es deshalb nicht.

**Testen.** `index.html#speed=ableiten-p5` öffnen; `data-sr="a-SEITE-STELLE"`, Stelle 0 ist die richtige Antwort (Seite 0 Blau, 1 Orange). Tipps in den ersten 400 ms zählen nicht. Nach Änderungen an Generatoren einige tausend Aufgaben ausgeben und unabhängig nachrechnen (z. B. sympy).

**Turnier** (Tim, 09.12.2026). Modus „Turnier, alle mit eigenem Tablet“ im Setup, Banner `SPEEDRECHNEN: Turnier` (Kopfkommentar mit Code-Aufbau). Lehrkraft stellt Anwesende und „Turniersieg bei“ ein (Vorschlag ⌈log₂ N⌉, frei änderbar), Partielänge nur `p…` (neu `p3`). Link `#turnier=KURZ-p3-z30-bMASKE-sSIEGE-tTID`; TID je Tag im Lehrergerät (`speed_turnier_lehrer_v1`), „Neues Turnier“ würfelt neu (für jede Klasse). Schülertablet: Spielerpass `ptstate` (`speed_turnier_v1`, Vorname nur auf dem eigenen Gerät), Section `srPass`. Nur gleiche Siegzahl. Vor und nach der Partie scannen beide (Tim, 09.12.2026; vorher erfuhr das Gast-Tablet nichts von der Partie, und ein Knopf „hat gescannt“ ließ das Ergebnis überspringen): A scannt den Pass von B und wartet (`ptstate.wartet`, zeigt den Partie-Code `S`), B scannt den Partie-Code und spielt auf seinem Tablet (Seite 0 = B). Danach scannt A den Ergebnis-Code `E` von B (`ptstate.offen`) und zeigt eine Quittung `Q` (`ptstate.quittung`), die B scannt. Vor dem Start zeigt jede Seite groß „Hier sitzt NAME“ mit Farbe und Zeichen dieser Seite (`srBereitHtml`, nur im Turnier; Tim, 09.12.2026). Solange A wartet oder B die Quittung fehlt, nimmt das Tablet keine neue Partie an. Ein doppelt gescanntes Ergebnis zählt nicht noch einmal, zeigt aber die Quittung erneut. Notausgänge mit Bestätigung: „Partie abbrechen“ (A, steht als „abgebrochen“ im Verlauf) und „… kann nicht scannen“ (B). Testen ohne Kamera: Testkopie mit `window.__pt = { nimm: ptNimm, … }` vor `/* ---- Bedienung ---- */` und die Codes direkt übergeben. Keine Frage doppelt: Bitfeld der festen Fragen beider Pässe, Schwierigkeit `t` (1–3, sonst Bereich-`t`, sonst 2) steigt mit den Siegen; Generator-Bereiche erst, wenn keine feste Frage mehr frei ist. Im Turnier kein Unentschieden (`srFertig`). Warum nicht „bis keiner mehr einen Gegner hat“: Das endet erst bei 0, 1, …, N−1 Siegen (bei 25 Personen 300 Partien). Testen: zwei Tablets oder `localhost` und `127.0.0.1` (getrennter Speicher).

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

**Weitere Sätze:** `flaeche8`, `ebenenq1`, `schwingungen`, `impulse`; Bereiche in Unterrichtsreihenfolge, vorgewählt ist nur der Anfang. `srEb(n, d, name)` Koordinatenform, `srCmG("ha", 4)` für h_a = 4 cm, `srSwBild(T, a, u)` flaches t-y-Diagramm (`.sr-kurve`).

**Turniersatz** `energie10` (09.12.2026, 208 feste Fragen mit `t`): Energieformen (`SR10_FORMEN` + `SRT_FORMEN`), Umwandlungen (`SR10_WANDLER`, über `srFormFrage`/`srWandelFrage` mit `strom10` geteilt), Begriffe, Arbeit als Energie zu-/abführen, Leistung (8 Rechnungen mit 1 W = 1 J/s, alle t3), Einheiten, Ketten. Ohne W = F · s (in 10a/10c noch nicht behandelt).

**Sätze vom 09.12.2026 (Januar-Themen):** `prozent7`, `aehnlich10` (Trigonometrie-Bereiche ab Februar, nicht vorgewählt), `energieformeln10` (E_Pot = m · g · H, E_kin, E_sp, g = 10 N/kg, ohne W = F · s; thermische Energie zuletzt, nicht vorgewählt; eigener Satz neben dem Turniersatz `energie10`), `atommodellq2`, `vektorene` (E, vorgewählt bis Betrag). Alle festen Fragen mit `t`. Helfer: `srEnFest(fn, tabelle)` baut feste Listen aus Zahlentabellen `[t, …]` und setzt `t` und `pr` (Aufgaben, für die `fn` `null` liefert, fallen still weg: nach Änderungen die Anzahl prüfen), `srEnListe(auftrag, [[t, Frage, richtig, f1, f2, f3, Begründung]])` für Handgeschriebenes; `srEnFest` steht im Physik-10-Block und wird von Q2 und E mitbenutzt. Klasse 7: `srWert7`, `srSatz7`, `srGrund7`, `srPreis7`, `srZins7`, `srAnteil7`, Liste `SRT_GWP`. Klasse 10: `srRwBild(d)` rechtwinklige Dreiecke in drei Lagen, `SR_VFIG`, Listen `SRT_VERH`, `SRT_WINKEL`, `SRT_SATZ`. Q2: `SRQ2_EN` (Niveaus mit zwei Nachkommastellen), `srAtDelta`, `srAtLambda` (h · c ≈ 1240 eV · nm). E: Generatoren `srERech`, `srEBetrag`, `srESkalar`, `srEOrtho`, `srEGer`, `srELage2` u. a., nutzen `srV`, `srPunkt` aus dem Q1-Satz.

**`funktionen7` erweitert (10.12.2026):** zwei Bereiche hinten angehängt (Bits 6 und 7, Link-Masken bleiben gültig). „Diagramme lesen: Geschichten“ (`srGeschichte7`): Zeit-Entfernungs-Diagramm aus `srDiag7` (flach, 8 × 4 Kästchen, Einheiten an den Achsen), Wege aus `srWegPfad7` (vier Abschnitte, genau eine Pause, höchstens ein Rückweg, höchstens 2 Kästchen je Einheit), Kontexte in `SR7_WEGE` (Schulweg, Radtour, Wanderung, Joggen, Roller). Fragen: Entfernung ablesen, Zeitpunkt ablesen, Pausendauer, Gesamtstrecke, schnellster Abschnitt (mindestens 1,5-mal so steil wie der zweitschnellste, sonst am Tablet nicht erkennbar), Rückweg oder Pause als Abschnitt. Art und Rang werden vor dem Würfeln festgelegt (`srGeschArt7`). „Darstellungswechsel“ (`srWechsel7`): Graph → Gleichung (`srGraphGl7`, markierter Punkt), Text → Gleichung (`srTextGl7`, `SR7_TEXTE`), Gleichung, Tabelle oder Je-desto-Satz → Graphform (`srTyp7`, vier kleine Graphen `srForm7` als Antworten). „Linear“ heißt in Klasse 7 proportional, y = m · x (Skript 2 kennt keinen y-Achsenabschnitt).

**Standard:** `kraefte` ohne Wechselwirkungsprinzip (Maske 31), `magnetfeld` ohne die beiden Induktionsbereiche (Maske 15). Wenn behandelt: im Setup anhaken.

### Kreuzworträtsel

Landkarte: `KREUZWORTRAETSEL` (Kopfkommentar mit Satz-Aufbau, `KW_SAETZE`), danach `KREUZWORTRAETSEL: Gitter, Zustand, Ablauf, Anzeige, Vorbereitung, Bedienung`. Sections `kwSetup` und `kwGame` (füllt den Schirm, `body.handy`). Ohne Internet, zu zweit an einem Tablet. Gebaut 09.12.2026 nach Tims Vorgaben: gemeinsam, Eingabe mit der iPad-Tastatur, feste Sätze, Gitter automatisch, Hinweise als Fachbegriff-Erklärung, Bild oder Einheit/Größe.

**Regeln.** Beide lösen gemeinsam. Hinweis oder Kästchen antippen wählt ein Wort und öffnet die Tastatur, zweiter Tipp auf ein Kreuzungskästchen wechselt die Richtung. „Prüfen“ (oder Return): falsche Länge zählt nicht, falsches Wort ist ein Fehlversuch. „Buchstabe aufdecken“ deckt den ersten unbekannten Buchstaben auf. Wörter, deren Buchstaben alle bekannt sind, gelten als gelöst. Endbild: Zeit, Fehlversuche, aufgedeckte Buchstaben. Beim Tippen stehen die Buchstaben grau im Gitter, Widerspruch zu einem bekannten Buchstaben rot hinterlegt.

**Satz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `woerter` an `KW_SAETZE` anhängen. Wort: `w` (genau ein Wort, 3–15 Buchstaben, wie geschrieben), `h` (Hinweis-HTML, `M()` für Formeln), optional `b` (SVG, z. B. `mm8Viereck`, `mm8Figur`, `mmBild`; `kwRechte` für rechte Winkel, `kwMit` hängt Zeichnung an). Mindestens 16 Wörter. Ä/Ö/Ü/ß stehen im Gitter als AE/OE/UE/SS (`kwNorm`), eingetippt werden dürfen beide Formen. Die Länge steht automatisch hinter dem Hinweis; zu jedem Hinweis darf mit dieser Länge nur ein Wort passen. `kwSatzInfo` meldet fehlende Hinweise, doppelte Wörter, Länge und Sonderzeichen.

**Gitter.** `kwLegen` macht 60 Versuche (`kwVersuch`) und nimmt den mit allen Wörtern, vielen Kreuzungen und kleinster, eher breiter Fläche; höchstens 17 × 13 (`KW_BREIT`, `KW_HOCH`). Wörter berühren sich nur an Kreuzungen. Wörter der letzten Partie kommen nur dran, wenn die anderen nicht reichen. Jedes Tablet legt sein eigenes Gitter.

**Tastatur.** `kwViewport` setzt Höhe und Lage von `#kwGame` auf `visualViewport`, damit Hinweis und Gitter über der iPad-Tastatur bleiben; unter 470 px Höhe Klasse `kw-eng` (knapper Kopf). Fokus ins Eingabefeld nur im selben Tipp, sonst öffnet iOS die Tastatur nicht.

**Zustand und Link.** `kwst`, Key `kreuzwort_v1` (Satz als `kurz`, Lage als `{i, x, y, r}`, gelöste Wörter, aufgedeckte Kästchen, Zeit). Neuladen im selben Tab setzt fort (sessionStorage), ein neuer Scan fragt „Neues Rätsel“ oder „Fortsetzen“. `kwGueltig` verwirft Stände, die nicht zum Satz passen. Link `#kreuzwort=KURZ-ANZAHL`, Anzahl 8, 10 oder 12, z. B. `#kreuzwort=vierecke8-10`. `kurz` nie ändern, `woerter` nur hinten ergänzen.

**Testen.** `index.html#kreuzwort=flaeche8-12` öffnen, Lage in `localStorage.kreuzwort_v1`. Nach Änderungen am Gitter den Generator außerhalb des Browsers einige hundert Mal laufen lassen und prüfen: alle Wörter gelegt, keine fremden Buchstabenfolgen, zusammenhängend (am 09.12.2026: 1200 Gitter ohne Fehler, bis etwa 110 ms je Gitter am PC).

Sätze: `vierecke8` (27 Wörter, 10 mit Bild), `flaeche8` (23 Wörter, 2 mit Bild).
