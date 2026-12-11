# Architecture

## Components
- `sis-db`: official `postgres:16` container
- `sis-app`: C++ CLI container built from my Dockerfile
- `sis-net`: private bridge network
- `sis-data`: named volume holding the database files

The app container connects to `sis-db` by container name on `sis-net`. No database port is published to the host, so the database is not reachable from outside.

## Code layout
- `validator`: pure functions that check input (unit tested)
- `student_repository`: all SQL, each operation runs in its own transaction
- `logger`: appends log lines to a file
- `main.cpp`: parses the command line, validates, calls the repository, returns exit codes

## Orchestration
Bash scripts in `scripts/` create and remove the network, volume and containers. The `.env` file holds the settings. `start.sh` is idempotent.

## CI
GitHub Actions runs shellcheck, builds and runs the unit tests, then starts the whole stack with `start.sh` and runs the integration tests.