# Stirnraten

Kleine Gruppe, ein Tablet, ohne Internet. Eine Person hält es an die Stirn, die anderen sehen die Karte. Gebaut 24.12.2026. Landkarte: Banner `STIRNRATEN`, Präfix `sn`, Sections `snSetup` und `snGame`.

**Zwei Kategorien (Vorgabe Tim).** `begriffe`: Fachbegriff erklären. `loesungen`: Auf der Karte steht eine Lösung, die anderen denken sich eine passende Aufgabe aus, die ratende Person rechnet. Wechsel vor jeder Runde möglich. Lösungen haben doppelte Zeit.

**Satz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `begriffe`, `loesungen` an `SN_SAETZE` anhängen. Begriff: `w`, `h` (Erklärung). Lösung: `w`, `art` (steht klein über der Karte, z. B. „Scheitelpunkt“), `b` (Beispielaufgabe, erscheint nur über den Hilfe-Knopf und in der Auswertung). `b` muss genau auf `w` führen und im Kopf lösbar sein, denn die ratende Person hält das Tablet. Beispielaufgaben nachrechnen. `kurz` nie ändern, Karten nur hinten anhängen. `snSatzInfoText` meldet Lücken und doppelte Karten.

**Kippen.** `snLage` rechnet `cos(beta) · cos(gamma)`: 0 = aufrecht, −1 = Schirm zum Boden (erraten), +1 = zur Decke (weiter). Gilt hochkant und quer. Danach erst wieder aufrecht halten. iOS fragt nur im Tipp nach dem Sensor (`snStart`) und nur über https; ohne Sensor gehen die Knöpfe.

**Link.** `#stirnraten=KURZ-KATEGORIE-ZEIT`, z. B. `#stirnraten=quadrat9-loesungen-60` (Zeit 60, 90 oder 120, gilt für Begriffe). Neuladen setzt fort, ein neuer Scan beginnt neu.

**Kurzform.** Alle Sätze außer `quadrat9` stehen als `snSatzAus(kurz, fach, stufe, titel, unter, [Begriffe], [Lösungen])` mit einer Karte je Zeile: `Begriff # Erklärung` bzw. `Lösung # Art # Beispielaufgabe`. `$…$` ist Formelsatz: `^{ }`, `_{ }`, `{a/b}`, `√( )`; außerhalb davon gehen `{a/b}` und der Spaltenvektor `[a;b;c]`. Lange Wörter mit weichem Trennstrich an der Wortfuge.

Sätze (55; Physik Klasse 8 fehlt, weil dort laut Stoffverteilung kein Physikunterricht ist):

- Mathematik Klasse 7: `rational7`, `funktionen7`, `prozent7`, `winkel7`
- Mathematik Klasse 9: `wahrsch9`, `reell9`, `kreis9`, `pythagoras9`, `zylinder9`
- Mathematik Klasse 8: `terme8`, `gleich8`, `flaeche8`, `linear8`, `lgs8`
- Mathematik Klasse 10: `potenzen10`, `expo10`, `aehnlich10`, `trigo10`, `koerper10`, `ganzrat10`
- Mathematik E: `ableitunge`, `kurvee`, `vektorene`, `stoche`
- Mathematik Q1: `integralq1`, `efunktionq1`, `ebenenq1`, `binomialq1`
- Mathematik Q2: `scharenq2`, `testenq2`
- Physik Klasse 7: `strom7`, `optik7`, `waerme7`, `magnet7`
- Physik Klasse 9: `bewegung9`, `kraft9`, `emag9`, `linsen9`, `radio9`
- Physik Klasse 10: `elektr10`, `energie10`, `kern10`, `klima10`, `beweg10`
- Physik E: `kinematike`, `dynamike`, `kreise`, `gravitation`, `efelde`
- Physik Q1: `induktionq1`, `schwingq1`, `wellenq1`
- Physik Q2: `quantenq2`, `atomq2`

`quadrat9` (Klasse 9, 32 Begriffe, 31 Lösungen) war der Pilot. Schreibweisen nach Tims Skript 9b: Scheitelpunktsform, Normalform, faktorisierte Form, p,q-Formel.

Die Fassung für die Spielstunde (25 Off-Topic-Kategorien, Punkte per QR-Code) liegt im Projekt `Spielstunde`.
