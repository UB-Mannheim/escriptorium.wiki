## Cloning an instance of eScriptorium

Here an existing instance is cloned to get a new test instance which can be updated with the latest code.
The test instance starts with the same users and projects as the original instance.

The following commands must be run by `root`.

First make sure that there is enough disk space available for a new database.
Then create a new PostgreSQL database `es_next` from the backup of the original database `escriptorium`.
```
# Check the sizes of all PostgreSQL databases. The largest one might be from eScriptorium.
du -BG -sc /var/lib/postgresql/15/main/base/*

# Now check the available disk space for the new database.
# It must be large enough for the cloned database.
df -BG /var/lib/postgresql/15/main/base

# Create a new PostgreSQL database `es_next` from the backup of the original database `escriptorium`.
# This takes much time (more than an hour for a database with about 52 GiB).
zcat /var/lib/autopostgresqlbackup/daily/escriptorium/escriptorium_2024-10-30_07h36m.Wednesday.sql.gz | sed -e 's/CREATE DATABASE \([^ ]*\)/CREATE DATABASE es_next/g'     -e 's/ALTER DATABASE \([^ ]*\)/ALTER DATABASE es_next/g'     -e 's/\\connect \([^ ]*\)/\\connect es_next/g' | psql -d postgres
```
