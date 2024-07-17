What does contributing mean?

## Running Shape Docs locally

After creating the .env.local file and setting the environment variables as descrbied in the [[Setting Environment Variables|Setting Environment Variables]] article, you may follow the steps outlined in this section to run Shape Docs locally.

### Install prerequisites

Shape Docs persists long-term data in PostgreSQL and caches data in Redis. Therefore you need both PostgreSQL and Redis isntalled in order to run Shape Docs.

#### Install and Setup PostgreSQL

PostgreSQL can be installed with [Homebrew](https://brew.sh):

```bash
brew install postgresql
```

Alternatively, you may download PostgreSQL from [postgresql.org](https://www.postgresql.org/download/). If you prefer to use a graphical interface for managing your database, you may install [Postgres.app](https://postgresapp.com/downloads.html).

With PostgreSQL installed, you need to create a database. Do this by running the following command in your Terminal.

```bash
createdb shape-docs
```

Make sure to replace `shape-docs` with the database name specified in the `POSTGRESQL_DB` environment variable.

By default, PostgreSQL will create databases under the current user and with an empty database. You can find your username by running the following in the terminal.

```bash
whoami
```

The output of the command should be assigned to the `POSTGRESQL_USER` environment variable while `POSTGRESQL_PASSWORD` should be left empty.

Next, connect to the database by running the following command:

```bash
psql shape-docs
```

Make sure to replace `shape-docs` with the database name specified in the `POSTGRESQL_DB` environment variable. Create the tables in the database by running the queries in [create-tables.sql](https://github.com/shapehq/shape-docs/blob/develop/create-tables.sql).

```bash
\i create-tables.sql
```

Verify that the tables have been created using the following command.

```bash
\dt
```

#### Install Redis

Redis can be installed with [Homebrew](https://brew.sh):

```bash
brew install redis
```

Alternatively, you may download Redis from [redis.io](https://redis.io/docs/latest/get-started/).

If you have installed Redis using Homebrew, you may start the server by running the following command.

```bash
brew services start redis
```

Alternatively, you may run the Redis server in the current session using the following command:

```bash
redis-server
```

Ping the Redis server to verify that it is running:

```bash
redis-cli ping
```

The Redis server may be stopped at any time by running:

```bash
brew services stop redis
```

If you have started the server by invoking `redis-server`, you can stop it with `CTRL+C`.

### Install npm dependencies

With the prerequisites installed, you can proceed to install the Node dependencies using:

```bash
npm install
```

### Run the app

Finally, you may run Shape Docs locally with:

```bash
npm run dev
```

Shape Docs should now be reachable on [http://localhost:3000](http://localhost:3000) 🚀

## Getting changes into the codebase