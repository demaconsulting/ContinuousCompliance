# PDF Document Generation

Release documentation is published as polished, professionally formatted PDF documents using a
two-stage process: Pandoc converts Markdown to HTML, and Weasyprint renders the HTML to PDF.

This pipeline means that all release documents are:

- **Always accurate** — generated from the same source files that the tools produce
- **Consistently styled** — a shared CSS template applies the same visual style to all documents
- **Archivable** — produced as PDF/A-3u, a format designed for long-term archiving

## Stage 1: Markdown to HTML with Pandoc

[Pandoc](https://pandoc.org/) is a universal document converter that transforms Markdown files into
HTML. In the DEMA Consulting pipeline, Pandoc is invoked via the
[`DemaConsulting.Pandoc`](https://www.nuget.org/packages/DemaConsulting.Pandoc) .NET tool wrapper,
which installs and manages the Pandoc binary.

### Configuration

Each document type has a `definition.yaml` file in its `docs/` subdirectory that defines the Pandoc
conversion options:

```yaml
# docs/guide/definition.yaml
input-files:
  - docs/guide/guide.md
template: docs/template/template.html
css: docs/template/template.css
standalone: true
self-contained: true
metadata:
  title: "User Guide"
  author: "DEMA Consulting"
filters:
  - docs/filters/canvasnet.lua
```

### Invocation

```bash
dotnet pandoc \
  --defaults docs/guide/definition.yaml \
  --metadata version="${{ inputs.version }}" \
  --metadata date="$(date +'%Y-%m-%d')" \
  --output docs/guide/guide.html
```

The `filters` entry runs the [CanvasNet](https://github.com/demaconsulting/CanvasNet) Pandoc filter, which
renders any Mermaid diagram blocks embedded in the Markdown into images during the conversion. The Lua
shim `docs/filters/canvasnet.lua` is written by
`dotnet canvasnet pandoc-filter --write-shim docs/filters/canvasnet.lua` and calls the CanvasNet .NET tool;
documents without diagrams build without starting the tool.

The templates in this repository do not pin CanvasNet, so add it to your repository's
`.config/dotnet-tools.json` at the version pinned in the
[TemplateDotNetTool manifest](https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.config/dotnet-tools.json),
then run `dotnet tool restore`:

```json
"demaconsulting.canvasnet.tool": {
  "version": "0.2.0-beta.16",
  "commands": [
    "canvasnet"
  ],
  "rollForward": false
}
```

## Stage 2: HTML to PDF with Weasyprint

[Weasyprint](https://weasyprint.org/) is a visual HTML/CSS renderer that produces PDF documents. In
the DEMA Consulting pipeline, Weasyprint is invoked via the
[`DemaConsulting.Weasyprint`](https://www.nuget.org/packages/DemaConsulting.Weasyprint) .NET tool
wrapper.

### Invocation

```bash
dotnet weasyprint \
  --pdf-variant pdf/a-3u \
  docs/guide/guide.html \
  "docs/MyProject User Guide.pdf"
```

The `--pdf-variant pdf/a-3u` flag produces a PDF/A-3u file, which is an ISO-standardized archival
format suitable for long-term storage.

## Documents Produced

The following PDF documents are produced for every release:

| Document | Source Markdown | Contents |
| :------- | :-------------- | :------- |
| **Build Notes** | `docs/build_notes.md` + `docs/build_notes/versions.md` | Changes, bug fixes, tool versions, and build environment |
| **User Guide** | `docs/guide/guide.md` | Comprehensive usage documentation |
| **Code Quality** | `docs/quality/sonar-quality.md` + `docs/quality/codeql-quality.md` | SonarQube/SonarCloud and CodeQL analysis results |
| **Requirements** | `docs/requirements_doc/requirements.md` | Full requirements list with IDs, titles, and justifications |
| **Requirements Justifications** | `docs/requirements_doc/justifications.md` | Rationale behind each requirement |
| **Trace Matrix** | `docs/requirements_report/trace_matrix.md` | Requirements-to-tests coverage evidence |
| **Review Plan** | `docs/code_review_plan/introduction.md` + `docs/code_review_plan/plan.md` | All files requiring review and the review-set covering each file |
| **Review Report** | `docs/code_review_report/introduction.md` + `docs/code_review_report/report.md` | Currency status of each review-set (Current, Stale, or Missing) |

## CI/CD Integration

All PDF generation runs in the `build-docs` job, after all test results, quality reports, and
requirements documents have been generated:

```yaml
# Self-validate the CanvasNet Pandoc filter before the first document is generated
- name: Run CanvasNet self-validation
  run: >
    dotnet canvasnet
    --validate
    --results artifacts/canvasnet-self-validation.trx

# Generate HTML with Pandoc
- name: Generate Guide HTML
  run: >
    dotnet pandoc
    --defaults docs/guide/definition.yaml
    --metadata version="${{ inputs.version }}"
    --metadata date="$(date +'%Y-%m-%d')"
    --output docs/guide/guide.html

# Convert to PDF with Weasyprint
- name: Generate Guide PDF
  run: >
    dotnet weasyprint
    --pdf-variant pdf/a-3u
    docs/guide/guide.html
    "docs/MyProject User Guide.pdf"
```

The resulting PDF files are uploaded as pipeline artifacts and attached to the GitHub Release.

## Stage 3: Document Validation with FileAssert

After each document group is generated, [DemaConsulting.FileAssert](https://github.com/demaconsulting/FileAssert)
validates that the Pandoc HTML and WeasyPrint PDF outputs are well-formed and carry the expected
metadata. Running FileAssert immediately after each document group — before moving to the next —
means that by the time ReqStream generates the requirements documents, there is already a full set of
passing test results proving Pandoc and WeasyPrint are operational.

FileAssert can check any combination of file existence, size, text content, PDF metadata and page
counts, and structured document content (HTML, XML, YAML, JSON). For the PDF generation pipeline
the most common assertions are HTML structure and PDF metadata:

```bash
dotnet fileassert \
  --tag build-notes \
  --results artifacts/fileassert-build-notes.trx
```

FileAssert checks are defined in `.fileassert.yaml` at the repository root, grouped by tag to match
the document groups in the pipeline. See [File Assertions](file-assertions.md) for the full
configuration reference.
