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
