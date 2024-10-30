## Cloning an instance of eScriptorium

Here an existing instance is cloned to get a new test instance which can be updated with the latest code.
The test instance starts with the same users and projects as the original instance.

The following commands must be run by `root`:
```
# Create a new PostgreSQL database `es_next` from the backup of the original database `escriptorium`.
zcat /var/lib/autopostgresqlbackup/daily/escriptorium/escriptorium_2024-10-30_07h36m.Wednesday.sql.gz | sed -e 's/CREATE DATABASE \([^ ]*\)/CREATE DATABASE es_next/g'     -e 's/ALTER DATABASE \([^ ]*\)/ALTER DATABASE es_next/g'     -e 's/\\connect \([^ ]*\)/\\connect es_next/g' | psql -d postgres
```
