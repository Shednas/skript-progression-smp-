# Commands

Player commands need no permission. Admin commands use the
`progression.admin` permission unless noted.

## Players

| Command | What it does |
|---|---|
| `/quest` | Open your quest board (27 quest lines, each with 3 tiers; finishing a tier unlocks the next). |
| `/quest reroll` | Reset all 27 quest lines to tier I with fresh progress and reshuffle the board. Once per day. Also available as the nether-star REROLL button at the bottom of `/quest`. |
| `/bounty` | Show the kill-bounty leaderboard. Rewards scale with the murderer's kill count AND the current day. |
| `/bossreward [day]` | List boss loot for every day, or a single day. |
| `/dailytask` | Show all six of today's daily tasks with progress and rewards. Aliases: `/dailytasks`, `/tasks`. |
| `/sidebar` | Toggle the sidebar on or off (remembered across relogs). Alias: `/board`. |
| `/reward` | Open your reward stash (holds rewards that didn't fit in your inventory). Alias: `/rewards`. |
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

### Testing / debug
| Command | What it does |
|---|---|
| `/resetme [player]` | Wipe your (or a player's) daily tasks, quests, and bounty, then re-roll fresh quests. |
| `/completetasks [player]` | Instantly finish all six of today's daily tasks (grants rewards and the daily relic). |
| `/testquest complete <name>` | Force-complete a quest by name. |
| `/testquest uncomplete <name>` | Un-mark a completed quest so it can be earned again. |
| `/addbounty <amount> [player]` | Put a bounty of that size on a player (use a second account to test the payout). |
