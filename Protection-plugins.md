# Protection plugins

A hit or a click that another plugin cancels does not count. The console says so once per party; for the pinata and the
treasure hunt it names the WorldGuard flag to allow. VoteFiesta never changes the protection of your regions: you allow the event where it takes place.

## WorldGuard

Tested with WorldGuard 7.0.17 on Paper 1.21.11, with a region on the pinata and on the treasure hunt spots.

| Flag | Event | Needed when |
|---|---|---|
| `damage-animals` | pinata | always, in the region where the pinata walks. The pinata is a non-hostile mob (llama by default) |
| `chest-access` | treasure hunt | `block: CHEST` in `events.yml`: the player opens the chest |
| `interact` | treasure hunt | `block: PLAYER_HEAD`: only if another plugin cancels the click (see below) |

Example, for a region named `spawn`:

```
/rg flag spawn damage-animals allow
/rg flag spawn chest-access allow
```

What was tested:
- Without the flag, no hit and no click is counted, and the console gives one warning that names `damage-animals` or
  `chest-access`.
- With `damage-animals allow` (14 hits) and `chest-access allow`, the event plays.
- On a head (`block: PLAYER_HEAD`), WorldGuard does not block the click with bare hands, even with `interact deny`: no
  warning, the treasure is won. The `interact` flag is only useful if another plugin cancels the click.

The boss and the drop party have no flag of their own in this page: they were not tested under a region. If a region
cancels the damage of players to mobs, or the pick-up of items, allow it there.

## Other plugins

Any plugin that cancels the hit event or the click event of the player has the same effect as WorldGuard. The console warning
for the pinata and the treasure hunt says so and names the WorldGuard flag.

## Peaceful worlds

A hostile mob vanishes at once in a peaceful world. There, a hostile pinata is replaced by a llama, a hostile boss by an
iron golem without minions, and a warning is written in the console. The mobs stay alive (tested: 4 to 5 s after the start).
