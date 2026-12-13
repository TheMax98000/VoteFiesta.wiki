# Configuration

All files are in `plugins/VoteFiesta/`. They are copied at the first start and are commented. `/vf reload` reads them
again; a running event keeps the settings it started with, the next party uses the new ones. `server-id`, `votifier.host`
and `votifier.port` are read at startup: restart to change them.

| File | What it holds |
|---|---|
| `config.yml` | language, storage, network, votes, goal, rewards of each vote, voting sites |
| `events.yml` | one block per event with its settings and rewards (and the spawn point written by `/vf <event> setspawn`) |
| `quiz.yml` | questions of the quiz (full edition) |
| `spots.yml` | treasure hunt spots, written by `/vf hunt add` (full edition) |
| `lang/en.yml`, `lang/fr.yml` | all texts, MiniMessage |

A missing key in a language file falls back to English. In the full edition each player sees the language of their game
when `lang/` has a file for it; add `lang/<code>.yml` (copy `en.yml`) to add a language.

## config.yml (full edition)

```yaml
# VoteFiesta (full edition). Language of the server log and of every player (each player sees the language of their
# game when lang/ has a file for it).
language: en
# Check GitHub for a new version at startup (one request, nothing sent about your server).
update-check: true

storage:
  # sqlite: one file in the plugin folder. mysql: one database shared by every server of a network (MariaDB works too).
  type: sqlite
  mysql:
    host: localhost
    port: 3306
    database: votefiesta
    user: votefiesta
    password: ""

# Network. server-id must be the name of this server in your proxy (Velocity or BungeeCord). Read at startup: restart
# to change it.
server-id: main
# Servers where the event is played, in order of priority. Empty: this server only.
event-servers: []
# one: the first server of the list that is online plays and everyone joins it. all: every online server of the list
# plays its own event.
event-mode: one

# Players needed on the event server before a party starts. Fewer: the party waits and says so.
min-players: 1
# Seconds between the announcement and the start of the event.
countdown: 60
# How the event of a party is chosen: fixed (always the same), rotation (in the order of events.yml) or weighted
# (random, with the weight of each event in events.yml).
selection: weighted

votes:
  # Player names of votes: letters, digits, _ and . only (16 at most). Bedrock players vote with their Floodgate name:
  # keep Floodgate's username-prefix "." (or another made of these characters) and replace-spaces: true.
  # Where votes come from. auto: votingplugin if VotingPlugin is installed, else votifier-event if a Votifier plugin
  # is installed, else builtin. Others: builtin (receiver of this plugin), votifier-event, votingplugin.
  source: auto
votifier:
  # Built-in receiver (votes.source builtin). Keys are created in plugins/VoteFiesta/rsa/ in the NuVotifier format
  # (give public.key to v1 voting sites). host and port are read at startup: restart to change them. Open the port in
  # your firewall only for the voting sites you use.
  host: 0.0.0.0
  port: 8192
  # Votifier v2 tokens, one per voting site (the service name the site sends), for example:
  #   tokens:
  #     default: "a-long-random-token"
  #     MinecraftServers.org: "another-long-random-token"
  # default signs the sites that have no token of their own. Reloaded by /vf reload. No token: v2 votes are refused.
  tokens: {}

# Votes needed to start a party. goal-step adds that many votes to the goal after each party (0: fixed goal).
# goal-max caps the goal (0: no cap).
goal: 100
goal-step: 0
goal-max: 0

# Rewards of each vote, with the same actions as the events (see events.yml), for example:
#   - command: oc key give {player} vote 1 virtual     OmniCrates key
#   - command: eco give {player} 100                   Vault money, by command
#   - message: votes.thanks                            a text of lang/
# default: every vote. Add a list named after a voting site (the service name the site sends, case ignored) to give
# the votes of that site these rewards instead of default. A player who is offline gets them at the next join, on
# any server. Not used with votes.source: votingplugin (VotingPlugin gives its own rewards).
vote-rewards:
  default:
    - message: votes.thanks
    - command: give {player} diamond 1
  # MinecraftServers.org:
  #   - message: votes.thanks
  #   - command: give {player} diamond 2

# true: only players who voted in the last voters-window hours win rewards. Others can play, and win nothing.
voters-only: false
voters-window: 24

# Voting sites shown by /vote. name: text shown to players (also used in %votefiesta_next_<name>%).
# url: link opened by the click (http or https only). cooldown-hours: time between two votes on that site.
# service: the service name the voting site sends with each vote, used to find the last vote of a player on that
# site. Optional, default: name. Sites usually send a domain such as "minecraftservers.org": to see it, vote once. The
# console shows the service of the first vote from each site after a start, and plugins/VoteFiesta/logs/votefiesta.log
# notes the service of every vote received. Casing is ignored.
sites:
  - name: Example Vote
    url: https://example.com/vote
    cooldown-hours: 24
```

## config.yml (free edition)

