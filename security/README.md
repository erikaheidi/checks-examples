# Security scans

Security checks that work in any repository, whatever its language. Each example is one file, and a repository without the files it checks reports "Skipped" or no findings and passes. All checks are `advisory: true`. They report findings as annotations on the diff and never block a merge. Once your repo is clean, remove `advisory: true` from a check to make it required.

## Use an example

Each example is a single file in `.chainguard/ci/`. The file names don't clash, so you can install several examples, and the [lint](../lint/) examples, side by side.

**The repository has no Checks config yet, or uses the directory layout (`.chainguard/ci/`).** Copy the example's `.chainguard/` folder into the root of your repository. Files you already have in `.chainguard/ci/` stay as they are.

```bash
cp -r security/semgrep-gitleaks-osv/.chainguard /path/to/your/repo/
```

**The repository has a single `.chainguard/ci.yaml`.** A repository uses either the directory layout or a single `ci.yaml` file, not both. Copy the example's file next to your `ci.yaml` instead. Your existing checks aren't changed.

```bash
cp security/semgrep-gitleaks-osv/.chainguard/ci/security.yaml /path/to/your/repo/.chainguard/security.yaml
```

If you have the Chainguard CLI, run `chainctl checks validate .` before you push. It works offline.

## [semgrep-gitleaks-osv](semgrep-gitleaks-osv/.chainguard/ci/security.yaml)

Three security checks for the code in your repository and the packages it depends on.

| Check | Tool | What it finds |
|---|---|---|
| `presubmit / security / cwe-scan` | [Semgrep](https://semgrep.dev), `p/cwe-top-25` ruleset | Weaknesses in your own code, such as injection, path traversal and unsafe deserialization. Each finding is labelled with its [CWE](https://cwe.mitre.org) ID. |
| `presubmit / security / secrets` | [gitleaks](https://github.com/gitleaks/gitleaks) | Hardcoded credentials such as API keys, tokens and private keys (CWE-798). |
| `presubmit / security / dependency-cves` | [OSV-Scanner](https://google.github.io/osv-scanner/) | Dependencies with known vulnerabilities (CVEs), read from lockfiles. |

- **No lockfile, no dependency scan.** `dependency-cves` reads lockfiles such as `package-lock.json`, `requirements.txt`, `uv.lock`, `poetry.lock`, `go.sum` and `Cargo.lock`. A `pyproject.toml` or `package.json` on its own can't be scanned, so the check reports "Skipped" and passes.
- **Network access is the minimum needed.** `cwe-scan` reaches only `semgrep.dev`, to download rules, and runs with Semgrep metrics turned off. `dependency-cves` reaches only `api.osv.dev`. `secrets` has no network access.

**CWE vs. CVE.** A CWE (Common Weakness Enumeration) is a *kind* of mistake, such as SQL injection (CWE-89). Static analysis like `cwe-scan` finds CWEs in code you wrote. A CVE is a specific known vulnerability in a specific version of a package. `dependency-cves` finds CVEs in the code you depend on.

## [iac-trivy](iac-trivy/.chainguard/ci/iac.yaml)

Scans infrastructure-as-code for insecure settings, such as public S3 buckets, security groups open to the internet and privileged Kubernetes pods. It uses [Trivy](https://trivy.dev)'s built-in checks. The check appears as `presubmit / iac / misconfig`.

- It reads Terraform (including plan JSON), CloudFormation, Kubernetes manifests, Helm charts, Azure ARM templates and Ansible playbooks. Dockerfiles are left out, because [lint/dockerfile-trivy](../lint/dockerfile-trivy/) covers them.
- Only `MEDIUM`, `HIGH` and `CRITICAL` findings are reported. `HIGH` and `CRITICAL` appear as errors, `MEDIUM` as warnings. To see every finding, change `severity` at the top of the script to `LOW,MEDIUM,HIGH,CRITICAL`.
- To skip a rule, add its ID, such as `AWS-0089`, to a `.trivyignore` file in the root of your repository.
- Trivy runs with `--skip-check-update`, so it uses the checks built into the `trivy` package and needs no network access. Newer checks arrive when the package is updated.

## [github-actions-zizmor](github-actions-zizmor/.chainguard/ci/github-actions.yaml)

Checks the GitHub Actions workflows in `.github/workflows/`, and any `action.yml` files, for security problems and mistakes. Useful while you still run GitHub Actions alongside Checks, or while you move from one to the other.

| Check | Tool | What it finds |
|---|---|---|
| `presubmit / github-actions / zizmor` | [zizmor](https://docs.zizmor.sh) | Security problems such as template injection, actions not pinned to a commit SHA, `pull_request_target` triggers, overly broad `permissions` and credentials left in artifacts. `High` findings appear as errors. |
| `presubmit / github-actions / actionlint` | [actionlint](https://github.com/rhysd/actionlint) | Mistakes such as invalid YAML, undefined expressions, wrong action inputs, bad `cron` syntax and untrusted input used in `run:` scripts. |

- zizmor runs with `--offline`, so it needs no GitHub token or network access. That leaves out its few audits that look things up on GitHub, such as checking for known-vulnerable actions.
- To configure zizmor, for example to turn off an audit, add a `zizmor.yml` to the root of your repository. Refer to [Configuration](https://docs.zizmor.sh/configuration/).

## [sbom-syft](sbom-syft/.chainguard/ci/sbom.yaml)

Generates an [SPDX](https://spdx.dev) SBOM (software bill of materials) of your repository's dependencies with [syft](https://github.com/anchore/syft). The check appears as `presubmit / sbom / sbom`. It doesn't look for problems, so it passes unless syft itself fails.

- syft reads lockfiles and manifests, such as `package-lock.json`, `go.mod`, `requirements.txt`, `Cargo.lock` and `pom.xml`, as well as the actions used by GitHub Actions workflows.
- The check's summary lists the number of packages in each ecosystem, their licenses, and the packages themselves.
- The full SPDX JSON is printed in the check's log. It's also the check's `sbom` output, so another check in the same run can read it, for example to scan it or send it somewhere:

  ```yaml
  checks:
    use-sbom:
      cmd: cat sbom/sbom.spdx.json
      advisory: true
      inputs:
        - path: sbom
          from: {check: sbom, output: sbom}
  ```

  Add the `use-sbom` check to the same `sbom.yaml` file. It must be `advisory: true` too, because a required check can't depend on an advisory one.
- No network access is needed.
