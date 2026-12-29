# 🐙 Key-Value App with Docker Compose

The goal of this project is to see how to run an API and a database together with Docker Compose.

=> It's the same app as my [previous project](https://github.com/AwesomeBoat/Key-value-app-with-data-persistence), but one `compose.yaml` replaces all the shell scripts

**Stack** : Node.js, Express, MongoDB, Docker Compose

## How it works

Everything is in `compose.yaml`:

- **backend** : the Express API, on port 3000
- **db** : the MongoDB database, on port 27017
- **key-value-net** : the network, the backend reaches the database by its service name `db`
- **mongodb-data** : the volume, keeps the data even if the containers are removed

## Setup

Create these two files at the root of the project (they are not on GitHub because they contain the credentials):

`.env.db-key-value`
```sh
KEY_VALUE_DB=key-value-db
KEY_VALUE_USER=your-user
KEY_VALUE_PASSWORD=your-password
```

`.env.db-root-creds`
```sh
MONGODB_INITDB_ROOT_USERNAME=your-root-user
MONGODB_INITDB_ROOT_PASSWORD=your-root-password
```

## Run it

```sh
docker compose up --build --watch
```

=> You should see `Connected to DB`

With `--watch`, each change in `backend/src` is copied into the container and nodemon restarts the API, so there's no need to rebuild.

## API routes

| Method | Route | Body | What it does |
|---|---|---|---|
| GET | `/health` | - | Check that the API is up |
| POST | `/store` | `{"key": "hello", "value": "world"}` | Create a pair |
| GET | `/store/:key` | - | Get a value |
| PUT | `/store/:key` | `{"value": "docker"}` | Update a value |
| DELETE | `/store/:key` | - | Delete a pair |

## Stop it

```sh
docker compose down
```

=> The data is still in the volume. To delete it too, run `docker compose down -v`

## Problem I had

**Problem** : Compose couldn't find the Dockerfile, it was looking in `backend/backend`

**The cause** : The `dockerfile` path starts from the `context`, not from the root of the project

**The solution** :
```yaml
build:
  context: backend
  dockerfile: dockerfile.dev
```
