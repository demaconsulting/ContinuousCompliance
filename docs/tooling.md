# DEMA Consulting Tooling

DEMA Consulting puts Continuous Compliance into practice with small, open-source .NET tools, a shared set of AI-agent
instructions, and two template repositories. Each tool produces or checks one kind of evidence, and one standard GitHub
Actions pipeline runs them all on every change. The tools are one way to do it: any tool that produces the same
evidence will do.

*The tool-independent idea: [Overview](concepts/overview.md) and [Choosing Tools](concepts/choosing-tools.md).*

## At a Glance

Each line pairs a kind of evidence with the DEMA tool that produces or checks it.

| Evidence | DEMA tool |
| :--- | :--- |
| Requirements traced to passing tests | [ReqStream][reqstream] |
| Reviews that are current for the exact file content | [ReviewMark][reviewmark] |
| Versions of every tool used in every CI job | [VersionMark][versionmark] |
| Build notes: what changed, what was fixed, what is open | [BuildMark][buildmark] |
| Code-quality results from SonarQube or SonarCloud | [SonarMark][sonarmark] |
| Static-analysis results from CodeQL (or any SARIF producer) | [SarifMark][sarifmark] |
| Checks on generated files and documents | [FileAssert][fileassert] |
| Software structure, as a model and as diagrams | [SysML2Tools][sysml2tools] |
| Consistent Markdown, spelling, and YAML | [LintMark][lintmark], [TextLint][textlint], [YamlLint][yamllint] |
| Release documents as archival PDFs | [PandocTool][pandoctool], [WeasyprintTool][weasyprinttool] |
| Diagrams drawn into the documents | [CanvasNet][canvasnet] |
| Agent instructions, standards, and project scripts | [Agents][agents] |

## The Pipeline

Every repository runs the same pipeline on every push and pull request. Jobs run from cheap to expensive, so a
problem fails the build as early as possible, and each job uploads its evidence for the last job to collect.

```mermaid
flowchart LR
    Q[Quality checks] --> B[Build and test<br/>Windows, Linux, macOS]
    Q --> C[CodeQL]
    B --> I[Integration test<br/>tools only]
    B --> D[Build documents]
    C --> D
    I --> D
    D --> R[Release]
```

- **Quality checks**: restores the pinned tools, self-validates the linters, and runs `lint.ps1 -All`. Evidence:
  linter self-validation results and a clean lint run.
- **Build and test**: builds and tests on Windows, Linux, and macOS under SonarScanner, then packs. Evidence: test
  results (TRX) per operating system and target framework, coverage, the SonarCloud analysis, and a package with an
  SBOM.
- **CodeQL**: builds the code for CodeQL security and quality analysis. Evidence: a SARIF file.
- **Integration test** (tools only): installs the package on each operating system and .NET runtime and runs its
  `--validate`. Evidence: self-validation results per combination.
- **Build documents**: generates every release document, checks each with FileAssert, then runs ReqStream with
  `--enforce`. Evidence: the release documents and the trace matrix.
- **Release**: attaches the documents to the GitHub release and publishes the package to NuGet.org.

Libraries skip the integration-test job, because their tests already run on each platform in the build job. The
pipeline lives in `.github/workflows/build.yaml` of [TemplateDotNetTool][template-tool] and
[TemplateDotNetLibrary][template-library].

## Release Documents

Every release of a DEMA tool or library carries nine PDF/A-3u documents, generated from Markdown by the pipeline and
attached to the GitHub release.

| Document | Contents |
| :--- | :--- |
| Build Notes | Changes, bugs fixed, known issues, and the tool versions of every CI job |
| User Guide | How to install and use the software |
| Code Quality | SonarCloud quality gate, issues, and hot spots; CodeQL findings |
| Requirements | Every requirement with its justification |
| Trace Matrix | Each requirement with the tests that prove it and their results |
| Review Plan | Every file that needs review and the review-set that covers it |
| Review Report | Whether each review-set is Current, Stale, Missing, or Failed |
| Software Design | The architecture and the design of each software item, with diagrams drawn from the model |
| Software Verification Design | How each software item is verified, and the evidence for each OTS item |

## Tool Catalog

The taglines below are those of each tool's own README; follow the link for details. Most DEMA tools serve
`help` topics (for example `dotnet reqstream help`), so people and AI agents can ask the tool directly, and every DEMA
tool in the pipeline except the repackaged PandocTool and WeasyprintTool has a built-in `--validate`
self-validation; FileAssert checks the output of those two instead (see
[Self-Validation and OTS Evidence](self-validation.md)).

### Evidence and Traceability

These tools produce the evidence a release is judged by.

