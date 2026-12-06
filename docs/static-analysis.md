# Static Analysis

Static analysis finds code-quality and security problems without running the code. DEMA projects use two complementary
analyses on every build, SonarCloud for continuous quality metrics and CodeQL for deep security and correctness
checks, and turn both results into one Code Quality document with every release.
[SonarMark](https://github.com/demaconsulting/SonarMark) and [SarifMark](https://github.com/demaconsulting/SarifMark)
do the reporting.

*The tool-independent idea: [The Evidence Model](concepts/evidence-model.md#supporting-evidence).*

## SonarQube / SonarCloud

SonarScanner analyzes the build and its test coverage and uploads the results to SonarCloud (or a SonarQube server).
SonarMark then fetches the quality gate status, issues, and security hot spots from the server's API and writes them as
Markdown.

### How the SonarCloud Analysis Works

SonarScanner wraps the build and test steps of the build job:

```bash
# Start analysis
dotnet dotnet-sonarscanner begin \
  /k:"my-org_my-project" \
  /o:"my-org" \
  /d:sonar.token="$SONAR_TOKEN" \
  /d:sonar.host.url="https://sonarcloud.io" \
  /d:sonar.cs.opencover.reportsPaths=**/coverage.opencover.*.xml \
  /d:sonar.scanner.scanAll=false

# Build and test with coverage (Microsoft.Testing.Platform)
dotnet build --no-restore --configuration Release
dotnet test --no-build --configuration Release \
  --coverlet --coverlet-output-format opencover \
  --report-trx --report-trx-filename "$OS_{asm}_{tfm}_{arch}.trx" \
  --results-directory artifacts

# End analysis and upload the results
dotnet dotnet-sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```

The same test run writes the TRX files that ReqStream later uses as requirement evidence. SonarScanner has no
self-validation, so FileAssert checks that the `end` step wrote its `report-task.txt` (see
[Self-Validation and OTS Evidence](self-validation.md)).

In the build-documents job, SonarMark writes the report:

```bash
dotnet sonarmark \
  --server https://sonarcloud.io \
  --project-key my-org_my-project \
  --branch "$BRANCH" \
  --token "$SONAR_TOKEN" \
  --report docs/code_quality/generated/sonar-quality.md \
  --depth 1
```

### Enforcing the Quality Gate

Adding `--enforce` makes SonarMark fail the build when the quality gate fails. Following the "green first" rule, turn
it on once the existing findings are resolved; until then the report still records the gate status in every release.

### SonarMark Self-Validation

SonarMark's self-validation uses mock data, so it needs no live server:

```bash
dotnet sonarmark --validate --results artifacts/sonarmark-self-validation.trx
```

## CodeQL

CodeQL runs in its own job and writes its findings as a SARIF (Static Analysis Results Interchange Format) file.
SarifMark turns any SARIF file into a Markdown report, so the same step works for other SARIF-producing analyzers.

### How the CodeQL Analysis Works

The CodeQL job builds the code under analysis and keeps the SARIF output as an artifact:

```yaml
- name: Initialize CodeQL
  uses: github/codeql-action/init@v4
  with:
    languages: csharp
    build-mode: manual
    queries: security-and-quality

- name: Build
  run: dotnet build --configuration Release

- name: Perform CodeQL Analysis
  uses: github/codeql-action/analyze@v4
  with:
    category: "/language:csharp"
    output: artifacts
    upload: false
```

In the build-documents job, SarifMark writes the report, leaving out findings in generated build output:

```bash
dotnet sarifmark \
  --sarif artifacts/csharp.sarif \
  --exclude "**/obj/**" \
  --exclude "**/bin/**" \
  --report docs/code_quality/generated/codeql-quality.md \
  --heading "My Project CodeQL Analysis" \
  --depth 1
```

### Enforcing a Clean Analysis

Adding `--enforce` makes SarifMark fail the build when the SARIF file contains findings. As with SonarMark, turn it on
once the existing findings are resolved.

### SarifMark Self-Validation

SarifMark's self-validation uses mock SARIF data:

```bash
dotnet sarifmark --validate --results artifacts/sarifmark-self-validation.trx
```

## Combined Code Quality Report

Pandoc binds the SonarMark and SarifMark reports into one Code Quality PDF, published with every release. See
[PDF Document Generation](pdf-generation.md).
