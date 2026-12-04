# 🦙 Alpaka-Treck

**Tür 8** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Dienstag, 8. Dezember 2026 · Minigame

> Hüte die Alpaka-Herde mit dem Finger über den Bergpass.

## MVP / PoC

- [x] Herde mit 10 Alpakas (Boids), weicht dem Finger aus
- [x] Level mit Abgründen als Polygone
- [x] Schlüssel einsammeln öffnet das Tor
- [x] Ziel: mindestens 6 Alpakas durchbringen
- [x] 3 Levels

**Fertig, wenn** Level 1–3 sind spielbar, die Herde verhält sich glaubwürdig.

## Optionale Ziel-Funktionen

- [ ] Hütehund-Modus
- [ ] Wind und Schnee
- [ ] Levels 4–10
- [ ] Sterne-Wertung nach Zeit und Anzahl

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1.5h
- Technik: web
- Ähnlichster bekannter Titel: 40% Flock!

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/08-alpaka-treck/

## V2 – Comic-Treck (aktuelles Design)

Neues Spielprinzip gemäss Review-Feedback:

- Kein Schlüssel/Tor mehr: Der Treck zieht **automatisch vorwärts**, der Bildschirm scrollt (Speed steigt, Level alle 300 m)
- **Hirte + virtueller Joystick** (unten links) statt Finger; Alpakas scheuen vor dem Hirten zurück und lassen sich so steuern
- **8 Richtungs-Sprites** pro Alpaka (vorgerendert, eine stehende Variante) je nach Gehrichtung; Alpakas wandern **durch die Seitenränder** (Wrap) und oben raus/unten wieder rein
- Alpakas, die nicht weiterkommen (Kaktus-Kollision), **stehen** (Idle-Sprite)
- Gefahren: **Schluchten** (fällt hinein = weg), **Kakteen** (Blocker), **Pumas** (jagen am Boden) und **Kondore** (kreisen, stossen herab) — per **Tap abwehren**, sonst schnappt sich einer ein Alpaka
- **Verschneite Berge** als Parallax-Panorama, Comic-Look: dicke schwarze Outlines, Flat-Farben, Halbton-Punkte
- Endlos-Lauf: Score = Distanz (m), Highscore lokal; Game over, wenn die Herde auf 0 ist

## V3 – Hirte scheucht, langsamer Scroll, sichtbarer Weg

- **Hirte verscheucht die Herde** wirklich: Flucht-Radius 135 px, Kraft stark erhöht, plus Panik-Stoss + Staubwolke wenn er nahe ist
- **Langsamer Scroll:** Start 30 px/s, max 85 px/s (Hirte 300 px/s → man kann aufholen)
- **Sichtbarer Track:** kurviger Weg (`trackX(y)`, biegt nach links/rechts), wird als Comic-Weg mit Kante, Mittelspur und Steinchen gezeichnet; Alpakas folgen dem Weg automatisch; Schluchten und Kakteen liegen teils direkt auf dem Weg → Herde drum herum scheuchen
- **Optik verbessert:** wuschelige Alpaka-Sprites (Scallops, Ohren, Rouge, Schatten/Highlight) + farbiger Hals pro Tier, detaillierter Hirte (Hut mit Band, Poncho-Muster, Stock), Puma mit Flecken/Beinen/Schwanz, Kondor mit Federflügeln, Kaktus mit Rippen/Dornen/Blüte, Blumen, Steine, Grasbüschel, Sonne mit Strahlen, treibende Wolken, Berge mit Gratlinien, Schneekappen und Tannen

## V4 – Horizont, zwei Modi, bessere Steuerung

- **Landschaft repariert:** Fester Horizont (≈20 % der Höhe) mit Himmel, Sonne, Wolken und Bergen oben; Weg, Schluchten, Kakteen und Tiere werden nur noch auf der Wiese gezeichnet und verschwinden im Dunst hinter der Kuppe statt in den Himmel zu laufen. Berge verschieben sich leicht mit der Wegkurve.
- **Zwei Modi** mit eigenem Highscore: 🧑‍🌾 *Mit Hirte* (Joystick, Hirte scheucht die Herde und rempelt Puma/Kondor weg) und ☝️ *Ohne Hirte* (Finger halten = Herde direkt scheuchen, wie im ursprünglichen MVP).
- **Bugfix Hirte:** Hirte (Bildschirm-Koordinaten) und Alpakas (Welt-Koordinaten) wurden gemischt → nach ein paar Sekunden hatte der Hirte keine Wirkung mehr. Jetzt korrekt umgerechnet.
- **Bugfix 120 Hz:** Dämpfung war pro Frame → auf ProMotion-iPhones lief die Herde halb so schnell. Jetzt zeitbasiert.
- **Steuerung:** Schwebender Joystick (irgendwo ziehen), Totzone, Stick wandert mit; Tastatur (Pfeile/WASD); Räuber antippen mit grosszügiger Trefferzone; sichtbarer Scheuch-Radius; kein Seiten-Wrap mehr; Nachzügler holen auf, wer ganz zurückfällt, ist weg.
- **Gefahren fairer:** Pumas schleichen von der Seite an (⚠️-Hinweis am Rand), Kondore fliegen sichtbar an, kreisen, stossen dann herab.
- **Optik/Emojis:** Sprites in doppelter Auflösung, Alpakas mit Hals, Schopf, Schnauze und Schal, verschiedene Fellfarben, Lauf-Wippen und Schatten; Hirte und Puma drehen sich in Laufrichtung. Emoji-Meldungen ohne schwarze Kontur, Puma = 🐾 (🐆 war Leopard), Schlucht = 🕳️, Kaktus = 🌵 Autsch.
- **Robustheit:** localStorage abgesichert, `roundRect`-Fallback für ältere Safari, Safe-Area (Notch), Querformat-Layout im Startbildschirm.

