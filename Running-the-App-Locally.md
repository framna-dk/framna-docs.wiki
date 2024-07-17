### Connecting the Web App to PostgreSQL

After setting the `.env` file with the proper keys and installing the project dependencies, follow these steps to connect your web app to PostgreSQL:

1. **Install PostgreSQL**  
   Use `brew install postgresql` or download it [here](https://www.postgresql.org/download/).

   > _If you prefer to use a database management interface, you can install [postgres.app](https://postgresapp.com/downloads.html)._

2. **Install Redis**  
   Use `brew install redis` or download it [here](https://redis.io/docs/latest/get-started/).

3. **Create the Database**  
   Create the database **db** owned by **dbuser** (refer to `POSTGRESQL_DB` & `POSTGRESQL_USER` keys in the `.env` file).

4. **Create Tables**  
   Use the file `./create-tables.sql` to create the tables by running:
   ```
   psql -h localhost -U dbuser -d db -f path/to/create-tables.sql
   ```

   _To verify the created tables, run:_
   ```
   psql -h localhost -U dbuser -d db
   ```
   _And once connected, list the tables with_

   ```
   \dt
   ```

5. **Start the Redis server**
   Start the Redis server with:
   ```
   brew services start redis
   ```
   Verify that Redis is running
   ```
   redis-cli ping
   ```
   If Redis is running, it should return `PONG`.

6. **Run the solution**
   Finally, run the solution with:
   ```
   npm run dev
   ```
