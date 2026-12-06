# OTS Items and Tool Evidence

Software is built from, and with, other people's software. Continuous Compliance treats every such dependency as an
off-the-shelf (OTS) item: it is declared, the capabilities the project relies on are written down as requirements, and
it is shown to work in the environment that used it, in the same CI run that produced everything else. That includes
the tools that produce the evidence.

## Two Kinds of OTS Item

OTS items differ in whether they ship with the product.

- **Runtime OTS**: libraries linked into the product and delivered with it. A defect in them is a defect in the
  product.
- **OTS tools**: compilers, test frameworks, analyzers, document generators, and the compliance tools themselves. They
  never ship, but a defect in them can hide a defect in the product or produce false evidence.

## Requirements for What You Rely On

Each OTS item gets requirements for exactly the capabilities the project relies on, not for everything it can do.
This makes each dependency explicit, so it can be reviewed, justified, and replaced.

## State the Outcome, Not the Tool

The project's own quality needs are written as outcomes, and the tool that currently achieves each outcome appears
only as a child requirement under it.

- An outcome such as "every change to reviewable files is peer reviewed before release" is the root.
- The current tool's capability ("tool X reports any review-set whose files changed since its review") is a child of
  that root.
- Replacing the tool replaces only the child; the outcome, and everything that depends on it, stays the same.

This is what keeps Continuous Compliance independent of any particular tool chain.

## Three Routes to Evidence

Every OTS item is shown to work by one of three routes, chosen to fit the item.

1. **Self-validation**: the tool runs its own built-in tests in the target environment and writes standard test
   results. This is the strongest route, because the tool proves itself where it is used.
2. **Output assertions**: the files the tool produced are checked (structure, content, metadata) and the checks are
   written as test results. This suits tools that cannot test themselves, such as document converters.
3. **Project tests**: the project's own tests exercise the item, so passing tests prove it. This suits test
   frameworks and runtime libraries.

## Order Matters

Tool evidence has to exist before the requirements are traced, so that the tracing step can count it. In practice,
each tool validates itself next to the step that uses it, and tracing runs last, right after the tracing tool has
validated itself.

## Document It Like Any Other Item

Each OTS item has a short design page (why it is used and how it is integrated) and a verification page (which
evidence proves it), and is reviewed in its own review-set.

## In DEMA's Toolchain

The DEMA tools in the pipeline have a built-in `--validate`, except the repackaged Pandoc and WeasyPrint, which have
none; FileAssert provides output assertions for those two and for SonarScanner; see
[Self-Validation and OTS Evidence](../self-validation.md) and [Requirements Enforcement](../requirements.md).
