# Kakshya — Orbital Intelligence backend

Backend services for the [Kakshya frontend](https://github.com/1980krishna/Kakshya1).

## Recovered baseline

- Main commit: `cffbb58ee5d5f357e7c7d8d2cb816bf0adbdc44e`
- `main.py`: FastAPI service, health checks, registration/login, CelesTrak and NOAA proxies.
- `requirements.txt`: Python dependencies.
- Existing patch branches are retained for separately reviewed changes.

## Target structure (proposed, not yet migrated)

```text
app/
  api/
  core/
  models/
  services/
tests/
docs/
requirements.txt
main.py
```

Before refactoring, verify installation and startup, assess dependency pins and patch branches, test API schemas and upstream error handling with mocks, review credential/session handling, and document local configuration. Maintain existing public API behaviour unless a separately reviewed migration is approved.

## Development workflow

- `main`: existing baseline; no direct changes during development.
- `develop`: integration and validation branch.
- `feature/<name>` and `fix/<name>`: short-lived branches based on `develop`.
- Open reviewable pull requests; merge to `main` only after approval and regression checks.
- Record a known-good commit and rollback path before each release.
- Do not commit credentials, environment secrets, customer data, or confidential research.
- Confirm the actual deployment branch and environment in the hosting service before release; this document does not change deployment settings.

These are working conventions, not enforced GitHub branch protection settings.
