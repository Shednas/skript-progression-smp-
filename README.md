# NAMI Finale SMP

A time-gated Minecraft SMP event, written in Skript. Gear, mining, and
enchanting unlock one day at a time, from wooden tools on Day 1 to
netherite on Day 7 and the End in Week 2. Around that spine sit daily
tasks, a quest board, a player kill-bounty, buff relics, day-scaled world
rewards, per-player boss fights, event-winner hearts, and a casino.

## About the name

This isn't an official NAMI College project. My friends and I are from
NAMI College, so I named it after that to keep things simple, nothing
more. If you use this for your own server, rename it to whatever you
like, see "Renaming for your server" below.

## Systems

- **Day progression** — a server-wide day gates what players can craft,
  wear, use, and mine. Anything above the current day is blocked, with a
  passive sweep as a backstop. Day 8 opens the End, elytra, and the mace.
- **Daily tasks** — six per day, two shown on the sidebar at a time.
  Finishing all six grants that day's relic. Day 8 adds End-themed tasks,
  including "obtain" tasks checked against your inventory rather than by
  mining or killing.
- **Quests** — 27 quest lines with three tiers each, 81 in total, shown
  on a per-player daily-shuffled board with one reroll per day.
- **Kill bounty** — killing players marks you with a growing bounty;
  whoever takes you down claims a reward that scales with both their kill
  count and the current day.
- **Relics** — right-click items granting a one-minute buff on a
  30-minute cooldown, bound to the player.
- **Bosses** — each player gets their own day-scaled boss after two hours
  of their own online time, with themed minions, telegraphed special
  attacks, and per-day loot. Day 8 sends the real Wither into the
  overworld, and beating it grants a permanent heart.
- **Hearts** — event winners gain bonus hearts, lost one per death.
  Permanent hearts from the Day 8 Wither are never lost.
- **Casino** — a Father Fortune NPC opening a hub of eight games:
  Coinflip, Dice Duel, Slots, Wheel of Fortune, High-Low, Rock Paper
  Shears, Sevens, and Blackjack. Stakes are real items and you win
  multiples of whatever you staked. Three free spins a day, a winners
  leaderboard, and server-wide broadcasts on big hits.

## Requirements

- Paper 1.21.11+ (the boss loot uses real spears from the Mounts of
  Mayhem update; on older versions, swap those items out)
- [Skript](https://github.com/SkriptLang/Skript)
- [SkBee](https://github.com/ShaneBeee/SkBee) — sidebar, entity
  metadata, and GUIs

## Installation

1. Install Skript and SkBee into `plugins/`.
2. Copy the files in `scripts/` into `plugins/Skript/scripts/`.
3. Start the server, or run `/sk reload scripts` if it's already up.
4. Grant `progression.admin` to your staff for the admin commands.

Reload order matters if you reload files individually, because later
scripts call functions defined in earlier ones:

```
progression  ->  boards  ->  events  ->  hearts  ->  bosses  ->  casino
```

Skript keeps the last working version of a script when a reload fails, so
always read the console line after a reload. "Successfully reloaded" means
your changes are live; an error means the server is still running the old
file. The casino carries a build stamp in its House Rules item for exactly
this reason.

## Commands

See [COMMANDS.md](COMMANDS.md).

## Reference sheets

- [BossList.xlsx](BossList.xlsx) — every boss variant, HP, armour,
  minions, special attacks, and per-day loot.
- [CasinoOdds.xlsx](CasinoOdds.xlsx) — how each game resolves, the shared
  bonus ladder, and the free spin prize table.

## Configuration

Tasks, quests, boss rosters, and loot tables are plain variable
assignments at the top of their scripts, so you can retune amounts,
rewards, and names without touching any logic.

The casino's generosity is controlled by one function, `casRollMult` at
the top of `casino.sk`. It rolls 1-1000 and maps the result to a payout
multiplier, so widening or narrowing those thresholds retunes every game
at once. `CasinoOdds.xlsx` mirrors those numbers with live formulas, so
you can preview the effect before editing the script.

## Renaming for your server

The name "NAMI" and the `[NAMI]` chat tag are hardcoded throughout the
scripts. To rebrand for your own server, find-and-replace `NAMI` across
everything in `scripts/` with your own name, then restart or run
`/sk reload scripts`. Nothing else depends on the name, so that single
replace is enough.

## License

MIT. See [LICENSE](LICENSE).
