# Week 3: Application, Tests, CI and Documentation

## What I did
- Implemented CRUD (add, list, update, delete) with libpqxx and transactions (commit and rollback)
- Added input validation (ID, name, department, email), error handling with exit codes, and file logging
- Wrote 16 GoogleTest unit tests and 12 Bash integration checks
- Added the GitHub Actions pipeline (shellcheck, unit tests, integration tests)
- Wrote `reset.sh` and `push.sh`
- Wrote README, INSTALL and MANUAL

## Problems and solutions
- **CI push rejected.** GitHub refused to push the workflow file because my Personal Access Token lacked the `workflow` scope. Solution: add the scope to the token and push again.
- **C++ standard.** libpqxx 7 needs C++17, so CMake sets C++17.
- **Deprecation warnings.** The compiler warns that `exec_params` is deprecated in newer libpqxx. The code works, and I can migrate to the newer `exec` API later.
- **Data persistence check.** I verified that students are still listed after `stop.sh` and `start.sh`, which proves the volume works. I also verified that `reset.sh` wipes the data.

## Result
All tests pass locally and in CI, and the Docker Hub image is public.