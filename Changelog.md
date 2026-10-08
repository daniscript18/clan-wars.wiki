# Changelog

This page is the documentation synchronization ledger for server commits. Every server change receives an entry here; evergreen pages are updated alongside it when current behavior changes.

## 2026-10-08

### `fix(ci): restore Windows Pawn compilation`

- Diagnosed the Windows CI failure as the legacy x86 `pawncc.exe` dependency on `MSVCR100.dll` rather than a Pawn source compilation error.
- Added an explicit Visual C++ 2010 SP1 runtime bootstrap/verification to the Windows job.
- Updated checkout to `actions/checkout@v7` to remove the deprecated Node.js 20 action runtime warning.
- Pinned CI to `windows-2025` and `ubuntu-24.04` instead of moving `*-latest` aliases.
- Both platform jobs now delete stale `GM.amx` output before compiling and verify that a fresh artifact is generated.


### `fix(matches): restore Pawn 3.10.10 compatibility`

- Tagged the runtime `mState` field with `E_MATCH_STATE`.
- Replaced the reserved `state` function parameter with `matchState`.
- Verified the complete gamemode with the bundled Pawn 3.10.10 compiler and project flags with no errors or project warnings.
- Established `server/` and `wiki/` as the only Git repositories in the workspace.
- Moved compile CI into the standalone server repository and documented the mandatory server-to-wiki workflow.
- Removed the unused legacy `gamemodes/Modules/` tree so the server has one authoritative domain structure.
