# Matches

A Clan Wars match is driven by an explicit state machine rather than scattered kill/death callbacks.

## Starting

Players enter a world, select Alpha or Bravo and use `/ready`. The server starts only when both teams have at least one player and every active-team player is ready. Participant records are written before gameplay begins.

## Rounds

Each round starts with a countdown and respawns/freezes all participants at their configured team spawn. During `LIVE`, a valid enemy kill awards one point to the killer's team. The first team to the world's `points_to_win` wins that round. The first team to `rounds_to_win` wins the match.

Kills, deaths, round results and the final winner are persisted asynchronously. Aggregate player statistics use atomic SQL increments/updates.

## Reconnect behavior

Disconnecting during a match does not erase membership. When the same account authenticates again while that exact runtime match still exists, the server restores the player to the original world/team and reloads match kills/deaths.

## Restart behavior

A server process restart cannot safely resume timers and in-memory state. Any database match left in `countdown`, `live` or `round_end` is therefore marked `cancelled` during startup before worlds become available.
