# Design and Verification Documentation

Design documentation explains **how** each software item meets its requirements, and verification documentation
explains **how each item is shown to work**. Together they connect what the software must do (requirements) to what it
does (source code) and to the proof that it does it (tests). Reviewers, human or AI, read them to judge the code
without reverse-engineering intent from it.

*The tool-independent idea: [Software Items and Architecture](concepts/software-items.md).*

## Why Design and Verification Documents Matter

The complete evidence chain for any software item has five layers.

1. **Requirements**: what the item must do and why (`docs/reqstream/`)
2. **Design**: how the item is structured and why (`docs/design/`)
3. **Source code**: what the item actually does (`src/`)
4. **Verification design**: how the item is tested and what counts as passing (`docs/verification/`)
5. **Tests and results**: which behaviors are verified, and the results (`test/`, TRX files)

Design and verification documents make the other three layers coherent:

- **For human reviewers**: they explain intent, so a reviewer can judge whether the code and tests realize it.
- **For AI review agents**: they give the structured context needed to reason across requirements, code, and tests
  in one pass.
- **For auditors**: they show that the implementation and its verification were planned, not described afterwards.

The design and verification documents are each published as a PDF with every release (Software Design and Software
Verification Design).

## One Tree, Mirrored Everywhere

Every software item has artifacts at matching paths in every tree, so a reader who finds one artifact can find all
the others. The structure itself is defined by the [architecture model](architecture-model.md) and narrated in
`docs/design/introduction.md`.

```text
docs/reqstream/    {system-name}[/{subsystem-name}...]/{unit-name}.yaml
docs/design/       {system-name}[/{subsystem-name}...]/{unit-name}.md
docs/verification/ {system-name}[/{subsystem-name}...]/{unit-name}.md
src/               {SystemName}[/{SubsystemName}...]/{UnitName}.cs
test/              {SystemName}.Tests[/{SubsystemName}...]/{UnitName}Tests.cs
```

The kinds of software item are:

- **System**: the complete deliverable product.
- **Subsystem**: a major component with a clear boundary; subsystems may nest to any depth.
- **Unit**: the smallest independently testable piece, typically a class.
- **OTS item**: third-party software, either linked into the product (runtime OTS) or used to build, test, analyze,
  or document it (OTS tool).
- **Shared package**: a package built by another repository of the same organization.

## Design Documents

The design folder holds one introduction, then one document per software item.

```text
docs/design/
├── introduction.md          # purpose, scope, the software structure, and the folder layout
├── {system-name}.md         # system architecture: subsystems, data flow, external interfaces
├── {system-name}/
│   ├── {subsystem-name}.md  # subsystem: its units and how they collaborate
│   ├── {subsystem-name}/
│   │   └── {unit-name}.md   # unit: data, methods, algorithms, error handling
│   └── {unit-name}.md       # a unit directly under the system
├── ots.md                   # how the OTS items are integrated (if any)
├── ots/                     # one page per OTS item; ots/tools/ for OTS tools
├── shared.md                # how shared packages are integrated (if any)
└── shared/                  # one page per shared package
```

- **Introduction**: the first document any reviewer or agent reads. It states the purpose and scope, shows the
  software structure, and maps each design document to its source folder.
- **System design**: how the subsystems work together, the main data flows, and the external interfaces.
- **Subsystem design**: the subsystem's responsibility, its units, and how they interact.
- **Unit design**: the data model, the behavior of each public member, design decisions with their rationale, and
  error handling.
- **OTS and shared-package design**: why each external item is used and how it is integrated.

The build renders the model's diagrams into `docs/design/generated/`, and the design document embeds them.

## Verification Design Documents

The verification folder mirrors the design folder one for one.

- **Introduction**: purpose, scope, and the parallel paths of requirements, design, verification, source, and tests.
- **System verification**: the verification approach (unit, integration, end-to-end), the test environment, and the
  acceptance criteria for system tests.
- **Subsystem and unit verification**: which tests verify which requirements, and how each scenario is set up and
  judged.
- **OTS verification**: the evidence that each OTS item works in this project, such as self-validation results,
  file assertions on its output, or project tests. See [Self-Validation and OTS Evidence](self-validation.md).

## Connecting Documents to Reviews

Design and verification documents are reviewed together with the requirements, code, and tests of the same item.
[ReviewMark](https://github.com/demaconsulting/ReviewMark) review-sets pull them in at each level:

| Review-set | Design and verification files included |
| :--- | :--- |
| `Decomposition` | `docs/design/introduction.md` (with the model and root requirements) |
| `{System}-Architecture` | Design and verification introduction, system design, and system verification |
| `{System}-Design` | All design documents of the system, plus OTS and shared-package overviews |
| `{System}-Verification` | All verification documents of the system, plus OTS and shared-package overviews |
| `{System}-{Subsystem}` | The subsystem's design and verification documents |
| `{System}-{Subsystem}-{Unit}` | The unit's design and verification documents |
| `OTS-{Name}` | The OTS item's design and verification pages |

See [File Reviews](file-reviews.md) for the full review-set hierarchy.

## Where the Standards Live

The detailed rules for each document (mandatory sections, heading depths, and quality checks) are in the
`design-documentation.md` and `verification-documentation.md` standards delivered by the
[Agents](https://github.com/demaconsulting/Agents) release zip. The [reference template][template-docs] has a starter
file for each document.

## Writing Guidelines

These practices keep design and verification documents useful to reviewers.

- **Describe intent, not mechanism**: explain why a design decision was made; the code already records what it does.
- **Keep them synchronized**: a changed document makes its review stale, so update it in the same change as the code.
- **Link to requirements**: cite requirement IDs where a design decision or test satisfies a specific requirement.
- **Use tables for interactions**: tables are easier to scan than prose, for people and agents.
- **Be specific**: concrete class, method, and type names give reviewers something to check.

[template-docs]: https://github.com/demaconsulting/Agents/tree/template/docs
