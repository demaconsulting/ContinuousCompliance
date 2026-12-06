# Self-Validation and OTS Evidence

Every tool in the pipeline is itself off-the-shelf (OTS) software, so a release must also show that each tool worked
in the environment that built it. DEMA projects collect that evidence in the same CI run as everything else, by one
of three routes: the tool validates itself, FileAssert checks what the tool produced, or the project's own tests
exercise it. ReqStream then treats the results like any other test evidence.

*The tool-independent idea: [OTS Items and Tool Evidence](concepts/ots-and-tool-evidence.md).*

## Three Routes to Evidence

Each OTS item is proven by whichever route fits it.

- **Self-validation**: the tool runs built-in tests with `--validate` and writes a TRX or JUnit file with
  `--results`. Used for every DEMA tool in the pipeline that provides `--validate`, which is all of them except the
  repackaged PandocTool and WeasyprintTool.
- **Output assertions**: [FileAssert](file-assertions.md) checks the files the tool produced and writes a TRX file.
  Used for Pandoc, WeasyPrint, and SonarScanner.
- **Project tests**: the project's own tests exercise the item, and their results are the evidence. Used for test
  frameworks (xUnit) and runtime libraries.

The results are linked to the OTS requirements in `docs/reqstream/ots/`, and each OTS requirement is a child of a
quality requirement; see [Requirements Enforcement](requirements.md).

## Self-Validation

Each DEMA tool except the repackaged PandocTool and WeasyprintTool includes a built-in `--validate` command that runs
self-validation tests without external services, live servers, or real repositories. Self-validation serves two
purposes:

1. **Verification**: it confirms that the installed version of the tool works in the target environment.
2. **Test evidence**: its TRX or JUnit results prove the tool's OTS requirements in the trace matrix.

This makes the approach self-consistent: the tools that check the evidence are proven by the same mechanism.

### Where Each Tool Validates

The template pipeline runs self-validation next to the step that depends on the tool, so the evidence and its use sit
together.

Every tool uses the same command, `dotnet <tool> --validate --results <file>`.

| Tool | Job |
| :--- | :--- |
| [VersionMark][versionmark] | Quality checks, build, and build documents |
| [YamlLint][yamllint], [TextLint][textlint], [LintMark][lintmark] | Quality checks |
| [CanvasNet][canvasnet] | Build documents, before the first document |
| [BuildMark][buildmark] | Build documents, with the build notes |
| [SarifMark][sarifmark], [SonarMark][sonarmark] | Build documents, with the code-quality report |
| [ReviewMark][reviewmark] | Build documents, with the review plan and report |
| [SysML2Tools][sysml2tools] | Build documents, with the design |
| [FileAssert][fileassert] | Build documents, after the last document group |
| [ReqStream][reqstream] | Build documents, just before tracing |

Other DEMA tools, such as ApiMark, DocDown, DictionaryMark, Ste100Mark, SpdxTool, and VHDLTest, have the same
command for projects that use them.

### The Product's Own Self-Validation

DEMA tools ship the same capability to their users. After the build job packs a tool, the integration-test job
installs the package on each supported operating system and .NET runtime and runs its `--validate`, producing one
result file per combination:

```yaml
- name: Run self-validation
  run: >
    mytool --validate
    --results artifacts/validation-${{ matrix.os }}-dotnet${{ matrix.dotnet-version }}.trx
```

Users of the tool can run the same command in their own environment and keep the results as their own evidence.

### Self-Validation Output

Running self-validation prints a summary and exits non-zero if any test fails, so it can gate a pipeline:

```text
# DEMA Consulting MyTool

| Information         | Value                              |
| :------------------ | :--------------------------------- |
| Tool Version        | 1.2.3                              |
| Machine Name        | runner-host                        |
| OS Version          | Ubuntu 24.04                       |
| DotNet Runtime      | 10.0.0                             |
| Time Stamp          | 2026-01-15 10:23:45 UTC            |

✓ MyTool_VersionDisplay - Passed
✓ MyTool_HelpDisplay - Passed

Total Tests: 2
Passed: 2
Failed: 0
```

## Output Assertions

Some tools have no self-validation, so their output is checked instead.

- **Pandoc and WeasyPrint**: after each document group is generated, FileAssert checks the HTML and the PDF (title,
  metadata, page count, expected text). Seven documents are checked this way before ReqStream runs, so both tools are
  well proven by the time the trace matrix is built.
- **SonarScanner**: after the analysis is uploaded, FileAssert checks that SonarScanner wrote its `report-task.txt`
  naming the submitted analysis task.

See [File Assertions](file-assertions.md) for the configuration and the ordering rules.

## Project Tests

Test frameworks and runtime libraries are proven by the project's own test results: a passing test run shows that
xUnit executed and reported the tests, and tests that exercise a library show that it provides what the project
needs.

## Documenting OTS Evidence

Each OTS item has a page under `docs/design/ots/` (why it is used and how it is integrated) and under
`docs/verification/ots/` (which evidence proves it). See
[Design and Verification Documentation](design.md).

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
