# Troubleshooting

This document covers common problems encountered when setting up or running the Continuous Compliance
toolchain, and their solutions.

## Linting

### Lint script fails with "No scope selected"

**Symptom:** Running `lint.ps1` (or `fix.ps1`) prints its usage text and an error such as:

```text
Error: No scope selected. Choose one or more of: -All, -Changed, -Check.
```

**Cause:** The scripts require a scope and exit 1 when run without one.

**Solution:** Pass a scope: `./lint.ps1 -All` for the full check (as CI/CD runs it), or
`./lint.ps1 -Changed` while iterating. Run `./lint.ps1 -Help` for every switch and check name.

---

### TextLint flags a valid technical term as misspelled

**Symptom:** TextLint reports an `Unknown word` that is a genuine tool name, identifier, or
technical term.

**Cause:** The word is not in the project word list.

**Solution:** Do **not** add the word to `.textlint.yaml` without a review. Instead:

1. Confirm the word is spelled correctly.
2. Add the word to the `words` list in `.textlint.yaml` as part of the pull request that introduces
   the technical term, or open a separate proposal (issue or pull request) if the term is being
   added independently.
3. Ensure the change is discussed and reviewed before merging — the word list update may be
   included in the same PR as the code change as long as reviewers can verify the term is genuine.

