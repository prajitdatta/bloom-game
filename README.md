# 🌸 BLOOM — Place One Flower Per Garden

> *A brutally satisfying logic puzzle. Place exactly one flower per garden region — no two blooms can ever touch.*

[![Play Now](https://img.shields.io/badge/▶%20Play%20Now-Live%20Demo-FF6B6B?style=for-the-badge)](https://prajitdatta.github.io/bloom-game)
[![Portfolio](https://img.shields.io/badge/🌐%20Portfolio-prajitdatta.github.io-FF9F43?style=for-the-badge)](https://prajitdatta.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-prajitdatta-1DD1A1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/prajitdatta)
[![License: MIT](https://img.shields.io/badge/License-MIT-A29BFE.svg?style=for-the-badge)](LICENSE)

---

<div align="center">
  <img src="https://static.wixstatic.com/media/68ad1b_96c952149d584505bdfc30a3cbf36795~mv2.jpg" width="80" height="80" style="border-radius:50%;" alt="Prajit Datta" />
  <br/>
  <strong>Built with 🌸 by <a href="https://prajitdatta.github.io/">Prajit Datta</a></strong>
</div>

---

## 🌿 What is BLOOM?

**BLOOM** is a browser logic puzzle inspired by LinkedIn Queens — taken much further. The grid is divided into colorful garden regions. Place **exactly one flower** in each garden so that **no two flowers touch** (not even diagonally).

It sounds simple. The first two levels are gentle. Then the snake-shaped regions kick in, and by Level 17 you're staring at an 11×11 grid wondering where it all went wrong.

20 puzzles. 8 difficulty tiers. Goes all the way to **Apex — 12×12 with 12 snake-like regions**. Good luck.

**[▶ Play it now →](https://prajitdatta.github.io/bloom-game)**

---

## ✨ Features

- **🎨 Vibrant Light UI** — Candy-bright color regions, warm cream background, animated petal confetti
- **💀 8 Difficulty Tiers** — From gentle Sprout (5×5) to soul-crushing Apex (12×12)
- **🐍 Snake-shaped Regions** — Puzzles use algorithmically generated irregular regions that maximize constraint pressure
- **💡 Smart Hint System** — Highlights the most-constrained garden when you're stuck (tracks how many hints you used)
- **⏱ Live Timer + Step Counter** — Track every move and your total solve time
- **🏆 Win Statistics** — Time, steps, and hints used on every solve
- **💾 Progress Saved** — Completed puzzles persist across sessions via localStorage
- **🔓 Progressive Unlock** — Complete each garden to unlock the next
- **🌑 Dark Mode for Hard Tiers** — Grandmaster and Apex switch to moody dark grids
- **🎉 Confetti Burst** — Colour-matched confetti on every win
- **📱 Fully Responsive** — Mobile tap and desktop click both work perfectly
- **⚡ Zero Dependencies** — Single HTML file, no build tools, no npm

---

## 📊 The 8 Difficulty Tiers

| Tier | Levels | Grid | What to expect |
|------|--------|------|----------------|
| 🌱 **Sprout** | 1–2 | 5×5 | Learn the rules. Very forgiving. |
| 🌸 **Bloom** | 3–5 | 6×6 | Regions start getting irregular. Think before placing. |
| 🌼 **Garden** | 6–8 | 7×7 | Constraint chains begin. One wrong flower ripples. |
| ✨ **Flourish** | 9–11 | 8×8 | Snake regions. Multiple false starts guaranteed. |
| 🏵️ **Grand Bloom** | 12–14 | 9×9 | You will need to restart at least once. |
| 👑 **Legend** | 15–16 | 10×10 | Serious puzzle solving required. Use hints sparingly. |
| 💀 **Grandmaster** | 17–18 | 11×11 | Dark theme unlocked. Regions designed to mislead. |
| 🔱 **Apex** | 19–20 | 12×12 | 144 cells. 12 snake regions. Maximum constraint pressure. Brutal. |

---

## 🌼 All 20 Gardens

| # | Name | Size | Tier |
|---|------|------|------|
| 1 | 🌼 Daisy Patch | 5×5 | 🌱 Sprout |
| 2 | 🌸 Cherry Blossom | 5×5 | 🌱 Sprout |
| 3 | 💜 Lavender Fields | 6×6 | 🌸 Bloom |
| 4 | 🌺 Poppy Garden | 6×6 | 🌸 Bloom |
| 5 | 🍃 Mint Meadow | 6×6 | 🌸 Bloom |
| 6 | 🌸 Sakura Valley | 7×7 | 🌼 Garden |
| 7 | 💐 Iris Cove | 7×7 | 🌼 Garden |
| 8 | 🔵 Wisteria Walk | 7×7 | 🌼 Garden |
| 9 | 🌷 Tulip Kingdom | 8×8 | ✨ Flourish |
| 10 | 🌹 Rose Paradise | 8×8 | ✨ Flourish |
| 11 | 🔮 Violet Horizon | 8×8 | ✨ Flourish |
| 12 | 🌍 Blossom World | 9×9 | 🏵️ Grand Bloom |
| 13 | 🌈 Eden's Gate | 9×9 | 🏵️ Grand Bloom |
| 14 | 🏔️ Paradise Peak | 9×9 | 🏵️ Grand Bloom |
| 15 | 🌌 Cosmos Garden | 10×10 | 👑 Legend |
| 16 | 🏆 The Great Bloom | 10×10 | 👑 Legend |
| 17 | ⚜️ Eternal Garden | 11×11 | 💀 Grandmaster |
| 18 | 🌑 The Final Bloom | 11×11 | 💀 Grandmaster |
| 19 | 🌠 Cosmic Eden | 12×12 | 🔱 Apex |
| 20 | ♾️ INFINITY BLOOM | 12×12 | 🔱 Apex |

---

## 🎯 How to Play

1. The grid is divided into **coloured garden regions**
2. **Tap/click** a cell to plant a flower 🌸 — tap again to remove
3. Place **exactly one flower per colour region**
4. **No two flowers may touch** — not side-by-side, not diagonally — a ✕ appears on conflicts
5. Use the **💡 Hint** button when stuck — it highlights the most-constrained garden
6. Solve every garden to make the grid **BLOOM** 🎉

**Strategy for hard levels:**
- Start with the smallest or most-isolated region
- If placing in one spot forces an impossibility elsewhere, that spot is wrong
- Use constraint propagation: each confirmed flower eliminates options in adjacent regions
- The hint button shows you which region has the fewest valid options — start there

---

## 🧠 How Puzzles Are Generated

Every puzzle is algorithmically generated using:

1. **N-Queens backtracking** — place N non-adjacent queens on an N×N grid
2. **Biased snake growth** — regions grow from each queen using a tail-biased random walk, creating thin, irregular, snake-like shapes rather than blobs
3. **Snakiness scoring** — each puzzle is scored by average perimeter-to-area ratio per region; only high-scoring puzzles are kept (maximises the number of "trap" cells that look valid but aren't)
4. **Validation** — every puzzle is verified to have a unique, valid solution matching the generation

The result: regions that wrap around each other, create false obvious placements, and require genuine logical deduction to solve.

---

## 🚀 Quick Start

### Play instantly
```
https://prajitdatta.github.io/bloom-game
```

### Run locally
```bash
git clone https://github.com/prajitdatta/bloom-game.git
cd bloom-game
open index.html   # drag into any browser — no server needed
```

### Deploy to GitHub Pages
1. Push repo as `bloom-game` (must be **public**)
2. **Settings → Pages → Source: main branch, / (root)**
3. Live at `https://prajitdatta.github.io/bloom-game` within ~60 seconds

---

## 🏗️ Project Structure

```
bloom-game/
├── index.html     # The entire game — HTML + CSS + JS + all 20 puzzles
├── README.md      # This file
└── LICENSE        # MIT License
```

---

## 🛠️ Tech Stack

| Tech | Purpose |
|------|---------|
| HTML5 | Semantic structure, single-file architecture |
| CSS3 | Animations, dark theme tiers, responsive grid, blob backgrounds |
| Vanilla JS | Game logic, constraint detection, hint engine, timer, confetti |
| Google Fonts | Fredoka One (display) + Nunito (UI) |
| localStorage | Puzzle completion persistence |

**Zero frameworks. Zero bundlers. Zero npm. Just open and play.**

---

## 📄 License

MIT License © 2026 [Prajit Datta](https://prajitdatta.github.io/)

---

<div align="center">

**If BLOOM made you think hard, please ⭐ star the repo!**

Made with 🌸 by **[Prajit Datta](https://prajitdatta.github.io/)** · [GitHub](https://github.com/prajitdatta)

*Plant with patience. Bloom with purpose.* 🌿

</div>
