# 影討ちアリーナ (Kageuchi Arena)

A browser prototype of a simplified **3v3 MOBA mode**: hunt shadows, rank up during the match, unlock skills, and destroy the enemy base within 8 minutes.

[日本語の説明はこちら](README.ja.md)

It was built to test a mode design: does an 8-minute match hold together, how fast does a lead snowball, and what happens to the healer? To answer that, the prototype includes computer-controlled players, a spectator mode in which two AI teams play each other, and a result screen that analyses every match.

![Battle](docs/battle.png)

| Hero select | Result and analysis |
|---|---|
| ![Menu](docs/menu.png) | ![Result](docs/result.png) |

## Play

**[Play it in your browser](https://homamfarag.github.io/kageuchi-arena/)**. There is nothing to install.

To run it locally, download the repository and open `index.html`; there is nothing to build.

| | Keyboard / mouse | Touch |
|---|---|---|
| Move | `W` `A` `S` `D` or arrow keys | drag on the left side of the screen |
| Attack | `J` or left click (hold to repeat) | attack button |
| Strong attacks 1–3, EX | `Q` `E` `R` `F`, aimed with the mouse | tap = auto-aim, drag = aim, release = fire |
| Ultimate | `Space` | ultimate button |
| Pause | `Esc` | pause button |

## Rules

- **3 vs 3.** You control one hero; your two allies and the three enemies are played by the computer.
- **Destroy the enemy base to win.** The base cannot be damaged until its tower has fallen. When time runs out (7 or 8 minutes), the team whose base has more health left wins.
- **Rank up inside the match.** Ranks go from 1 to 10. Shadows give a little experience, enemy heroes a lot. Each rank raises stats, and ranks 2, 4, 5, 6 and 8 unlock a new skill, the ultimate arriving at rank 5.
- **Neutral objectives.** Shadow camps in the forest and on the lane, a giant shadow from 3:00 that strengthens the team that kills it, and a boss from 6:00 that joins the team that defeats it.
- **Six heroes, four roles**: two frontliners (swordsman, heavy fighter), two ranged heroes (archer, lightning mage), a healer and an assassin.

## What it was built to check

- **Balance switches.** Three counter-measures against snowballing can be turned on and off between matches: a *bounty* on a hero with a kill streak, an *underdog bonus* for defeating a higher-ranked enemy, and *assist experience* for allies who helped (healing and shielding included).
- **AI vs AI.** The spectator mode runs a full match without a human player at ×1, ×2 or ×4 speed, which makes it quick to compare settings.
- **Result screen.** After every match: the MVP, a chart of all six heroes' ranks over time, notes written from the match data (when each team reached rank 5, who used the first ultimate, where the experience came from, how far the healer fell behind) and a table with kills, damage, healing and the experience breakdown per hero.

## How it is built

One HTML file of about 4,500 lines: plain JavaScript, no libraries.

- **Simulation and drawing are separate.** `Game` advances the match in fixed steps of 1/60 s and knows nothing about the screen; `Renderer` draws the current state on a 2D canvas. Because of that, the same simulation can run at ×4 speed for spectating or be fast-forwarded without drawing.
- **Two-level AI.** Each team first picks a shared goal (defend, fight for a boss, push, or farm) from the state of the match, such as numbers alive, ranks, health and active buffs. Each hero then decides how to move, whom to target and which skills to use in service of that goal. Three difficulty levels.
- **Skills are data plus small effect functions**, so every hero uses the same engine for projectiles, area warnings, zones, shields, heals and dashes.
- **All artwork is drawn in code** on the canvas (heroes, portraits, map, effects), and sound effects are synthesised with the Web Audio API, so the file has no image or audio assets.
- **Input**: keyboard and mouse, or touch with a virtual stick and drag-to-aim skill buttons. The layout adapts to phones and desktops.
- Settings and the last selected hero are remembered in `localStorage`.

## Notes

All characters, enemies and the setting are original.

© 2026 Homam Farag. All rights reserved. The source is published for reference; please do not reuse the code or artwork without permission.
