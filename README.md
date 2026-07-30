# creator-outreach-agent

creator marketing agent for tiktok shop brands. matches creators, drafts outreach, human-approves before send. django + celery, agent loop from scratch.

## run it

you need docker. nothing else.

```bash
git clone https://github.com/crackedresearcher/creator-outreach-agent
cd creator-outreach-agent
docker compose up --build
```

app runs on http://localhost:8000

first boot builds the image, pulls postgres and redis, and runs migrations. takes a couple of minutes. after that `docker compose up` is enough.

to use the agent you need an anthropic api key:

```bash
cp .env.example .env
# put your key in ANTHROPIC_API_KEY, then restart
docker compose up
```

## what's running

| service | what it is |
| --- | --- |
| web | django on :8000 |
| worker | celery worker |
| db | postgres 17 |
| redis | celery broker |

code is mounted into the container, so edits reload without a rebuild.

## commands

```bash
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser

docker compose logs -f web
docker compose down        # stop
docker compose down -v     # stop and wipe the database
```

## without docker

runs on sqlite when postgres isn't configured, so this works too:

```bash
uv sync
uv run python manage.py migrate
uv run python manage.py runserver
```

celery needs redis running locally for this path.
