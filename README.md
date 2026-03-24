# Design Review skill

A Claude Code skill that reviews Figma designs against product requirements (PRD + project docs), creates a review document in Obsidian, and posts actionable comments directly in Figma.

## What it does

1. **Gathers context** — Reads project docs from Obsidian and fetches the PRD from Notion
2. **Reviews designs** — Screenshots every section/frame in the Figma file and checks against PRD requirements
3. **Creates a review doc** — Writes a structured design review document in Obsidian, linked to the project
4. **Posts Figma comments** — Adds `[Review]`-prefixed comments on specific nodes via the Figma REST API

## Install

Copy the skill into your Claude Code skills directory:

```bash
# Personal (available across all projects)
mkdir -p ~/.claude/skills/design-review
cp SKILL.md ~/.claude/skills/design-review/

# Or project-level (committed to git)
mkdir -p .claude/skills/design-review
cp SKILL.md .claude/skills/design-review/
```

## Usage

```
/design-review https://www.figma.com/design/<fileKey>/<fileName>?node-id=0-1
```

## Requirements

- **Figma MCP** — For reading designs (screenshots, metadata)
- **Notion MCP** — For fetching PRDs
- **Figma personal access token** — For posting comments via REST API
- **Obsidian vault** — For storing review documents (path configurable in SKILL.md)

## Customization

Edit `SKILL.md` to:
- Change the Obsidian vault path (default: `~/Documents/LILT Notes/Notes/`)
- Adjust the review document template
- Modify the review checklist criteria
- Change the Figma comment prefix (default: `[Review]`)
