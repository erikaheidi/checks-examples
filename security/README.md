# Security scans

[`security.yaml`](security.yaml) adds three security checks to any repository. It doesn't depend on the language or on any other Checks config you have.

| Check | Tool | What it finds |
|---|---|---|
| `cwe-scan` | [Semgrep](https://semgrep.dev), `p/cwe-top-25` ruleset | Weaknesses in your own code, such as injection, path traversal and unsafe deserialization. Each finding is labelled with its [CWE](https://cwe.mitre.org) ID. |
| `secrets` | [gitleaks](https://github.com/gitleaks/gitleaks) | Hardcoded credentials such as API keys, tokens and private keys (CWE-798). |
| `dependency-cves` | [OSV-Scanner](https://google.github.io/osv-scanner/) | Dependencies with known vulnerabilities (CVEs), read from lockfiles. |

## Use it

Copy the file into your repository's `.chainguard/` folder and open a pull request. The file name depends on whether the repository already uses Checks.

**The repository has no Checks config yet.** Save the file as `ci.yaml`. Checks needs a `.chainguard/ci.yaml` before it reads any other file in the folder.

```bash
mkdir -p .chainguard
curl -fsSL -o .chainguard/ci.yaml \
  https://raw.githubusercontent.com/erikaheidi/checks-examples/main/security/security.yaml
```

**The repository already has a `.chainguard/ci.yaml`.** Save the file as `security.yaml`, next to it. Your existing checks aren't changed.

```bash
curl -fsSL -o .chainguard/security.yaml \
  https://raw.githubusercontent.com/erikaheidi/checks-examples/main/security/security.yaml
```

On the PR, the checks appear as `presubmit / <file name> / <check>`, for example `presubmit / security / cwe-scan`. If you have the Chainguard CLI, run `chainctl checks validate .` before you push. It works offline.

## What to expect

- **Nothing is blocked.** All three checks are `advisory: true`. They report findings without failing the PR. Once your repo is clean, remove `advisory: true` from a check to make it required.
- **Findings appear on the diff** as annotations, labelled with the CWE or rule ID. Each check also writes a short summary to its check run.
- **No lockfile, no dependency scan.** `dependency-cves` reads lockfiles such as `package-lock.json`, `requirements.txt`, `uv.lock`, `poetry.lock`, `go.sum` and `Cargo.lock`. A `pyproject.toml` or `package.json` on its own can't be scanned, so the check reports "Skipped" and passes.
- **Network access is the minimum needed.** `cwe-scan` reaches only `semgrep.dev`, to download rules, and runs with Semgrep metrics turned off. `dependency-cves` reaches only `api.osv.dev`. `secrets` has no network access.

## CWE vs. CVE

A **CWE** (Common Weakness Enumeration) is a *kind* of mistake, such as SQL injection (CWE-89). Static analysis like `cwe-scan` finds CWEs in code you wrote. A **CVE** is a specific known vulnerability in a specific version of a package. `dependency-cves` finds CVEs in the code you depend on.
