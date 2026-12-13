# Installation

## Requirements

- Paper or Folia 1.21.4 to 26.x, Java 21 or newer.
- Optional: Floodgate (Bedrock forms and the identity of Bedrock voters), PlaceholderAPI (full), VotingPlugin,
  NuVotifier or an equivalent (full), WorldGuard.
- Nothing else is required: VoteFiesta starts without any of them.

## Install

1. Put `votefiesta-1.0.0.jar` (full edition) or `votefiesta-free-1.0.0.jar` (free edition) in `plugins/`. Use only one of
   the two.
2. Start the server. `plugins/VoteFiesta/` is created with `config.yml`, `events.yml`, `quiz.yml` and `lang/`.
3. Stand where the pinata must start and run `/vf pinata setspawn`. The pinata does not start without a spawn point:
   there is no default position. Do the same for `/vf drop setspawn` and `/vf boss setspawn` (full edition). The treasure
   hunt uses spots, see below.
4. Run `/vf start pinata`. After the countdown (60 s by default) the pinata appears and players can hit it.

To test faster, set `countdown: 5` in `config.yml` and run `/vf reload`.

## Free edition

`/vf start` starts the pinata. To use it as a vote party, add `vf start pinata` as a console command in the vote party
rewards of VotingPlugin (see [Vote sources](Vote-sources)), or in any plugin that runs console commands on a schedule.
The other events and the vote counter are part of the full edition: a `/vf start boss` answers with a line pointing to it.

## Full edition: a first vote party

1. Set the spawn points of the events you keep (the others can be disabled with `enabled: false` in `events.yml`).
2. For the treasure hunt, look at a block and run `/vf hunt add [hint]` for each spot (a hunt hides `treasures` of them,
   5 by default, all if there are fewer). `/vf hunt list` and `/vf hunt remove` manage the spots.
3. Choose the goal in `config.yml` (`goal: 100`) and list your voting sites in `sites`.
4. Choose where the votes come from: see [Vote sources](Vote-sources). With nothing installed, the built-in Votifier
   receiver listens on port 8192.
5. Try it: `/vf setcount 99`, then `/vf addvote <player>`. The 100th vote starts a party.

## Updates

New versions of the full edition are uploaded to the Payhip product. The plugin checks GitHub once at startup and says
in the console when a version is newer (`update-check: false` switches it off). The database schema migrates by itself.

## Uninstall

Remove the jar. The events leave no block and no entity in the world: marked entities are removed at each start, and the
blocks of the treasure hunt are put back at the end or at the next start.
