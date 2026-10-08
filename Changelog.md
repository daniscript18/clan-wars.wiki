# Changelog

This page is the documentation synchronization ledger for server commits. Every server change receives an entry here; evergreen pages are updated alongside it when current behavior changes.

## 2026-10-08

### `fix(matches): restore Pawn 3.10.10 compatibility`

- Tagged the runtime `mState` field with `E_MATCH_STATE`.
- Replaced the reserved `state` function parameter with `matchState`.
- Verified the complete gamemode with the bundled Pawn 3.10.10 compiler and project flags with no errors or project warnings.
- Established `server/` and `wiki/` as the only Git repositories in the workspace.
- Moved compile CI into the standalone server repository and documented the mandatory server-to-wiki workflow.
- Removed the unused legacy `gamemodes/Modules/` tree so the server has one authoritative domain structure.
