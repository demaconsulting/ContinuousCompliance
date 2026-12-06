# Continuous Compliance: Overview

Software makes claims: what it does, how well, and on which platforms. Continuous Compliance means that every claim
has evidence, that the evidence is produced automatically on every change, and that a gap in the evidence fails the
build at the change that caused it. The result is a release that is always ready to audit. This page states the
principles; the pages it links refine each one.

## Claims and Evidence

Compliance is the match between what the software claims and what can be shown.

- **Claims** are the requirements: short, testable statements of what the software must do, each with a reason. They
  live with the code, so they change with it.
- **Evidence** is anything that objectively shows a claim holds: a passing test, a current review, an analysis
  result, a record of the tools used. Machines produce it wherever possible.
- **Traceability** is the link between the two: every claim points to its evidence, and every piece of evidence
  belongs to a claim.

A project is compliant when every claim is linked to current, passing evidence. See
[The Evidence Model](evidence-model.md).

## Continuously, Not at the End

The same checks run on every change, not once before a release.

- **Every change produces evidence**: tests, analysis, review status, and documents are regenerated on each CI run.
- **Gaps fail the build**: a requirement without a passing test, a file without a current review, or a broken
  document stops the change while its author still remembers it.
- **Documents are outputs**: release documents are generated from the sources and the evidence, so they cannot drift.

## Evidence Is Only Valid for What It Describes

Evidence is tied to the exact inputs it was produced from.

- A review is valid only for the exact content of the files reviewed; change one file and the review is stale.
- A test result is valid only for the platform and build it ran on.
- A document is valid only for the version it was generated for.

Currency is therefore checked automatically, by fingerprints and versions, not by memory. See [Reviews](reviews.md).

## Describe the Software Once

Requirements, design, verification, source, and tests all follow one description of the software's structure, so any
artifact leads to all the others. A machine-readable model of that structure lets tools check it and lets people and
agents query it. See [Software Items and Architecture](software-items.md).

## Verify the Tools Too

Third-party libraries and the tools that build, test, and document the software are part of the evidence chain. Each
is a declared dependency with its own requirements, and each is shown to work in the environment that used it. See
[OTS Items and Tool Evidence](ots-and-tool-evidence.md).

## Green First, Then Enforce

A new gate starts in report-only mode and starts failing the build only once the existing gaps are closed. This lets
an existing project adopt the practice one stage at a time without stopping development.

## Written for People and Machines

Rules, structure, and evidence are kept as text files in the repository, so both people and AI coding agents can read
them. Agents that know the rules produce compliant changes, and the pipeline catches what they miss. See
[Agent-Assisted Development](agent-assisted-development.md).

## What It Is Not

Continuous Compliance is not a tool, a standard, or a document template.

- It does not replace a regulatory standard such as IEC 62304, DO-178C, or ISO 26262; it produces the evidence those
  standards ask for, continuously.
- It does not need a particular tool chain; see [Choosing Tools](choosing-tools.md).
- It does not remove human judgment: people still decide what the software must do, and people sign reviews.

## How DEMA Consulting Does It

DEMA Consulting's open-source tools and templates are one implementation of these principles; see
[DEMA Consulting Tooling](../tooling.md).
