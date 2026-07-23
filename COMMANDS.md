# Commands

Player commands need no permission. Admin commands use the
`progression.admin` permission unless noted.

## Players

| Command | What it does |
|---|---|
| `/quest` | Open your quest board (27 quest lines, three tiers each). |
| `/quest reroll` | Reset all 27 lines to tier I with fresh progress and a new shuffle. Once per day. Also available as the nether-star button in the quest board. |
| `/dailytask` | List all six of today's daily tasks with progress and rewards. Finishing all six grants the day's relic. |
| `/sidebar` | Toggle the sidebar on or off (remembered across relogs). |
| `/reward` | Open your reward stash: overflow rewards land here when your inventory is full. Take-only. |
| `/bounty` | Show the kill-bounty leaderboard. Payouts scale with both the murderer's kill count and the current day. |
| `/bossreward [day]` | List boss loot for every day, or a single day. |
| `/syncrelic` | Re-grant today's relic if you finished all six daily tasks but never received it (op-gated safety net). |

## Admin

### Progression
| Command | What it does |
|---|---|
| `/day` | Show the current day and usage help. |
| `/day <1-8> start` | Advance the whole server to a day (8 = Week 2). |
| `/day check` | Show the current day. |
| `/day bypass <player>` | Toggle a player's exemption from all day locks. |

### Bosses
| Command | What it does |
|---|---|
| `/bosses now` | Spawn a boss for every eligible player (respects the once-per-day gate). |
| `/bosses force` | Spawn a boss for everyone, ignoring the gate (testing). |
| `/bosses reset` | Clear the daily kill/death locks so everyone is eligible again. |
| `/bosses stop` | Despawn all active bosses and minions. |

### Rewards & events
| Command | What it does |
|---|---|
| `/heart give <player>` | Grant a bonus heart (event winner reward). |
| `/heart take <player>` | Remove one bonus heart. |
| `/heart check <player>` | Show a player's bonus hearts. |
| `/relic <type>` | Give yourself a relic. Types: speed, strength, haste, jump, resist, regen, fire. |
| `/worldreward start` | Spawn a buried world-reward now. |
| `/worldreward stop` | Remove the active world-reward. |

### Casino
| Command | What it does |
|---|---|
| `/casino spawn` | Place the Father Fortune casino NPC where you stand (the town church, ideally). |
| `/casino remove` | Remove all casino NPCs. |

Players right-click Father Fortune, pick a game, place their stake (iron,
gold, emeralds, diamonds, netherite ingots or blocks, XP bottles, or logs)
in the deposit slot, confirm, and hit START. Every game is a 50/50 round;
a win then rolls a bonus ladder: about half of wins push (stake back),
the rest pay 2x up to a rare 50x jackpot, giving the house a gentle ~3%
edge overall. Results stay on screen with PLAY AGAIN and GO BACK buttons.
Closing any screen mid-bet refunds the stake, and a stake stranded by a
crash is returned on next join. Eight games, three free spins per day,
and a Top Winners board. Big wins are broadcast to the whole server.

### Testing / debug
| Command | What it does |
|---|---|
| `/resetme [player]` | Wipe your (or a player's) daily tasks, quests, and bounty, then re-roll fresh quests. |
| `/completetasks [player]` | Instantly finish all six of today's daily tasks (grants rewards and the daily relic). |
| `/testquest complete <name>` | Force-complete a quest by name. |
| `/testquest uncomplete <name>` | Un-mark a completed quest so it can be earned again. |
| `/addbounty <amount> [player]` | Put a bounty of that size on a player (use a second account to test the payout). |
