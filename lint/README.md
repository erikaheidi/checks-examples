# Lint

Lint checks that work in any repository, whatever its language. Each example is one file, and a repository without the files it checks reports "Skipped" and passes. All checks are `advisory: true`. They report findings as annotations on the diff and never block a merge. Once your repo is clean, remove `advisory: true` from a check to make it required.

None of these checks need network access.

## Use an example

Each example is a single file in `.chainguard/ci/`. The file names don't clash, so you can install several examples, and the [security](../security/) examples, side by side.

**The repository has no Checks config yet, or uses the directory layout (`.chainguard/ci/`).** Copy the example's `.chainguard/` folder into the root of your repository. Files you already have in `.chainguard/ci/` stay as they are.

```bash
cp -r lint/repo-hygiene/.chainguard /path/to/your/repo/
```

**The repository has a single `.chainguard/ci.yaml`.** A repository uses either the directory layout or a single `ci.yaml` file, not both. Copy the example's file next to your `ci.yaml` instead:

```bash
cp lint/repo-hygiene/.chainguard/ci/hygiene.yaml /path/to/your/repo/.chainguard/hygiene.yaml
```

If you have the Chainguard CLI, run `chainctl checks validate .` before you push. It works offline.

## [repo-hygiene](repo-hygiene/.chainguard/ci/hygiene.yaml)

Catches mistakes that are easy to commit in any repository. A good first check to add.

| Check | What it finds |
|---|---|
| `presubmit / hygiene / basics` | Leftover merge conflict markers (`<<<<<<<`, `>>>>>>>`), files over 5 MiB that the pull request adds, scripts that start with `#!` but aren't executable, and files with Windows (CRLF) line endings. |
| `presubmit / hygiene / spelling` | Common misspellings in code, comments and docs, using [codespell](https://github.com/codespell-project/codespell). |

- `basics` needs only `git`. Conflict markers are the first finding to make required.
- To change the large-file limit, edit `max_mib` at the top of the `basics` script. The check compares the pull request with its base commit (`CHAINGUARD_BASE_REVISION`), so files that are already in the repository aren't reported again.
- Files that Windows tools expect to have CRLF line endings (`.bat`, `.cmd`, `.ps1`, `.sln`, `.vcxproj`) are left out of the line-ending check.
- `spelling` reads only tracked files and skips lockfiles, `go.sum`, SVGs and minified files. If it flags a word that's correct for your project, add a `.codespellrc` to the root of your repository:

  ```ini
  [codespell]
  ignore-words-list = crate,te
  skip = testdata/*,*.csv
  ```

  Write `skip` paths relative to the repository root without a leading `./`, because the check passes codespell the file paths from `git ls-files`.

## [dockerfile-trivy](dockerfile-trivy/.chainguard/ci/dockerfile.yaml)

Lints every `Dockerfile` and `Containerfile` in the repository, and checks where their base images come from.

| Check | What it finds |
|---|---|
| `presubmit / dockerfile / lint` | Dockerfile best-practice problems, such as running as root, `apt-get` without `--no-install-recommends` and `:latest` tags, using [Trivy](https://trivy.dev)'s built-in Dockerfile checks. Each finding is labelled with its ID, such as `DS-0002`. |
| `presubmit / dockerfile / base-images` | `FROM` images that aren't pinned to a digest (`@sha256:…`), as warnings, and images that don't come from `cgr.dev`, as notices. The summary lists every base image. |

- Trivy runs with `--skip-check-update`, so it uses the checks built into the `trivy` package and needs no network access.
- `base-images` skips `scratch`, earlier build stages (`FROM build`) and images set by a build argument (`FROM $BASE`).
- The `cgr.dev` notice is a policy choice. If you use images from other registries on purpose, delete the `not-chainguard` `case` block in the script.
- Some Trivy findings, such as `DS-0002` (no `USER` line), don't apply to images that already run as a non-root user, like most Chainguard Containers. To skip a rule, add its ID to a `.trivyignore` file in the root of your repository.

## [docs-links-lychee](docs-links-lychee/.chainguard/ci/docs-links.yaml)

Finds broken links between the Markdown files in your repository, such as a link to a file that was moved or to a heading that was renamed. It uses [lychee](https://lychee.cli.rs). The check appears as `presubmit / docs-links / links`.

- Only links inside the repository are checked: relative links, links that start with `/` (from the repository root) and `#anchors`. Links to websites are skipped, because checking them would need open network access. This also keeps the check fast and its results stable.
- Only tracked `*.md` and `*.markdown` files are checked, so ignored folders like `node_modules` are left out.
