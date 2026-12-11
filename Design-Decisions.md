# Design Decisions

## Why `pg_isready -h 127.0.0.1`
On the first start, the official PostgreSQL image runs a temporary server to create the database and user. That temporary server listens only on a Unix socket, not on TCP. A plain `pg_isready` checks the socket, so it can report "ready" while that temporary server is running. The server then restarts, and if the app connects in between, the connection fails. Forcing a TCP check with `-h 127.0.0.1` only succeeds once the final server is up.

## Why `stop.sh` keeps the volume
Containers are disposable, but the data is not. Keeping the container lifecycle separate from the data lifecycle means `stop.sh` is safe to run any time, and the students survive restarts. Deleting data is a deliberate action done only by `reset.sh`, which asks for confirmation unless `--yes` is given.

## Why a pinned PostgreSQL version
`postgres:16` is a fixed, known layout. `latest` can change between runs and break the volume mount.

## Why a core library in CMake
The validators and repository are built as `sis_core`, so the unit tests link against the same code as the CLI without duplicating it.

## Why transactions per operation
Each add, update or delete runs in one transaction. A failure (duplicate, missing student, invalid state) rolls back, so the database never ends up half-updated.

## Why parameterized queries
Values are sent as parameters, not concatenated into SQL, which prevents SQL injection. Column names in `update` come from a whitelist.

## Why no Docker Compose
It is forbidden by the project rules, so the orchestration is done with Bash scripts, which also shows the individual Docker commands.