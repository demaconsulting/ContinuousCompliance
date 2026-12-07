# File Reviews

Regulated projects must show that the files making up a release were reviewed, and that each review still matches the
file content that ships. [ReviewMark](https://github.com/demaconsulting/ReviewMark) automates the bookkeeping: it
fingerprints every file that needs review, groups the files into named review-sets, looks up signed review evidence,
and reports on every CI run which review-sets are current, stale, or missing.

*The tool-independent idea: [Reviews](concepts/reviews.md).*

## Role in Continuous Compliance

ReviewMark fills the **file-review evidence** role. On every CI run it:

- **Detects stale reviews**: if any file in a review-set changed since it was reviewed, the SHA256 fingerprint no
  longer matches and the review-set is reported as Stale.
- **Detects uncovered files**: a file that matches the `needs-review` patterns but belongs to no review-set is listed
  as uncovered.
- **Enforces coverage**: with `--enforce`, the build fails if any review-set is stale, missing, or failed, or any
  file is uncovered.

It produces two release documents:

| Document | Purpose |
| :--- | :--- |
| **Review Plan** | Shows that every file requiring review is covered by at least one named review-set |
| **Review Report** | Shows whether each review-set is Current, Stale, Missing, or Failed against the evidence store |

Both are published as PDF/A-3u documents alongside the requirements, trace matrix, and code-quality report.

## The Review Cycle

A review follows the same cycle every time, whoever performs it.

1. **Select** a review-set: `dotnet reviewmark --affected` maps changed files to the review-sets that need
   re-review.
2. **Elaborate** it: `dotnet reviewmark --elaborate <id>` prints the review-set's ID, title, fingerprint, context
   files, and file list.
3. **Review** the files against the [review checklist](review-template/review-template.md), human or agent assisted.
4. **Sign** the completed checklist as a PDF whose Keywords field carries the review-set ID and fingerprint.
5. **Store and index** the PDF in the evidence store, then run `dotnet reviewmark --index` to update `index.json`.
6. **Verify**: the next CI run reports the review-set as Current.

## Review Definition

Reviews are configured in `.reviewmark.yaml` at the repository root. It lists the files that need review, where the
evidence lives, the context every reviewer sees, and the named review-sets.

```yaml
# .reviewmark.yaml

# Files that require review; processed in order, '!' excludes.
needs-review:
  - "README.md"
  - "requirements.yaml"
  - "**/*.cs"
  - "docs/reqstream/**/*.yaml"
  - "docs/design/**/*.md"
  - "docs/verification/**/*.md"
  - "docs/user_guide/**/*.md"
  - "docs/sysml2/**/*.sysml"
  - "!**/obj/**"
  - "!**/bin/**"

# Where the signed review PDFs and their index.json live.
evidence-source:
  type: url
  location: https://raw.githubusercontent.com/my-org/MyProduct/reviews/index.json

# Shown to every reviewer for orientation; not fingerprinted.
context:
  - docs/design/introduction.md

reviews:
  - id: MyProduct-Cli-Context
    title: Review that MyProduct Cli Context Satisfies its Requirements
    context:
      - docs/design/my-product/cli.md
      - docs/reqstream/my-product/cli.yaml
    paths:
      - docs/reqstream/my-product/cli/context.yaml
      - docs/design/my-product/cli/context.md
      - docs/verification/my-product/cli/context.md
      - src/MyProduct/Cli/Context.cs
      - test/MyProduct.Tests/Cli/ContextTests.cs
```

| Field | Description |
| :---- | :---------- |
| `needs-review` | Glob patterns for every file that must be covered by a review-set |
| `evidence-source` | Where the evidence index lives: `none`, `url`, or `fileshare` |
| `evidence-source.credentials` | Optional environment-variable names for an authenticated URL source |
| `context` | Files shown to every reviewer but not fingerprinted (top level or per review-set) |
| `reviews[].id` | Unique review-set identifier |
| `reviews[].title` | The compliance question the review-set answers |
| `reviews[].paths` | Glob patterns for the files covered and fingerprinted by the review-set |

Run `dotnet reviewmark --lint` to check the file; in a repository built from the template, `lint.ps1` runs it on
every change. The
[TemplateDotNetTool `.reviewmark.yaml`][template-reviewmark] is a complete, working example.

### Credentials for Authenticated URL Sources

For an authenticated evidence store, name the environment variables that hold the credentials, so that secrets never
appear in the definition file:

```yaml
evidence-source:
  type: url
  location: https://reviews.example.com/evidence/index.json
  credentials:
    username-env: REVIEWMARK_USER   # environment variable holding the username
    password-env: REVIEWMARK_TOKEN  # environment variable holding the password
```

In CI, map repository secrets to those variables on the ReviewMark step.

## Review-Set Hierarchy

Each review-set answers one compliance question, and the review-sets form a hierarchy from the user-facing promise
down to each unit. Higher levels rely on design documents to describe the levels below them, so no review-set has to
include everything.

| Review-set | Question it answers |
| :--- | :--- |
| `Purpose` (one per repository) | Are the README and user guide coherent and complete? |
| `Decomposition` (one per repository) | Does the software structure address the stated purpose? |
| `{System}-Architecture` | Is the system designed and tested to satisfy its requirements? |
| `{System}-Design` | Is the design consistent and complete? |
| `{System}-Verification` | Is the verification design consistent and complete? |
| `{System}-AllRequirements` | Are the requirements consistent and complete? |
| `{System}-{Subsystem}` | Does the subsystem satisfy its requirements? |
| `{System}-{Subsystem}-{Unit}` | Does the unit satisfy its requirements? |
| `OTS-{Name}` | Is the OTS item justified and shown to work here? |
| `Shared-{Package}` | Is the use of the shared package justified and verified? |

The files follow from the question: `Purpose` holds the README and user guide; `Decomposition` holds the root and
quality requirements, the design introduction, and the SysML2 model; each item-level review-set holds the item's
requirements, design, verification design, tests, and (for units) source.

Unit and subsystem review-sets list their parent's design and requirements as `context`, so a reviewer sees the
intended role of the item without those files being part of the review. The `reviewmark-usage.md` standard delivered
by the [Agents](https://github.com/demaconsulting/Agents) release zip defines the exact patterns and titles for each
level.

## Review Checklist

Every formal review answers the same checklist, so reviews are comparable whoever performs them, a person or an AI
agent. The checklist is
[`docs/review-template/review-template.md`](review-template/review-template.md) in this repository, with a Word copy
for signing. It has sections for requirements, design documentation, technical documentation, code, logic, error
handling, usability, tests, security, readability, and the cross-checks between requirements, documentation,
implementation, and tests; sections that do not apply are marked N/A with a reason.

DEMA's formal-review agents download the Markdown checklist from its stable URL at the start of every review, so its
location never changes; the checklist's [README](review-template/README.md) explains its versions and change rules.

## CI/CD Integration

ReviewMark runs in the build-documents job, after all files are in their final state:

```yaml
- name: Generate Review Plan and Review Report with ReviewMark
  run: >
    dotnet reviewmark
    --plan docs/code_review_plan/generated/plan.md
    --plan-depth 1
    --report docs/code_review_report/generated/report.md
    --report-depth 1
    --enforce
```

The documents are always written before enforcement fails, so the plan and report show what to fix. Projects
adopting reviews run without `--enforce` until the evidence store holds a review for every review-set, then turn it
on; the templates follow this "green first" approach.

Pandoc and WeasyPrint then turn each document into a PDF; see [PDF Document Generation](pdf-generation.md).

### Document Folders

Each of the two documents has a folder with a hand-written introduction and a Pandoc definition. ReviewMark writes
the generated Markdown into a `generated/` subfolder, which is never committed.

```text
docs/
  code_review_plan/
    title.txt            # document title page metadata
    introduction.md      # hand-written introduction
    definition.yaml      # Pandoc definition
    generated/plan.md    # written by ReviewMark --plan (not committed)
  code_review_report/
    title.txt
    introduction.md
    definition.yaml
    generated/report.md  # written by ReviewMark --report (not committed)
```

## Evidence Storage

Signed review PDFs need a home that CI can read, and an `index.json` that catalogs them.

ReviewMark builds the index from the PDFs:

```bash
dotnet reviewmark --index "evidence/**/*.pdf"
```

The index records each PDF with the review-set ID and fingerprint from its Keywords field, so later CI runs can tell
whether the review still matches the files.

- **`reviews` branch**: evidence PDFs and `index.json` on a dedicated branch of the same repository. DEMA's choice;
  suits open-source projects and small teams.
- **Separate evidence repository**: a repository that holds only review evidence, for teams that keep code and
  compliance records apart.
- **Object storage**: S3, Azure Blob Storage, or Google Cloud Storage behind a public or token-protected URL.
- **File share**: a network share that the CI runners can reach (`type: fileshare`), common on premises and in
  regulated environments.
- **GitHub Releases**: PDFs attached as release assets, for projects that already release on GitHub.

A consistent layout keeps the index manageable:

```text
evidence/
  index.json
  reviews/
    2025-01-15-core-logic-v1.2.0.pdf
    2025-03-01-core-logic-v1.3.0.pdf
```

## Digital Signing of Review Evidence

For regulated work, sign the review PDFs. A signed PDF shows that a named, authenticated person reviewed a specific
file set at a specific time, and that the record has not changed since.

- [DocuSeal](https://www.docuseal.com/): open-source signing platform with a free tier; can be self-hosted and
  preserves PDF metadata. Used by DEMA Consulting.
- [DocuSign](https://www.docusign.com/): widely used e-signature platform with a limited free tier.
- [Adobe Acrobat Sign](https://acrobat.adobe.com/us/en/sign.html): Adobe's e-signature service.

DEMA Consulting fills in the Word checklist, signs it with DocuSeal (the Word copy carries the DocuSeal fields), and
stores the signed PDF on the repository's `reviews` branch.
[ReviewCenter](https://github.com/demaconsulting/ReviewCenter), a web service for formal reviews with per-reviewer
checklist ballots and re-authenticated sign-off, is in development as an alternative to this manual flow.

A typical signing workflow:

1. **Generate** the checklist for the review-set and complete the review.
2. **Submit** the completed checklist to the signing service.
3. **Sign**: each named reviewer signs through the service.
4. **Store** the signed PDF in the evidence store.
5. **Re-index** with `reviewmark --index`.
6. **Verify**: the next CI run reports the review-set as Current.

## AI-Assisted Reviews

Review-sets are also the natural unit for AI-assisted reviews. A review-set groups the requirements, design,
verification design, source, and tests of one item, so an agent reviewing it sees the whole chain of evidence in one
context:

- **Requirements**: what the code must do and why
- **Design**: how the code is structured and why
- **Source code**: what the code actually does
- **Verification design and tests**: how the behavior is verified, and the tests that do it

With that context an agent can find requirements without tests, design documents that no longer match the code, and
behavior that contradicts a requirement.

DEMA's `formal-review` agent follows the review cycle above: it downloads the checklist, runs
`reviewmark --elaborate` for the requested review-set, reads the context files and then the reviewed files, and
writes the completed checklist to `.agent-logs/reviews/`. It records findings only and never changes code; a person
still signs the review. See [AI Coding Agents](agentic.md).

## Self-Validation

ReviewMark includes built-in self-validation:

```bash
dotnet reviewmark --validate --results artifacts/reviewmark-self-validation.trx
```

The results are the evidence for ReviewMark's OTS requirements; see
[Self-Validation and OTS Evidence](self-validation.md).

## Generated Documents

ReviewMark writes two Markdown documents.

### Review Plan

The plan shows which review-set covers each file, and lists any file that no review-set covers:

```markdown
# Review Plan

## MyProduct-Cli-Context

**Title:** Review that MyProduct Cli Context Satisfies its Requirements

| File | Status |
| :--- | :----- |
| docs/reqstream/my-product/cli/context.yaml | ✅ Covered |
| src/MyProduct/Cli/Context.cs | ✅ Covered |
| test/MyProduct.Tests/Cli/ContextTests.cs | ✅ Covered |

## Uncovered Files

| File |
| :--- |
| src/MyProduct/Utilities/Helper.cs |
```

### Review Report

The report shows the status of each review-set against the evidence store:

```markdown
# Review Report

| Review | Title | Status |
| :----- | :---- | :----- |
| MyProduct-Cli-Context | Review that MyProduct Cli Context Satisfies its Requirements | ✅ Current |
| MyProduct-AllRequirements | Review that All MyProduct Requirements are Complete | ⚠️ Stale |
```

[template-reviewmark]: https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.reviewmark.yaml
