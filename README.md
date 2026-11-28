# Neon Hustle

Ein Endless-Hopper im Neon-Cyberpunk-Look fürs iPhone. Du bist Kurier eines Syndikats und springst über Hover-Highways, Datenkanäle und Gassen – je mehr Beute, desto heißer wirst du, und desto härter jagt dich die Polizei.

## Spielen

**Als App aufs iPhone (empfohlen):**

1. Auf GitHub: *Settings → Pages → Build and deployment → Source: Deploy from a branch*, Branch `main`, Ordner `/ (root)`, speichern. (Mit kostenlosem Konto muss das Repo dafür öffentlich sein.)
2. Nach etwa einer Minute läuft das Spiel unter `https://arseniyvaneev-spacy.github.io/neon-hustle/`.
3. Die Adresse in **Safari** öffnen → **Teilen** → **„Zum Home-Bildschirm“**. Danach startet Neon Hustle mit eigenem Icon im Vollbild und läuft nach dem ersten Laden auch offline.

**Sonst:**

- **Am Rechner:** `index.html` im Browser öffnen. Steuerung mit den Pfeiltasten, `M` schaltet den Ton.
- **Auf dem iPhone:** Tippen = vorwärts, Wischen = links, rechts oder zurück, Knopf „Super“ = Supersprung. Steht der Stummschalter auf lautlos, bleibt das Spiel stumm.

## Mechaniken

| Mechanik | Kurz erklärt |
|---|---|
| ◆ Beute | +3 Punkte (mal Multiplikator), erhöht die Heat |
| Heat | 5 Stufen: schnellerer Verkehr, Polizei-Drohnen, Sirenenlicht, treibendere Musik |
| Combo | ohne Pause vorwärts → Multiplikator bis ×5; nach 1,1 s Stillstand weg |
| Near-Miss | knapp an einem Auto vorbei → Bonus und kurze Zeitlupe |
| Datenkanal | nur auf Server-Plattformen landen, sie tragen dich mit |
| Safehouse | Heat kühlt schnell ab, keine Drohnen – kostet aber die Combo |
| Magnetbahn | Gleis blinkt rot und läutet, dann rast ein langer Zug durch |
| Laser-Gitter | Gassen mit Laser im Takt (flackert vor dem Einschalten); cyan markierte Spalten sind immer frei |
| Supersprung | Leertaste, Shift oder Knopf „Super“: 2 oder 3 Reihen auf einmal, gleiche Spalte (ist das Ziel ein Gebäude, springst du in die nächste freie). 7 s Pause. |
| Katzen | Vier Katzen sitzen am Rand. Manchmal springt eine und schubst dich eine Spalte zur Seite – nie in eine Wand. |
| Stadt aus Blöcken | Avenuen mit Namen, Zebrastreifen, Gassen mit Gebäuden am Rand, Plätze, Parks mit Bäumen und Flüsse. Spalten 2–6 sind in Gassen und Plätzen immer frei, Parks haben immer eine Lücke von 3 Spalten. Parks und Flüsse entstehen aus Rauschen (Value-Noise), der Daily ist für alle gleich. |
| Bau-Animation | Die Stadt baut sich vor dir von der Mitte nach außen auf. Deine Reihe und die nächste sind immer fertig. |
| Schwarzmarkt | Beute wird zu Credits (1 pro ◆, 10 pro Mission). Im Safehouse wird Beute **gebunkert**; stirbst du vorher, sind 30 % der ungebunkerten Beute weg. Credits kaufen Ausrüstung für einen Run (2 Slots, nicht im Daily): Startschild, Kaltstart, Leap-Akku, Schmiergeld, Katzenfutter, Zweite Chance. Stellschrauben: `SHOP`, `ITEMS`. |
| Lebendige Stadt | Wetter pro Run (Regen, Smog, Neon-Schnee; im Daily für alle gleich, reine Optik), Passanten in Gassen und Parks, die ab Heat 3 wegrennen, senkrechte Holo-Werbung an den Fassaden, und SPIEGEL kommentiert, was du tust (Near-Miss, Rückwärts, Stillstand, Supersprung …). Stellschrauben: `WEATHER`, `PEDS`, `HOLO`, `REACT`. |
| Blackout | Stadt dunkel, nur Lichtkreis und Scheinwerfer; keine Drohnen, Heat kühlt doppelt |
| Rush Hour | Verkehr 45 % schneller, Beute zählt doppelt |
| Razzia | Heat +2 und Drohnenstaffel; wer überlebt, bekommt Bonus |
| Bezirks-Events | jeder Bezirk hat sein eigenes Event: Ampel-Hack (Sektor 7), Hafennebel (Hafen 9), Goldrausch (Neon-Basar), Express-Takt (Kuppelstadt), Schwerlast-Konvoi (Untergrund) |
| ⬡ EMP-Schild | fängt einen Treffer ab, holt Drohnen in der Nähe runter |
| ⬡ Zeitlupe | 4 s lang läuft alles außer dir in 40 % Tempo |
| ⬡ Tarnmodus | 6 s unsichtbar für Drohnen, Heat eingefroren |
| ⬡ Magnet | 8 s lang wird Beute von den Nachbarfeldern angezogen |

