# Contributing

This repository holds the Docker Compose stack and its documentation. The
builder and the publisher are developed in
[webstudio-fork](https://github.com/webstudio-community/webstudio-fork/blob/develop/CONTRIBUTING.md).
Issues for both repositories live
[here](https://github.com/webstudio-community/webstudio-self-host/issues).

## Before you start

Open an issue or comment on an existing one before a feature or a large change,
so that we agree on the approach first. Typos and fixes of a few lines don't
need an issue.

## Make the change

- Branch from `main`.
- Keep `docker-compose.yml` and `docker-compose.coolify.yml` in step.
- Document every new variable in `.env.example` and in the README.
- Never commit a secret or a real domain.

Check the files before pushing:

```bash
docker compose --env-file .env.example config -q
.github/scripts/check-images.sh
```

## Open the pull request

- Target `main`.
- Title: `type(scope): summary`, for example `fix(nginx): raise the upload limit`.
- Fill in the template and link the issue.

CI runs on its own; your first PR waits for a maintainer to start it. A comment
lists anything missing from the description. It never blocks the PR.
