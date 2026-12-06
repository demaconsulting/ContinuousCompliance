# File Assertions

Some evidence is not a unit test: a generated PDF has the right title, a package contains its files, an analysis tool
wrote its report. [FileAssert](https://github.com/demaconsulting/FileAssert) turns such checks into ordinary test
results: it runs YAML-defined assertions against files and writes TRX or JUnit results that ReqStream can trace like
any other test.

*The tool-independent idea: [OTS Items and Tool Evidence](concepts/ots-and-tool-evidence.md).*

## Role in Continuous Compliance

FileAssert fills two roles in the pipeline.

1. **OTS evidence**: assertions on files produced by third-party tools (Pandoc, WeasyPrint, SonarScanner) show that
   those tools worked in this environment. They run *before* ReqStream, so their results count as evidence for the
   tools' OTS requirements.
2. **Output validation**: assertions on every release document, including the requirements and trace matrix,
   confirm that each one was generated with the right content and metadata.

## What FileAssert Can Check

FileAssert applies to any file the pipeline produces, not only documents.

| File type | What can be checked |
| :--- | :--- |
| **Any file** | Existence (`count`, `min`, `max`) and size (`min-size`, `max-size`) |
| **Text files** | Contains or does not contain a string; matches or does not match a regular expression |
| **PDF documents** | Metadata fields (Title, Author, Subject, Keywords), page count, and body text |
| **HTML and XML documents** | XPath queries with `count`, `min`, or `max` |
| **YAML and JSON documents** | Dot-notation path queries with `count`, `min`, or `max` |
| **Zip archives** | The files inside the archive, with the same criteria |

Run `dotnet fileassert help` for the full reference.

## Configuration

FileAssert reads `.fileassert.yaml` at the repository root. Each test has a name, tags for selecting groups of tests,
and one or more file patterns with their criteria:

```yaml
# .fileassert.yaml
tests:

  # --- OTS evidence for SonarScanner (build job) ---

  - name: SonarScanner_AnalysisSubmitted
    tags: [sonarscanner]
    files:
      - pattern: ".sonarqube/**/report-task.txt"
        count: 1
        text:
          - contains: "ceTaskId="

  # --- Pandoc output (build-documents job) ---

  - name: Pandoc_UserGuideHtml
    tags: [user-guide]
    files:
      - pattern: "docs/user_guide/generated/user_guide.html"
        count: 1
        html:
          - query: "//head/title"
            count: 1
        text:
          - contains: "User Guide"

  # --- WeasyPrint output (build-documents job) ---

  - name: WeasyPrint_UserGuidePdf
    tags: [user-guide]
    files:
      - pattern: "docs/generated/MyProject User Guide.pdf"
        count: 1
        pdf:
          metadata:
            - field: "Title"
              contains: "MyProject"
            - field: "Author"
              contains: "DEMA Consulting"
            - field: "Subject"
              contains: "User guide"
          pages:
            min: 3
          text:
            - contains: "User Guide"

  # --- Package contents ---

  - name: MyProject_PackageContainsSbom
    tags: [package]
    files:
      - pattern: "artifacts/*.nupkg"
        count: 1
        zip:
          files:
            - pattern: "_manifest/**/manifest.spdx.json"
              count: 1
```

The [TemplateDotNetTool `.fileassert.yaml`][template-fileassert] is a complete, working example with one tag per
document group.

## Invocation

Name the tests or tags to run as arguments; with none, every test runs. Add `--results` to write a TRX (`.trx`) or
JUnit (`.xml`) file:

```bash
# Run the tests tagged build-notes
dotnet fileassert --results artifacts/fileassert-build-notes.trx build-notes

# Run one test by name
dotnet fileassert --results artifacts/fileassert-sonar.trx SonarScanner_AnalysisSubmitted

# Run every test
dotnet fileassert --results artifacts/fileassert-all.trx
```

## PDF Metadata Assertions

PDF metadata comes from each document's `title.txt` Pandoc front matter:

| PDF metadata field | Source in `title.txt` |
| :--- | :--- |
| `Title` | `title:` |
| `Author` | `author:` |
| `Subject` | `description:` |
| `Keywords` | `keywords:` list |

> **Note:** the `subtitle:` field appears only on the cover page and does not map to any PDF metadata field, so
> `Subject` assertions must match `description:`.

## OTS Evidence Timing

Order matters, because ReqStream only counts results that exist when it runs.

- The `sonarscanner` tests run in the build job, right after the SonarScanner `end` step.
- The tests for each document group (build-notes, code-quality, code-review, design, verification, user-guide) run
  right after that group is generated, before ReqStream.
- FileAssert's own self-validation runs after the last document group and before ReqStream.
- The `requirements` tests run *after* ReqStream, because they check its output; they validate the final documents
  but are not OTS evidence.

## Self-Validation

FileAssert includes built-in self-validation:

```bash
dotnet fileassert --validate --results artifacts/fileassert-self-validation.trx
```

## CI/CD Integration

A document-generation job interleaves generation and assertions:

```yaml
# Generate and assert the Build Notes group
- name: Generate Build Notes HTML with Pandoc
  shell: bash
  run: >
    dotnet pandoc
    --defaults docs/build_notes/definition.yaml
    --metadata version="$VERSION"
    --output docs/build_notes/generated/build_notes.html

- name: Generate Build Notes PDF with WeasyPrint
  run: >
    dotnet weasyprint --pdf-variant pdf/a-3u
    docs/build_notes/generated/build_notes.html
    "docs/generated/MyProject Build Notes.pdf"

- name: Assert Build Notes Documents with FileAssert
  run: >
    dotnet fileassert
    --results artifacts/fileassert-build-notes.trx
    build-notes

# ... repeat for code-quality, code-review, design, verification, user-guide ...

- name: Run FileAssert self-validation
  run: >
    dotnet fileassert --validate
    --results artifacts/fileassert-self-validation.trx

- name: Generate Requirements Report, Justifications, and Trace Matrix
  run: >
    dotnet reqstream
    --requirements requirements.yaml
    --tests "artifacts/**/*.trx"
    --report docs/requirements_doc/generated/requirements.md
    --justifications docs/requirements_doc/generated/justifications.md
    --matrix docs/requirements_report/generated/trace_matrix.md
    --enforce

# ... generate the Requirements and Trace Matrix PDFs ...

- name: Assert Requirements Documents with FileAssert
  run: >
    dotnet fileassert
    --results artifacts/fileassert-requirements.trx
    requirements
```

See [PDF Document Generation](pdf-generation.md) for the Pandoc and WeasyPrint steps.

[template-fileassert]: https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.fileassert.yaml
