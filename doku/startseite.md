# Startseite und Einstellungsseiten

Ausgelagert aus CLAUDE.md (08.12.2026), Wortlaut unverändert.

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
Texte auf diesen Seiten kurz halten: Kacheltext eine Zeile, Regeln in Stichpunkten,
leere Spiele zeigen nur Name und „noch leer“ (Tim, 25.12.2026). Dazu Overlays (`qOverlay`,
`podestOverlay`, `bCheckOverlay`, `confirmOverlay`) außerhalb von `.app`.
