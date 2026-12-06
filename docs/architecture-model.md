# Architecture Model

DEMA repositories describe their software structure once, as a SysML v2 text model under `docs/sysml2/`.
[SysML2Tools](https://github.com/demaconsulting/SysML2Tools) checks the model on every CI run, draws its diagrams into
the Software Design document, and answers questions about it for people and AI agents. Every other artifact
(requirements, design, verification, source, and tests) follows the structure the model defines.

*The tool-independent idea: [Software Items and Architecture](concepts/software-items.md).*

## Why a Model

A written design introduction explains the structure to a person, but nothing checks it, and an agent has to read
all of it to answer one question. A model is text that a tool can parse, so the structure becomes checkable,
drawable, and queryable while staying reviewable as an ordinary file in a pull request.

- **One source of truth**: the systems, subsystems, units, OTS items, and shared packages of the repository, and how
  they depend on each other.
- **Checked**: syntax errors and unresolved references fail the lint job.
- **Drawn**: the diagrams in the Software Design document are rendered from the model on every build, so they cannot
  drift from it.
- **Queried**: agents ask the model where something lives or what depends on it, instead of searching the code.

## Layout

The model sits in three folders, as in the Agents [reference template][template-sysml2].

- `docs/sysml2/common/`: shared definitions, such as the software-item kinds and the metadata that links each item
  to its files.
- `docs/sysml2/model/`: one file per system, subsystem, and unit (nested to any depth), plus files for the runtime
  OTS items, the OTS tools, and the shared packages.
- `docs/sysml2/views/`: the views to draw, such as the software-structure view and one view per subsystem.

Each system, subsystem, and unit in the model records where its requirements, design, verification design, source, and
tests live, so the model doubles as a map of the repository. The `sysml2-modeling.md` standard delivered by the
[Agents](https://github.com/demaconsulting/Agents) release zip defines the conventions.

## In the Pipeline

SysML2Tools runs at two points, plus its own self-validation.

- **Lint**: in a repository built from the template, `lint.ps1` runs
  `dotnet sysml2tools lint --strict-unresolved` on `docs/sysml2/**/*.sysml`, so a broken model fails the
  quality-checks job like any other lint error.
- **Render**: the build-documents job runs `dotnet sysml2tools render` to write SVG diagrams into
  `docs/design/generated/`, which Pandoc then embeds in the Software Design document.
- **Self-validation**: `dotnet sysml2tools --validate --results <file>` produces the evidence for the SysML2Tools OTS
  requirements.

## For People and Agents

The model answers structural questions faster than reading code.

- `dotnet sysml2tools query` reports on the model as Markdown or JSON; agents use it through the `sysml2tools-query`
  skill that the Agents release zip installs.
- `dotnet sysml2tools export` writes the model as JSON or JSONL for bulk analysis.
- `dotnet sysml2tools help` lists every command and its options.

## Relationship to the Documents

The model and the documents describe the same structure at different levels of detail.

- `docs/design/introduction.md` tells the story of the decomposition in prose, and the model is its authoritative,
  checkable form.
- The `Decomposition` review-set reviews the model together with the design introduction and the root requirements,
  so a change to the structure is reviewed as a whole. See [File Reviews](file-reviews.md).
- Design and verification documents follow the same tree. See
  [Design and Verification Documentation](design.md).

[template-sysml2]: https://github.com/demaconsulting/Agents/tree/template/docs/sysml2
