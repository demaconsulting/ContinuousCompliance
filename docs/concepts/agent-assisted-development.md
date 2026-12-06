# Agent-Assisted Development

AI coding agents write and review code quickly, but on their own they optimize for the prompt, not for the project's
rules. Continuous Compliance gives them what they need: the rules, the structure, and the evidence written as small
text files in the repository, loaded only when a task needs them, and a pipeline that checks whatever the agent
produces. The same files serve people, so the project explains itself to everyone.

## Why Agents Need Compliance

An agent with no project context implements what it is asked in isolation. It rarely adds the requirement for a new
feature, updates the design document, or notices which reviews its change makes stale. The result is a loop of CI
failures and fixes, each costing a pipeline run.

## Targeted Context

Giving an agent the whole repository does not work: it floods the context with material irrelevant to the task.
Instead the repository offers context in layers, from general to specific, and the agent loads only what it needs.

1. **A short entry file**: what the project is, where things are, which rules apply to which work, and how to check
   the work locally.
2. **The structure**: the software-item model and its introduction, so the agent finds the right files without
   searching.
3. **Detailed standards**: one file per domain (code, tests, requirements, design, reviews), read only when the task
   touches that domain.
4. **Self-describing tools**: each tool and script explains its own options, so the agent asks instead of guessing.

An agent fixing a spelling error needs only the lint rules; one adding a feature needs the requirements and testing
standards; one reviewing needs the review-set and the checklist.

## Roles

Different tasks need different instructions, so agents are given roles: planning a change, implementing it, checking
its quality, cleaning up lint before a pull request, and performing formal reviews. Each role has its own instruction
file and writes a short report of what it did, so another agent or a person can pick up from there.

## Agents in Reviews

A review-set is a natural unit of work for an AI reviewer: a small, complete context holding the requirements, design,
verification design, code, and tests of one item. Working through the shared checklist, an agent can find requirements
without tests, documents that no longer match the code, and behavior that contradicts a requirement. It records
findings only; a person decides and signs. See [Reviews](reviews.md).

## The Pipeline Still Decides

Agents make compliant changes more likely, not certain. The same gates run on every change whoever made it, so an
agent's mistakes are caught exactly like a person's.

## Keep the Instructions Shared

Instructions and standards improve over time. Keeping them in one shared source and distributing them to every
repository means each improvement reaches all projects at once, and each repository fills in only what is specific to
it.

## In DEMA's Toolchain

DEMA Consulting distributes `AGENTS.md`, the agent roles, the standards, and the skills from its Agents repository;
see [AI Coding Agents](../agentic.md).
