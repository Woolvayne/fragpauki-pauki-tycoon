# 🏫 Pauki Tycoon – School Empire

![Screenshot](docs/screenshot.png)

**Genre:** 3D Tycoon / Idle Builder · **Engine:** Three.js (lokal, kein CDN) · **Plattform:** CrazyGames HTML5 / Browser · **Branding:** FragPauki.de (nur Text/Maskottchen, keine externen Links)

Baue Paukis Schulcampus aus, klicke Münzen, kaufe Gebäude und löse Quiz-Boni.

## ▶️ Spielen
`index.html` im Browser öffnen (file:// geht) oder Ordner auf statischem Hosting/Vercel deployen. Kein Build, keine Installation.

## 🎮 Steuerung
Klick/Tap Schule/Pauki/Gebäude: Münzen. Ziehen: Kamera drehen. Buttons: Upgrades, Sound, Reset.

## ✨ Features
- Klick-Münzen + Floating Text + Partikel
- Auto-Einkommen/Sekunde
- 6 Gebäude: Klassenzimmer, Bibliothek, Labor, Sportplatz, Cafeteria, Pauki-Turm
- Level/XP, Meilensteine ×2/×4/×8
- Quiz alle ~45s Mathe/Englisch A/B
- 3D Campus, Pauki-Eule, Schüler, Wolken
- localStorage Save pauki_tycoon_v1
- WebAudio Sound + Mute

## 📚 Dokumentation
- [Gameplay & Balancing](docs/GAMEPLAY.md)
- [Steuerung](docs/CONTROLS.md)
- [CrazyGames SDK v3 & Einreichung](docs/CRAZYGAMES.md)
- [Entwicklung & Architektur](docs/DEVELOPMENT.md)
- [Changelog](CHANGELOG.md)

## 📦 CrazyGames ZIP
`pauki-tycoon-crazygames.zip` enthält `index.html` + `three.min.js`.
SHA256: `27f5729a816e20f9e14c84ce60902c335a0a98f1045fef37a28b9c878e982be8`

## 🧩 CrazyGames SDK v3
`<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>` defensiv: `init()` try/catch, `gameplayStart()` Play/Resume, `gameplayStop()` Pause/Game Over, alle Aufrufe guarded. Ohne SDK läuft lokal alles.

## 🧪 Test
Headless Chromium/Puppeteer 1280×720, Play + Gameplay simuliert, Screenshot geprüft, keine JS-Fehler.

## 🤖 Entstehung
Design/Balancing mit Arena API Modell `gpt-6.3-astra`, Ergebnis geprüft/angepasst.

## 📄 Lizenz
Proprietär © FragPauki / Maximilian Diekmann. Keine Weiterverwendung ohne Erlaubnis.
