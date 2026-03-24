---
name: design-review
description: Review Figma designs against PRD and project docs, create a review document in Obsidian, and post comments in Figma
argument-hint: [figma-url]
---

# Design Review

Review the Figma designs at: $ARGUMENTS

## Workflow

### Step 1: Identify the project

From the Figma URL, determine which project this belongs to. Look in the Obsidian vault at `~/Documents/LILT Notes/Notes/` for project files that reference this Figma file. Read the project's main page to find links to the PRD (Notion), design brief, open questions, and research docs.

### Step 2: Gather context from product documents

1. **Obsidian notes**: Read all project-related docs found in Step 1 (design brief, open questions, research, etc.)
2. **Notion PRD**: If a Notion PRD link is found, fetch it using the `mcp__notion__notion-fetch` tool. Read the full PRD content — feature requirements, JTBDs, key decisions, open questions, and scope.
3. Build a mental model of: what's in scope for V1, key decisions already made, design principles, and any open questions.

### Step 3: Review the Figma designs

1. Use `mcp__figma__get_metadata` on the page node (usually `0:1`) to get the full file structure — all sections and frames.
2. Extract the section names and top-level frame names/IDs to understand how the file is organized.
3. Take screenshots of each **section** using `mcp__figma__get_screenshot` to get an overview of all screens. Do these in parallel.
4. For key screens that need closer inspection, take individual frame screenshots. Do these in parallel.
5. Review each screen against the PRD requirements, checking for:
   - **Completeness**: Are all PRD requirements represented in the designs?
   - **Consistency**: Are UI patterns, copy, and conventions consistent across screens?
   - **States**: Are empty states, error states, loading states, and edge cases covered?
   - **Gaps**: Are there PRD requirements with no corresponding design?
   - **UX issues**: Confusing interactions, misleading affordances, accessibility concerns
   - **Copy**: Is the UX copy clear, consistent, and accurate?

### Step 4: Create the review document in Obsidian

Create a new file at `~/Documents/LILT Notes/Notes/{project-name}-design-review-{YYYY-MM-DD}.md` with:

```markdown
# {Project Name} — Design Review ({date})

**Figma:** [{file name}]({figma-url})
**PRD:** [{prd name}]({prd-url})
**Reviewed by:** Karan Mhatre

Linked to [[{project-page}|{Project Display Name}]].

## Summary

{2-3 sentence overview of the review: what was reviewed, overall assessment}

## Findings

### Critical (PRD gaps)
{Numbered list of missing or incorrect requirements vs PRD}

### Improvements
{Numbered list of UX/UI suggestions}

### Questions
{Numbered list of things that need clarification}

## Screens Reviewed

{List of all sections/frames reviewed with brief notes}
```

Then link this review doc from the project's main Obsidian page under a "## Design Reviews" section (create the section if it doesn't exist).

### Step 5: Post comments in Figma

For each finding, post a comment on the relevant Figma node using the Figma REST API:

```bash
curl -s -X POST "https://api.figma.com/v1/files/{fileKey}/comments" \
  -H "X-Figma-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "[Review] {comment text}",
    "client_meta": {
      "node_id": "{nodeId}",
      "node_offset": {"x": 0, "y": 0}
    }
  }'
```

- Prefix all comments with `[Review]` for easy filtering
- Post comments on the most specific relevant node (a specific component, not the whole page)
- Post all comments in parallel for speed
- The Figma token can be found in memory (reference_figma_token.md) — if not available, ask the user

### Step 6: Present results

Show the user:
1. A summary table of all comments posted (finding, Figma location, node ID)
2. Link to the Obsidian review document
3. Top 3-5 priority items to address

## Important notes

- Extract `fileKey` and `nodeId` from Figma URLs: `figma.com/design/:fileKey/:fileName?node-id=:nodeId` — convert `-` to `:` in nodeId
- Use today's date (from system context) for the review document filename
- Do NOT create a review document if there are no findings
- Keep review comments actionable — say what to change, not just what's wrong
