# Environment Setup

This guide describes how to set up a local development environment for working with the Continuous
Compliance toolchain. The same toolchain runs in CI/CD, so a correctly configured local environment
lets you catch linting and compliance failures before pushing to the remote.

## Prerequisites

The following tools must be installed before setting up a Continuous Compliance project:

| Tool | Purpose | Install |
| :--- | :------ | :------ |
| [.NET SDK](https://dotnet.microsoft.com/download) (10 or later) | Runs all DEMA Consulting .NET tools, including the linters and the Mermaid filter | dotnet.microsoft.com |
| [PowerShell](https://github.com/PowerShell/PowerShell) (7 or later) | Runs the `lint.ps1` and `fix.ps1` scripts | github.com/PowerShell |
| [Git](https://git-scm.com/) | Source control and build-notes history access | git-scm.com |

Check that each tool is available in your shell after installation:

```bash
dotnet --version
pwsh --version
git --version
```

## Linting Setup

The linters (TextLint, LintMark, and YamlLint) are .NET local tools, run by the lint scripts bundled in
every Continuous Compliance project. Copy the lint scripts, `scripts/ProjectScripts.psm1`,
`.config/dotnet-tools.json`, `.gitattributes`, and the configuration files from `templates/lint/` (or from a reference
project) into your repository root, then run the lint script:

```powershell
./lint.ps1 -All
```

The script will:

1. Restore the pinned .NET tools with `dotnet tool restore`
2. Run YamlLint, TextLint, and LintMark against the repository, followed by the compliance-tool checks

The scripts require a scope: run `./lint.ps1 -Help` to list the switches, and use `./lint.ps1 -Changed`
while iterating so that only the checks whose inputs changed are run.

## .NET Tool Setup

The DEMA Consulting tools (VersionMark, SonarMark, SarifMark, ReqStream, ReviewMark, BuildMark,
TextLint, LintMark, YamlLint, CanvasNet, Pandoc, Weasyprint) are distributed as .NET local tools and
declared in `.config/dotnet-tools.json`.
Install them with:

```bash
dotnet tool restore
```

Run this command once after cloning the repository, and again whenever `.config/dotnet-tools.json`
is updated.

## Verifying the Setup

After installing all dependencies, run tool self-validation to confirm everything is working:

```bash
dotnet versionmark --validate --results test-results/versionmark-check.trx
dotnet reqstream --validate --results test-results/reqstream-check.trx
dotnet reviewmark --validate --results test-results/reviewmark-check.trx
dotnet textlint --validate --results test-results/textlint-check.trx
dotnet lintmark --validate --results test-results/lintmark-check.trx
dotnet yamllint --validate --results test-results/yamllint-check.trx
```

Each command prints a summary and exits with code 0 if all built-in tests pass.

## Mermaid Diagrams

The PDF generation pipeline renders Mermaid diagram blocks embedded in Markdown with the
[CanvasNet](https://github.com/demaconsulting/CanvasNet) Pandoc filter. CanvasNet is a .NET local tool
declared in `.config/dotnet-tools.json` alongside the other tools (see [PDF Document
Generation](pdf-generation.md) for the entry to add); Pandoc runs it through the Lua shim
`docs/filters/canvasnet.lua`. Write the shim once after adding the tool, and again after each update of
the tool:

```bash
dotnet canvasnet pandoc-filter --write-shim docs/filters/canvasnet.lua
```

CanvasNet draws the diagrams itself, so no browser, Node.js, or Puppeteer installation is needed, on
developer machines or on headless CI runners.

## Troubleshooting

See [Troubleshooting](troubleshooting.md) for solutions to common setup problems.