| Tool | Tagline | Guide |
| :--- | :--- | :--- |
| [ReqStream][reqstream] | Requirements traced to test results | [Requirements](requirements.md) |
| [ReviewMark][reviewmark] | File-review evidence tracked by SHA256 hash | [File Reviews](file-reviews.md) |
| [VersionMark][versionmark] | Tool versions captured from CI/CD jobs | [Tool Versions](tool-versions.md) |
| [BuildMark][buildmark] | Markdown build notes from GitHub or Azure DevOps | [Build Notes](build-notes.md) |
| [SonarMark][sonarmark] | Code quality reports from SonarQube or SonarCloud | [Static Analysis](static-analysis.md) |
| [SarifMark][sarifmark] | Markdown reports from SARIF analysis results | [Static Analysis](static-analysis.md) |
| [FileAssert][fileassert] | File content checks from a YAML test suite | [File Assertions](file-assertions.md) |

### Structure and Documents

These tools describe the software and turn Markdown into release documents.

- [SysML2Tools][sysml2tools]: parses SysML v2 text models and renders them as nested block diagrams. Guide:
  [Architecture Model](architecture-model.md).
- [CanvasNet][canvasnet]: "Every format in, crisp pictures out": draws SVG, Mermaid, PlantUML, Vega-Lite, OpenSCAD,
  MathML, PDF, PowerPoint, and Visio in pure .NET, and includes the Pandoc filter that puts the pictures into the
  documents. Guide: [PDF Document Generation](pdf-generation.md).
- [PandocTool][pandoctool] and [WeasyprintTool][weasyprinttool]: the Pandoc converter and the WeasyPrint
  HTML-to-PDF renderer, repackaged as .NET tools so their versions are pinned like any other tool. They have no
  self-validation; FileAssert checks their output instead. Guide: [PDF Document Generation](pdf-generation.md).
