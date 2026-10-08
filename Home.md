# Clan Wars

Clan Wars is a team-combat server where independent worlds can define their own teams, maps, loadouts and match rules. The project is being rebuilt from a clean baseline so gameplay features can grow without inheriting the coupling and database assumptions of the previous implementation.

The reset establishes account authentication, worlds, team selection, moderation primitives, automatic migrations and a normalized match-history schema. The match engine now provides ready checks, countdowns, point-based rounds, persistent results and reconnect restoration. World-management tools are the next major domain to rebuild.

See [Architecture](Architecture.md), [Matches](Matches.md), [Database](Database.md), [Development](Development.md), [Dependencies](Dependencies.md), [Commands](Commands.md) and [Changelog](Changelog.md).
