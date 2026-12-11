# checks-examples
Example workflows for Chainguard Checks

Each folder is a category. Each example folder holds its files exactly where they go in your repository, under `.chainguard/`, so you can copy the folder as is. The exception is `security`, a single file whose name depends on your repository. Each category's README explains how to install its examples and what to change.

| Category | Examples |
|---|---|
| [languages](languages/) | Java with Maven, Rust |
| [containers](containers/) | Build and run a container image with Docker |
| [services](services/) | Integration tests against Postgres and Redis |
| [monorepo](monorepo/) | Separate checks for a Go service and a Node.js app in one repository |
| [security](security/) | CWE scan (Semgrep), secret scan (gitleaks), dependency CVE scan (OSV-Scanner) |

The languages, containers, services and monorepo examples come from the [Chainguard Checks examples](https://www.chainguard.dev/docs/chainguard/checks/examples/) in the docs.
