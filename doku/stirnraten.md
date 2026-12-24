# Stirnraten

Kleine Gruppe, ein Tablet, ohne Internet. Eine Person hält es an die Stirn, die anderen sehen die Karte. Gebaut 24.12.2026. Landkarte: Banner `STIRNRATEN`, Präfix `sn`, Sections `snSetup` und `snGame`.

**Zwei Kategorien (Vorgabe Tim).** `begriffe`: Fachbegriff erklären. `loesungen`: Auf der Karte steht eine Lösung, die anderen denken sich eine passende Aufgabe aus, die ratende Person rechnet. Wechsel vor jeder Runde möglich. Lösungen haben doppelte Zeit.

**Satz ergänzen.** Objekt mit `kurz`, `fach`, `stufe`, `titel`, `unter`, `begriffe`, `loesungen` an `SN_SAETZE` anhängen. Begriff: `w`, `h` (Erklärung). Lösung: `w`, `art` (steht klein über der Karte, z. B. „Scheitelpunkt“), `b` (Beispielaufgabe, erscheint nur über den Hilfe-Knopf und in der Auswertung). `b` muss genau auf `w` führen und im Kopf lösbar sein, denn die ratende Person hält das Tablet. Beispielaufgaben nachrechnen. `kurz` nie ändern, Karten nur hinten anhängen. `snSatzInfoText` meldet Lücken und doppelte Karten.

**Kippen.** `snLage` rechnet `cos(beta) · cos(gamma)`: 0 = aufrecht, −1 = Schirm zum Boden (erraten), +1 = zur Decke (weiter). Gilt hochkant und quer. Danach erst wieder aufrecht halten. iOS fragt nur im Tipp nach dem Sensor (`snStart`) und nur über https; ohne Sensor gehen die Knöpfe.

**Link.** `#stirnraten=KURZ-KATEGORIE-ZEIT`, z. B. `#stirnraten=quadrat9-loesungen-60` (Zeit 60, 90 oder 120, gilt für Begriffe). Neuladen setzt fort, ein neuer Scan beginnt neu.

Sätze: `quadrat9` (32 Begriffe, 31 Lösungen). Schreibweisen nach Tims Skript 9b: Scheitelpunktsform, Normalform, faktorisierte Form, p,q-Formel.

Die Fassung für die Spielstunde (16 Off-Topic-Kategorien, Punkte per QR-Code) liegt im Projekt `Spielstunde`.
