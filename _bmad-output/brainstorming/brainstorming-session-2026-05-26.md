# Brainstorming Session: skill-sync TUI

**Date:** 2026-05-26  
**Techniques:** Mind Map + SCAMPER  
**Duration:** ~20 min

---

## Problem Statement

A 5-person internal team needs a shared way to manage reusable assets (skills, commands, MCP server configs) across AI coding tools (OpenCode now, Copilot later). Currently no tooling exists to distribute, update, or propose changes to these shared assets.

## Goal

Design a cross-platform TUI tool (`skill-sync`) backed by a central Git registry that lets team members install, update, propose, and delete shared assets.

---

## Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Interface | TUI (+ CLI fallback) | Core value prop; CLI-only too light for browsing |
| Registry | Git mono-repo | Simple, PR-based workflow, team already uses Git |
| Metadata | Frontmatter YAML in main file | Co-located, no separate manifest.json |
| Versioning | `.skill-sync.lock` in consuming project | Tracks installed versions, enables diff-based updates |
| Target v1 | OpenCode only | Start focused, add Copilot driver in v2 |
| Language | Go or Rust or TypeScript (TBD) | Cross-platform, no Python |
| Workflow | PR-based propose/delete | Leverages `gh` CLI, familiar review process |

---

## Registry Structure

```
registry-repo/
  skills/
    <skill-name>/
      SKILL.md          # frontmatter YAML metadata + content
      workflow.md
      ...
  commands/
    <command-name>.md   # single file, frontmatter metadata
  mcp-servers/
    <server-name>.json  # config to copy/paste (v1)
```

---

## TUI Screens (v1)

| Screen | Description |
|--------|-------------|
| **Browse + Install** | Explore registry catalog, filter by type, select assets, install to project or user scope |
| **Status + Update (Pull)** | View installed assets vs registry latest, diff preview, selective pull |
| **Propose (Push)** | Scaffold new asset from template OR push local modifications to registry via PR |
| **Delete** | Remove from project; optionally propose registry deletion via PR |

---

## Architecture Sketch

```
+------------------+       +------------------+
|   TUI / CLI      |       |  Registry (Git)  |
|                  | <---> |  skills/         |
|  Browse          |       |  commands/       |
|  Install/Delete  |  gh   |  mcp-servers/    |
|  Pull/Push       | ----> |  (PRs)           |
+------------------+       +------------------+
        |
        v
+------------------+
|  Target Driver   |
|  (OpenCode v1)   |
|  (Copilot v2)    |
+------------------+
        |
        v
  .opencode/skills/
  .opencode/commands/
  ~/.config/opencode/
```

**Key components:**
- **Registry client** - clone/fetch/cache the registry repo locally
- **Target drivers** - know where/how to write assets for each tool
- **Lockfile manager** - read/write `.skill-sync.lock`
- **PR engine** - scaffold + create PRs via `gh` CLI or GitHub API

---

## Asset Format

### Skill (folder)
```yaml
# SKILL.md frontmatter
---
name: my-skill
version: 1.2.0
description: Does something useful
author: john
targets: [opencode]
---
# Skill content below...
```

### Command (single file)
```yaml
---
name: my-command
version: 1.0.0
description: A slash command
author: mary
targets: [opencode]
---
Command content...
```

### MCP Server (JSON config, v1 = copy/paste reference)
```json
{
  "name": "my-server",
  "version": "1.0.0",
  "description": "Local MCP server",
  "config": { ... }
}
```

---

## v1 MVP Scope

1. TUI with all 4 screens (Browse+Install, Status+Pull, Push/Propose, Delete)
2. CLI companion commands (`skill-sync install|update|propose|delete|status`)
3. OpenCode target driver only
4. Registry = Git repo with 3 asset folders
5. Frontmatter YAML metadata
6. `.skill-sync.lock` per consuming project
7. Propose wizard (template scaffold + PR via `gh`)
8. Local cache of registry

## Deferred (v2+)

- Copilot target driver
- Dependency management between assets
- Auto-update notifications
- Web UI for registry browsing
- Conflict resolution for local overrides
- MCP server auto-install (beyond copy/paste)

---

## Open Questions for Next Phase

1. **Language choice** - Go (bubbletea TUI), Rust (ratatui), or TypeScript (ink)?
2. **Registry repo** - dedicated repo or subfolder in existing team monorepo?
3. **Install scope UX** - how to indicate project vs user scope in TUI?
4. **Auth** - rely on existing `gh` auth or separate token?
