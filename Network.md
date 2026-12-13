# Network (full edition)

A network of servers shares one counter, one list of parties, the votes waiting for offline players and the delivery
box, in one MySQL or MariaDB database. No Redis, no plugin on the proxy.

## Setup

On every server of the network, in `config.yml`:

```yaml
storage:
  type: mysql
  mysql:
    host: db.example.com
    port: 3306
    database: votefiesta
    user: votefiesta
    password: "a-strong-password"

server-id: lobby          # the name of THIS server in your proxy (Velocity or BungeeCord)
event-servers: [lobby, survival]   # servers that play the event, in order of priority
event-mode: one
```

1. Create a database of its own and a user that can read and write it. VoteFiesta creates its tables (`counter`,
   `parties`, `votes`, ...: no prefix, so do not share the database with another plugin) and migrates them by itself.
2. Use the same database on every server.
3. `server-id` must be the name of the server in the proxy: it is the name used to send players (`/fiesta join`).
   Restart to change it. Two servers must not share an id.
4. `event-servers` is written in the config of each server. Empty: this server only (single server behavior).

## event-mode

| Mode | What happens |
|---|---|
| `one` (default) | one server plays: the first of `event-servers` that is online. The list is an order of priority. Everyone meets in the same place |
| `all` | every online server of the list plays its own event |

A server is online when it wrote its sign of life in the database less than 10 s ago (it writes every 2 s). No server
of the list online: the party waits, and says so. A party of a server that has been silent for 30 s is closed by another
server. If the silent server was only cut from the database, it pays nothing more for that party and stops its event as
soon as it sees the database again.

On the servers that do not play, players get the announcement in the chat and in a title, then use `/fiesta join` (or
the "Join" button of the form on Bedrock) to be sent to the server that plays. The proxy command is not needed: the plugin
sends the player with the `Connect` message of the `BungeeCord` channel, which Velocity accepts too. Players need
`votefiesta.use`.

Rewards of a party are counted per player over the whole network. In mode `all`, a player who won something on server A
and goes to B wins nothing more there for the same party.

## Votes on a network

The same vote often reaches every server: NuVotifier on the proxy sends it to all of them, VotingPlugin has a proxy mode,
and some sites send a vote again when they got no answer. A vote has a key (site, name in lower case, time sent by the
site) with a unique index in the database: only the server whose insert succeeds counts it and prepares its reward.
A vote without a time gets a key rounded to the minute. You can send the votes to one server or to all of them.

The database is read every 2 s by every server, so a party started on A shows on B within seconds.

## Tested

- 200 votes sent at the same time to two servers on the same MariaDB, goal 100: exactly 2 parties, a correct counter.
- The same vote delivered to two servers, then replayed one hour later: counted once, paid once.
- Mode `one`, first server frozen in the middle of a pinata: the second takes the party over after 30.8 s.
- Mode `all`: a player who wins on A then joins B wins nothing more there.
