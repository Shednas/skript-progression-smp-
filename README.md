# NAMI Finale SMP

A time-gated Minecraft SMP event, written in Skript. Gear, mining, and
enchanting unlock one day at a time, from wooden tools on Day 1 to
netherite on Day 7 and the End in Week 2. Around that spine sit daily
tasks, a rotating quest board, a player kill-bounty, buff relics,
day-scaled world rewards, per-player boss fights, and event-winner
hearts.

## About the name

This isn't an official NAMI College project. My friends and I are from
NAMI College, so I named it after that to keep things simple, nothing
more. If you use this for your own server, rename it to whatever you
like, see "Renaming for your server" below.

## Systems

- **Day progression** — a server-wide day gates what players can craft,
  wear, use, and mine. Anything above the current day is blocked, with a
  passive sweep as a backstop.
- **Daily tasks** — two per day on the sidebar; finishing both grants
  that day's relic.
- **Quests** — a pool of 27 named quests, 9 active per player at once,
  rotating as they're completed, with anti-exploit tracking.
- **Kill bounty** — killing players marks you with a growing bounty;
  whoever takes you down claims the reward.
- **Relics** — right-click items granting a one-minute buff on a
  30-minute cooldown, bound to the player.
- **Bosses** — each player gets their own day-scaled boss with themed
  minions, special attacks, and loot only the owner can claim. Two
  variants per day, and Day 7 splits by dimension (Overworld, Nether,
  End). Kill it and you're done for the day; die and it returns once
  after two hours; die again and it's gone until tomorrow.
- **World rewards** — a buried block or chest spawns periodically, its
  loot scaled to the current day.
- **Bonus hearts** — event winners gain a heart; each death removes one.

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

## Commands

See [COMMANDS.md](COMMANDS.md).

## Configuration

Tasks, quests, boss rosters, and loot tables are plain variable
assignments at the top of their scripts, so you can retune amounts,
rewards, and names without touching any logic. The event schedule is set
by the `every 3 hours` triggers in `events.sk` and `bosses.sk`.

A full boss reference (every variant, HP, minions, special attacks, and
per-day loot) is in [BossList.xlsx](BossList.xlsx).

## Renaming for your server

The name "NAMI" and the `[NAMI]` chat tag are hardcoded throughout the
scripts. To rebrand for your own server, find-and-replace `NAMI` across
everything in `scripts/` with your own name, then restart or run
`/sk reload scripts`. Nothing else depends on the name, so that single
replace is enough.

## License

MIT. See [LICENSE](LICENSE).
