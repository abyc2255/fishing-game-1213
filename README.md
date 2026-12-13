# Lantern Tide — a night fishing ledger

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/abyc2255/fishing-game-1213/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/abyc2255/fishing-game-1213/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

An entry for the [make.fun "Make the best fishing game" bounty](https://make.fun/bounty/best-fishing-game-20261213-1200).

**Lantern Tide** is a complete fishing game that runs offline in a desktop
browser from static files — no network request, no build step. You fish from a
lantern-lit dock under a lighthouse beam: charge the cast, watch the bobber's
ripples, strike when the bite flashes, then reel against a tension bar that
screams red when the fish runs. Every catch is counted into your creel log
with its weight and worth; sell the creel at the shop and spend the coins on a
longer rod, glow bait and a brighter lantern before the tide clock ends the day.

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

Or open `game/index.html` from any static file server.

## Controls

- **Hold / release SPACE or mouse** — charge and throw the cast; deeper water, rarer fish
- **Click / SPACE on the BITE flash** — set the hook before it slips away
- **Hold to reel, release to ease** — land the fish without snapping the line
- **L / S** — creel log & shop; **1–3** buy upgrades, **V** sells the creel

## The water

- 8 original species from Moon Minnow to the legendary Drowned King, each with
  its own colour, weight range and coin value; deep casts favour the rare ones
- Fish shadows drift under the surface and gather at your bobber; the lantern
  upgrade makes them easier to read and widens the bite window
- A 150-second tide clock per day, a counted catch tally, a priced creel log
  and a three-track upgrade shop — the day's worth is always on screen
- Hand-drawn canvas night scene (moon glitter, lighthouse beam, dock lantern)
  and synthesised WebAudio splashes, bites and coin chimes — no asset files

## Layout

- `game/index.html` — the whole playable game (canvas, keyboard + mouse)
- `screenshots/` — four real renders of the game's own code
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` and
  writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's library, unchanged
- `shots.json` — the deterministic scenes (`?shot=...&seed=...`) each
  screenshot was taken from

## License

MIT — see [LICENSE](LICENSE).
