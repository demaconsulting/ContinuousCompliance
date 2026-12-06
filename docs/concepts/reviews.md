# Reviews

A review is a person's confirmation that a set of files is correct and consistent. Continuous Compliance makes reviews
continuous by grouping files into named review-sets, tying each review to a fingerprint of the exact file content, and
checking on every build that every reviewable file is covered by a review that is still current. A fixed checklist and
a signed record make each review comparable and trustworthy.

## Review-Sets

A review-set is a named group of files that answers one compliance question.

- **One question each**: for example "Does this unit satisfy its requirements?" or "Are the requirements consistent
  and complete?".
- **The whole chain at once**: an item's review-set holds its requirements, design, verification design, source, and
  tests, so the reviewer can check them against each other, not just one by one.
- **Every file covered**: every file that needs review belongs to at least one review-set, and an uncovered file fails
  the build.
- **Context without scope**: a review-set can show reviewers extra files for orientation (such as the parent design)
  without making them part of the review.

## A Hierarchy of Questions

Review-sets form a hierarchy, from the promise made to users down to each unit.

1. **Purpose**: do the README and user guide describe a coherent product?
2. **Decomposition**: does the structure of software items address that purpose?
3. **Each system**: are its architecture, design, verification design, and requirements consistent and complete?
4. **Each subsystem and unit**: is it designed and tested to satisfy its requirements?
5. **Each OTS item and shared package**: is its use justified, and is it shown to work?

Higher levels rely on design documents to describe the levels below them, so no single review has to read
everything.

## Currency by Fingerprint

A review is valid only for the exact content it covered.

- When a review is recorded, it stores a fingerprint (a cryptographic hash) of the review-set's files.
- On every build, the current files are fingerprinted again and compared with the recorded reviews.
- A match means the review is **current**; a mismatch means it is **stale** and must be repeated; no record means it
  is **missing**.

The build can report this, and fail on it, without anyone keeping track by hand.

## Checklists

Every review answers the same checklist, so reviews are comparable whoever performs them and whatever they cover.

- A checklist turns "looks good" into explicit checks: requirements are testable and unambiguous, code matches the
  design, tests cover the requirements, errors are handled, nothing leaks sensitive data, and so on.
- Sections that do not apply are marked "not applicable" with a reason, rather than skipped silently.
- The checklist is versioned, and a review records which version it used.

DEMA's checklist is published in this repository; see
[Part 3 of the README](../../README.md#part-3-the-review-checklist).

## Signed Records

The completed checklist is the review record.

- A named, authenticated person signs it, and the signature shows that it has not changed since.
- The record carries the review-set's identity and fingerprint, so the build can match it to the files.
- Records are kept in an evidence store that the build can read, with an index of what each record covers.

## AI-Assisted Reviews

A review-set is also the right unit of work for an AI reviewer: a small, complete context holding the whole chain of
evidence for one question. An agent can work through the checklist and report its findings, while a person remains
responsible for the signed record. See [Agent-Assisted Development](agent-assisted-development.md).

## In DEMA's Toolchain

DEMA Consulting tracks review-sets and their currency with ReviewMark, signs records with DocuSeal, and stores them on
a `reviews` branch; see [File Reviews](../file-reviews.md).
