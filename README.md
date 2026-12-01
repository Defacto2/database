# Defacto2's database

The Defacto2 database houses many thousands of records documenting the history of the PC Scene 
and it is the data powers the famed **[Defacto2](https://defacto2.net)** website.

---

### &copy; Copyright and licensing

This database uses the **Creative Commons Attribution 4.0 International** license.

It enables you to use the content with your projects. 
The license is a liberal implementation of copyright - you are free to use the original content as-is or modify it to your needs.

The only requirement: **You must give credit** to defacto2.net for _each piece_ of content you use. This attribution can be placed on the content itself or in a separate file.

---

### Daily downloads

There are daily exports of the SQL database:

### [DOWNLOAD : defacto2-files.sql](https://defacto2.net/sql/files.sql)

While the download is an SQL file, [PostgreSQL](https://www.postgresql.org) 16+ is recommended for usability.

> [!TIP]
> There is a **RESTful** API available.<br>
> [**defacto2/api**](https://defacto2.net/api).

---

### First time setup

These instructions are for a Linux or macOS environment with a running PostgreSQL application and
assumes the `postgres` username.

1. Download the SQL export file
2. Create a new database in your PostgreSQL server
3. Import the SQL export file into the new database
4. Test the table creation and data

```sh
cd ~

# 1) download the latest SQL file
curl https://defacto2.net/sql/files.sql --output files.sql

# 2) create the database
createdb --username=postgres defacto2_ps

# 3) import the table and the data
psql --username=postgres --dbname=defacto2_ps --file=files.sql
```

To test the table creation and data.

```sh
psql --username=postgres --dbname='defacto2_ps' --command='SELECT COUNT(*) FROM files;'
```

```sql
 count 
-------
  50000
(1 row)
```
> [!TIP]
> The count result will depend on the latest export which will not be 50000 exactly.

---

### Update records with the latest data

Download and import the latest SQL file.

```sh
cd ~
curl https://defacto2.net/sql/files.sql --output files.sql
psql --username=postgres --dbname=defacto2_ps --file=files.sql
```

---

### Update a Docker container with the latest data

These instructions are for a Linux or macOS environment with a running a Docker [PostgreSQL container](https://hub.docker.com/_/postgres) with the following assumptions:

- Container name: `pgdb` 
- Database name: `defacto2_ps`
- Database username: `postgres`

```sh
cd ~

# download the SQL file
curl https://defacto2.net/sql/files.sql --output files.sql

# copy the SQL file into the container
docker cp files.sql pgdb:/tmp/files.sql

# restore the data
docker exec pgdb psql --username=postgres --dbname=defacto2_ps --file=/tmp/files.sql

# cleanup
docker exec pgdb rm /tmp/files.sql
```

To test the data import.

```sh
docker exec -it pgdb psql --username=postgres --dbname='defacto2_ps' --command='SELECT COUNT(*) FROM files;'
```

```sql
 count
-------
  50000
(1 row)
```
