# Requirements Enforcement

Requirements enforcement makes sure every stated requirement is proven by at least one passing test, on every build.
It closes the loop between "what the software must do" and "proof that it does it", which is the foundation of any
compliance regime. [ReqStream](https://github.com/demaconsulting/ReqStream) does this for DEMA projects: it reads
requirements from YAML files, links them to test results, fails the build when any requirement is unproven, and
writes the requirements document and trace matrix.

*The tool-independent idea: [The Evidence Model](concepts/evidence-model.md).*

## How It Works

ReqStream joins two inputs and produces three documents.

- **Inputs**: the requirement YAML files (starting at `requirements.yaml`) and every TRX or JUnit test-result file
  the pipeline collected.
- **Check**: each requirement must have at least one passing test, directly or through its child requirements, and
  must trace back to a root requirement.
- **Outputs**: a requirements report, a justifications report, and a trace matrix (Markdown, later rendered to PDF).

With `--enforce`, an unproven or orphaned requirement fails the build.

## Requirement Files

Requirements live in one YAML file per software item under `docs/reqstream/`, at paths that mirror the design and
source trees. The root `requirements.yaml` only names the root tags and includes the other files.

```text
requirements.yaml                         # root-tags and includes only
docs/reqstream/
  quality.yaml                            # repository quality outcomes (root, tag: quality)
  {system-name}.yaml                      # system requirements (root, tag: system)
  {system-name}/
    platform-requirements.yaml            # supported operating systems and runtimes
    {subsystem-name}.yaml                 # subsystem requirements
    {subsystem-name}/{unit-name}.yaml     # unit requirements (subsystems nest to any depth)
  ots/
    {ots-name}.yaml                       # runtime OTS items (libraries the product ships with)
    tools/{tool-name}.yaml                # OTS tools (build, test, analysis, documentation)
  shared/{package-name}.yaml              # packages built by another repository of the organization
```

The Agents [reference template][template-reqstream] has a starter file for each kind, and
[TemplateDotNetTool][template-tool-reqstream] shows a complete working set.

## Requirement Levels

Requirements are written at the level of the software item they describe.

### System Requirements

System requirements describe the complete product from the point of view of its users and external interfaces:
observable behavior, qualities, and constraints. They are tagged `system`, are roots of the requirement tree, and are
proven by end-to-end or integration tests.

### Subsystem Requirements

Subsystem requirements describe the externally visible behavior of a major component, without saying how it is
built. They are children of system requirements and are proven by subsystem tests.

### Unit Requirements

Unit requirements describe the precise behavior of the smallest independently testable piece, typically a class.
They are children of subsystem (or system) requirements and are proven by unit tests.

### OTS Requirements

OTS requirements state what the project needs from third-party software: libraries the product ships with, and
tools that build, test, analyze, or document it. They make each dependency explicit, so it can be reviewed and
replaced. They are proven by the tool's self-validation, by checks on its output, or by project tests; see
[Self-Validation and OTS Evidence](self-validation.md).

### Quality Requirements

Quality requirements state the outcomes the repository needs, such as peer review of every change, traceable tool
versions, or static analysis. They are tagged `quality` and are the second kind of root. A quality requirement names
the outcome, never the tool: the tool that currently achieves it appears only as an OTS child requirement, so the
outcome survives a change of tool.

## Requirement Format

Each file holds sections of requirements:

```yaml
---
sections:
  - title: MyTool Requirements
    requirements:
      - id: MyTool-System-Version
        title: The tool shall display version information when the version flag is provided.
        tags: [system]
        justification: |
          Users need to identify the installed version for troubleshooting and for the
          records that regulated environments keep.
        children:
          - MyTool-Cli-Version
        tests:
          - MyTool_VersionFlag_Provided_OutputsVersion
```

| Field | Required | Description |
| :---- | :------- | :---------- |
| `id` | Yes | Unique, semantic identifier (see below) |
| `title` | Yes | The requirement statement, as a single testable "shall" |
| `justification` | No | Why the requirement exists; collected into the justifications report |
| `tests` | No | Names of the tests that prove the requirement |
| `children` | No | IDs of the requirements that refine this one; coverage flows up from them |
| `tags` | No | Labels for root detection and filtering (for example `system`, `quality`, `ots`) |

The root file declares which tags mark roots:

```yaml
---
root-tags: [system, quality]
includes:
  - docs/reqstream/quality.yaml
  - docs/reqstream/my-tool.yaml
  # ... every other requirement file
```

### Choosing Requirement IDs

Requirement IDs appear in trace matrices, reports, code comments, and test names, so they should explain themselves.
DEMA uses `{Project}-{Item}-{Feature}`, for example `MyTool-System-Version`, `MyTool-Cli-Version`, or
`MyTool-OTS-xUnit-Execute`.

Good IDs are:

- **Unique**: no two requirements share an ID.
- **Stable**: no sequence numbers or dates that may need to change.
- **Descriptive**: a reader unfamiliar with the project can tell the subject from the ID alone.

### Naming Tests

ReqStream links a requirement to tests by name (method, class, or namespace). DEMA test names follow
`{Prefix}_{Functionality}_{Scenario}_{ExpectedBehavior}`, where the prefix is the system name for system tests, the
subsystem name for subsystem tests, and the class name for unit tests.

## Checking and Enforcing

ReqStream runs twice in the pipeline.

- **Lint** (every change): in a repository built from the template, `lint.ps1` runs
  `dotnet reqstream --requirements requirements.yaml --lint --enforce`, which reports structural problems, broken
  references, and orphans before any test runs.
- **Trace** (build-documents job, after all test results are collected):

```bash
dotnet reqstream \
  --requirements requirements.yaml \
  --tests "artifacts/**/*.trx" \
  --report docs/requirements_doc/generated/requirements.md \
  --justifications docs/requirements_doc/generated/justifications.md \
  --matrix docs/requirements_report/generated/trace_matrix.md \
  --enforce
```

The reports are written before enforcement fails, so the trace matrix shows which requirements are not proven.
`--filter <tags>` scopes the reports and enforcement to tagged requirements.

## Test Source Linking

Some requirements must be proven on a specific platform. Test-result files carry the platform in their names (for
example `windows-latest_MyTool.Tests_net10.0_x64.trx`), and a `source@` prefix takes evidence only from matching
files:

```yaml
tests:
  - windows@MyTool_Paths_WindowsDrive_Resolves    # only from result files whose name contains "windows"
  - ubuntu@MyTool_Paths_Symlink_IsFollowed        # only from result files whose name contains "ubuntu"
  - MyTool_VersionFlag_Provided_OutputsVersion    # from any result file
```

## Generated Documents

ReqStream writes three Markdown documents; the pipeline renders them into two PDFs.

- **Requirements report**: every requirement by section, with ID and title.
- **Justifications**: the rationale for each requirement. It is bound into the Requirements PDF together with the
  report.
- **Trace matrix**: each requirement with its tests and their results, published as the Trace Matrix PDF.

## Self-Validation

ReqStream includes built-in self-validation:

```bash
dotnet reqstream --validate --results artifacts/reqstream-self-validation.trx
```

The results are the evidence for ReqStream's own OTS requirements, so the tool that checks the evidence is itself
proven in the same run.

[template-reqstream]: https://github.com/demaconsulting/Agents/tree/template/docs/reqstream
[template-tool-reqstream]: https://github.com/demaconsulting/TemplateDotNetTool/tree/main/docs/reqstream
