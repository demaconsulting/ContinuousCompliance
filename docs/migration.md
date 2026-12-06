# Adopting Continuous Compliance in Existing Projects

An existing project can adopt Continuous Compliance one stage at a time, without stopping development. Each stage adds
one kind of evidence, runs in report-only mode until the existing gaps are closed, and only then starts failing the
build. This guide lists the stages in a low-risk order, using the DEMA tools as the example.

*The tool-independent idea: [Overview](concepts/overview.md#green-first-then-enforce).*

## Guiding Principles

- **One stage at a time**: add each stage on its own; do not introduce linting, requirements enforcement, and file
  reviews at once.
- **Green first**: run each new gate in report-only mode until the existing failures are resolved, then enforce it.
- **Match the existing process**: Continuous Compliance adds automation around your current practices; it needs no
  new branching strategy, issue tracker, or workflow.
- **Document what exists**: describe the software as it is before planning what it should become.

## Getting the Files

Start from the shared files rather than writing them by hand:

- The [Agents](https://github.com/demaconsulting/Agents) release zip provides `AGENTS.md`, the agent roles and
  standards, and `scripts/ProjectScripts.psm1` for `build.ps1`, `lint.ps1`, and `fix.ps1`.
- The Agents [`template` branch][template] provides the reference layout and starter files (lint configuration,
  `requirements.yaml`, `.reviewmark.yaml`, `.fileassert.yaml`, `.versionmark.yaml`, and the `docs/` folders).
- [TemplateDotNetTool][template-tool] and [TemplateDotNetLibrary][template-library] show the complete pipeline,
  including the current tool pins.

## Migration Checklist

### Stage 1: Linting

Linting is the lowest-risk start: it depends on nothing else and needs one CI job.

- [ ] Copy `lint.ps1`, `fix.ps1`, `scripts/ProjectScripts.psm1`, `.gitattributes` (LF line endings, which YamlLint
  expects), and the lint configuration files (`.lintmark.yaml`, `.textlint.yaml`, `.yamllint.yaml`) into the
  repository root, and add the linters to `.config/dotnet-tools.json`
- [ ] Remove the checks in `lint.ps1` that do not apply yet (for example ReqStream before Stage 4)
- [ ] Run `./fix.ps1 -All` to apply the automatic fixes, then `./lint.ps1 -All`, and resolve the remaining errors
- [ ] Add a quality-checks job to the CI pipeline that runs `./lint.ps1 -All`

See [Linting](linting.md).

### Stage 2: Tool Version Capture

VersionMark records which tool versions each CI job used. It only produces a report, so it cannot break the build.

- [ ] Add `.versionmark.yaml` listing the tools your jobs use
- [ ] Add a VersionMark capture step to each CI job
- [ ] Add a VersionMark publish step to the documentation (or release) job

See [Tool Version Capture](tool-versions.md).

### Stage 3: Static Analysis

Mature projects often run SonarCloud and CodeQL already; then this stage only adds reports.

- [ ] Add SonarScanner around the build and test steps, and a CodeQL job, if they are not there yet
- [ ] Add SonarMark and SarifMark reporting steps to the documentation job, without `--enforce`
- [ ] Resolve the existing findings, then add `--enforce`

See [Static Analysis](static-analysis.md).

### Stage 4: Requirements

This is the largest step. Document what the software already does, rather than redesigning it.

- [ ] Add ReqStream to the tool manifest and create the root `requirements.yaml` with `root-tags`
- [ ] Add requirement files under `docs/reqstream/`: the system requirements first, then subsystems and units, then
  OTS items and the quality outcomes they serve
- [ ] Link each requirement to the existing tests that prove it
- [ ] Run ReqStream without `--enforce` and read the trace matrix
- [ ] Close the gaps: write tests for unproven requirements, or retire requirements that no longer apply
- [ ] Add the ReqStream lint check and the tracing step to CI, then add `--enforce`

See [Requirements Enforcement](requirements.md).

### Stage 5: Architecture and Design

Describe the structure that the requirements already imply, so reviewers and agents can navigate it.

- [ ] Write `docs/design/introduction.md` with the software structure and folder layout
- [ ] Add the SysML2 model under `docs/sysml2/` and the SysML2Tools lint check
- [ ] Add one design document per system, subsystem, and unit, starting with the parts that change most

See [Architecture Model](architecture-model.md) and [Design and Verification Documentation](design.md).

### Stage 6: Verification Design

Record how each item is verified, starting from the tests that already exist.

- [ ] Add `docs/verification/` mirroring `docs/design/`
- [ ] For each OTS item, record which evidence proves it (self-validation, file assertions, or tests)

See [Self-Validation and OTS Evidence](self-validation.md).

### Stage 7: File Reviews

File reviews make every reviewable file part of a current, signed review. They matter most in regulated projects,
but the review plan alone is useful to any team.

- [ ] Add ReviewMark to the tool manifest and create `.reviewmark.yaml` with the `needs-review` patterns and the
  review-set hierarchy
- [ ] Choose an evidence store (for example a `reviews` branch) and add its `index.json`
- [ ] Generate the review plan and report in CI without `--enforce`
- [ ] Review each review-set against the [review checklist](review-template/review-template.md), sign the records,
  store them, and re-index
- [ ] Add `--enforce` once every review-set is Current

See [File Reviews](file-reviews.md).

### Stage 8: PDF Document Generation

PDF generation collects the documents of the earlier stages into archival PDFs, so it comes after them.

- [ ] Add PandocTool, WeasyprintTool, and CanvasNet to the tool manifest, and write the CanvasNet Pandoc shim
- [ ] Add a folder with `title.txt`, `introduction.md`, and `definition.yaml` for each document, and the shared
  `docs/template/template.html`
- [ ] Add the Pandoc and WeasyPrint steps to the documentation job, and attach the PDFs to releases

See [PDF Document Generation](pdf-generation.md).

### Stage 9: File Assertions

FileAssert checks each generated document, and its results prove that Pandoc and WeasyPrint work.

- [ ] Add FileAssert to the tool manifest and create `.fileassert.yaml` with one tag per document group
- [ ] Add an assertion step after each document group, FileAssert self-validation before ReqStream, and a final
  `requirements` assertion step after ReqStream
- [ ] Confirm that ReqStream picks up the FileAssert results as evidence

See [File Assertions](file-assertions.md).

## Handling Existing Documentation

Most projects already have documentation. Bring it in gradually:

1. **Audit**: decide which documents become managed (linted, reviewed, and published) and which stay informal notes.
2. **Lint first**: run LintMark and TextLint on the managed documents and fix the errors before adding them.
3. **One document at a time**: add each document to the PDF generation, check the output, then move on.

## Handling Existing Tests

ReqStream links requirements to tests by name. With an existing test suite:

1. **Do not rename passing tests** just to match a convention; renaming breaks links and may affect other tooling.
2. **Add requirements for what the tests already verify** before writing requirements for untested areas.
3. **Grow coverage gradually**: once the existing tests are linked, add requirements and tests for the gaps.

## Rollback Considerations

Every stage can be removed on its own. If a stage causes problems, take it out of the pipeline without affecting the
others; the documents it already produced stay in the release history.

[template]: https://github.com/demaconsulting/Agents/tree/template
[template-library]: https://github.com/demaconsulting/TemplateDotNetLibrary
[template-tool]: https://github.com/demaconsulting/TemplateDotNetTool
