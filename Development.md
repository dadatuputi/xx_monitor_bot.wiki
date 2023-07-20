### Development Requirements

If you want to change the code and test it outside docker, install:

* `nodejs`
* `npm`


# Running Locally (non-Docker)

Start `mongodb`:

```bash
docker compose -f docker-compose.mongo.yml up
```

Run the bot:

```bash
npm run dev
```

# Running in Docker

Be in directory with dev branch checked out. Pull latest from git:

```bash
git pull origin <branch name>
```

Build image: 

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml build --no-cache
```

Start containers:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

View logs of bot:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml logs --follow --timestamps bot
```

