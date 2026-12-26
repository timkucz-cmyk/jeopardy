# Fehlerjagd mit Tablets, Live-Quiz, Diagnose

Ausgelagert aus CLAUDE.md (08.12.2026), Wortlaut unverändert.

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

### Fehlerjagd auf dem iPad quer

Von 1000 bis 1400 px Breite und bis 900 px Höhe im Querformat gilt ein eigenes,
kompaktes Layout (Medienabfrage „Fehlerjagd: iPad quer“, am Beamer über
`body.fquer`, am Tablet über `.ftab.faufg`). Ziel: jede Aufgabe passt bei
1180×820 ohne Scrollen, auch aufgelöst. Deshalb zentral ändern und keine Aufgabe
kürzen. Regeln:

- Zeilen 30 px, Tippflächen mindestens 44 px, Beschriftung im Bild möglichst ab 12 px.
- Hohe Bilder stehen neben den Zeilen, flache (Breite über 2,8-mal Höhe) darüber;
  das entscheidet `fBildKlasse` am `viewBox`.
- Ab fünf Gruppen oder mit Tablet-Antworten steht die Wertung nach dem Auflösen
  breiter, die Knöpfe neben dem Namen (`fantw`).
- Hochformat bleibt unberührt.
- Beamer (ab 1401 px Breite, eigener Block „Fehlerjagd: Beamer quer“): gleiche
  Anordnung über die volle Breite, Schrift nach Fensterhöhe (44 px bei 1080,
  40 px bei 950). Jede Aufgabe passt dort mit 4 und mit 8 Gruppen ohne Scrollen.
  Bei 730 px Höhe (Laptop mit 125 %) dürfen wenige Bruchaufgaben überstehen.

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
