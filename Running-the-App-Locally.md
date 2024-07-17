After setting the `.env` file with the proper keys and installing the project dependencies, you should now connect the web app to PostgreSQL.

1. Install PostgreSQL using `brew install postgresql` or download it [here](https://www.postgresql.org/download/).

> _If you prefer to use a database management interface, you can install [postgres.app](https://postgresapp.com/downloads.html)._

2. Install Redis using `brew install redis` or download it [here](https://redis.io/docs/latest/get-started/).

3. Create the database **db** owned by **dbuser** (refer to POSTGRESQL_DB & POSTGRESQL_USER keys in the `.env` file)

4. Use the file `./create-tables.sql` to create the tables by running 

```
psql -h localhost -U dbuser -d db -f path/to/create-tables.sql
```

_If you want to verify the created tables, run_
```
psql -h localhost -U dbuser -d db
```
_And once connected, list the tables with_

```
\dt
```

5. Start the Redis server
```
brew services start redis
```
Verify that Redis is running
```
redis-cli ping
```
If Redis is running, it should return `PONG`.

6. Run the solution
```
npm run dev```
