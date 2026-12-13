# Reward examples

Every reward list of VoteFiesta (`pinata.rewards`, `boss.rewards`, `drop.loot`, `hunt.rewards`, `quiz.rewards` in
`events.yml`, and `vote-rewards` in `config.yml`) uses the same actions. Each entry is one action. `{player}` is the
name of the winner, `{uuid}` their UUID. A command runs in the console.

| Action | Example |
|---|---|
| `command` | `- command: give {player} diamond 1` |
| `item` | `- item: DIAMOND` with optional `amount`, `name` (a key of `lang/`, see below), `custom-model-data` |
| `message` | `- message: votes.thanks` (a key of `lang/`) |
| `chance` | on any action: `chance: 25` means 25 % |

An item that does not fit in the inventory goes to the delivery box (`/fiesta claim`), never on the ground. Every reward is
written to the database before it is given and given once.

## OmniCrates keys

The command that gives a key in OmniCrates is `oc key give <player> <key> <n> [virtual|physical]`. Use `virtual` keys for
rewards that can be paid to a player who has just left.

```yaml
pinata:
  rewards:
    last-hit:
      - command: oc key give {player} vote 1 virtual
    break:
      - command: oc key give {player} rare 1 virtual
        chance: 20
      - item: EMERALD
        amount: 2

vote-rewards:           # in config.yml, every vote
  default:
    - message: votes.thanks
    - command: oc key give {player} vote 1 virtual
```

The key `vote` is in the three example crates of OmniCrates. Both plugins are optional and independent: a key reward is
just a console command.

## LuckPerms

A temporary rank, a permission, a group for a day:

```yaml
boss:
  rewards:
    rank-1:
      - command: lp user {player} parent addtemp vip 1d
      - item: DIAMOND
        amount: 5
    participation:
      - command: lp user {player} permission settemp essentials.fly true 1h
        chance: 10
```

## Vault money, by command

VoteFiesta has no money API on purpose: use the command of your economy plugin.

```yaml
quiz:
  rewards:
    first-correct:
      - command: eco give {player} 500
    correct:
      - command: eco give {player} 50
```

## Mixed examples

```yaml
hunt:
  rewards:
    found:
      - message: votes.thanks
      - item: DIAMOND
        amount: 2
      - command: say {player} found a treasure
        chance: 25
```

## Items with a name

The `name` of an item is a key of the files in `lang/`, so that each player reads it in their language. Write the name in
`lang/en.yml` (and `fr.yml`), under a key of your choice, in MiniMessage:

```yaml
# lang/en.yml
items:
  party-blade: "<aqua>Party Blade"
```

```yaml
# events.yml
drop:
  loot:
    - item: GOLD_NUGGET
      amount: 2
      weight: 40
    - item: DIAMOND_SWORD
      name: items.party-blade
      weight: 1
```

In `drop.loot` use `weight`, not `chance`. The item on the ground is plain (material and amount); the player receives the
full item, with its name.

## Vote rewards per site

```yaml
vote-rewards:
  default:
    - message: votes.thanks
    - command: give {player} diamond 1
  MinecraftServers.org:       # the service name the site sends, case ignored
    - message: votes.thanks
    - command: give {player} diamond 2
```

A site with its own list gives those rewards instead of `default`. A player who is offline gets them at the next join, on any
server. Not used with `votes.source: votingplugin`.
