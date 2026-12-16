# Find the Difference! — Five Scenes

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/denbisa/spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/denbisa/spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

A spot-the-difference game built for the [make.fun](https://make.fun) bounty
[Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400).

## Play

Open `game/index.html` in a desktop browser, or serve the entry locally:

```sh
node serve.ts
# then open http://localhost:8080
```

The game is one self-contained static page: no build step, no network requests,
no external assets. Every scene is drawn procedurally as SVG in the page itself.

## The game

Five original scenes, each shown as two near-identical panels:

1. **Sunny Park** — 7 differences
2. **Beach Day** — 8 differences
3. **City Dusk** — 8 differences
4. **Forest Night** — 9 differences
5. **Festival Fair** — 10 differences

Click a difference in either panel and a ring marks it on both. The HUD counts
how many remain, with a timer bar, five lives, three hints per game, combo
bonuses for fast consecutive finds, and a time bonus for finishing a scene
early. Wrong clicks cost points and a life. Sound is synthesized with WebAudio
(no audio files) and can be muted.

Keyboard play: focus a panel, move the reticle with the arrow keys
(Shift for fine movement), confirm with Enter. Shortcuts: `H` hint,
`M` mute, `R` restart.

## Layout

- `game/index.html` — the whole game (markup, styles, scene builders, logic, sound)
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `screenshots/` — real renders of the game in a browser; the first by name is the cover
- `serve.ts` — a tiny static server for local play
- `LICENSE` — MIT

## Check the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That writes `out/game/`, `out/screenshots/` and `out/dossier.json`, exactly as
the grader's run does.
