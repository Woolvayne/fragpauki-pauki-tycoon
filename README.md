# Pauki Tycoon – School Empire

Spielbares Three.js Tycoon-/Idle-Builder-Game für CrazyGames, mit FragPauki-Branding (nur Text/Maskottchen, keine externen Links).

## Dateien
- `index.html` – komplettes Spiel (CSS/JS inline, keine externen Fonts/Bilder/Assets)
- `three.min.js` – lokale Three.js-Bibliothek (kein CDN)

Einzige externe Abhängigkeit: CrazyGames SDK v3 (`https://sdk.crazygames.com/crazygames-sdk-v3.js`), defensiv geladen – das Spiel läuft auch lokal/ohne SDK.

## Gameplay
- Klick/Tap auf Schule, Pauki oder Gebäude = Münzen + Floating-Text + Münz-Partikel
- Auto-Einkommen pro Sekunde, Klick-Power steigt mit Gebäuden
- 6 Gebäude: Klassenzimmer, Bibliothek, Labor, Sportplatz, Cafeteria, Pauki-Turm
  (steigende Kosten, sichtbar wachsend, Meilenstein-Bonus ×2/×4/×8 ab Lv. 5/10/20)
- Level/XP (+5 % Einkommen pro Level), dynamisches Ziel, Meilenstein-Toasts
- Quiz-Bonus alle ~45 s: Mathe/Englisch A/B, richtig = Münzregen + XP, falsch = kein Abzug
- 3D-Campus: Schule, Pauki-Eule aus Primitiven, Bäume, Brunnen, Wolken, laufende Schüler-Würfel
- Ziehen dreht die Kamera, Maus + Touch, responsives HUD/Upgrade-Panel
- Sound per WebAudio (startet erst nach Interaktion), Mute-Button
- Save in `localStorage` (`pauki_tycoon_v1`), Reset-Button mit Bestätigung
- Pause bei Tab-Wechsel (`visibilitychange`), CrazyGames `gameplayStart`/`gameplayStop` guarded

## Balancing
Design/Balancing/Code-Struktur: Arena API, Modell `gpt-6.3-astra`
(Kosten $0.200808, 5.245 Tokens), Ergebnis geprüft und angepasst eingebaut.
Erstes Klassenzimmer: 10 Münzen (10 Klicks), Bibliothek ab Klassenzimmer Lv. 3.

## Test
Puppeteer (1280×720, `file://`): Play klicken, Schule klicken, Upgrade kaufen,
Konsolenfehler sammeln, Screenshot nach
`~/workspace/your_files/fragpauki-games/pauki-tycoon.png`.
