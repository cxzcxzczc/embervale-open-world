# Embervale — 星火谷

A bright anime open-world game in a single static HTML file. No network, no assets, no build step.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/cxzcxzczc/embervale-open-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/cxzcxzczc/embervale-open-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A star fell over Embervale and scattered 12 shards across the valley. Play as a cute twin-tail heroine in a frilly dress; walk or ride your
cart between Ember Village, Windmill Hill, the Crystal Shrine, the Harbor of Reeds,
Mount Cinder and the Sunken Arch; talk to the valley folk, follow the 5-quest chain,
collect every shard, and light the great lantern.

## Play

Open `game/index.html` in a desktop browser.

- WASD / arrow keys — move
- Shift — run
- E — talk / interact
- F — mount / dismount the cart (faster travel)
- M — world map
- Space — jump

Demo scenes for screenshots: `game/index.html?scene=village|shrine|harbor|map`

## Layout

- `game/index.html` — the whole game (canvas, procedural art, deterministic world)
- `main.ts` — Node 22 entrypoint; copies game/ + screenshots/ to /output and writes dossier.json
- `serve.ts` — tiny local static server (`node serve.ts`)
- `shots.json` — screenshot scenes
- `screenshots/` — real renders of the game
- `vendor/makefun-game.ts` — copied from the competition kit unchanged

MIT licensed. Original idea, art and names.