```yaml
# VoteFiesta (free edition). Full edition (4 more events, vote counter and goal, built-in Votifier receiver, Bedrock
# vote identity, /vote menu, recent voters only, network, MySQL, PlaceholderAPI, each player's own language):
# https://payhip.com/b/2tPa5
# Language of the server log and of every player (the full edition shows each player the language of their game
# when lang/ has a file for it).
language: en
# Check GitHub for a new version at startup (one request, nothing sent about your server).
update-check: true

storage:
  # sqlite: one file in the plugin folder.
  type: sqlite

# Players needed on the event server before a party starts. Fewer: the party waits and says so.
min-players: 1
# Seconds between the announcement and the start of the event.
countdown: 60
# How the event of a party is chosen: fixed (always the same), rotation (in the order of events.yml) or weighted
# (random, with the weight of each event in events.yml). The free edition has the pinata only.
selection: weighted
```

In the free edition `storage.type: mysql` is refused with a warning and SQLite is used.

## events.yml

The same file in both editions. In the free edition only `pinata` plays; the other blocks are there for the full edition
and are ignored.

```yaml
# Events of a party. One block per event id.
#   enabled: false removes the event from the choice (selection in config.yml) and from /vf start.
#   weight:  chance of the event when selection is "weighted".
#   spawn:   written by /vf <event> setspawn. Without it the event does not start: there is no default position.
#   timeout: time before the event ends by itself, without end rewards (5m, 45s, or seconds).
#   present-radius: players closer than this to the spawn take part (default 48).
# A running event keeps the settings read when it started: /vf reload applies from the next party.
# Rewards use the same actions everywhere. Each entry is one action, for example:
#   - command: give {player} diamond 1                 console command ({player}, {uuid})
#   - command: oc key give {player} vote 1 virtual     OmniCrates key
#   - command: eco give {player} 500                   Vault money, by command
#   - command: lp user {player} parent addtemp vip 1d  temporary LuckPerms rank
#   - item: DIAMOND                                    item (amount, name, custom-model-data are optional)
#     amount: 2
#   - command: say {player} was lucky                  any action can have a chance in %
#     chance: 25
# Protection plugins: a hit or a click that another plugin cancels does not count, and the console says so once per
# party. With WorldGuard, allow in the region of the event: damage-animals for the pinata (any non-hostile mob), and
# chest-access (block CHEST) or interact (block PLAYER_HEAD) for the treasure hunt.
# The piñata keeps its rewards under rewards: per-hit (each hit, use chance), last-hit and break.
pinata:
  enabled: true
  weight: 10
  spawn: {}
  timeout: 5m
  # A living mob (llama, sheep, pig...). Anything else falls back to LLAMA. A hostile mob vanishes at once on a
  # peaceful world: there it is replaced by LLAMA (a warning is logged). The pinata never explodes, shoots or changes
  # blocks, whatever the mob.
  mob: LLAMA
  # Hits to break it = hits-base + hits-per-player x players within present-radius of the spawn.
  hits-base: 30
  hits-per-player: 10
  # A player needs this many hits to get the break reward.
  min-hits: 3
  # Roaming area around the spawn, in blocks. Players taking part are chosen by present-radius.
  radius: 8
  scale: 1.5
  # Random abilities: knockback (pushes players away), leap, speed, dodge (quick side dash). One every ability-every (a range such as 6s-12s).
  abilities: [knockback, leap, speed, dodge]
  ability-every: 6s-12s
  # Walking speed multiplier (0.5 to 3.0).
  speed: 1.3
  # A small hop away from the player on every counted hit.
  hit-hop: true
  # What happens when it breaks: both, fireworks (harmless), confetti (candies nobody can pick up) or none.
  break-effect: both
  # Java: colored glow (any chat color name). Bedrock: particles instead (Geyser does not show the glow).
  glow-color: GOLD
  bedrock-particles: HAPPY_VILLAGER
  rewards:
    per-hit:
      - item: GOLD_NUGGET
        chance: 30
    last-hit:
      - item: DIAMOND
        amount: 3
    break:
      - item: EMERALD
        amount: 2

# Drop party (full edition): items rain down around the spawn point. A player who picks one up gets it as a reward
# (written to the database first, voters-only and the delivery box apply). Leftovers vanish at the end.
drop:
  enabled: true
  weight: 10
  spawn: {}
  timeout: 120
  # How long items keep falling (45s, 2m). Players get 5 more seconds to pick up the last ones.
  duration: 45s
  # Items fall at random spots within this radius (blocks) of the spawn point.
  radius: 8
  items-per-second: 4
  # Most items one player can pick up. 0 = no limit. Items above it stay on the ground for the others.
  max-per-player: 0
  # Weighted list: the higher the weight, the more often it falls. Each entry is an item action (item, amount,
  # custom-model-data) with a weight. Use weight, not chance (ignored). The item on the ground is plain (material and
  # amount); the player receives the full item. A player with a full inventory can still pick up: what does not fit
  # goes to the delivery box (/fiesta claim).
  loot:
    - item: GOLD_NUGGET
      amount: 2
      weight: 40
    - item: IRON_INGOT
      weight: 25
    - item: COOKED_BEEF
      amount: 2
      weight: 15
    - item: EMERALD
      weight: 15
    - item: DIAMOND
      weight: 5

# Boss (full edition): a tough mob at the spawn point. Damage is counted per player (a projectile counts for the shooter,
# a tamed pet for its owner; TNT and other damage not caused by a player is cancelled). When it dies, ranks and
# participation are rewarded. If nobody kills it before the end it leaves: everyone who hit it gets participation.
# The boss never breaks blocks and never drops anything; neither do its minions or their projectiles (no fire, no
# explosion damage to blocks). Its minions are removed at the end.
boss:
  enabled: true
  weight: 10
  spawn: {}
  # The boss leaves after this long, 3 seconds before the engine timeout. Not beaten: EVERY player who hit it gets
  # participation (no minimum, no rank). The same happens if it dies without a player killing it (/kill, void) or its
  # chunk unloads because everyone left.
  timeout: 5m
  # Any living mob. Default RAVAGER; use IRON_GOLEM if it does not render well for Bedrock players. On a peaceful
  # world a hostile boss becomes an IRON_GOLEM and hostile minions are left out (a warning is logged): hostile mobs
  # vanish there at once.
  mob: RAVAGER
  # Optional MiniMessage name; empty uses the language file.
  name: ""
  # Health = health-base + health-per-player x players within present-radius of the spawn.
  # Minecraft caps a mob at 1024 health by default (spigot.yml attribute.maxHealth.max); above it the boss gets the cap
  # and a warning is logged.
  health-base: 200
  health-per-player: 100
  # Beaten boss: players who dealt less than this % of its health get nothing (no rank, no participation).
  min-damage-percent: 5
  # At these % of health: minions appear, players around are pushed back and the boss speeds up. Each fires once.
  phases: [50, 25]
  minions: 3
  minion-mob: ZOMBIE
  # The boss stays within this radius of the spawn (blocks); it is teleported back to the center if it leaves.
  radius: 16
  # Players who die within the radius during the event keep their inventory and experience.
  keep-inventory: true
  # Beaten boss, only among players above min-damage-percent: rank-1 the first, top-3 the first three, participation
  # all of them. Boss not beaten: participation for everyone who hit it. A player who left gets them on return.
  rewards:
    rank-1:
      - item: DIAMOND
        amount: 5
    top-3:
      - item: EMERALD
        amount: 3
    participation:
      - item: GOLD_INGOT
        amount: 3

# The treasure hunt hides treasure blocks at the spots of spots.yml (no spawn point). Add spots with /vf hunt add while
# looking at a block (a block without content: not a chest or a sign), /vf hunt list, /vf hunt remove. Each hunt hides
# `treasures` of them (all if there are fewer), and puts the original blocks back at the end.
hunt:
  enabled: true
  weight: 10
  timeout: 10m
  # Treasures hidden per hunt.
  treasures: 5
  # Block placed on a spot: CHEST or PLAYER_HEAD.
  block: CHEST
  # Hints (the hint of a spot still to find, written with /vf hunt add <hint>) are shown at these % of the time.
  hints-at: [0, 50]
  rewards:
    # The first player to click a treasure gets it.
    found:
      - item: DIAMOND
        amount: 2

# The quiz asks `questions` questions drawn from quiz.yml (no spawn point: it is played in the chat, everyone online
# can answer). Java players click an answer in the chat, Bedrock players get a form, and typing the letter (a-d) or the
# answer works too. Only the first answer of a player counts. Keep timeout above questions x (answer-time + 4 s).
quiz:
  enabled: true
  weight: 10
  timeout: 300
  questions: 5
  answer-time: 20s
  rewards:
    # The first player with the right answer, once per question (instead of `correct`).
    first-correct:
      - item: DIAMOND
        amount: 2
    # Every other player with the right answer, once per question.
    correct:
      - item: GOLD_INGOT
        amount: 1
```

