# Database

The server owns database migrations. Startup connects through `mysql.ini`, checks `schema_migrations`, applies pending files with `mysql_tquery_file`, and only then loads gameplay data.

The reset baseline is `server/scriptfiles/migrations/0001_core.sql`. It defines players, stats, punishments, worlds, maps, loadouts, world staff, match history and audit logs. It also creates a small public development world so a clean installation can be tested immediately.

After the reset, applied migration files are immutable. Every later schema change receives the next migration number.