## V5 – Bergpfad mit Abgründen, eigensinnige Herde

- **Hirten-Modus gestrichen:** nur noch Finger-Steuerung (Finger halten = scheuchen, Räuber antippen)
- **Trampelpfad statt Strasse:** schmal, ausgefranste Ränder, Hufspuren, Kiesel, Gras auf dem Pfad
- **Abgründe links und rechts:** Felskanten mit Felswand, tief unten Tal mit Bach und Wald (Parallaxe); die Schlucht-Löcher auf dem Weg sind weg. Kante rückt mit der Distanz näher an den Pfad.
- **Absturz = roter Klecks** an der Felswand (💥 Abgestürzt!)
- **Herde mit eigenem Kopf:** jedes Alpaka hat Tempo, Fresslust und Schlenker; manche bleiben stehen und fressen (🌿 mampf, eigenes Sprite mit Kopf unten), andere rennen voraus und sind dabei unvorsichtig an der Kante
- **Räuber schleppen weg:** Puma packt ein Alpaka und zieht es ins Gebüsch, Kondor fliegt mit ihm davon. Antippen während des Wegschleppens lässt los → 🎉 Gerettet! (über dem Abgrund fallen gelassen = Absturz)
- **Detailliertere Welt:** Büsche mit Beeren, Steine, Steinmännchen, gelbe Wanderweg-Schilder, Edelweiss, viele Grasbüschel, Grasbüschel an den Kanten
- Highscore neu (`alpakaTreckBestV5`), Game-over zeigt Anzahl Gerettete

## V6 – Realistischere Tiere, Anden-Musik, Geräusche

- **Alpakas** mit echten Proportionen: langer Hals, kleiner Kopf mit Schnauze, Bananen-Ohren mit farbigen Ohr-Quasten (statt Schal), Woll-Locken, dünne Beine mit Hufen; Seiten-, Rücken- und Frontansicht je nach Laufrichtung, 2 Lauf-Frames, eigenes Fress-Sprite; echte Fellfarben bis Schwarz
- **Puma** lohfarben ohne Flecken, langer Schwanz mit dunkler Spitze, helle Schnauze, Bernstein-Augen, Lauf-Animation
- **Andenkondor** von oben mit weissem Flügelband, gespreizten Handschwingen, weisser Halskrause und kahlem Kopf; dreht sich in Flugrichtung
- **Musik:** eigene Huayno-Melodie in A-Moll-Pentatonik (Panflöte/Quena mit Anblasgeräusch und Vibrato, Charango-Schläge, Bombo, Bass, Berg-Echo), alles live per WebAudio, keine Dateien
- **Geräusche:** Puma faucht, Kondor kreischt beim Herabstossen, Alpaka-Alarmruf, „Husch“-Wusch beim Abwehren, Fanfare beim Retten, traurige Flöte wenn eins weg ist, Pfeifen im Fall + **Platsch** im Abgrund, Level- und Game-over-Melodie
- 🔊/🔇-Schalter oben rechts (wird gemerkt); Ton pausiert, wenn der Tab im Hintergrund ist
- **Horizont-Sperre:** Alpakas bleiben mindestens ~70 px unter dem Horizont (weiche Bremse + harte Grenze), Sprints enden vorher

## V7 – Laufanimation & rückwärts scheuchen

- Alpakas laufen mit echtem 4-Phasen-Gang (Passgang wie bei Kameliden, Kopf nickt mit); die Schrittfrequenz hängt an der tatsächlichen Geschwindigkeit → kein Gleiten mehr nach links/rechts
- Laufen sie zum Spieler hin (rückwärts), gibt es eigene Lauf-Frames von vorne
- Angst schlägt Vorwärtsdrang: Finger vor der Herde scheucht sie jetzt auch zurück
