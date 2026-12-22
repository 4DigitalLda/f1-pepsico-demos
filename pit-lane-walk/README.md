# Pit Lane Walk + Fan Village games (demo)

Mobile-first prototype for the PepsiCo Türkiye F1 brief, concept 4 (walking route and Terminal İstanbul Fan Village).
Single file: `index.html`. Open it in any browser; no server or internet needed (fonts fall back if offline).

## What it shows
- **Walk tab**: illustrated ~1.5 km route from the mall car park to the Istanbul Park gate, six stations:
  1. Lights Out (Doritos) – start-lights reaction test
  2. Pit Wall Quiz (Gatorade) – 3 Istanbul Park questions, speed bonus
  3. Crunch Time (Doritos) – 5-second tap challenge
  4. Turn 8 (Pepsi, rights TBC) – hit the four apexes
  5. Kimi Asks (links to the Kimi chatbot concept) – scripted question in the demo
  6. Finish Line – walk score + reward code to show at the gate (unlocks after 3 stations)
- **On-site games** (diamonds A–F on the map): physical installations along the path, each feeding the same points total.
  A. Lights Out gantry (short stop) · B. Speed trap (played by walking) · C. Triangle Toss (opt-in) · D. Turn 8 floor (played by walking) · E. Crowd noise meter (shared goal) · F. Wheel Nut Wall (opt-in). In the demo a button stands in for the result each installation sends.
- **Fan Village tab**: Reaction Wall (30 s, Batak-style) and Pit Stop Challenge (4 wheels × 3 taps + release).
- **Leaderboard**: one points system across walk, on-site games and village (Overall, Reaction Wall, Pit Stop, On-site games). Other names are sample data; scores stay on the device.

## QR deep links
Each station opens directly from `index.html#station-1` … `#station-6`, so a printed QR on a route marker can point to it.

## Facts used (checked Dec 2026)
- Turn 8: four apexes, ~640 m, ~8.5 s; lap 5.338 km; anticlockwise; Hermann Tilke design; first GP 2005 (guideistanbul.com, Wikipedia).
- Kimi Antonelli car number 12 (project chatbot knowledge base).

## Open points
- **"Beaport Shopping Mall" could not be verified.** No public listing found under that name. The well-known Tuzla mall, Viaport Marina, is on the Tuzla coast, well over 10 km from the circuit, so it is not the 1.5 km route. The map is deliberately illustrative until the site plan is confirmed.
- **Terminal İstanbul** (Fan Village venue) also has no public listing yet; official 2027 shuttles and car parks are not announced.
- Brand per station is a placeholder; Pepsi use next to the PepsiCo–Mercedes deal (Gatorade, Sting, Doritos) needs confirmation.
- Production version: shared leaderboard backend, NFC/QR markers, Turkish language, prize logic and anti-cheat (one score per ticket).
