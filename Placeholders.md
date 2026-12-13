# Placeholders (full edition)

Needs PlaceholderAPI. The values are read from a cache refreshed in the background every few seconds, so a placeholder
never waits for the database and never throws: while nothing is read yet, it gives a stable fallback (counter 0).

| Placeholder | Value |
|---|---|
| `%votefiesta_count%` | votes since the last party |
| `%votefiesta_goal%` | votes needed for the next party |
| `%votefiesta_remaining%` | votes left (`goal - count`, never below 0) |
| `%votefiesta_event%` | name of the event of the running party, empty if none (in the language of the player) |
| `%votefiesta_votes%` | votes of the player |
| `%votefiesta_next_<site>%` | seconds before the player can vote again on that site, 0 when they can. `<site>` is the `name` of the site in `config.yml`, lower case, spaces as `_` |

Example, in a scoreboard or a hologram:

```
Vote party: %votefiesta_count%/%votefiesta_goal%
Next vote on Example Vote in %votefiesta_next_example_vote% s
```