- [ApiMark][apimark]: Markdown API reference from .NET, C++ and VHDL, written for gradual disclosure to AI agents, and
  able to ship inside the NuGet package. See [Packaging Evidence](#packaging-evidence).
- [DictionaryMark][dictionarymark]: Markdown glossaries from YAML dictionary files.

### Linting

These tools keep documentation and configuration consistent. They are .NET tools, so linting needs no Node.js or
Python.

| Tool | Tagline | Guide |
| :--- | :--- | :--- |
| [LintMark][lintmark] | Markdown linting and formatting | [Linting](linting.md) |
| [TextLint][textlint] | A spell checker for Markdown and source code | [Linting](linting.md) |
| [YamlLint][yamllint] | YAML linting and fixing for .NET | [Linting](linting.md) |
| [Ste100Mark][ste100mark] | An ASD-STE100 prose linter for Markdown documents (optional) | Its README |

### Reviews and Agents

These tools and assets support the people and AI agents doing the work and reviewing it.

- [Agents][agents]: the shared `AGENTS.md`, agent roles, standards, skills, and project scripts, delivered as a release
  zip; its `template` branch is the reference repository layout. Guide: [AI Coding Agents](agentic.md).
- [Review checklist](review-template/review-template.md): the formal review checklist that review agents download and
  human reviewers sign. Guide: [File Reviews](file-reviews.md).
- [ReviewCenter][reviewcenter]: a web service for formal reviews of file sets, with per-reviewer checklist ballots,
  re-authenticated sign-off, and a hash-chained audit trail. It has not been released yet.
- [DocDown][docdown]: PDF and Office documents as Markdown, so agents can read specifications and data sheets.
- [HelpCards][helpcards]: Markdown help cards for people and agents; the library behind the tools' `help` commands.

### Supply Chain and Test Results

These packages carry evidence that travels with the product.

- [SpdxTool][spdxtool]: SPDX SBOM editing from the CLI or MSBuild.
- [SpdxWorkflows][spdxworkflows]: standard SpdxTool workflows that capture build-tool versions and enrich SBOMs.
- [TestResults][testresults]: TRX and JUnit results for .NET code; the tools use it to write their self-validation
  results.
- [VHDLTest][vhdltest]: a VHDL test bench runner with TRX or JUnit results, so VHDL tests are traced like any other.

## Packaging Evidence

Each package carries evidence about itself, so a consumer does not need access to the source repository.

- **SBOM**: DEMA packages generate an SPDX software bill of materials during `dotnet pack`
  (`Microsoft.Sbom.Targets`); SpdxTool and SpdxWorkflows decorate and enrich SBOMs where more detail is needed.
- **Source link and deterministic builds**: packages are built with SourceLink and `ContinuousIntegrationBuild` in CI,
  so a debugger and an auditor can map the binary back to the exact commit.
- **API reference in the package**: libraries that use the ApiMark MSBuild integration ship their Markdown API
  reference inside the NuGet package and can fail the build on undocumented public API.
- **Trusted publishing**: releases publish to NuGet.org through short-lived credentials from the CI run, not stored
  API keys.

## Where Things Come From

A repository gets its compliance setup from three places, so improvements reach every repository the same way.

- **[Agents][agents] release zip**: `AGENTS.md`, `.github/agents/`, `.github/standards/`, `.github/skills/`, and
  `scripts/ProjectScripts.psm1` (the shared logic behind `build.ps1`, `lint.ps1`, and `fix.ps1`). Extract a newer
  release to update.
- **Agents `template` branch**: the reference repository layout (`docs/`, `requirements.yaml`, `.reviewmark.yaml`,
  `.fileassert.yaml`, `.versionmark.yaml`, lint configuration) that the template-sync agent compares against; see its
  [repository map][repository-map].
- **[TemplateDotNetTool][template-tool] and [TemplateDotNetLibrary][template-library]**: working examples of the whole
  pipeline, including the current tool pins in `.config/dotnet-tools.json`.

## Working Locally

Three PowerShell scripts run the same checks locally as CI, so problems are found before a push.

- `pwsh ./fix.ps1 -Changed` applies the auto-fixers (Markdown, YAML, C# formatting) to what changed.
- `pwsh ./lint.ps1 -Changed` runs the lint checks whose inputs changed; `-All` is the CI merge gate.
- `pwsh ./build.ps1 -Changed` builds and tests the projects a change affects; `-All` is the full build.

Each script needs a scope: run it with `-Help` for its switches, and add `-DryRun` to see what would run.

## Guides

The guides below explain each part of the DEMA toolchain in more detail.

- [Linting](linting.md): LintMark, TextLint, YamlLint, and the lint scripts
- [Tool Version Capture](tool-versions.md): VersionMark
- [Static Analysis](static-analysis.md): SonarMark and SarifMark
- [Requirements Enforcement](requirements.md): ReqStream
- [Architecture Model](architecture-model.md): SysML2Tools
- [Design and Verification Documentation](design.md): what the design and verification documents contain
- [File Reviews](file-reviews.md): ReviewMark, review-sets, evidence storage, signing, and the review checklist
- [Self-Validation and OTS Evidence](self-validation.md): how every tool in the pipeline is shown to work
- [Build Notes Generation](build-notes.md): BuildMark
- [PDF Document Generation](pdf-generation.md): Pandoc, WeasyPrint, and CanvasNet
- [File Assertions](file-assertions.md): FileAssert
- [AI Coding Agents](agentic.md): agent roles, standards, skills, and formal reviews
- [Environment Setup](environment-setup.md): a local development environment
- [Adopting Continuous Compliance](migration.md): an incremental path for existing projects
- [Troubleshooting](troubleshooting.md): common problems and their fixes

[agents]: https://github.com/demaconsulting/Agents
[apimark]: https://github.com/demaconsulting/ApiMark
[buildmark]: https://github.com/demaconsulting/BuildMark
[canvasnet]: https://github.com/demaconsulting/CanvasNet
[dictionarymark]: https://github.com/demaconsulting/DictionaryMark
[docdown]: https://github.com/demaconsulting/DocDown
[fileassert]: https://github.com/demaconsulting/FileAssert
[helpcards]: https://github.com/demaconsulting/HelpCards
[lintmark]: https://github.com/demaconsulting/LintMark
[pandoctool]: https://github.com/demaconsulting/PandocTool
[reqstream]: https://github.com/demaconsulting/ReqStream
[repository-map]: https://github.com/demaconsulting/Agents/blob/template/repository-map.md
[reviewcenter]: https://github.com/demaconsulting/ReviewCenter
[reviewmark]: https://github.com/demaconsulting/ReviewMark
[sarifmark]: https://github.com/demaconsulting/SarifMark
[sonarmark]: https://github.com/demaconsulting/SonarMark
[spdxtool]: https://github.com/demaconsulting/SpdxTool
[spdxworkflows]: https://github.com/demaconsulting/SpdxWorkflows
[ste100mark]: https://github.com/demaconsulting/Ste100Mark
[sysml2tools]: https://github.com/demaconsulting/SysML2Tools
[template-library]: https://github.com/demaconsulting/TemplateDotNetLibrary
[template-tool]: https://github.com/demaconsulting/TemplateDotNetTool
[testresults]: https://github.com/demaconsulting/TestResults
[textlint]: https://github.com/demaconsulting/TextLint
[versionmark]: https://github.com/demaconsulting/VersionMark
[vhdltest]: https://github.com/demaconsulting/VHDLTest
[weasyprinttool]: https://github.com/demaconsulting/WeasyprintTool
[yamllint]: https://github.com/demaconsulting/YamlLint
