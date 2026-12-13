# Bedrock

VoteFiesta runs the same events for Java players and for Bedrock players (Geyser). Bedrock players are detected by
Floodgate, or by Geyser on the same server. Forms need Floodgate or Geyser on the server; without them everyone gets
the chat.

## What changes for a Bedrock player

| Where | Java | Bedrock |
|---|---|---|
| Pinata | colored glow (`glow-color`) | particles (`bedrock-particles`): Geyser does not show the glow |
| Pinata size | `scale: 1.5` | `scale: 1.5` too: seen and hit by finger on a phone (tested on Android) |
| Quiz | click the answer in the chat | a form with one button per answer, so a phone is as fast as a PC. The answer time is written in the form title |
| `/vote` (full) | clickable lines in the chat | a form with one button per site, showing the address to type |
| Join button (full, network) | clickable text in the chat | a form with a "Join" button, because chat links are not clickable on Bedrock |
| Boss, drop party, treasure hunt | the same | the same, nothing to learn |

Typing the letter (a-d) or the text of an answer works in the quiz on both.

## /vote shows the address as text

A Bedrock form cannot open the browser. Tested on a phone (Android, Geyser):
- a form button closes the form and opens nothing;
- a Java `open_url` dialog converted by Geyser shows a warning about links, then nothing;
- the button cannot copy the address (no access to the clipboard);
- on a phone, leaving for the browser disconnects from the server.

So `/vote` keeps the address in text, to read and type elsewhere. Short addresses help: use short `url:` values in `sites`.

## Hits and latency

Hits are limited to 1 counted hit per player every 250 ms (4 per second). The latency of a Bedrock player through Geyser
(more than 200 ms) costs nothing: VoteFiesta counts hits, not combos.

## Votes for Bedrock players

A voting site sends a name, not an UUID. VoteFiesta looks for the player, in this order:
1. an online player of that exact name, case ignored;
2. the same with the Floodgate prefix added (read from Floodgate, `.` by default), then with the prefix removed: many
   sites refuse the dot;
3. a player known to the database or the server, with the same variants;
4. else the vote waits by name and is given to the first player who joins with a matching name.

A name received with the prefix (`.Steve`) goes first to the Bedrock player of that name; the version without the prefix
only comes after. A player with a linked Floodgate account (Java and Bedrock) gets the vote on the UUID of the Java
account, whatever the name received. If two players match (`Steve` on Java and `.Steve` on Bedrock, with no prefix in the
vote), the vote goes to the exact name received and the doubt is written in `logs/votefiesta.log`.

Voting sites accept letters, digits, `_` and `.` in names (16 at most): keep the Floodgate `username-prefix` as `.` (or
another prefix made of these characters) and `replace-spaces: true` in the Floodgate config, so that Bedrock names can vote.

## Tested

A real Android phone through Geyser (`nethernet`) on Paper 1.21.11: pinata (hit by finger, break effect, rewards),
drop party, boss, treasure hunt (5 chests, 5 rewards), quiz form, `/vote`. Java and Bedrock bots on Paper 1.21.11 (265 checks), Bedrock bots on Paper 26.3 (228)
and Folia 26.3 (203): 0 failure. Not tested: a real Java client on a PC (Java is tested with bots).
