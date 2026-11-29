<div align="center">

<img src="icon-512.png" width="140" alt="Yanshufi">

# 🦉 Yanshufi – ינשופי מלמד

**An educational Hebrew phonics game for kindergarten kids (ages 5–6)**

[▶️ Play now](https://koral-hizkiyau.github.io/yanshufi/)

</div>

---

## 💡 About

Yanshufi is a tablet-first web app that teaches young children **phonological awareness**, specifically how to split Hebrew words into **syllable units** (צירופים: a consonant plus a vowel). This is a key pre-reading skill practiced in kindergarten before first grade.

The content follows the Israeli Ministry of Education's kindergarten curriculum: hearing syllable units, identifying the opening unit, and blending units into words. All of it is wrapped in a playful experience with stars, stickers and rewards.

> **Example:** שֶׁ-מֶ-שׁ (sun) = 3 units, מְ-כוֹ-נִי-ת (car) = 4 units

## 🎮 Mini-games

| | Game | How it works |
|---|---|---|
| ✋ | **How many parts?** | Hear a word and place a sticker on a finger for each syllable unit |
| 🧩 | **Blend it** | Hear the units one by one and pick the matching picture |
| 🔢 | **Find the number** | A number appears, and you pick the word with that many units |
| 👂 | **First unit** | Find the word that starts with the same unit (שֶׁמש ↔ שֶׁלג) |

## 🏆 Rewards

- ⭐ **Stars** for every correct answer
- 📒 **8 themed sticker albums** (sea, space, magic, dinosaurs…), with a new sticker every 5 stars
- 🏅 **A certificate** with the child's name and a 🎁 **prize voucher** for every completed album
- 👗 **Yanshufi's wardrobe**: spend stars on hats, glasses and toys to dress up the owl
- 🎨 **Decorating board**: place collected stickers on different scenes

## 📸 Screenshots

<div align="center">
<img src="docs/home.png" width="45%" alt="Home screen"> <img src="docs/hand.png" width="45%" alt="How many parts">
<img src="docs/shop.png" width="45%" alt="Yanshufi's wardrobe"> <img src="docs/decor.png" width="45%" alt="Decorating board">
</div>

## ✨ Features

- 📚 **128 words**, each with a full syllable-unit breakdown, across 3 difficulty levels
- 🔊 **Hebrew voice narration** using the device's voice (Web Speech API)
- 📱 **Tablet-first**: works in landscape and portrait, with large touch targets for small hands
- 📲 **PWA**: installable on the home screen, runs full-screen and works offline
- 💾 **Saved progress** in the browser (stars, stickers, owl outfits, decorating board)
- 🧪 **Tested**: automated validation of every word, its spelling and its syllable breakdown, plus UI tests on several screen sizes

## 🛠️ Tech stack

- A single HTML file: vanilla HTML, CSS and JavaScript, with no frameworks and no build step
- Custom SVG graphics (the owl and the hand), Canvas effects and Web Audio sound effects
- Service Worker for offline support and a Web App Manifest for installation

## 🚀 Running locally

```bash
# Option 1: open index.html in a browser

# Option 2: run a local server (needed for installation and offline support)
npx serve .
```

## 📁 Project structure

```
├── index.html            # The whole game
├── manifest.webmanifest  # App install settings
├── sw.js                 # Service Worker (offline support)
├── icon-192.png          # App icons
├── icon-512.png
├── apple-touch-icon.png
└── docs/                 # Screenshots
```

## 📄 License

© 2026 Koral Hizkiyau. All rights reserved.
This project may not be copied, modified or distributed without written permission. See [LICENSE](LICENSE).
