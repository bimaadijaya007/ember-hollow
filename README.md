# Ember Hollow

[![make.fun · best-survival-game-20261130-2200](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![rank](https://make.fun/badge/best-survival-game-20261130-2200/bimaadijaya007/ember-hollow/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![reward](https://make.fun/badge/best-survival-game-20261130-2200/bimaadijaya007/ember-hollow/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)

A small survival game in a single HTML page, built for make.fun's
"Make the best survival game" bounty
([the bounty on make.fun](https://make.fun/bounty/best-survival-game-20261130-2200)). No build step, no network: open
`game/index.html` in a desktop browser (or serve the folder with
`node serve.ts` and visit http://localhost:8080) and play.

Survive until the dawn of Day 3. Each day lasts 60 seconds and runs
morning → afternoon → night → late night.

- **Move:** WASD or arrow keys
- **Gather:** walk up to a tree, rock or berry bush and press **E**
  (wood, stone, berries)
- **Eat a berry:** **Q** (+25 hunger)
- **Build a campfire:** **B** — costs 5 wood + 2 stone; its light keeps
  wolves away and it restores health nearby
- **Attack:** **Space** near a wolf

Health and hunger are in the HUD. Hunger drains every second; at zero it
drains health. Wolves come out at night and hunt you.

## Layout

- `main.ts` — the hand-in program (Node 22): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with
  `buildDossier`. Run it with
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `game/` — the game itself, plain static files
- `screenshots/` — real renders of the game; the first by name is the cover
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `LICENSE` — MIT
