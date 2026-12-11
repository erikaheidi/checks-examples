# Containers

Source: [Build a container image](https://www.chainguard.dev/docs/chainguard/checks/examples/#build-a-container-image) and [Run Docker](https://www.chainguard.dev/docs/chainguard/checks/variations-services-caches/#run-docker).

## [build-image](build-image/.chainguard/ci/)

Builds an image from your repository's `Dockerfile`, then runs it once, so an image that can't start fails the check. The check appears on pull requests as `presubmit / image / build`.

```text
.chainguard/ci/
├── image.yaml                 the check
└── services/docker/
    ├── docker.yaml            the Docker daemon, run as a service
    └── docker.sh              starts dockerd and waits until it's ready
```

To use it, copy the `.chainguard/` folder into the root of your repository:

```bash
cp -r containers/build-image/.chainguard /path/to/your/repo/
```

- This example uses the **directory layout** (`.chainguard/ci/`). A repository uses either the directory layout or a single `.chainguard/ci.yaml` file, not both.
- `network.egress` lists `cgr.dev` and the host that serves its image data, so a `FROM cgr.dev/chainguard/...` line works. If your `Dockerfile` pulls from another registry or downloads files while it builds, add those hosts too.
- The Docker daemon needs root, so the check must run as `root`. That's the default.
