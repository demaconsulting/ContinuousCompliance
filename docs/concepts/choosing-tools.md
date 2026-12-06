# Choosing Tools

Continuous Compliance needs a handful of capabilities, not particular products. Any tool that produces the right
evidence in a form the pipeline can check will do, and tools from different vendors can be mixed, because they meet
at plain files: test results, analysis reports, Markdown, and PDF. This page lists the capabilities, shows the tool
DEMA Consulting uses for each, and names some alternatives.

## The Capabilities

Each capability produces or checks one kind of evidence.

| Capability | Evidence | DEMA tool |
| :--- | :--- | :--- |
| Requirements traceability | Requirements traced to passing tests; unproven ones fail the build | ReqStream |
| Review tracking | Every file covered by a review that matches its content | ReviewMark |
| Tool-version capture | The tool versions of every CI job | VersionMark |
| Build notes | Changes, fixes, and open issues per release | BuildMark |
| Static analysis | Quality-gate status and findings | SonarMark, SarifMark |
| Output checks | Generated files have the expected content | FileAssert |
| Architecture model | A checkable, drawable model of the structure | SysML2Tools |
| Document generation | Archival release documents | Pandoc, WeasyPrint, CanvasNet |
| Linting | Consistent Markdown, spelling, and YAML | LintMark, TextLint, YamlLint |

## Some Alternatives

The examples below show that each capability has other implementations. They are illustrations, not endorsements;
check each against your own needs, and whether it can run in CI and fail the build.

- **Requirements traceability**: Doorstop, StrictDoc, or Sphinx-Needs keep requirements as text in the repository;
  ALM tools such as Jama Connect or Polarion keep them in a database with an export or API.
- **Review tracking**: pull-request approvals combined with signed review records; dedicated review tools.
- **Tool-version capture**: lock files, pinned container images, and an SBOM of the build environment.
- **Build notes**: release-note generators that read pull requests and issues.
- **Static analysis**: SonarQube, CodeQL, or any analyzer that writes SARIF.
- **Architecture model**: other SysML v2 tools, or architecture-as-code tools such as Structurizr.
- **Document generation**: Sphinx, MkDocs, or Asciidoctor with a PDF back end.
- **Linting**: markdownlint, cspell, and yamllint.

## What to Look For

Whatever the tool, check that it fits a continuous pipeline.

- **Runs unattended in CI** and returns a failing exit code when its check fails.
- **Writes standard formats** (TRX or JUnit test results, SARIF, Markdown) that other tools can read.
- **Can be pinned to an exact version**, so builds are reproducible and the version can be recorded.
- **Can show that it works**, through self-validation, checkable output, or tests, so it can be treated as an
  [OTS item](ots-and-tool-evidence.md).
- **Keeps its configuration as text in the repository**, so it is reviewed and versioned with the code.

## The Smallest Useful Set

A project can start with three capabilities and add the rest over time: linting, requirements traceability against
test results, and generated release documents. Each later capability adds one kind of evidence without changing the
others; see [Adopting Continuous Compliance](../migration.md).
