# Week 2: Docker and Bash Orchestration

## What I did
- Wrote `start.sh`: creates the network and volume (only if missing), starts PostgreSQL, waits for readiness, builds the C++ image, runs the app container
- Wrote `stop.sh` and `status.sh`
- Wrote the Dockerfile for the C++ application and a `./sis` wrapper that runs the CLI inside the container
- Built a first minimal libpqxx program to prove the app container reaches the database over the private network
- Logged in to Docker Hub and pushed the first image (`v0.1` and `latest`)

## Problems and solutions
- **PostgreSQL version.** I pinned `postgres:16`. Newer images changed the data directory layout, which breaks the usual volume mount path `/var/lib/postgresql/data`. It is still the official image.
- **Readiness check.** A plain `pg_isready` can report "ready" too early. See the Design Decisions page.
- **Idempotence.** Running `start.sh` twice must not fail. I used `docker network inspect`, `docker volume inspect` and container checks before creating anything. I confirmed it by running the script twice.
- **Docker warning.** The "legacy builder is deprecated" message appears because buildx is not installed. It is harmless.

## Result
`./scripts/start.sh` brings up the whole system, and `./sis` connected to PostgreSQL from the application container.