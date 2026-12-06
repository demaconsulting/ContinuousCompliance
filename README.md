# Continuous Compliance

[![License](https://img.shields.io/github/license/demaconsulting/ContinuousCompliance?style=plastic)](LICENSE)

**Continuous Compliance means software that keeps proving it does what it claims.** Every change to the code
automatically produces the evidence (requirements traced to passing tests, current reviews, quality results, and the
exact tools used), so a release is always ready to audit instead of being made ready at the last minute.

In one minute:

- **Claims are written down** as requirements, next to the code.
- **Every claim is linked to evidence**, such as a passing test, and a missing link fails the build.
- **Evidence is produced on every change** by the CI pipeline, never assembled by hand before a release.
- **Evidence is only valid for what it describes**: a changed file makes its review stale, and the build says so.
- **Every release carries its evidence** as documents an auditor can read without access to the build system.

The idea does not depend on any tool. This repository explains the idea first, then the open-source tools DEMA
Consulting built to practice it, and hosts the formal review checklist those tools use.

| If you want to… | Read |
| :--- | :--- |
| Understand the idea and its benefits | [Part 1](#part-1-the-idea), then [the concepts](docs/concepts/overview.md) |
| See how DEMA Consulting does it | [Part 2](#part-2-how-dema-consulting-does-it), then [the tooling](docs/tooling.md) |
| Use the formal review checklist | [Part 3](#part-3-the-review-checklist) |
| Adopt it in an existing project | [Adopting Continuous Compliance](docs/migration.md) |

## Part 1: The Idea

Continuous Compliance moves compliance work from the end of a project into every change, so the evidence that the
software does what it claims is produced, checked, and kept current automatically.

### Why

When compliance is a last-mile activity, a checklist ticked before release, the same problems keep coming back:

- **Last-minute surprises**: audits find missing tests or stale documents days before a deadline.
- **Inconsistency**: quality checks are applied differently, or not at all, from build to build.
- **Documentation drift**: requirements, trace matrices, and reports are written once and never updated.
- **Manual effort**: gathering evidence is slow, error-prone, and does not scale.

The root cause is timing. Every problem found at release time costs far more to fix than if it had been found at the
change that caused it.

### What

Continuous Compliance makes every change, on every CI run:

- ✅ **Enforce** consistent formatting and spelling of code and documents.
- ✅ **Verify** that every requirement is proven by passing tests, on every supported platform.
- ✅ **Check** code quality and security with static analysis.
- ✅ **Record** the exact tools and versions that built the software.
- ✅ **Confirm** that every reviewable file is covered by a review that matches its current content.
- ✅ **Generate** the release documents, so the evidence is current with every build.

Problems surface at the change that introduced them, and every release ships with documents that show it meets its
requirements.

### Benefits

The benefits start with everyday development and grow for regulated work.

#### For All Development Teams

- **Catch problems early**: issues are found at the commit that introduced them, not at release time.
- **Always-current documents**: build notes, quality reports, requirements, and trace matrices are regenerated on every
  build, so they are never stale.
- **Faster audits**: the evidence is already generated and attached to every release; there is nothing to chase.
- **Transparent quality**: requirement coverage and code quality are visible to the whole team at all times.
- **Lower overhead**: automation replaces the manual evidence-gathering sprint before each release.
- **Safer AI assistance**: coding agents can read the same rules and evidence, so they produce compliant changes and
  the pipeline catches the rest.

#### Additional Benefits for Regulated Industries

Regulated domains (medical devices, automotive, avionics, industrial control) must show documented proof that software
meets its requirements before it can be certified. Continuous Compliance addresses this directly:

- **Traceability**: every requirement is linked to tests, and every test result is archived with the release.
- **Justifications**: the reason for each requirement is recorded with the requirement.
- **Repeatable process**: the same pipeline enforces the same gates on every build, removing human variability.
- **Standards alignment**: the requirements → tests → evidence model maps naturally onto IEC 62304, IEC 62443,
  DO-178C, ISO 26262, and similar standards.

### Repository Model

Continuous Compliance works best with one repository per deliverable package. Each repository is a self-contained
machine that produces one package and its complete set of evidence.

- Every repository has a clear scope: one package, one set of requirements, one release.
- Each release is independently auditable: all evidence comes from the same source and version.
- Teams can adopt the approach one repository at a time.

A monorepo that builds many packages can still apply individual stages (linting, static analysis, requirements
enforcement), but it needs its own scoping to produce meaningful per-package evidence.

### Learn More About the Idea

The concept pages refine each part of the idea without depending on any particular tool:

- [Overview](docs/concepts/overview.md): claims and evidence, continuously; the principles behind the practice
- [The Evidence Model](docs/concepts/evidence-model.md): the chain from requirement to signed review, and what a
  release carries
- [Software Items and Architecture](docs/concepts/software-items.md): describing the software once, so everything else
  can follow its structure
- [Reviews](docs/concepts/reviews.md): review-sets, currency by fingerprint, checklists, and signed records
- [OTS Items and Tool Evidence](docs/concepts/ots-and-tool-evidence.md): proving that third-party software and the
  tools themselves work
- [Agent-Assisted Development](docs/concepts/agent-assisted-development.md): how AI coding agents fit, and why
  compliance helps them
- [Choosing Tools](docs/concepts/choosing-tools.md): the capabilities you need, and the tools that can provide them

## Part 2: How DEMA Consulting Does It

DEMA Consulting practices Continuous Compliance with small, open-source .NET tools, one standard GitHub Actions
pipeline, a shared set of AI-agent instructions, and two template repositories. They are one way to do it; any tools
that produce the same evidence will do.

### The Pipeline at a Glance

Every repository runs the same jobs on every push and pull request:

1. **Quality checks**: linting and the compliance tools' configuration checks.
2. **Build and test** on Windows, Linux, and macOS, with SonarCloud analysis; **CodeQL** in parallel.
3. **Integration test** (tools only): the packaged tool validates itself on each platform and .NET runtime.
4. **Build documents**: every release document is generated and checked, then requirements are traced to all
   collected test results.
5. **Release**: the documents are attached to the GitHub release and the package is published.

### The Tools

| Evidence | DEMA tool |
| :--- | :--- |
| Requirements traced to passing tests | [ReqStream][reqstream] |
| Reviews current for the exact file content | [ReviewMark][reviewmark] |
| Tool versions of every CI job | [VersionMark][versionmark] |
| Build notes from the Git history and issues | [BuildMark][buildmark] |
| SonarQube or SonarCloud quality results | [SonarMark][sonarmark] |
| CodeQL (SARIF) analysis results | [SarifMark][sarifmark] |
| Checks on generated files and documents | [FileAssert][fileassert] |
| Software structure as a model and diagrams | [SysML2Tools][sysml2tools] |
| Markdown, spelling, and YAML linting | [LintMark][lintmark], [TextLint][textlint], [YamlLint][yamllint] |
| Diagrams in documents | [CanvasNet][canvasnet] |
| Agent roles, standards, and scripts | [Agents][agents] |

[DEMA Consulting Tooling](docs/tooling.md) has the full catalog, including ApiMark, DocDown, ReviewCenter, HelpCards,
SpdxTool, and the repackaged Pandoc and WeasyPrint.

### Release Documents

Every release of a DEMA tool or library carries nine PDF/A-3u documents: Build Notes, User Guide, Code Quality,
Requirements, Trace Matrix, Review Plan, Review Report, Software Design, and Software Verification Design.

### Agents and Templates

The [Agents](https://github.com/demaconsulting/Agents) repository delivers `AGENTS.md`, the agent roles, the standards,
the skills, and the project scripts to every repository as a release zip; its `template` branch is the reference
layout. [TemplateDotNetTool](https://github.com/demaconsulting/TemplateDotNetTool) and
[TemplateDotNetLibrary](https://github.com/demaconsulting/TemplateDotNetLibrary) show the whole pipeline working and are
the recommended starting point for new projects.

### Guides

Each guide covers one part of the DEMA toolchain:

- [DEMA Consulting Tooling](docs/tooling.md): the catalog, the pipeline, and where the shared files come from
- [Linting](docs/linting.md): LintMark, TextLint, YamlLint, and the lint scripts
- [Tool Version Capture](docs/tool-versions.md): VersionMark
- [Static Analysis](docs/static-analysis.md): SonarMark and SarifMark
- [Requirements Enforcement](docs/requirements.md): ReqStream
- [Architecture Model](docs/architecture-model.md): SysML2Tools
- [Design and Verification Documentation](docs/design.md): the design and verification documents
- [File Reviews](docs/file-reviews.md): ReviewMark, review-sets, evidence storage, and signing
- [Self-Validation and OTS Evidence](docs/self-validation.md): how every tool in the pipeline is shown to work
- [Build Notes Generation](docs/build-notes.md): BuildMark
- [PDF Document Generation](docs/pdf-generation.md): Pandoc, WeasyPrint, and CanvasNet
- [File Assertions](docs/file-assertions.md): FileAssert
- [AI Coding Agents](docs/agentic.md): agent roles, standards, skills, and formal reviews
- [Environment Setup](docs/environment-setup.md): a local development environment
- [Adopting Continuous Compliance](docs/migration.md): an incremental path for existing projects
- [Troubleshooting](docs/troubleshooting.md): common problems and their fixes

## Part 3: The Review Checklist

This repository hosts the formal review checklist that DEMA reviews use, whether a person or an AI agent performs
them: [`docs/review-template/review-template.md`](docs/review-template/review-template.md), with a Word copy for
signing. DEMA's formal-review agents download it at runtime from

<https://github.com/demaconsulting/ContinuousCompliance/raw/refs/heads/main/docs/review-template/review-template.md>

so its path never changes, and its checks are only ever added, never removed or reordered. See
[File Reviews](docs/file-reviews.md#review-checklist) for how it is used, and the checklist's
[README](docs/review-template/README.md) for its change rules.

## License

Copyright (c) DEMA Consulting. Licensed under the [MIT License](LICENSE).

[agents]: https://github.com/demaconsulting/Agents
[buildmark]: https://github.com/demaconsulting/BuildMark
[canvasnet]: https://github.com/demaconsulting/CanvasNet
[fileassert]: https://github.com/demaconsulting/FileAssert
[lintmark]: https://github.com/demaconsulting/LintMark
[reqstream]: https://github.com/demaconsulting/ReqStream
[reviewmark]: https://github.com/demaconsulting/ReviewMark
[sarifmark]: https://github.com/demaconsulting/SarifMark
[sonarmark]: https://github.com/demaconsulting/SonarMark
[sysml2tools]: https://github.com/demaconsulting/SysML2Tools
[textlint]: https://github.com/demaconsulting/TextLint
[versionmark]: https://github.com/demaconsulting/VersionMark
[yamllint]: https://github.com/demaconsulting/YamlLint
