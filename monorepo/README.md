# Monorepo

Source: [A monorepo](https://www.chainguard.dev/docs/chainguard/checks/examples/#a-monorepo).

## [go-node](go-node/.chainguard/ci/)

A repository with a Go service in `services/api/` and a Node.js app in `web/`. Each project gets its own check file, and each check runs only when its project changes.

```text
.chainguard/ci/
├── api.yaml        go test, runs when services/api/ changes
├── web.yaml        npm ci + npm test, runs when web/ changes
└── env/
    ├── go.yaml     Go packages and caches
    └── node.yaml   Node.js packages
```

To use it, copy the `.chainguard/` folder into the root of your repository, then change the paths to match your projects:

```bash
cp -r monorepo/go-node/.chainguard /path/to/your/repo/
```

- The checks appear on pull requests as `presubmit / api / test` and `presubmit / web / test`, so each project's result is separate.
- `workdir` runs each check's commands in its project's directory.
- Each `when.changed` list includes the check's own config files, so a change to a check runs it.
- Every check names its environment, so the folder needs no `env/default.yaml`.
- Only the Go check runs after merging, because only its environment has caches to fill. Caches need [cache pools](https://www.chainguard.dev/docs/chainguard/checks/variations-services-caches/#set-up-cache-pools) to work.
