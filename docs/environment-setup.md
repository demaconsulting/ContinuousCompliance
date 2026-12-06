# Environment Setup

A local environment runs the same tools as CI, so lint and compliance failures show up before a push. Everything
except Git and PowerShell is a .NET tool restored from the repository's tool manifest, so setup is three installs and
one command.

## Prerequisites

Install these before working on a Continuous Compliance project. Use the .NET SDK release that the template workflows
install (the `setup-dotnet` step in `.github/workflows/build.yaml`).

| Tool | Purpose |
| :--- | :--- |
| [.NET SDK](https://dotnet.microsoft.com/download) | Runs every DEMA tool |
| [PowerShell](https://github.com/PowerShell/PowerShell) 7 or later | Runs `build.ps1`, `lint.ps1`, and `fix.ps1` |
| [Git](https://git-scm.com/) | Source control; BuildMark reads the history |

Check that each is available:

```bash
dotnet --version
pwsh --version
git --version
```

## .NET Tool Setup

The DEMA tools (LintMark, TextLint, YamlLint, ReqStream, ReviewMark, VersionMark, BuildMark, SonarMark, SarifMark,
FileAssert, SysML2Tools, CanvasNet, PandocTool, and WeasyprintTool) are .NET local tools declared in
`.config/dotnet-tools.json`. Install them with:

```bash
dotnet tool restore
```

Run it once after cloning, and again whenever the manifest changes. The project scripts run it for you.

## Project Scripts

Every DEMA repository has the same three scripts, delivered with the shared module `scripts/ProjectScripts.psm1` by
the [Agents](https://github.com/demaconsulting/Agents) release zip:

```powershell
./fix.ps1 -Changed     # apply the auto-fixers to what changed
./lint.ps1 -Changed    # run the lint checks whose inputs changed
./build.ps1 -Changed   # build and test the projects a change affects
./lint.ps1 -All        # the CI merge gate, before a pull request
```

Each script needs a scope; run it with `-Help` to list its switches, and add `-DryRun` to see what would run. See
[Linting](linting.md) for the details.

## Verifying the Setup

Run a few self-validations to confirm the tools work on this machine:

```bash
dotnet reqstream --validate
dotnet reviewmark --validate
dotnet versionmark --validate
dotnet lintmark --validate
dotnet textlint --validate
dotnet yamllint --validate
```

Each prints a summary and exits with code 0 if all its built-in tests pass. Add `--results <file>.trx` to keep the
results.

## Diagrams

Release documents draw their diagrams with the [CanvasNet](https://github.com/demaconsulting/CanvasNet) Pandoc filter,
through the Lua shim `docs/filters/canvasnet.lua`. Write the shim after adding CanvasNet to the tool manifest, and
again after each update of the tool:

```bash
dotnet canvasnet pandoc-filter --write-shim docs/filters/canvasnet.lua
```

CanvasNet draws in pure .NET, so no browser, Node.js, or Java is needed on developer machines or CI runners. See
[PDF Document Generation](pdf-generation.md).

## Troubleshooting

See [Troubleshooting](troubleshooting.md) for solutions to common setup problems.
