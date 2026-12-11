# Services

Source: [Postgres and Redis](https://www.chainguard.dev/docs/chainguard/checks/examples/#postgres-and-redis) and [Services](https://www.chainguard.dev/docs/chainguard/checks/variations-services-caches/#services).

## [postgres-redis](postgres-redis/.chainguard/ci/)

Runs a Go project's integration tests against Postgres and Redis. Both start inside the check's VM before the tests do.

```text
.chainguard/ci/
├── integration.yaml           the check: go test ./integration/...
└── services/
    ├── postgres/
    │   ├── postgres.yaml
    │   └── postgres.sh
    └── redis/
        ├── redis.yaml
        └── redis.sh
```

To use it, copy the `.chainguard/` folder into the root of your repository:

```bash
cp -r services/postgres-redis/.chainguard /path/to/your/repo/
```

- The tests start after both services print `::service-ready::`.
- The services export `PGHOST`, `PGUSER` and `REDIS_URL`, so your tests can read their connection details from the environment.
- Both services listen on `127.0.0.1` inside the VM, so the check needs no `egress` entry to reach them. Its `egress` list only covers Go module downloads.
- `redis-8.8` and `redis-cli-8.8` come from Chainguard's Extra Packages repository. Keep the two packages on the same version.
- This example uses the **directory layout** (`.chainguard/ci/`). A repository uses either the directory layout or a single `.chainguard/ci.yaml` file, not both.
