# Templates Have Moved

This folder used to hold copies of the lint scripts and configuration, a ReqStream example, and a ReviewMark example.
Those copies drifted from the files DEMA repositories actually use, so they have been replaced by the single sources
below.

- **Reference layout and starter files** (lint configuration, `requirements.yaml`, `.reviewmark.yaml`,
  `.fileassert.yaml`, `.versionmark.yaml`, and the `docs/` folders): the
  [Agents `template` branch](https://github.com/demaconsulting/Agents/tree/template) and its
  [repository map](https://github.com/demaconsulting/Agents/blob/template/repository-map.md).
- **Project scripts and agent files** (`scripts/ProjectScripts.psm1`, `AGENTS.md`, `.github/agents/`,
  `.github/standards/`, `.github/skills/`): the [Agents release zip](https://github.com/demaconsulting/Agents/releases).
- **A complete, working pipeline with the current tool pins**:
  [TemplateDotNetTool](https://github.com/demaconsulting/TemplateDotNetTool) and
  [TemplateDotNetLibrary](https://github.com/demaconsulting/TemplateDotNetLibrary).

See [DEMA Consulting Tooling](../docs/tooling.md#where-things-come-from) for how these fit together.
