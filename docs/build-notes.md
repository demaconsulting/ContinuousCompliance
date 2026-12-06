# Build Notes Generation

Build notes record what a release contains: what changed, what was fixed, what is still open, and which tools built
it. Written by hand they are tedious and drift from the real history, so
[BuildMark](https://github.com/demaconsulting/BuildMark) generates them on every build from the Git history and the
issue tracker (GitHub or Azure DevOps), and VersionMark adds the tool versions.

*The tool-independent idea: [The Evidence Model](concepts/evidence-model.md#supporting-evidence).*

## How It Works

BuildMark compares the current version with the previous release tag and collects the pull requests, issues, and
commits in between, sorting them into report sections.

```bash
dotnet buildmark \
  --build-version "$VERSION" \
  --report docs/build_notes/generated/build_notes.md \
  --depth 1
```

Useful options:

- `--include-known-issues` adds the open issues to the report.
- `--lint` checks the optional `.buildmark.yaml` configuration (connector settings, report sections, routing rules,
  and report options).

Run `dotnet buildmark help` for every option.

## Generated Report

The Markdown report looks like this:

```markdown
# Build Report

## Version Information

**Version:** 1.2.3
**Baseline Version:** 1.2.0
**Commit:** abc123def456

## Changes

- [#42](https://github.com/owner/repo/pull/42): Add self-validation support
- [#43](https://github.com/owner/repo/pull/43): Improve error messages

## Bugs Fixed

- [#40](https://github.com/owner/repo/issues/40): Fix crash on empty input

## Known Issues

- [#44](https://github.com/owner/repo/issues/44): Performance degradation on large files

## Complete Changelog

[View Full Changelog](https://github.com/owner/repo/compare/v1.2.0...v1.2.3)
```

BuildMark can also route items by label or type and track dependency updates from Dependabot and Renovate.

## Tool Versions

The Build Notes document also lists the exact tool versions of every CI job, published by
[VersionMark](tool-versions.md) into the same folder:

```bash
dotnet versionmark \
  --publish \
  --report docs/build_notes/generated/versions.md \
  --report-depth 1 \
  -- "artifacts/**/versionmark-*.json"
```

Both reports are bound into the **Build Notes** PDF of every release.

## CI/CD Integration

BuildMark needs a token to read the issue tracker. On GitHub Actions, pass the built-in token:

```yaml
- name: Generate Build Notes with BuildMark
  env:
    VERSION: ${{ inputs.version }}
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: >
    dotnet buildmark
    --build-version "$VERSION"
    --report docs/build_notes/generated/build_notes.md
    --depth 1
```

On Azure Pipelines, BuildMark reads the Azure DevOps token from the standard environment variables (for example
`SYSTEM_ACCESSTOKEN`); see its README.

## Self-Validation

BuildMark includes built-in self-validation that uses mock repository data, so it needs no real repository or network
access:

```bash
dotnet buildmark --validate --results artifacts/buildmark-self-validation.trx
```