Spawn points: stand where the event must start and run `/vf pinata setspawn`, `/vf drop setspawn` or `/vf boss setspawn`.
The command writes `spawn:` in `events.yml` (world and position). Without a spawn point the event does not start and the
admin gets a message: there is no default position. A missing world, an unloaded world or a solid block at the spawn
point also stop the start, with a clear message.

## quiz.yml (full edition)

```yaml
# Questions of the quiz event (full edition). One list per language under questions:, each entry has
#   text:    the question (plain text, no MiniMessage)
#   choices: 3 or 4 answers (plain text)
#   answer:  the number of the right choice (1 is the first)
# Question n of a language is the translation of question n of the others, in the same order: the quiz draws
# numbers, and each player reads that question in the language of their game (a language without it falls back to
# the `language` of config.yml, else to en). To add a language, add a list with the same questions in the same order
# (es:, de:...). A question with fewer than 3 or more than 4 choices, or a wrong answer number, is skipped with a warning.
questions:
  en:
    - text: "What is the main material of a diamond pickaxe?"
      choices: ["Iron", "Diamond", "Gold", "Stone"]
      answer: 2
  # ... more questions
  fr:
    # the same questions, in the same order
```

The quiz draws question numbers, and each player reads the question in the language of their game. A question with fewer
than 3 or more than 4 choices, or a wrong answer number, is skipped with a warning.
