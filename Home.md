## Prerequirements

- **Docker**  
- **make tool**  
- **setup `.env` file**

---

## Prepare `.env`

Create a file `.env`:

```bash
touch .env
```

---

## Run Databases

To start the databases, run:

```bash
docker-compose -f docker-compose.dbs.yaml up   
```

---

## Restore Database from Backup

To restore the database from a backup file, run the following script:

```bash
bash scripts/psql_restore.sh 2024-09-20.dump.sql
```

---

## Run API and Web

Finally, to run the API and frontend, use:

```bash
docker-compose -f docker-compose.yaml up  
```

---

