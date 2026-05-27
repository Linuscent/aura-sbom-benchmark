# AGENTS.md

## Purpose

This repo holds GitHub Actions workflows that benchmark the [sbomify-action](https://github.com/sbomify/sbomify-action) across open-source projects representing each supported language/ecosystem.

## Repo structure (intended)

```
.github/workflows/
  benchmark-<language>.yml   # one workflow per language/ecosystem
```

Each workflow runs `sbomify/sbomify-action@master` against a real open-source project's lockfile to validate SBOM generation quality per ecosystem.

## sbomify-action input model

Exactly **one** of these is required per workflow step:
- `LOCK_FILE` — path to a lockfile (see supported list below)
- `SBOM_FILE` — path to an existing SBOM
- `DOCKER_IMAGE` — image reference

Key optional env vars:
- `OUTPUT_FILE` — where to write the SBOM (default: stdout)
- `ENRICH: true` — fetches metadata from public registries (no account needed)
- `AUGMENT: true` — adds supplier/author metadata (requires `sbomify.json` or TOKEN)
- `UPLOAD: false` — skip upload if no sbomify account
- `SBOM_FORMAT: spdx` — override default CycloneDX output

## Supported lockfiles by language

| Language | Files |
|---|---|
| Python | `requirements.txt`, `poetry.lock`, `Pipfile.lock`, `uv.lock`, `pyproject.toml` |
| JavaScript | `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock` |
| Java | `pom.xml`, `build.gradle`, `build.gradle.kts`, `gradle.lockfile` |
| Go | `go.mod`, `go.sum` |
| Rust | `Cargo.lock` |
| Ruby | `Gemfile.lock` |
| PHP | `composer.json`, `composer.lock` |
| .NET/C# | `packages.lock.json` |
| Swift | `Package.swift`, `Package.resolved` |
| Dart | `pubspec.lock` |
| Elixir | `mix.lock` |
| Scala | `build.sbt` |
| C++ | `conan.lock` |
| Terraform | `.terraform.lock.hcl` |

## Generator selection (automatic, priority order)

1. **cyclonedx-py** — Python only (most accurate)
2. **cargo-cyclonedx** — Rust only (most accurate)
3. **cdxgen** — Java/Gradle, Dart, and most others
4. **Syft** — fallback for most ecosystems; required for SPDX output

The action auto-selects; no config needed. If primary fails, next is tried.

## Typical benchmark workflow pattern

```yaml
name: Benchmark - Python
on: [push, workflow_dispatch]
jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: <target-oss-project>

      - uses: actions/cache@v4
        with:
          path: .sbomify-cache
          key: sbomify-${{ runner.os }}-python

      - uses: sbomify/sbomify-action@master
        env:
          LOCK_FILE: requirements.txt
          OUTPUT_FILE: sbom.cdx.json
          UPLOAD: false
          ENRICH: true
          SBOMIFY_CACHE_DIR: ${{ github.workspace }}/.sbomify-cache
          SYFT_CACHE_DIR: ${{ github.workspace }}/.sbomify-cache/syft
```

## Important constraints

- **Do not rely on `working-directory:` at the job level** for the sbomify-action step — it does not affect the action. Use `with: working-dir:` or `env: WORKING_DIR:` instead.
- `LOCK_FILE: none` creates an empty SBOM; at least one `ADDITIONAL_PACKAGES` entry is then required.
- `PRODUCT_RELEASE` requires both `TOKEN` and `COMPONENT_ID`.
- Trivy support is **disabled** upstream (security vulnerabilities). Use Syft or cdxgen.
- For SPDX output: set `SBOM_FORMAT: spdx` — Syft is selected automatically.
- Dependency Track only supports CycloneDX, not SPDX.

## Caching

Always add `actions/cache` before the sbomify step pointing at `.sbomify-cache`. Without it, license databases (~20–50 MB) are re-downloaded on every run.

## Commit conventions

All commits must follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>
```

Common types: `feat`, `fix`, `chore`, `ci`, `docs`. Scope is optional but use the language/ecosystem name when relevant (e.g. `ci(nextjs):`).

## Secrets

- `SBOMIFY_TOKEN` — only needed if uploading to sbomify or using `AUGMENT` with API
- `DTRACK_API_KEY` — only needed for Dependency Track upload destination
