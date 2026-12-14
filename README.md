# checks-examples
Example workflows for Chainguard Checks

Each folder is a category. Each example folder holds its files exactly where they go in your repository, under `.chainguard/`, so you can copy the folder as is. Each category's README explains how to install its examples and what to change.

| Category | Examples |
|---|---|
| [languages](languages/) | Java with Maven, Rust |
| [containers](containers/) | Build and run a container image with Docker |
| [services](services/) | Integration tests against Postgres and Redis |
| [monorepo](monorepo/) | Separate checks for a Go service and a Node.js app in one repository |
| [security](security/) | CWE, secret and dependency CVE scans (Semgrep, gitleaks, OSV-Scanner); infrastructure-as-code scan (Trivy); GitHub Actions workflow audit (zizmor, actionlint); SBOM (syft) |
| [lint](lint/) | Repository hygiene and spelling (git, codespell); Dockerfile lint and base image check (Trivy); broken Markdown links (lychee) |

The `security` and `lint` examples are plug-and-play: they work in any repository, whatever its language, and you can install several of them together.

The languages, containers, services and monorepo examples come from the [Chainguard Checks examples](https://www.chainguard.dev/docs/chainguard/checks/examples/) in the docs.