See the [word list policy](linting.md#word-list-policy) for details.

---

### YamlLint fails with "wrong indentation"

**Symptom:** YamlLint reports indentation errors in a YAML file that looks correctly indented.

**Cause:** The file uses tabs instead of spaces, or inconsistent indentation widths.

**Solution:** Convert all indentation to 2-space soft tabs. Many editors can be configured in
their settings to enforce this; teams may also add an `.editorconfig` file to standardize
indentation. Check that your editor is not inserting tab characters in YAML files. Run
`./fix.ps1 -Changed` to let `dotnet yamllint --fix` repair the indentation of the changed files.

---

### YamlLint fails with "wrong new line character"

**Symptom:** YamlLint reports `wrong new line character: expected \n (new-lines)` for a YAML file,
typically on Windows.

**Cause:** The file has Windows (CRLF) line endings, and the template `.yamllint.yaml` expects LF.

**Solution:** Copy the template `.gitattributes` (`* text=auto eol=lf`) to the repository root so
that Git checks out text files with LF on every platform, then run `./fix.ps1 -Changed` to convert
the files that are already checked out.

---

## .NET Tools

### "dotnet tool restore" fails with "No manifest file found"

**Symptom:**

```text
Cannot find a manifest file; for a list of locations searched, specify the "-d" diagnostic switch.
```

**Cause:** The `.config/dotnet-tools.json` manifest is missing from the repository root or was
not copied from the template.

**Solution:** Copy `.config/dotnet-tools.json` from the
[TemplateDotNetTool tool manifest](https://github.com/demaconsulting/TemplateDotNetTool/blob/main/.config/dotnet-tools.json),
keep the tools your project uses, then run `dotnet tool restore` again.

---

### Tool command not found after "dotnet tool restore"

**Symptom:** Running `dotnet versionmark` (or another tool) produces:

```text
No executable found matching command "dotnet-versionmark"
```

**Cause:** The tool restore did not complete successfully, or the tool is being invoked from a
directory that does not have the manifest on its search path.

**Solution:**

1. Run `dotnet tool restore` in the repository root and check for errors.
2. Confirm that `.config/dotnet-tools.json` lists the tool.
3. Run the tool command from the repository root (local tools are not available from subdirectories
   unless `dotnet tool restore` is run there as well).

---

## Requirements Enforcement

### ReqStream reports "Only N of M requirements are satisfied"

**Symptom:**

```text
Error: Only 14 of 16 requirements are satisfied with tests.
```

**Cause:** One or more requirements are not linked to any passing test.

**Solution:**

1. Run ReqStream without `--enforce` to generate the trace matrix.
2. Open the trace matrix (`docs/requirements_report/generated/trace_matrix.md`) and identify the unsatisfied
   requirements (those with no tests or a ❌ status).
3. For each unsatisfied requirement, either:
   - Add a test that covers it and link the test name in the `tests` field, or
   - Remove the requirement if it is no longer applicable.

---

### ReqStream cannot find test result files

**Symptom:**

```text
Warning: No test results found matching "artifacts/**/*.trx"
```

**Cause:** The glob pattern does not match the location or naming of the test result files.

**Solution:**

1. Confirm that the test run produces `.trx` files and that they are saved to the `artifacts/`
   directory (or whichever directory the glob targets).
2. Update the glob pattern in the ReqStream invocation to match the actual file location.
3. If tests are run on multiple platforms, confirm that all result files are downloaded before
   ReqStream runs.

---

## File Reviews

### ReviewMark reports a review as "Stale"

**Symptom:** The review report shows a review-set with status **Stale**.

**Cause:** One or more files in the review-set have changed since the review evidence was produced.
The fingerprint recorded in the evidence no longer matches the current file content.

**Solution:**

1. Run `dotnet reviewmark --elaborate <review-set>` to see the files and the current fingerprint.
2. Re-conduct the review for the affected review-set against the review checklist.
3. Sign the new review record (its PDF Keywords field carries the review-set ID and the current fingerprint) and
   store it in the evidence store.
4. Run `dotnet reviewmark --index` on the evidence store to update `index.json`.
5. Run ReviewMark to confirm the review-set is now **Current**.

`dotnet reviewmark --affected` lists the review-sets that a set of changed files makes stale, so the reviews can be
planned before the change merges.

---

### ReviewMark reports a file as "Missing" from coverage

**Symptom:** The review plan shows one or more files that are not covered by any review-set.

**Cause:** A file matching the `needs-review` pattern was added to the repository after the
review-sets were last updated.

**Solution:**

1. Identify the uncovered file(s) in the review plan.
2. Add the file to an appropriate review-set in `.reviewmark.yaml` (or create a new review-set).
3. Conduct a review for the affected review-set and store the evidence.

---

## PDF Generation

### Pandoc fails to run the CanvasNet filter

**Symptom:** Pandoc stops while running `docs/filters/canvasnet.lua`, for example because the
`canvasnet` command cannot be found, or with a `usage-error` from the filter.

**Cause:** The CanvasNet .NET tool has not been restored, or the Lua shim was written by a different
version of the tool than the one pinned in `.config/dotnet-tools.json`.

**Solution:**

1. Confirm that `.config/dotnet-tools.json` lists `demaconsulting.canvasnet.tool`, then run
   `dotnet tool restore` in the repository root.
2. Write the shim again with the pinned tool and commit it:

   ```bash
   dotnet canvasnet pandoc-filter --write-shim docs/filters/canvasnet.lua
   ```

Run `dotnet canvasnet help pandoc` for the filter's attributes, cache, and error codes. See
[PDF Generation](pdf-generation.md) for the document definition that lists the filter.

---

### WeasyPrint produces blank or truncated PDFs

**Symptom:** The generated PDF is blank, cut off, or missing content.

**Cause:** Common causes include missing fonts, CSS incompatibility, or an HTML file that references
external resources unavailable at render time.

**Solution:**

1. Open the intermediate HTML file (for example `docs/user_guide/generated/user_guide.html`) in a browser and confirm it
   renders correctly.
2. Check that all CSS and image paths referenced in the HTML are relative and available alongside
   the HTML file.
3. Make sure the Pandoc definition sets `embed-resources: true`, so that Pandoc produces
   self-contained HTML before WeasyPrint processes it.

---

### PDF/A-3u validation fails

**Symptom:** A downstream PDF/A validator reports that the generated file is not valid PDF/A-3u.

**Cause:** The `--pdf-variant pdf/a-3u` flag was not passed to WeasyPrint, or the HTML contains
content that cannot be represented in PDF/A (e.g., JavaScript, external links to non-embedded
resources).

**Solution:**

1. Confirm the WeasyPrint invocation includes `--pdf-variant pdf/a-3u`.
2. Remove any JavaScript from the HTML template.
3. Ensure all fonts and images are embedded (use `embed-resources: true` in Pandoc or embed assets
   directly in the CSS).

---

### FileAssert rejects `--tag`

**Symptom:** FileAssert prints `Error: Unsupported argument '--tag'` and exits 1.

**Cause:** FileAssert selects tests by name or tag through plain arguments, not through a `--tag` option.

**Solution:** Pass the tags (or test names) as arguments, for example
`dotnet fileassert --results artifacts/fileassert-build-notes.trx build-notes`. Run `dotnet fileassert --help` for
the options.

---

## CI/CD

### Pipeline fails with "GH_TOKEN not set"

**Symptom:** BuildMark fails with a GitHub API authentication error.

**Cause:** The `GH_TOKEN` environment variable is not set in the pipeline job.

**Solution:** Add the following to the CI/CD step:

```yaml
env:
  GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

The `GITHUB_TOKEN` secret is provided automatically by GitHub Actions for all repository workflows.

---

### VersionMark reports different tool versions across jobs

**Symptom:** The published versions report shows two different versions of the same tool (e.g.,
the .NET SDK) across build jobs.

**Cause:** The CI/CD matrix uses different runner images or tool installation steps for different
jobs.

**Solution:**

1. Pin the tool version explicitly in the CI/CD workflow (e.g., use a specific `dotnet-version`
   in `actions/setup-dotnet`).
2. Ensure all build jobs use the same runner image version.
3. If cross-platform version differences are intentional (e.g., testing on multiple OS versions),
   document the expected differences in the build notes.
