# Project Execution Journal

Document how a software project is actually carried out with AI agents: the decisions, the
agent work, the failures and corrections, the evidence, and the lessons. The skill works
across stacks, repositories, plan formats, and agent harnesses.

The journal is a narrative companion, not a second plan. When a plan or milestone record
exists, that record owns status and acceptance criteria; the journal explains what happened
and why.

## When To Use

Use this skill for requests such as:

- "Write the execution journal for this project."
- "Update the project journal with today's work."
- "Keep running session notes for this build."
- "Reconstruct the decision history from the plan and the Git history."
- "Turn these agent sessions into a phased project narrative."

Skip it for a status report, a changelog, meeting minutes, or repository archaeology. Use
the plan, `create-project-documentation`, `agent-meeting-minutes`, or `repo-story-time` for
those.

## Installation

Copy the complete skill directory into the skill location used by your assistant:

```bash
cp -r collection/skills/project-execution-journal .agents/skills/
```

Keep the directory name `project-execution-journal` unchanged. The package is self-contained
and includes `SKILL.md` and `references/`.

## Requirements

- No scripts, network access, or runtime dependencies.
- Access to the project's records: plan, tickets, diffs, CI runs, test output, and notes.
- Git is useful but optional; the journal can be built from other records when no repository
  history is available.

## Workflow

The skill:

1. Establishes the journal action, audience, destination, and source-of-truth record.
2. Builds an evidence map that distinguishes the project owner/requester, the implementation
   agent, research sub-agents, skills, and tools.
3. Chooses a phase model from the project's plan, or a flat chronology when no plan exists.
4. Writes append-only dated entries with an explicit outcome and evidence boundary.
5. Reconciles summaries and inventories, checks links and sensitive content, confirms the
   plan was untouched, and reports gaps.

## Entry Shape

```markdown
### 2026-11-28 — Switched retry logic to exponential backoff

**Project owner/requester:** Approved the change after the third timeout report.
**Agent:** Replaced the fixed retry loop; added unit tests.
**Research sub-agent:** Compared three backoff strategies against vendor limits.
**Outcome/evidence:** Unit tests pass; no staging run yet.
**Status:** completed
**Skills used:** tdd
**Tools used:** CLI, editor, npm
```

Fields with no evidence are omitted. Skills and tools are always separate, and an unknown
value is "not recorded" rather than "none". See
[`references/entry-shapes.md`](references/entry-shapes.md) for solo, multi-agent, review
gate, and incident variants.

## Defaults

- Append-only dated entries; restructure only on explicit request.
- The plan owns status; the journal reports evidence and lessons.
- "Not recorded" for unknowns; "none" only for verified absence.
- No at-a-glance summary for journals under roughly ten entries.
- No skills/tools inventory unless the user or project instructions ask for one.

## File Layout

```text
project-execution-journal/
├── README.md
├── SKILL.md
├── evals/
│   └── evals.json
└── references/
    ├── activity-inventory.md          # optional skills/tools tables
    ├── entry-shapes.md                # entry variants and field rules
    └── evidence-and-attribution.md    # evidence ladder, test levels, privacy
```

References load on demand: entry shapes when the format is unsettled, evidence and
attribution when sources are thin or contested, and the inventory only when one is
requested.

## Rules That Keep It Honest

- An agent's claim of success is not evidence; verify the artifact, diff, or test report.
- Name the test or verification level instead of saying "tests pass".
- A commit or chat timestamp is not a completion or acceptance date.
- Presence in a thread is not authorship or approval.
- Keep failed attempts and later corrections visible.
- Never let the journal become a second plan or a status board.
- Remove secrets, customer identifiers, and internal URLs before the audience widens.

## Validation

```bash
git diff --check                       # whitespace and conflict markers
git diff --stat                        # only the journal should change
git diff | grep -nEi 'password|passwd|secret|api[_-]?key|bearer [A-Za-z0-9]' || true
```

The skill's own checklist in `SKILL.md` covers traceability, actor attribution, test level,
inventory reconciliation, link resolution, and plan integrity.

## License

MIT
