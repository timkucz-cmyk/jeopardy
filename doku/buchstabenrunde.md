# Buchstabenrunde

Am Beamer, 2 bis 8 Teams. Zustand `brst`, Key `buchstabenrunde_v1`, Seiten `brSetup`/`brGame`.

**Ablauf.** Buchstabe losen, reihum nennt je ein Team einen Fachbegriff, die Zeit je Antwort ist
einstellbar. Zeit um oder nichts gewusst: „Raus“. Die letzten drei Teams bekommen 3 / 2 / 1 Punkte
(`BR_PUNKTE`). Danach lost die App genannte Begriffe aus (fehlende aus der Liste), richtig erklärt
gibt 2 Punkte (`BR_ERKLAERT`); die früh ausgeschiedenen Teams beginnen. Zum Schluss alle Begriffe
des Buchstabens mit Kurzerklärung.

Bei Zeitablauf scheidet niemand automatisch aus, die Lehrkraft entscheidet. Mitschreiben ist
freiwillig: Nur mitgeschriebene Begriffe werden auf Doppelte und Anfangsbuchstaben geprüft.

**Begriffe.** `BR_MATHE`, `BR_PHYSIK`, je Zeile `"Begriff|Stufe|Kurzerklärung"`. Die Stufe ist die,
ab der der Begriff bekannt ist (5 … 10, E, Q1, Q2). `BR_SAETZE` entsteht daraus: je Fach und Stufe
alle Begriffe bis dorthin. Gelost werden nur Buchstaben mit mindestens `BR_MIN` (6) Begriffen.

Die Variante ohne Fachbezug steckt in der Spielstunde (`js/buchstaben.js`).
