# Languages

Test checks for single-language projects. Each example is one `.chainguard/ci.yaml` file.

Source: [Chainguard Checks examples](https://www.chainguard.dev/docs/chainguard/checks/examples/). To use an example, copy its `.chainguard/` folder into the root of your repository. Then change the packages, commands and network access to match your project.

```bash
cp -r languages/rust/.chainguard /path/to/your/repo/
```

## [java-maven](java-maven/.chainguard/ci.yaml)

Installs OpenJDK 21 and Maven, then runs `mvn --batch-mode verify`.

- `openjdk-21-default-jdk` sets `JAVA_HOME`, which Maven needs. For another Java version, use that version's package, such as `openjdk-25-default-jdk`.
- Maven downloads from Maven Central (`repo.maven.apache.org`). Add any other repositories that your `pom.xml` or `settings.xml` names to `network.egress`.

## [rust](rust/.chainguard/ci.yaml)

Installs a Rust toolchain and runs `cargo test --locked`.

- Choose the `rust-*` package for the Rust version your project uses. The toolchain comes from the package, not from `rustup`.
- `build-base` provides the C compiler and linker that `rustc` and crates with C code need.
- `--locked` fails the check if `Cargo.lock` doesn't match `Cargo.toml`, so commit `Cargo.lock`.

## Caches

Both examples declare a cache (`java` or `cargo`) and also run after merging (`trigger: [presubmit, postsubmit]`), so that runs on your default branch fill the cache. **A cache does nothing until you set up cache pools** on your default branch. Refer to [Set up cache pools](https://www.chainguard.dev/docs/chainguard/checks/variations-services-caches/#set-up-cache-pools). Without pools, the checks still work. They just download everything on every run.
