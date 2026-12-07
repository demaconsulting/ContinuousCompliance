# Linting

Linting is the first stage of every CI/CD pipeline run. It enforces consistent style and formatting across
all documentation, source code, and configuration files, ensuring that quality problems are caught at the
earliest possible point in the development process.

Linting failures block all downstream pipeline stages, preventing lower-quality code or documentation from
progressing further. DEMA projects lint with three .NET tools, LintMark, TextLint, and YamlLint, run by the shared
`lint.ps1` script; in a repository built from the template, the script also checks the configuration of the compliance
tools.

*The tool-independent idea: [Overview](concepts/overview.md#continuously-not-at-the-end).*

## Tools

| Tool | Scope | Purpose |
| :--- | :---- | :------ |
| [LintMark][lintmark] | `**/*.md` | Markdown style and formatting rules |
| [TextLint][textlint] | `files` in `.textlint.yaml` | Spell-checking of text and source files |
| [YamlLint][yamllint] | `**/*.yaml`, `**/*.yml` | YAML structure and formatting |

All three are .NET tools, so linting needs only the .NET SDK: no Node.js or Python installation is required.

## Configuration

The configuration files live at the repository root. Copy them from the Agents [`template` branch][template] when
setting up linting for a new project; this repository uses the same files.

### LintMark

Markdown linting is configured via `.lintmark.yaml` at the repository root. Every setting has a default, so the file
lists only what it changes. Key configuration highlights:

- LintMark's default rules apply, including ATX-style headers (`# Header`) and a 120-character line length
- Documents without a top-level header are permitted, so Markdown fragments assembled by Pandoc lint cleanly
- Vendored, generated, and agent-log folders are excluded through the `ignore` list

Run `dotnet lintmark help configuration` for every setting and `dotnet lintmark help rules` for the full list
of rules.

### TextLint

Spell-checking is configured via `.textlint.yaml` at the repository root. Key configuration highlights:

- Selects the files to check with the `files` setting, including hidden paths such as `.github/`
- Includes a project word list of genuine technical terms (tool names, identifiers) to prevent false positives
- Excludes build artifacts and dependency directories (`.git`, `bin`, `obj`, `generated`, `.agent-logs`)

Run `dotnet textlint help configuration` for every setting.

#### Word list policy

**Never** add a word to the `.textlint.yaml` word list in order to silence a spell-checking failure.
Doing so defeats the purpose of spell-checking and reduces the quality of the repository.

- If TextLint flags a word that is **misspelled**, fix the spelling in the source file.
- If TextLint flags a word that is a **genuine technical term** (tool name, project identifier, etc.) and is
  spelled correctly, raise a **proposal** (e.g. open an issue or pull request) explaining why the word
  should be added. The proposal must be reviewed and approved before the word is added to the list.

### YamlLint

YAML linting is configured via `.yamllint.yaml` at the repository root. YamlLint reads the same configuration format as
Python's yamllint. Key configuration highlights:

- Extends the yamllint default rule set
- Allows `on:` and `off:` as non-boolean values (required for GitHub Actions workflow keys)
- Line length is capped at 120 characters
- Enforces 2-space indentation and requires at least 2 spaces before inline comments

YamlLint expects LF line endings. The template `.gitattributes` (`* text=auto eol=lf`) checks text files out with LF
on every platform. Run `dotnet yamllint help rules` for the full list of rules.

### .config/dotnet-tools.json

The linters are pinned as .NET local tools in `.config/dotnet-tools.json`. In a repository built from the template, the
manifest also pins the compliance tools that its `lint.ps1` runs (ReqStream, VersionMark, ReviewMark, and SysML2Tools);
this repository has no requirements, reviews, or model, so it pins only the three linters. If the consuming project
already has a tool manifest, merge these tools into it rather than replacing the file. Take the entries, with their
current versions, from the [TemplateDotNetTool tool manifest][template-manifest]; the package IDs are
`demaconsulting.lintmark`, `demaconsulting.textlint.tool`, and `demaconsulting.yamllint.tool`.

Install the pinned tools with `dotnet tool restore`. The lint scripts run it before linting.

## Running Linting

The lint scripts are the single source of truth for linting: developers run them locally and the CI pipeline runs
them, so the rules are defined in only one place. To use them in your own repository, take `fix.ps1`, `lint.ps1`,
`.gitattributes`, and the lint configuration files from the Agents [`template` branch][template], and
`scripts/ProjectScripts.psm1` from the [Agents release zip][agents-releases]. Remove the checks that do not apply yet
(for example ReqStream before the project has requirements).

`lint.ps1` and `fix.ps1` follow the same script contract as `build.ps1` in the
[template projects](https://github.com/demaconsulting/TemplateDotNetTool):

- **A scope is required.** Run with no arguments, a script prints its usage and exits 1; `-Help` prints the
  usage and exits 0.
- **`-All`** runs the full job. `lint.ps1 -All` is the CI/CD merge gate.
- **`-Changed [-Base <ref>]`** limits the run to what the files changed since `origin/main` (plus uncommitted
  files) affect.
- **`-Check <names>`** runs only the named checks or fixers.
- **`-DryRun`** prints what would run without running anything.

The shared scoping logic lives in `scripts/ProjectScripts.psm1`. Copy it unchanged and never edit it;
repository-specific checks and fixers go in the `[PROJECT-SPECIFIC]` blocks of the scripts.

### fix.ps1 — Auto-fix

`fix.ps1` applies the available auto-fixers and always exits 0 when it runs. Run it after making changes to
automatically handle formatting so that agents and developers do not need to respond to lint output.

It handles:

- **YAML formatting** via `dotnet yamllint --fix`
- **Markdown formatting** via `dotnet lintmark --fix`
- **C# formatting** via `dotnet format` (when a `.sln` or `.slnx` file is present)

Running locally:

```powershell
./fix.ps1 -Changed   # while iterating: only the changed files
./fix.ps1 -All       # before opening a pull request
```

### lint.ps1 — Lint checks

`lint.ps1` runs the lint checks and reports failures. It exits 1 if any check fails. Use it as the
CI/CD merge gate and during pre-PR cleanup.

In a repository built from the template, it checks:

- **YAML** via `dotnet yamllint`
- **Spelling** via `dotnet textlint`
- **Markdown** via `dotnet lintmark`
- **Compliance tools** via `reqstream`, `versionmark`, `reviewmark`, and `sysml2tools`
- **C# formatting** via `dotnet format --verify-no-changes`

A repository keeps only the checks that apply to it. This repository, for example, runs YAML, spelling, and Markdown
checks plus a guard for the review checklist; run `./lint.ps1 -Help` to see a repository's checks.

In CI/CD:

```yaml
- name: Setup dotnet
  uses: actions/setup-dotnet@v6
  with:
    dotnet-version: 10.x

- name: Restore Tools
  run: dotnet tool restore

- name: Run linters
  shell: pwsh
  run: ./lint.ps1 -All
```

Running locally:

```powershell
./lint.ps1 -Changed   # while iterating: only the checks whose inputs changed
./lint.ps1 -All       # before opening a pull request
```

Run `./lint.ps1 -Help` or `./fix.ps1 -Help` for the full list of switches and check names.

[template-manifest]: https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.config/dotnet-tools.json
[lintmark]: https://github.com/demaconsulting/LintMark
[textlint]: https://github.com/demaconsulting/TextLint
[yamllint]: https://github.com/demaconsulting/YamlLint
[agents-releases]: https://github.com/demaconsulting/Agents/releases
[template]: https://github.com/demaconsulting/Agents/tree/template
