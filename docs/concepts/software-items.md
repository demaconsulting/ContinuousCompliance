# Software Items and Architecture

Before anything can be traced, the software has to be divided into named parts. Continuous Compliance describes that
structure once, as software items arranged in a tree, and makes every other artifact follow it: each item has its own
requirements, design, verification design, source, and tests at matching locations. Keeping the structure in a
machine-readable model lets tools check it and lets people and agents ask it questions.

## Kinds of Software Item

Every part of the software is one kind of item, and the kind decides what evidence it needs.

- **System**: the complete product delivered to users.
- **Subsystem**: a major part of the system with a clear boundary; subsystems may contain subsystems.
- **Unit**: the smallest part that can be tested on its own, typically a class or module.
- **OTS item**: third-party software, either shipped inside the product (a runtime library) or used to build, test,
  analyze, or document it (a tool).
- **Shared package**: a package built by another project of the same organization, with its own evidence.

The terms follow the software-item vocabulary of standards such as IEC 62304, so the evidence maps onto them
directly.

## One Tree, Mirrored Everywhere

Each item's artifacts sit at matching paths in parallel trees, so finding one artifact leads to all the others:

```text
requirements/   system/subsystem/unit
design/         system/subsystem/unit
verification/   system/subsystem/unit
source/         System/Subsystem/Unit
tests/          System.Tests/Subsystem/UnitTests
```

A reviewer looking at a unit's code knows where its requirements, design, and tests are without searching, and so
does an AI agent.

## Design and Verification Design

For each item, two documents explain intent.

- **Design** explains how the item meets its requirements: structure, data, behavior, decisions and their reasons,
  and error handling.
- **Verification design** explains how the item is shown to work: the kinds of test, the environment, which tests
  cover which requirements, and what counts as passing. For OTS items it names the evidence that proves them.

Both are reviewed together with the requirements, code, and tests of the same item.

## A Model of the Structure

The structure is written down once, as a model in a text format that tools can parse, rather than only as prose or
pictures.

- **Checked**: the build fails if the model is broken or refers to items that do not exist.
- **Drawn**: diagrams in the design document are generated from the model, so they cannot drift from it.
- **Queried**: people and agents ask the model what an item is, where its files are, and what depends on it.
- **Reviewed**: the model is a text file, so a change to the structure is reviewed like any other change.

A prose introduction still tells the story of the structure for human readers; the model is its checkable form.

## In DEMA's Toolchain

DEMA Consulting writes the model in SysML v2 and checks, draws, and queries it with SysML2Tools; see
[Architecture Model](../architecture-model.md) and [Design and Verification Documentation](../design.md).
