# Activity inventory

Load this reference only when the user asks for an at-a-glance inventory of skills, tools,
or methods, or when project instructions require one inside the journal. The inventory is
optional. A journal that reads well without it should not gain tables it does not need.

The inventory summarizes activity already recorded in dated entries. It is not a status
board, and it is not evidence by itself.

## Choose the variant

| Request | Variant | Columns |
|---|---|---|
| Skills and tools used across phases | Skills and tools | Phase, Skills, Tools, Use |
| Methods, systems, or resources used | Methods and resources | Phase, Method, Resource, Use |
| Platform or vendor split | Grouped inventory | One table per group, same columns |

Use the platform split only when the user asks for it, for example a primary platform table
and an "Other" table. Do not hardcode a vendor, cloud, or product family into the skill.

## Skills and tools table

```markdown
## Quick highlights

### Skills and tools

| Phase | Skills | Tools | Use |
|---|---|---|---|
| 1 — Discovery | research, doc-map | MCP search, CLI | Gathered sources and mapped existing docs |
| 2 — Implementation | tdd | CLI, editor, CI | Built and tested the export path |
| 3 — Hardening | — | CI, load-test runner | Not started |
```

## Methods and resources table

Use this when the project records practices or resources rather than assistant skills.

```markdown
| Phase | Method | Resource | Use |
|---|---|---|---|
| 1 — Discovery | Interviews | Product brief, support tickets | Established constraints |
| 2 — Build | Trunk-based development | Repository, CI | Delivered the first slice |
```

## Rules

- Include the phase number and title in each phase cell.
- Label a row that spans phases explicitly, for example "Cross-phase — review".
- Use names exactly as the dated entries record them. Do not rename a skill or tool to make
  the table look consistent.
- Keep skills separate from tools. A skill is a reusable workflow; a tool is a CLI, API,
  MCP server, editor, CI system, or similar instrument.
- Summarize the purpose briefly. Do not paste the full entry.
- Use `—` when no use is recorded. Use "Not started" for future phases, and never mark them
  as delivered.
- Refresh the rows whenever a new entry records use; remove a row that no entry supports.
- Leave phase status to the authoritative plan. The inventory says what was used, not
  whether a phase is accepted.

## Reconciliation

Before finishing, check each row against at least one dated entry. If a tool appears in the
inventory but no entry records it, either the entry is missing or the row is wrong. Fix the
evidence gap rather than leaving the table as the only source.
