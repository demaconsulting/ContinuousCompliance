# The Evidence Model

Every claim the software makes is connected to its proof by a chain of artifacts: requirement, design, code,
verification design, test result, and review. Continuous Compliance keeps that chain complete and current on every
change, and publishes it with each release as documents an auditor can read. This page describes the chain, what each
link adds, and what a release carries.

## The Chain

Each software item has the same six links, each answering one question.

1. **Requirement**: what must the item do, and why?
2. **Design**: how does the item do it, and why this way?
3. **Implementation**: what does the code actually do?
4. **Verification design**: how is the item shown to work, and what counts as passing?
5. **Test results**: did the tests pass, on which platform and build?
6. **Review record**: did a qualified person confirm that the links agree, for this exact content?

The chain is only as strong as its weakest link: a passing test proves nothing about a requirement it is not linked
to, and a review proves nothing about files that changed after it.

## What Each Link Adds

The links are produced and checked in different ways.

- **Requirements** are written by people. Each is a single testable statement with a justification, and each traces
  up to a root need of the product or the project. A requirement that no root needs is scope creep.
- **Design and verification design** are written by people and explain intent, so a reviewer can judge the code and
  the tests without guessing it. See [Software Items and Architecture](software-items.md).
- **Implementation and tests** are code, checked by compilers, linters, and static analysis.
- **Test results** are produced by machines on every run, in a standard format that a tracing tool can read.
- **Review records** are produced by people (with or without AI assistance), signed, and fingerprinted. See
  [Reviews](reviews.md).
- **Tracing** joins requirements to test results automatically and fails the build if any requirement is unproven.

## Platform Evidence

A claim about a platform needs evidence from that platform. The pipeline runs the tests on every supported operating
system and runtime, the test-result files record where they ran, and a requirement can demand results from a specific
platform rather than from any.

## Supporting Evidence

Beyond the chain itself, a release records how it was made.

- **Tool versions**: the exact version of every tool in every CI job, so the build can be reproduced and differences
  between jobs are visible.
- **Build notes**: what changed since the last release, what was fixed, and what is still open.
- **Code quality**: static-analysis results and quality-gate status.
- **Supply chain**: a software bill of materials (SBOM) inside each package, and a link from the binary to the exact
  source commit.

## What a Release Carries

Each release carries its evidence as documents in an archival format, so it can be audited without access to the
build system:

- the requirements with their justifications, and the trace matrix linking each to its test results;
- the design and the verification design;
- the review plan (which review covers each file) and the review report (whether each review is current);
- the code-quality report;
- the build notes with the tool versions;
- the user guide.

## In DEMA's Toolchain

DEMA Consulting produces these documents with ReqStream, ReviewMark, VersionMark, BuildMark, SonarMark, SarifMark,
SysML2Tools, Pandoc, and WeasyPrint, checked by FileAssert; see [DEMA Consulting Tooling](../tooling.md) and
[PDF Document Generation](../pdf-generation.md).
