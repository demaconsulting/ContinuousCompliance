# Review Checklist

This folder holds DEMA Consulting's formal review checklist: the checks every formal review answers, whether a person
or an AI agent performs it. Because agents download it at runtime and ReviewCenter embeds a copy, its location and its
check IDs never change; new checks are only ever added.

## Files

The checklist exists in two forms. The Markdown form is authoritative; the Word form is being brought back in line with
it and is currently missing some checks, so check a Word review against the Markdown checks.

- [`review-template.md`](review-template.md): the authoritative Markdown checklist, which formal-review agents
  download and fill in.
- [`review-template.docx`](review-template.docx): the Word copy that people fill in and sign through DocuSeal; it
  carries the signing fields, and is being brought back in line with the Markdown checks.
- [`check-ids.txt`](check-ids.txt): every check ID in order, which `lint.ps1` uses to make sure that no check is
  removed, renamed, or reordered.

The checklist has an introduction (purpose, scope, outcomes, review details, reviewers, files under review), the
checks in fourteen sections, and a conclusion. Each check is answered Pass, Fail, or N/A, with a justification for
Fail and N/A. See [File Reviews](../file-reviews.md#review-checklist) for how it fits into a review.

## Stable Location

The formal-review agents of every DEMA repository download the checklist from this URL at the start of each review,
and stop if the download fails:

<https://github.com/demaconsulting/ContinuousCompliance/raw/refs/heads/main/docs/review-template/review-template.md>

GitHub raw URLs do not follow moved or renamed files, so the repository name, the `main` branch, the folder, and the
file name must all stay as they are.

## Consumers

These depend on the checklist's path or wording:

- `.github/agents/formal-review.agent.md`, delivered to every DEMA repository by the
  [Agents](https://github.com/demaconsulting/Agents) release zip, downloads the Markdown checklist.
- [ReviewCenter](https://github.com/demaconsulting/ReviewCenter) embeds the checks of section 2 as its default
  checklist, frozen under its own version label; a changed wording needs a new ReviewCenter checklist version.

## Change Rules

Changes are additive, so every existing review stays comparable and every consumer keeps working.

1. **Never move or rename** the file, the folder, the repository, or the default branch.
2. **Never remove, rename, renumber, or reorder** a check ID. To retire a check, keep its row and mark its text
   "(retired)".
3. **Add new checks at the end** of their section (or as a new section after the last one), with new IDs, and append
   the IDs to `check-ids.txt` in the same order.
4. **Increase the Checklist Version** in the Review Details table with every change to the checks.
5. **Change the Word copy in the same pull request**, keeping its DocuSeal fields.
6. **Tell ReviewCenter**: open an issue there for a new default checklist version.

`lint.ps1` enforces rules 2 and 3 and the presence of the version row on every change; the `main` ruleset (pull
requests only, no deletion or force-push) and `CODEOWNERS` cover the rest.

## Versions

| Version | Summary |
| :--- | :--- |
| 1 | The fourteen sections and 58 checks of March 2026 (also ReviewCenter's first default checklist) |
