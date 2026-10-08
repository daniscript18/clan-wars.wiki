# Architecture

The server is a modular Pawn monolith. `GM.pwn` composes domain modules instead of owning gameplay logic.

- **Core** — boot, MySQL, migrations, dialogs and utilities.
- **Players/Auth** — session-safe identity and bcrypt authentication.
- **Worlds** — cached world configuration, team selection, spawns and weapon presets.
- **Admin** — permissions and punishments.
- **Commands** — thin input adapters.
- **Matches** — explicit ready/countdown/live/round-end state machine with persistent participants and rounds.

Runtime slots and database IDs are deliberately separate. Async callbacks that can outlive a player connection are guarded by a session generation.

## Match state typing

Match runtime state is stored with the `E_MATCH_STATE` Pawn tag. State helpers accept the same tagged type rather than untyped integers. This prevents accidental state/value mixing and keeps Pawn 3.10.10 compilation warning-free.

Match timers use a per-world serial/generation token. A callback from an older generation returns without mutating a newer match.

## Match engine

Players choose a team and toggle `/ready`. Once every player on both active teams is ready, the server creates a persistent match, freezes participants for countdown, starts the round and awards one point per valid enemy kill. A team wins the round at the world `points_to_win` threshold and wins the match at `rounds_to_win`.

Disconnects are recorded in `match_players`. Re-authenticating during the same running match restores the original team and per-match counters. On server startup, unfinished matches from an older process are cancelled before worlds load.
