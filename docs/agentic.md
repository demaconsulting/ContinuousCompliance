# AI Coding Agents

DEMA repositories are built to be worked on by AI coding agents as well as people. Each repository carries short,
machine-readable instructions (`AGENTS.md`), role definitions for specialized agents, detailed standards that agents
load only when their task needs them, and skills for tools agents use often. All of it comes from one shared source,
the [Agents](https://github.com/demaconsulting/Agents) repository, so every repository improves at the same time.

*The tool-independent idea: [Agent-Assisted Development](concepts/agent-assisted-development.md).*

## The Challenge

Agents left to themselves implement what the prompt asks without regard to the project's gates. They rarely ask:

- Does this feature have a requirement, and is the requirement linked to a passing test?
- Do the design and verification documents still match the code?
- Does the change pass the project's lint and formatting rules?
- Which review-sets does the change make stale?

The result is a CI failure loop: add a requirement after ReqStream fails, fix formatting after LintMark fails, and so
on, each cycle costing a pipeline run. Giving the agent the whole repository does not help either: it floods the
context with material irrelevant to the task.

## What a Repository Provides

A DEMA repository gives agents targeted, layered context. An agent loads the general layers first and the specific
ones only when its task needs them.

1. **Entry point** (`AGENTS.md`): the project overview, the key files, which standards to load for which work, which
   agent to delegate to, and how to validate.
2. **Structure** (`docs/sysml2/`, `docs/design/introduction.md`): what the software items are and where each item's
   files live.
3. **Standards** (`.github/standards/*.md`): detailed rules for code, tests, requirements, design and verification
   documents, reviews, the model, diagrams, and project scripts.
4. **Roles** (`.github/agents/*.agent.md`): instructions for each specialized agent.
5. **Skills** (`.github/skills/*/SKILL.md`): how to draw diagrams with CanvasNet, read PDF and Office files with
   DocDown, and query the SysML2 model.
6. **Compliance configuration** (`requirements.yaml`, `.reviewmark.yaml`, lint configuration): what must be proven,
   what must be reviewed, and how files must be formatted.
7. **Tools** (`dotnet <tool> help <topic>`, `pwsh ./<script> -Help`): the exact options of each tool and script, from
   the tool itself.

### AGENTS.md

`AGENTS.md` at the repository root is the agent's quick-reference card. Its first section is the project overview
(name, tagline, languages, packages, test and naming conventions), which each repository fills in. The rest is shared:

- **Standards application**: a matrix of which standards to read for which kind of work, for example
  `coding-principles.md` and `csharp-language.md` for C# code, or `requirements-principles.md`, `software-items.md`,
  and `reqstream-usage.md` for requirements.
- **Delegation**: which agent to call for which task.
- **Reporting**: every specialized agent writes a report to `.agent-logs/{agent}-{subject}-{id}.md` that starts with
  `**Result**: SUCCEEDED`, `FAILED`, or `INCOMPLETE`.
- **Efficient validation**: use the scoped `-Changed` runs of `fix.ps1`, `lint.ps1`, and `build.ps1` while
  iterating, and the full `-All` gates once before handing back.
- **Scope discipline**: change only the files the task needs; report, do not fix, unrelated problems.

### Agent Roles

Each role has an instruction file in `.github/agents/`:

| Agent | Purpose |
| :--- | :--- |
| `developer` | General development of code, documentation, and requirements, applying the right standards |
| `implementation` | Runs a change through planning, development, and quality, retrying on failed gates |
| `planning` | Produces a verified implementation plan, including the companion artifacts |
| `quality` | Grades completed work against the standards and Continuous Compliance practices |
| `formal-review` | Performs a formal review of one review-set against the review checklist |
| `lint-fix` | Loops `lint.ps1 -All` and fixes every issue before a pull request |
| `orchestrator` | A long-lived coordinator that delegates all work to sub-agents to preserve its own context |
| `software-architect` | Interviews the user to design a software architecture |
| `template-sync` | Audits or synchronizes a repository against the reference template |

### Standards

The standards in `.github/standards/` hold the full detail that `AGENTS.md` only summarizes: one file per domain,
such as `testing-principles.md`, `software-items.md`, `design-documentation.md`, `verification-documentation.md`,
`reviewmark-usage.md`, `sysml2-modeling.md`, and `project-scripts.md`. Because they live in the repository, the project
explains itself: no external configuration or training is needed.

### Self-Describing Tools

Most DEMA tools serve help topics with runnable examples (`dotnet reqstream help`, `dotnet canvasnet help pandoc`),
many with JSON output for agents, and every project script prints its switches with `-Help`. `AGENTS.md` tells agents
to ask the tool before reading its source or guessing.

## Getting and Updating the Files

The shared files are released together:

1. Download the latest [Agents release](https://github.com/demaconsulting/Agents/releases) zip and extract it into
   the repository root. It contains `AGENTS.md`, `.github/agents/`, `.github/standards/`, `.github/skills/`, and
   `scripts/ProjectScripts.psm1`.
2. On first use, fill in the project overview in `AGENTS.md`.
3. Commit the files. Never edit `scripts/ProjectScripts.psm1` or the shared standards locally; improve them in the
   Agents repository and extract the next release.

The `template-sync` agent compares a repository with the Agents [`template` branch][template] and reports or fixes
differences in layout and starter files.

## Formal Reviews with Agents

The `formal-review` agent prepares a review that a person then signs. For one review-set it:

1. downloads the [review checklist](review-template/review-template.md) from its stable URL, and stops if the
   download fails;
2. runs `dotnet reviewmark --elaborate <review-set>` to get the file list, context files, and fingerprint;
3. reads the context files first, then reviews the listed files as a whole, checking them against each other and
   against the checklist;
4. saves the completed checklist to `.agent-logs/reviews/review-report-<review-set>.md` and writes its report.

It records findings only and never changes code. Because review-sets group the requirements, design, verification
design, source, and tests of one item, the agent sees the whole chain of evidence at once and can find requirements
without tests, documents that no longer match the code, or behavior that contradicts a requirement. See
[File Reviews](file-reviews.md).

## Agent Report Files

Agents write their reports and hand-over notes to `.agent-logs/`, which is excluded from Git, Markdown linting, and
spell checking, so agent output never pollutes the history or the lint results. Formal review checklists go to
`.agent-logs/reviews/`.

[template]: https://github.com/demaconsulting/Agents/tree/template
