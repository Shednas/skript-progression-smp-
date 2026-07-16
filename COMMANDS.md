# Commands

All admin commands use the `progression.admin` permission unless noted.
Player commands need no permission.

## Players

| Command | What it does |
|---|---|
| `/quest` | Open your quest menu (9 active quests, rotate as you finish them). |
| `/bounty` | Show the kill-bounty leaderboard and each hunter's reward. |
| `/bossreward [day]` | List boss loot for every day, or a single day. |
| `/syncrelic` | Re-grant today's relic if you finished both daily tasks but never received it (op-gated safety net). |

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