## Intro

Jede Runde beginnt mit einer kurzen Nahaufnahme (≈1,5 s): Kurier 7 schiebt die Sonnenbrille auf die Augen, die Gläser leuchten in der Visier-Farbe des Outfits auf, dann zoomt die Kamera zurück ins Spiel. Antippen oder eine Taste überspringt das Intro. Einstellbar über `INTRO`.

## Story: Die Spiegelkönigin

Du bist Kurier Nr. 7, ohne Erinnerung, mit einem versiegelten Paket – und du weißt nur, dass du rennen musst. Eine Stimme namens SPIEGEL sieht dich durch jede Kamera der Stadt; eine andere, Eins, hilft dir. Meistens.

- **Der Jäger** folgt dir von unten. Bleibst du etwa 10 Sekunden stehen, hat er dich. Wird er nah, färbt sich der Rand rot und du hörst einen Herzschlag. Im Safehouse (oder wenn dein EMP-Schild platzt) verliert er deine Spur.
- **Erinnerungs-Splitter** (weiße, flimmernde Kristalle, höchstens einer pro Run) erzählen Stück für Stück, warum du rennst. 16 Erinnerungen in 5 Kapiteln; jedes Kapitel öffnet sich mit dem nächsten Rang. Nachlesen im Menü unter **Archiv**.
- **Funksprüche** tippen sich unten ins Bild, ohne das Spiel anzuhalten.

## Cosmic Neon-Trip

Eigener Modus, freigeschaltet ab Rang **Runner**: Verkehr 1,6× so schnell, Punkte doppelt, Musik mit 140 statt 112 BPM. Springst du genau auf den Bass, gibt es **Beat-Bonus** und die Combo hält länger – ein schrumpfender Ring um deine Figur zeigt den Takt. Alle 25 Reihen wird es eine Stufe intensiver (bis Stufe VI). Effekte: Nachbilder mit Farbdrift, Tunnelringe, Bézier-Gitter und Beat-Puls. Das Gameplay bleibt dasselbe Raster-Hüpfen (inklusive Supersprung). Läuft der Trip dauerhaft zu langsam, schaltet das Spiel die Optik selbst ab. Im Menü lassen sich die Effekte reduzieren („Trip-Effekte“); bei „Bewegung reduzieren“ am Gerät sind sie von Anfang an aus. Eigene Bestenliste.

## Daily Run und Missionen

- **Daily Run:** Jeden Tag eine feste Stadt, für alle gleich (nach lokalem Datum). Eigener Tagesbestwert und ein Ergebnis zum Kopieren und Teilen.
- **Missionen:** Immer drei aktiv, z. B. „Sammle 10 Beute in einem Run“ oder „Überlebe eine Razzia“. Jede erfüllte Mission bringt einen Stern; alle 4 Sterne steigt dein Rang (Laufbursche → Kurier → Runner → Fixer → Schatten → Syndikats-Boss) und die Ziele werden härter.

- **Bestenliste:** die zehn besten Läufe, Standard und Daily getrennt, mit Datum und Bezirk (Startmenü → „Bestenliste“).
- **Garderobe:** vier Outfits, freigeschaltet bei 0, 4, 8 und 12 Sternen; sie ändern nur die Farben deiner Figur.
- **Bezirke:** Sektor 7, Hafen 9, Neon-Basar, Kuppelstadt und Untergrund, freigeschaltet über deinen Rang. Jeder hat eigene Farben und eine eigene Mischung aus Straßen, Kanälen, Bahnen, Lasern und Safehouses. Der Daily Run läuft immer in Sektor 7.

Fortschritt, Rekorde, Missionen, Credits, Ausrüstung, Outfit und Bezirk werden nur im Browser auf deinem Gerät gespeichert.

## Aufbau

Das Spiel steckt in einer einzigen Datei, `index.html`: HTML, CSS und JavaScript, ohne Build-Tools und ohne externe Bilder oder Sounds. Grafik wird auf ein `<canvas>` gezeichnet, Sound mit der Web Audio API live erzeugt. Dazu kommen `manifest.webmanifest` und `icons/` (App-Name und -Icon) sowie `sw.js` (Service Worker für Offline-Spielen).

Mehr zur Idee, zum Stil und zur Roadmap: [`docs/konzept.md`](docs/konzept.md).
