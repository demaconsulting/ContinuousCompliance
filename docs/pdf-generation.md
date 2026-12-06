# PDF Document Generation

Release documents are written in Markdown, so they live beside the code and change with it, and the pipeline turns
them into archival PDFs on every build. Pandoc converts the Markdown to HTML (drawing any diagrams on the way), and
WeasyPrint renders the HTML to PDF/A-3u. FileAssert then checks each document.

*The tool-independent idea: [The Evidence Model](concepts/evidence-model.md#what-a-release-carries).*

This means that all release documents are:

- **Always accurate**: generated on every build from the same sources the tools produce.
- **Consistently styled**: one HTML template gives every document the same look.
- **Archivable**: produced as PDF/A-3u, an ISO format designed for long-term archiving.

## Documents Produced

Each document has a folder under `docs/` with a hand-written part, a Pandoc definition, and a `generated/` subfolder
for the parts the tools write (never committed). The PDFs are written to `docs/generated/`.

| Document | Folder | Generated input |
| :--- | :--- | :--- |
| Build Notes | `docs/build_notes/` | BuildMark build notes and VersionMark tool versions |
| User Guide | `docs/user_guide/` | None (hand-written) |
| Code Quality | `docs/code_quality/` | SonarMark and SarifMark reports |
| Requirements | `docs/requirements_doc/` | ReqStream requirements and justifications |
| Trace Matrix | `docs/requirements_report/` | ReqStream trace matrix |
| Review Plan | `docs/code_review_plan/` | ReviewMark review plan |
| Review Report | `docs/code_review_report/` | ReviewMark review report |
| Software Design | `docs/design/` | SysML2Tools diagrams (the design documents themselves are hand-written) |
| Software Verification Design | `docs/verification/` | None (hand-written) |

## Stage 1: Markdown to HTML with Pandoc

[Pandoc](https://pandoc.org/) converts the Markdown of each document into one self-contained HTML file. DEMA projects
run it through [PandocTool](https://github.com/demaconsulting/PandocTool) (NuGet package `DemaConsulting.PandocTool`,
command `dotnet pandoc`), a repackaging of Pandoc as a .NET tool, so the version is pinned in the tool manifest like
every other tool.

### Configuration

Each document folder has a `title.txt` with the document metadata and a `definition.yaml` with the Pandoc options:

```yaml
# docs/user_guide/definition.yaml
resource-path:
  - docs/user_guide
  - docs/template
input-files:
  - docs/user_guide/title.txt
  - docs/user_guide/introduction.md
template: template.html
table-of-contents: true
number-sections: true
embed-resources: true
filters:
  - docs/filters/canvasnet.lua
```

```yaml
# docs/user_guide/title.txt
---
title: MyProject User Guide
subtitle: One line about the project
author: DEMA Consulting
description: User guide
lang: en-US
keywords:
  - MyProject
  - User Guide
---
```

`title.txt` also sets the PDF metadata that FileAssert checks; see [File Assertions](file-assertions.md). The shared
HTML template lives in `docs/template/template.html`.

### Invocation

```bash
dotnet pandoc \
  --defaults docs/user_guide/definition.yaml \
  --metadata version="$VERSION" \
  --metadata date="$(date +'%Y-%m-%d')" \
  --output docs/user_guide/generated/user_guide.html
```

### Diagrams with CanvasNet

The `filters` entry runs the [CanvasNet](https://github.com/demaconsulting/CanvasNet) Pandoc filter, which turns
diagrams in the Markdown into pictures while the document is built. It draws Mermaid, PlantUML, Vega-Lite, OpenSCAD,
MathML, and SVG sources, as well as pages of PDF, PowerPoint, and Visio files, in pure .NET: no browser, Node.js, or
Java is needed.

The Lua shim `docs/filters/canvasnet.lua` connects Pandoc to the CanvasNet .NET tool. Write it with
`dotnet canvasnet pandoc-filter --write-shim docs/filters/canvasnet.lua` after adding the tool to the manifest, and
again after updating the tool. Run `dotnet canvasnet help pandoc` for the filter's attributes and options.

## Stage 2: HTML to PDF with WeasyPrint

[WeasyPrint](https://weasyprint.org/) renders the HTML and its CSS to PDF. DEMA projects run it through
[WeasyprintTool](https://github.com/demaconsulting/WeasyprintTool) (NuGet package `DemaConsulting.WeasyprintTool`,
command `dotnet weasyprint`), a repackaging of WeasyPrint as a .NET tool.

```bash
dotnet weasyprint \
  --pdf-variant pdf/a-3u \
  docs/user_guide/generated/user_guide.html \
  "docs/generated/MyProject User Guide.pdf"
```

`--pdf-variant pdf/a-3u` produces PDF/A-3u, the ISO archival format.

## Stage 3: Document Validation with FileAssert

After each document is generated, [FileAssert](https://github.com/demaconsulting/FileAssert) checks that the HTML and
PDF have the expected structure, text, and metadata:

```bash
dotnet fileassert --results artifacts/fileassert-user-guide.trx user-guide
```

Because the checks run before ReqStream, their results are also the evidence that Pandoc and WeasyPrint work; see
[Self-Validation and OTS Evidence](self-validation.md).

## Installing the Tools

PandocTool, WeasyprintTool, and CanvasNet are .NET local tools: add them to `.config/dotnet-tools.json` and run
`dotnet tool restore`. Copy the entries, with their current versions, from the
[TemplateDotNetTool tool manifest][template-manifest].

## CI/CD Integration

All documents are generated in the build-documents job, after every other job has uploaded its evidence. The job
self-validates CanvasNet first, because every document runs its filter, and then generates each document group in
turn:

```yaml
- name: Run CanvasNet self-validation
  run: >
    dotnet canvasnet --validate
    --results artifacts/canvasnet-self-validation.trx

- name: Generate User Guide HTML with Pandoc
  shell: bash
  run: >
    dotnet pandoc
    --defaults docs/user_guide/definition.yaml
    --metadata version="$VERSION"
    --metadata date="$(date +'%Y-%m-%d')"
    --output docs/user_guide/generated/user_guide.html

- name: Generate User Guide PDF with WeasyPrint
  run: >
    dotnet weasyprint --pdf-variant pdf/a-3u
    docs/user_guide/generated/user_guide.html
    "docs/generated/MyProject User Guide.pdf"

- name: Assert User Guide Documents with FileAssert
  run: >
    dotnet fileassert
    --results artifacts/fileassert-user-guide.trx
    user-guide
```

The job uploads `docs/generated/` as the `documents` artifact, and the release workflow attaches the PDFs to the
GitHub release.

[template-manifest]: https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.config/dotnet-tools.json
