# Commands

Every admin command needs the `progression.admin` permission (`/syncrelic` needs `op`).
Player commands need no permission and are available to everyone.

## Player commands

| Command | What it does |
|---|---|
| `/dailytask` | List today's six daily tasks with live progress and rewards. |
| `/sidebar` | Toggle the scoreboard sidebar on or off. |
| `/quest` | Open the quest board (27 quests, 3 tiers each). |
| `/quest reroll` | Swap one quest for another. Once per day. |
| `/bounty` | Show current bounties and what each one pays. |
| `/relic` | Show your relic and its active effect. |
| `/reward` | Open your reward stash. Anything that would not fit in your inventory waits here. |

## Admin commands

### Progression

| Command | What it does |
|---|---|
| `/day` | Show the current day and the usage help. |
| `/day <1-8> start` | Advance the server to a day. 8 is Week 2, the End. |
| `/day check` | Show the current day. |
| `/day bypass <player>` | Toggle day locks off for one player. Useful for building. |

### Bosses

| Command | What it does |
|---|---|
| `/bosses now` | Spawn a boss, respecting the daily gate. |
| `/bosses force` | Spawn a boss, ignoring the gate. Testing only. |
| `/bosses loot` | Drop today's boss loot at your feet. The quickest way to verify a day's rewards. |
| `/bosses reset` | Clear the daily kill and death locks. |
| `/bosses stop` | Despawn every active boss. |
| `/bossreward [day]` | Print the loot table for one day, or all days if omitted. |

### Tasks, quests and relics

| Command | What it does |
|---|---|
| `/completetasks [player]` | Instantly complete today's six tasks. |
| `/resetme [player]` | Reset tasks, quests and bounty for a player. |
| `/addbounty <amount> [player]` | Add bounty points to a player. |
| `/syncrelic` | Re-check relic eligibility. Requires `op`. |
| `/relic <text>` | Grant a relic by key: `speed`, `haste`, `jump`, `resist`, `regen`, `strength`, `fire`. |
| `/testquest <name>` | Complete or uncomplete a quest by name. |
| `/worldreward start` / `stop` | Start or stop the world reward cycle. |

### Casino

| Command | What it does |
|---|---|
| `/casino spawn` | Place Father Fortune where you stand. |
| `/casino remove` | Remove every casino NPC. |

### Hearts

| Command | What it does |
|---|---|
| `/heart check <player>` | Show a player's bonus and permanent hearts. |
| `/heart give <player>` | Grant a bonus heart. |
| `/heart take <player>` | Remove a bonus heart. |
