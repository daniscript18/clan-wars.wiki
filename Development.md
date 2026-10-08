# Development

## Repository layout

The local workspace contains exactly two Git repositories:

- `server/` — Pawn source, runtime files, compiler, migrations and CI.
- `wiki/` — this documentation repository.

`include-plugins-source/` is local upstream reference material and intentionally contains no nested Git repositories. The workspace root itself is not a repository.

## Dependency research

Use the bundled upstream source and wikis in `include-plugins-source/` when working with plugins/includes. Prefer those references over guessing signatures, callbacks or lifecycle behavior.

## Compile gate

Every server change must compile the full `gamemodes/GM.pwn` with Pawn 3.10.10 and the project flags before handoff. The repository includes Windows and Linux compilers under `server/compiler/`, and CI executes equivalent compile checks on both platforms.

Project warnings are treated as defects. Third-party include warnings may only be accepted when their origin/reason is documented.

## Documentation gate

Every server change must also change this wiki in the same task:

1. Add a concise entry to [Changelog](Changelog.md).
2. Update every affected evergreen page.
3. Verify documented commands, paths, SQL names and states against source.

This applies even to internal fixes: `Changelog.md` records the implementation change while evergreen pages are edited when their current-state documentation changes.

## Local-only agent files

`server/.ai`, `server/AGENTS.md`, `wiki/.ai` and `wiki/AGENTS.md` contain local agent instructions. They are deliberately ignored by their respective repositories.

## Git hygiene

Do not commit `mysql.ini`, runtime logs, crash dumps, generated `.amx` files, `.ai/` or `AGENTS.md`. Check `git status` independently in `server/` and `wiki/` rather than from the workspace root.
