# Evidence and attribution

Load this reference when the evidence is thin or contested, when test levels are easy to
confuse, or when the journal's audience changes. It defines what counts as proof, how to
date an event, how to attribute it, and how to say "unknown" without overclaiming.

## Evidence ladder

Rank sources from strongest to weakest, and say which one supports the claim:

1. **Observed production or delivery artifact** — a deployed build with a live check, a
   published package, a signed acceptance, or a customer-visible result.
2. **Recorded automated run** — a CI job, test report, deployment log, or monitoring record
   tied to a specific commit or artifact.
3. **Committed and reviewed change** — a merged diff, pull request, review approval, or
   release tag.
4. **Local or draft artifact** — an uncommitted diff, a local test run, a notebook, or a
   draft document.
5. **Contemporaneous note** — a session log, ticket comment, or message written during the
   work.
6. **Later recollection** — memory or a summary written after the fact.
7. **Inference** — a conclusion drawn from chronology, naming, or plausibility.

A lower rung is not automatically wrong, but the journal must not present it as a higher
one. If the only support is rung 6 or 7, label the claim as recollection or inference.

## Test and verification levels

Name the level precisely. "Tests pass" hides the difference between a unit test and a live
integration check.

| Level | What it proves | What it does not prove |
|---|---|---|
| Unit | Isolated logic behaves as tested | Integration, deployment, or real data |
| Integration | Components work together in a controlled environment | Production configuration or scale |
| Contract | A consumer and provider agree on an interface | A live provider deployment |
| End-to-end | A user path works in a test environment | Production data or operational load |
| Deployment smoke | The deployed artifact starts and responds | Full functional correctness |
| Manual check | A person observed the stated behavior | Repeatability or coverage |
| Load, security, or chaos | Behavior under the tested condition | General correctness |

Record the command or report when known, for example `npm test`, `pytest -q`, or a CI run
URL. A mocked or contract test can support "the interface is exercised", never "the
integration works live".

## Dating rules

- Record the event date when it is known. Record the entry date separately when the entry
  is written materially later.
- A commit timestamp, upload time, or message time is not the date a decision was made or
  a result was accepted.
- If only the month or quarter is known, say so; do not invent a day.
- If dates conflict between sources, prefer the primary artifact and note the conflict.
- Keep entries chronological within their group; an out-of-order entry needs a stated
  reason, such as a late-discovered record.

## Attribution rules

- Attribute an action only when the evidence names the actor or ties the actor to the
  artifact.
- Use the project's roles: owner/requester, implementation agent, research sub-agent,
  reviewer, approver, responder. Add a role only when the project uses it.
- A commit author field may be a shared or configured identity. Do not infer a person or a
  specific agent from it without corroboration.
- Several agents working in one session are not interchangeable. Name each when the
  evidence distinguishes them, or write "agent (unattributed)".
- Presence in a thread, meeting, or commit range does not prove authorship or approval.
- When the actor is unknown, say "unattributed" rather than guessing.

## Outcome vocabulary

| Term | Meaning |
|---|---|
| completed | The stated work finished, with the stated evidence |
| failed | The attempt finished without the intended result |
| blocked | Work cannot proceed without a decision, dependency, or access |
| deferred | Intentionally postponed, with the reason recorded |
| not run | The check or task was never started |
| planned | Future work, not yet started |

Qualify mixed results in words: "mitigated; root cause deferred". Do not let one completed
sub-task imply that the whole entry completed.

## None versus not recorded

- **None** — verified absence. Example: the session used no skills, and the record shows the
  full session.
- **Not recorded** — the evidence cannot establish use or non-use. Example: the journal
  update was written from a summary that omitted tool details.
- **Unattributed** — something happened, but the actor is not established.

Never use "none" to fill a field you did not verify. Never use "not recorded" to avoid
looking something up that is readily available.

## Conflict handling

When sources disagree, do not average or silently choose:

1. Identify the strongest source by the ladder above.
2. Record the stronger claim and note the conflicting source in the entry.
3. If the conflict affects status or acceptance, report it to the user and leave the entry
   marked unresolved rather than declaring success.

## Privacy and audience

An internal journal is not automatically safe to publish. Before widening the audience,
remove or replace:

- credentials, tokens, keys, and connection strings;
- customer names, account identifiers, and personal or health details;
- internal hostnames, URLs, IP addresses, and environment identifiers;
- security findings that are not yet disclosed;
- screenshots or logs that contain any of the above.

Use placeholders such as `<customer>`, `<internal-host>`, and `<redacted-token>`, and keep
the original detail in the trusted workspace rather than in the published document.
