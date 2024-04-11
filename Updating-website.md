This outlines the steps required to update the website for each release.

## Step 1: Transferring the database

On Watson, run the command below. Then copy it across to the database server.

```shell
pg_dump -U gtdb --data-only --format=tar --no-owner --no-acl --no-privileges --dbname=gtdb_pierre_r220 --file "/tmp/gtdb_r220.tar"
```

On the database server, restore the release into a new database:

docker exec -it gtdb-postgres pg_restore -U postgres --data-only --format=tar --dbname=fastani --no-acl --no-privileges --no-owner --file "/backup/genomes_20240228.tar"

## Step 2: Creating the website database

To do this, dump the previous release website database, then restore it as follows:

```shell
docker exec -it gtdb-postgres pg_dump -U postgres --dbname=gtdb_r214_web --no-acl --no-privileges --no-owner --file="/backup/gtdb_r214_web.sql"

docker exec -it gtdb-postgres psql -U postgres gtdb_r220_web -f /backup/gtdb_r214_web.sql
```