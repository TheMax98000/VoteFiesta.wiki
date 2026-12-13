# Vote sources (full edition)

`votes.source` in `config.yml` chooses where votes come from:

| Value | Votes come from |
|---|---|
| `auto` (default) | `votingplugin` if VotingPlugin is installed, else `votifier-event` if a Votifier plugin is installed, else `builtin` |
| `builtin` | the Votifier receiver of VoteFiesta |
| `votifier-event` | the vote event of NuVotifier, VotifierPlus or azuvotifier (they share the same event) |
| `votingplugin` | the vote event of VotingPlugin (after it has handled the vote) |

Whatever the source, a vote adds 1 to the counter, pays the reward of each vote (`vote-rewards`, except with
`votingplugin`), and is counted once on the whole network. A vote received during an event counts for the next party.

## Built-in receiver (Votifier v1 and v2)

Nothing else to install.

1. Set `votes.source: builtin` (or keep `auto` with no Votifier plugin installed).
2. The receiver listens on `votifier.host` and `votifier.port` (`0.0.0.0` and `8192`). Restart to change them. Open the
   port in your firewall, only for the voting sites you use.
3. At the first start it creates `plugins/VoteFiesta/rsa/public.key` and `private.key`, in the NuVotifier format.
   - Votifier v1 (RSA): give `public.key` to the voting sites that ask for a public key.
   - Votifier v2 (token): write one token per site in `votifier.tokens`, with the service name the site sends:

     ```yaml
     votifier:
       tokens:
         default: "a-long-random-token"
         MinecraftServers.org: "another-long-random-token"
     ```

     `default` signs the sites that have no token of their own. `/vf reload` reads the tokens again. With no token, v2
     votes are refused.
4. Add the sites in `sites` (name, address, hours between two votes). See below for the `service` name.

The receiver runs on its own thread and never touches the game thread. A wrong key or a wrong token is refused.

### Moving from NuVotifier

Copy `public.key` and `private.key` from `plugins/Votifier/rsa/` to `plugins/VoteFiesta/rsa/`, and the tokens from the
`tokens:` of NuVotifier's `config.yml` to `votifier.tokens`. Nothing changes on the voting sites. Do not run both on
the same port: stop NuVotifier, or change `votifier.port`.

### The service name of a site

Each site sends a service name with its votes, often a domain such as `minecraftservers.org`. It is used for the tokens
and for `/vote` (time before the next vote on that site). To see it, vote once: the console shows the service of the
first vote of each site after a start, and `plugins/VoteFiesta/logs/votefiesta.log` notes it for every vote. Put it in
`service:` of the site if it differs from `name:`. Casing is ignored.

## NuVotifier, VotifierPlus, azuvotifier

Install the Votifier plugin as usual, keep `votes.source: auto` (or `votifier-event`). VoteFiesta listens to its vote
event and adds the vote. On a network, a Votifier plugin on the proxy that sends the vote to all servers, or to one, both
work: the vote is counted once.

## VotingPlugin: two recipes

VotingPlugin is free and well maintained. Use it for what it does best, the rewards of each vote, and let VoteFiesta run
the party.

### Recipe 1: VotingPlugin counts, VoteFiesta plays (free and full)

VotingPlugin keeps its vote party. Its vote party reward only runs a console command that starts the event:

```
vf start pinata
```

Write that command in the rewards of VotingPlugin's vote party, in its own config (see the VotingPlugin wiki). The free
edition is enough here. With the full edition, `vf start` without an event follows `selection` of `config.yml`: all
events are possible.

### Recipe 2: VoteFiesta counts, VotingPlugin gives the vote rewards (full)

1. Keep VotingPlugin for the vote rewards, `/vote` links and everything it gives for each vote.
2. In VotingPlugin, turn off its own vote party, so that two parties do not start.
3. In `config.yml`: `votes.source: votingplugin` (or `auto`, which picks it).
4. Set `goal` and the rewards of the events.

With `votingplugin`, `vote-rewards` is not used: VotingPlugin gives its own rewards. VoteFiesta listens to the event
VotingPlugin sends after it handled the vote, so a vote refused by VotingPlugin is not counted.

Do not choose both: the counter of VoteFiesta and the vote party of VotingPlugin must not both start an event.

## Testing

- `/vf addvote <player> [n]` goes through the same path as a real vote.
- Most voting sites have a "test vote" button. The vote shows in the console and in `logs/votefiesta.log`.
