# Entry shapes for software and agent work

Use this reference when the existing journal format does not settle the entry shape or
actor labels. The default in `SKILL.md` covers a project owner working with one
implementation agent. The variants below adapt it without changing the evidence rules.

## Selection rule

Match the shape to the actors the evidence actually identifies:

| Situation | Actor labels | Typical evidence |
|---|---|---|
| Solo owner working with one agent | Owner/requester, Agent | Session log, diff, test run, CI result |
| Owner plus implementation and research agents | Owner/requester, Agent, Research sub-agent | Task assignment, sources, diff, verification |
| Several agents in parallel | Agent A/B or the named role for each | Per-agent task record, branch, PR, test output |
| Human review or approval gate | Reviewer, Approver, Owner/requester | Review comment, approval, sign-off, merge record |
| Incident or hotfix | Detected by, Responder, Reviewer | Alert, timeline, mitigation commit, post-incident note |
| Client or stakeholder delivery | Requester, Delivery agent, Reviewer | Acceptance note, demo record, release tag |

Omit rows that have no evidence. Do not add an actor to make the template look complete.

## Core anatomy

Every entry needs four things: when it happened, who acted, what changed, and what proves
it. Optional fields carry the lesson and the resources used.

```markdown
### 2026-11-28 — Switched retry logic to exponential backoff

**Project owner/requester:** Approved the change after the third timeout report.
**Agent:** Replaced the fixed retry loop in `client/retry.ts`; added unit tests.
**Research sub-agent:** Compared three backoff strategies against the vendor limits.
**Outcome/evidence:** `npm test` passes (unit only); no staging run yet.
**Status:** completed
**Skills used:** tdd
**Tools used:** CLI, editor, npm
```

## Variant A: solo owner and one agent

The most common shape. Keep the owner line even when the owner is also the operator; it
records who approved scope and accepted the result. If the owner did no separate action,
omit the line rather than inventing one.

```markdown
### 2026-11-28 — Added CSV export

**Project owner/requester:** Requested CSV export for the monthly report.
**Agent:** Implemented export, added a golden-file test, updated the user guide.
**Outcome/evidence:** Unit and integration tests pass; manual export checked on sample data.
**Status:** completed
**Skills used:** tdd
**Tools used:** CLI, editor, test runner
```

## Variant B: owner, implementation agent, and research sub-agent

Use when research was delegated and its output is separable from implementation. Record the
sources and the result, not just "researched options".

```markdown
### 2026-11-28 — Chose Postgres advisory locks for job claiming

**Project owner/requester:** Set the constraint that workers must run on multiple hosts.
**Agent:** Implemented advisory-lock claiming and a contention test.
**Research sub-agent:** Compared advisory locks, `SKIP LOCKED`, and an external queue;
cited vendor documentation and two benchmark notes.
**Outcome/evidence:** Integration test on two workers passes; benchmark deferred.
**Status:** completed
**Skills used:** research
**Tools used:** MCP documentation search, CLI, Docker
```

## Variant C: multiple agents or parallel workstreams

Identify each agent by role or label only when the evidence distinguishes them. Never write
"the agent" for several agents when the reader cannot tell which one acted. Record
per-workstream outcomes separately so one success does not cover another's failure.

```markdown
### 2026-11-28 — Parallel migration and documentation work

**Project owner/requester:** Approved splitting the work into two branches.
**Agent A (migration):** Added the schema migration and rollback test.
**Agent B (documentation):** Drafted the upgrade guide from the migration diff.
**Outcome/evidence:** Migration test passes; guide reviewed but not published.
**Status:** completed for migration; deferred for publication
**Skills used:** none
**Tools used:** CLI, editor
```

## Variant D: human review gate

Record the review as an event, not as an implicit part of implementation. A review comment
is evidence of review, not of approval.

```markdown
### 2026-11-28 — Release candidate reviewed

**Project owner/requester:** Requested the release candidate.
**Agent:** Prepared the build and release notes.
**Reviewer:** Found a missing changelog entry; no security findings.
**Outcome/evidence:** Build artifact produced; one documentation fix requested.
**Status:** blocked pending the changelog fix
**Skills used:** none
**Tools used:** CI, CLI
```

## Variant E: incident or hotfix

Separate detection, mitigation, and root-cause work. A mitigation that restores service is
not a completed root-cause fix.

```markdown
### 2026-11-28 — Mitigated queue backlog

**Project owner/requester:** Declared the incident and approved a temporary rate limit.
**Agent:** Added the rate-limit flag and a rollback path.
**Outcome/evidence:** Alert cleared after deployment; root cause still unknown.
**Status:** mitigated; root-cause investigation deferred
**Skills used:** none
**Tools used:** CLI, deployment pipeline, monitoring dashboard
```

## Field rules

- Use ISO dates (`YYYY-MM-DD`) inside the entry heading unless the project already uses
  another unambiguous format.
- One event per entry. Split an entry when it mixes independent outcomes or dates.
- Status is one of `completed`, `failed`, `blocked`, `deferred`, `not run`, or `planned`.
  Use a qualifier after the word when needed (`mitigated; root cause deferred`).
- Skills and tools are separate fields. A skill is a reusable workflow; a tool is a CLI,
  API, MCP server, editor, CI system, or similar instrument.
- Link to the plan, ticket, pull request, or run instead of copying its status.
- Leave out a field with no evidence. Empty is honest; a plausible guess is not.
