# CLAUDE.md

Public repository of example workflows for **Chainguard Checks** (CI that runs checks in microVMs, configured under `.chainguard/` in a repository). Readers copy an example into their own repo and adapt it. Everything here is public: no internal hostnames, org names, tokens, customer names or unreleased features.

Docs to stay consistent with:
- Examples: https://www.chainguard.dev/docs/chainguard/checks/examples/
- Services and caches: https://www.chainguard.dev/docs/chainguard/checks/variations-services-caches/

## Layout

```
<category>/README.md                 explains every example in the category
<category>/<example>/.chainguard/... files exactly where they go in a user's repo
README.md                            top-level table: one row per category
```

- Categories so far: `languages`, `containers`, `services`, `monorepo`, `security`, `lint`. Add a new category only when an example doesn't fit an existing one.
- An example folder mirrors the `.chainguard/` tree so users can `cp -r <example>/.chainguard /path/to/repo/`.
- When adding an example, update **all three**: the example files, its category README (a `## [name](path)` section) and the top-level README table.

## Checks config, as used here

Two layouts. A repo uses one, never both:
- **Single file:** `.chainguard/ci.yaml`
- **Directory:** `.chainguard/ci/*.yaml` (one workflow per file), with `ci/env/<name>.yaml` for named environments and `ci/services/<name>/<name>.yaml` plus a start script for services.

Fields seen in this repo: `version: 1`, `environment` (`packages`, `caches`, `services`), `checks.<name>` with `cmd` | `script` | `steps`, `shell`, `workdir`, `environment` (named env), `trigger: [presubmit, postsubmit]`, `when.changed`, `network.egress`, `advisory`, `timeout`, `description`. Service files use `name`, `packages`, `cmd`, `timeout`, `inputs`, `exports`.

Conventions to follow:
- **Packages** are Wolfi / Chainguard package names (for example `nodejs-22`, `openjdk-21-default-jdk`, `postgresql-18`, `rust-1.99`). Pin versioned package names where the ecosystem has them. Don't invent package names: verify they exist (the `cg-apk` MCP connector, if authorized, or the docs).
- **Network egress is minimal.** List only the hosts the check really needs, and say in the README why each is there.
- **Caches** do nothing without cache pools. A check that declares a cache also runs on `postsubmit` so the default branch fills it, and the README links to "Set up cache pools".
- **Services** follow the pattern in `services/` and `containers/`: start the daemon in the background, poll until ready while checking the daemon is still alive, print `::service-ready::`, then `wait`. Bind to `127.0.0.1`. Export connection details (`PGHOST`, `REDIS_URL`, `DOCKER_HOST`).
- **Annotations and summaries:** `::warning file=…,line=…,title=…::msg`, `::error …`, and a `::sandbox-summary::` … `::end-sandbox-summary::` block (see `security/semgrep-gitleaks-osv/.chainguard/ci/security.yaml`).
- Checks that report findings but shouldn't block merges at first use `advisory: true`.
- Check names show on PRs as `presubmit / <file name> / <check>`. Mention that name in the README.

## Plug-and-play examples (`security/`, `lint/`)

Examples that work in any repo, whatever its language. Follow the pattern in `lint/repo-hygiene/.chainguard/ci/hygiene.yaml`:
- **One file, unique name.** `.chainguard/ci/<name>.yaml`, with a name no other plug-and-play example uses, so several can be installed side by side. Users with a single `ci.yaml` copy it to `.chainguard/<name>.yaml` instead. Validate both ways (see below).
- **Skip when there's nothing to scan.** Find input files with `git ls-files` (tracked files only, so `node_modules` and the like are left out). If there are none, print a "Skipped" summary and exit 0.
- **Fail loudly when the tool itself fails.** Check the tool's exit code. Don't let a crash look like "0 findings".
- **At most 50 annotations.** Checks shows only 50 per check, and only reads `::` lines from the last 1 MiB of the log. When there are more, print the full list to the log *before* the summary and say so in the summary.
- `shell: bash`, `set -o pipefail`, reports in `/var/tmp`, `advisory: true`, a `timeout`, a `description`, and a comment at the top saying what it does and how to make it required.
- No network access where possible (`trivy --skip-check-update`, `zizmor --offline`, `lychee --offline`).
- `CHAINGUARD_BASE_REVISION` is the PR's base commit (`HEAD^1`), for checks that only look at what the PR changed.
- A required check can't depend on (`inputs.from`) an advisory one. The validator refuses it.
- Not available in the docs: `cron` triggers and uploading artifacts. `outputs` only pass files between checks in the same run.
- Not in the public Wolfi repository: `hadolint`, `shellcheck`, `typos`. Use `trivy config`, nothing, and `py3-codespell` instead.

## Validate before committing

Every example must pass offline validation (no VM, network or login needed):

```bash
chainctl checks validate <category>/<example>  # an example folder (treated as a repo root)
chainctl checks explain <category>/<example>    # print the resolved config
```

Validation only checks the config. It doesn't prove package names exist or commands work, so say so if an example hasn't been run for real.

To check a package exists and to smoke-test a script locally:

```bash
docker run --rm cgr.dev/chainguard/wolfi-base sh -c 'apk update >/dev/null && apk search -x <pkg>'
```

Then run the check's `script` in a `wolfi-base` container with its packages added, with `--network none`, against a test git repo with problems planted for the check to find, and against an empty repo for the skip path.

## Writing style for READMEs

Match the existing READMEs: short, plain sentences, second person, present tense. One-line intro of what the example does and what the check is called on a PR. Then a file tree for multi-file examples, a `cp -r` command, and a bullet list of what to change and why (versions, egress hosts, root requirements, caches). Link the docs section the example comes from with a `Source:` line when there is one. No marketing language.

## Git

Commits on `main` so far, with descriptive messages (subject line, then a short body on what was added and that it validates).
