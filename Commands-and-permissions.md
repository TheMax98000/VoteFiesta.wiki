# Commands and permissions

## Permissions

| Permission | Default | What it gives |
|---|---|---|
| `votefiesta.use` | everyone | `/vote`, `/fiesta`, `/fiesta join`, `/fiesta claim` |
| `votefiesta.admin` | op | every `/vf` command |

There is no permission per event and none to bypass the limits: the rules of an event are the same for everybody.
`/vf` has the alias `/votefiesta`.

## Player commands

| Command | What it does |
|---|---|
| `/vote` (full) | voting sites from the config, voted or not, time before the next vote on each. Clickable lines on Java, a form with one button per site on Bedrock |
| `/fiesta` (full) | counter (73/100), next event if known, and a join button during a party |
| `/fiesta join` (full) | go to the server of the running party (network). |
| `/fiesta claim` | take the items that did not fit in your inventory when you won them. Items never fall on the ground |

## Admin commands

| Command | What it does |
|---|---|
| `/vf start [event] [server]` | start a party now. Without an event, the choice follows `selection`. `server` (full): the server that plays it |
| `/vf stop` | stop the running event and clean everything, no end reward. Without a running event: cancel the oldest party waiting on this server (too few players, invalid spawn point, wrong server name) and say which |
| `/vf <event> setspawn` | write the spawn point of `pinata`, `drop` or `boss` where you stand (in `events.yml`). Players only |
| `/vf addvote <player> [n]` (full) | add `n` votes (1 to 1000, 1 by default) through the same path as a real vote, so it also pays the reward of each vote. Useful for tests |
| `/vf setcount <n>` (full) | set the votes since the last party. The next vote starts a party if it reaches the goal |
| `/vf hunt add [hint]` (full) | register the block you look at as a treasure spot, with an optional hint. A block with content (chest, sign) is refused |
| `/vf hunt remove [x y z [world]]` (full) | remove a spot (the one you look at, or by position) |
| `/vf hunt list` (full) | list the spots |
| `/vf pending` | list undelivered rewards, parties cut by a stop or a crash, and parties waiting on this server |
| `/vf pending give <id>` | give an undelivered reward, once |
| `/vf pending drop <id>` | discard an undelivered reward |
| `/vf pending replay <id>` | replay a cut party. It keeps its number: what was already paid is not paid twice |
| `/vf pending drop party <id>` | discard a cut party |
| `/vf reload` | read the config, `events.yml`, `quiz.yml` and `lang/` again. A running event keeps its settings |
| `/vf version` | version and edition |

Events: `pinata` (free), `drop`, `boss`, `hunt`, `quiz` (full). `hunt` and `quiz` have no spawn point.

In the free edition `/vf addvote`, `/vf setcount`, `/vf hunt` and `/vote` answer with a line pointing to the full edition.

## From another plugin or the console

Every `/vf` command works from the console, except the ones that need a position (`/vf <event> setspawn`, `/vf hunt add`). This is how a vote party of
another plugin starts an event: run `vf start pinata` (or `vf start` for the choice of the config) as a console command.
