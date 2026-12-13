[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/hananghifari204-png/cinder-spire/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/hananghifari204-png/cinder-spire/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

# Cinder Spire — a roguelike deckbuilder

**Climb a burning tower, one card at a time.** Cinder Spire is a complete roguelike
deckbuilder in a single offline file: a **15-floor branching climb** of combats, elites,
shops, rest sites and mystery events; **29 cards** (every one with an upgraded form) and
**12 relics** to build your deck around; **13 enemies** — imps, elites and **THE ASHEN KING** on the throne;
and **intent-based tactical combat** — every foe telegraphs its exact next move, so every
turn is a readable puzzle of damage, Block and timing. Runs take 10–20 minutes, death is
permanent, and the spire is patient.

Built fresh on 12 Dec 2026 for the make.fun bounty
`best-roguelike-deckbuilder-game-20261212-1600`. All code, art (inline SVG/CSS),
names and sounds (WebAudio) are original. No external assets, no network requests:
`game/index.html` is a single self-contained file that plays offline in desktop Chrome.

## Play

```sh
node serve.ts          # serves game/ at http://localhost:8080
# or simply open game/index.html in Chrome
```

- **Mouse:** click glowing map nodes, click cards, click a glowing enemy to aim.
- **Keyboard:** `1`–`9` play a card, `E` / `Space` end turn, `D` view deck, `Esc` cancel/close.
- `?seed=<n>` starts a deterministic run; `?sim=300` runs the balance simulation
  (greedy AI vs random AI) and prints the result.

## What's inside

- **Branching map** — 15 floors of ⚔️ combat, 💀 elites (relic drops), 🛒 shops,
  🔥 rest/upgrade sites, ❓ mystery events, and a 👑 boss.
- **Turn-based card combat** — 3 Energy, draw 5, Block, Strength, Vulnerable, Weak,
  Burn; every enemy telegraphs its next move with exact numbers (damage × hits,
  block, buff, debuff) plus a total "incoming" readout.
- **29 cards** across starter/common/uncommon/rare, each with an upgraded `+` form:
  multi-hit, AoE, exhaust, powers (retain-Block, thorns, extra draw, growing Strength),
  execute, self-damage gambles, gold and healing riders.
- **13 enemies** (imps to the Ashen King) with distinct move sets, and **12 relics**.
- **Deckbuilding economy** — pick 1 of 3 cards after combat (or skip), buy cards/relics
  and card removal at shops, heal or upgrade at rest sites, gamble at mystery events.
- Generated sound effects with a mute toggle, combat log, floating damage numbers,
  help overlay, and an end-of-run stat screen.

## Balance verification

Headless-Chrome simulation of full runs (same engine as the game, `?sim=300`):

- Greedy AI (blocks incoming damage, takes lethals, paths by HP/gold): **11.3% wins**,
  average floor reached 10.7 / 15.
- Random AI: **0% wins**, average floor 5.2 / 15.

A click-through test (title → map → combat → card play with targeting → end turn →
reward → deck view) passes with zero console errors.

## Bundle layout (make.fun kit)

```
main.ts                  Node 22 entry: copies game/ + screenshots/ to /output,
                         writes /output/dossier.json via the vendored kit library
vendor/makefun-game.ts   copied unchanged from the official kit
game/index.html          the whole game (inline CSS/JS/SVG, offline)
screenshots/             4 gameplay renders (01-combat.jpg is the cover)
LICENSE                  MIT
serve.ts                 local static server for game/ (dev convenience)
transcripts/             build-session transcript for this entry
```

Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
