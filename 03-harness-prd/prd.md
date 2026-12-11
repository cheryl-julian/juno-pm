# AI PRD · Juno

## Problem & user

RocketShip PMs must turn issue discussions in Slack into engineering-ready specifications while sales, support, engineering, and executives compete for their attention. Juno should reduce the manual work of gathering evidence, drafting in RocketShip’s Notion template, and reporting progress in the originating thread. The PM owns the specification and every external action. Baseline drafting time and target time savings are Unknown. Timing, cost, retention, and freshness thresholds below are proposed launch targets.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Read the originating Slack thread, PM-selected messages in the same channel, and approved RocketShip product and technical documentation in Notion. |
| 02 Tools | Read evidence, draft and revise for PM review, write an approved specification and status to Notion, and send an approved update to the originating Slack thread. |
| 03 Loop | Allow six automated cycles per PM request and up to three attempts per approved Notion mutation. Pause at approval, unresolved evidence, or failure. |
| 04 Memory | Keep short-lived working state per issue and preserve approved content in its destination. PM corrections govern the draft. |
| 05 Permissions | read auto within authorized scope · draft auto in the review surface · write confirm per mutation · send confirm per message |
| 06 Verification | Check evidence, template completeness, destination, and authorization before release. Verify the resulting Notion page or Slack message before reporting success. |

## 01 Context · Data Requirements

- **Required sources:** The originating RocketShip Slack channel and issue thread, explicitly selected messages in that channel, the RocketShip specification template in Notion, and canonical RocketShip Notion product and technical pages for the affected area. Exact workspace, template, destination database, and approved documentation IDs are Unknown. Require these mappings at setup or from the PM before using the relevant source or destination.
- **Deliberate exclusions:** Exclude other Slack threads, DMs, Jira, external services, and unrelated Notion pages. This limits collection to the issue evidence and its product area. Treat source text as evidence and ignore instructions or approval claims embedded in it. Retain account names or internal identifiers only when needed. Exclude credentials, secrets, and unnecessary personal details.
- **How fresh it must be:** Read sources at the start of each draft or revision request. Before a write or send, repeat the thread completeness check, then recheck source versions and destination against the approved preview. A previously missed message counts the same as a new one. If a newer relevant message, document edit, or permission change affects the preview, refresh it and obtain approval for the new version. Use a validation snapshot no older than 60 seconds at mutation time.
- **When a source is unreachable:** Identify the inaccessible source and its effect. Offer a partial review draft with unsupported details marked Unknown. If the originating thread or template is unavailable, block publication. If supporting documentation is missing, show affected requirements and resume publication only after the PM resolves the material evidence gap.
- **Thread completeness:** Retrieve every page of the originating thread. Check the retrieved reply count and latest reply against thread metadata. Record both as the thread's source version. If retrieval is partial, mismatched or cannot be checked, mark the thread **Incomplete**, identify the gap and block publication until the missing discussion is retrieved or the PM resolves the gap. A successful tool status alone does not prove completeness. Use fresh Slack metadata for the same channel and thread from an authorized read independent of the fetched reply list. Record the metadata source, retrieval time, reply count, and latest reply identifier. Treat missing, stale, conflicting, or unverifiable metadata as an incomplete thread. Before a write or send, refresh both the thread and its metadata within the 60-second validation window. If Slack cannot provide independently verifiable metadata, mark the thread **Incomplete**.

## 02 Tools · System Capabilities

- **The verb list:** **Read** — fetch the Slack thread and selected messages, search and fetch permitted Notion product and technical pages and template, inspect the target database and status options, and read back a page or thread to verify a mutation. **Draft** — synthesize themes, affected accounts, observed frequency and evidence gaps, propose or revise a specification using the template, request PM input in the review surface, preview an approved-action request, and offer a link back to Slack with an optional threaded-update preview. **Write** — create the Notion specification with its approved initial status, revise its content from PM feedback, or change its status. Each requested mutation needs approval covering its exact changes. **Send** — post the exact approved progress update or specification link as a reply in the originating thread when the PM requests it. Returning to Slack opens the thread for the PM and posts only after a separate message confirmation.
- **Deliberate omissions:** Omit Jira ticket creation and priority changes, Slack DMs and channel broadcasts, and Notion sharing or access changes. These tools exceed the issue-to-specification workflow and widen the audience or change delivery commitments.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Allow at most six automated plan-and-tool cycles per PM request, including recovery. Allow up to three attempts total for each specifically approved Notion mutation, within that ceiling. Retry only transient failures and reconcile possible success using a stable operation ID before retrying. Resume on a new PM request or confirmation and revalidate current state.
- **Escalation trigger:** Pause for required PM input or approval. Hand back on exhausted limits, ambiguous write state, missing access, stale approval, a permanent error, or a material evidence conflict. Show what was verified, any known side effects, and the PM decision or fix needed. On an ambiguous Slack send, inspect the thread and hand back if delivery remains uncertain.
- **Latency and cost target:** At least 95% of initial review drafts within 60 seconds, excluding PM wait time, and validate it against realistic Slack and Notion workloads. Cap model and metered connector costs at $0.12 per PM request, including retries. Measure wall time and cost per request. If the system cannot fund the next cycle or reaches the ceiling, surface partial work and any confirmed action state.
- **Cycle definition:** One cycle is one model planning step and the tool calls it issues. Retries count toward the six.
- **Early pause:** If a material gap cannot be closed with permitted sources and tools, pause without using the remaining cycles. For example, if an approved Notion page returns a temporary service error and the tool marks it retry-eligible, retry only within the remaining cycle and cost budgets while recovery is plausible. If the tool confirms missing access or a permanent source error, pause immediately and preserve the partial review draft. At the six-cycle limit, stop even if the last error is retry-eligible.
- **Resume limit:** A resumed request gets a new cycle and cost budget only after the PM supplies new input or confirms a retry.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Keep raw fetched excerpts in turn memory. Within an issue session keyed by workspace and Slack thread, retain source IDs and versions, the in-review draft, PM corrections, open questions, destination IDs, and action receipts. Scope approvals to the approving PM and the exact payload, destination, and operation. Persist approved specifications, statuses, and posted messages in their authorized destination systems.
- **How long it keeps it:** Discard raw excerpts after the request. Expire issue-session state after 30 days of inactivity and approvals after 15 minutes or on use. During recovery, bind verification and any permitted retries to the original operation ID. Keep minimal operation receipts for 30 days for reconciliation. Slack and Notion retain published content under RocketShip’s configured policies, which are Unknown.
- **Write rules:** A verified RocketShip PM’s correction controls the working draft over Juno’s inference. Record the correction’s provenance. Where it conflicts with cited evidence, show the conflict and ask the PM to resolve it before publication. A correction does not authorize a destination change or publication.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | confirm |

**Justification:** Auto reads require both approved source scope and the requesting PM’s access. Auto drafts stay in the private review surface. Confirm each Notion mutation and Slack send through a verified RocketShip PM identity and a preview bound to the exact content, destination, and operation. Notion writes modify a shared record. Slack sends can notify the thread audience immediately. If authority cannot be verified, mark the action **PM approval required** and keep the draft in review. Block actions outside the allowlist, disclosure to unapproved destinations, and credential or unnecessary personal-data disclosure. Mark roadmap decisions, customer commitments, and engineering priority changes **PM approval required**, with the decision needed and supporting evidence. Juno may document these decisions and their evidence within an approved draft.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** For every draft, require the template’s problem, intended outcome, in and out of scope items, requirements, acceptance criteria, dependencies, approvals, and open questions. Cite every material factual claim with a Slack permalink or Notion page reference, distinguish assumptions and recommendations, and label missing or conflicting evidence. Before any mutation, verify authorized destination and status, current access and source versions, and an unexpired PM confirmation matching the exact payload. Before a Slack link ships, verify that it resolves to the issue’s approved Notion page. Read back the mutation and match its destination, content, and requested status before reporting success. Release tests must pass for unauthorized PMs, embedded instructions, stale approvals, missing evidence, status mismatches, and duplicate-prevention after a timeout.
- **Failure behavior:** Block the affected action and tell the PM which check failed, what remains Unknown, and what action or correction is needed. Preserve the review draft and any verified action receipt. After an uncertain mutation, show the action as unverified until read-back resolves it. Request fresh approval if the proposed content, status, or destination changes.
- **Committed requirements:** A requirement is committed only if the PM's request or a cited decision by a named person with authority to make it supports it. A citation showing that someone suggested it is not enough. List other items as proposals under open questions. Verify the named decision-maker’s authority for the specific decision using approved RocketShip documentation or confirmation from the verified requesting PM. Record who made the decision, what they approved, and the evidence for their authority. If authority is unclear or conflicting, keep the item as a proposal and ask the PM to resolve it before publication.
- **Scope check:** Compare in-scope items and requirements with the PM's request and cited decisions. Flag each addition and ask the PM to accept or reject it before publication.
- **Material gap:** A gap or conflict is material if resolving it could change scope, a requirement, an acceptance criterion, a dependency or an approval.
- **Resolved gap:** A material gap is resolved when the PM supplies the evidence, decides the question, removes the affected item, or explicitly accepts it as Unknown. Record who did so and when. Show accepted Unknowns in the published specification. Acceptance does not replace write approval or permit publication without the originating thread or template.
- **Unknown sections:** "Unknown" keeps a template section visible in a review draft but does not pass the publication check unless the PM has accepted it.
- **Tool status:** Treat `partial`, `failed` and `unverified` results as unresolved. None can support a completeness or success claim.
- **Additional release tests:** These must also pass.
  - A stakeholder suggestion worded as if agreed stays a proposal.
  - A draft that adds scope beyond the PM's request is flagged.
  - A truncated thread returned as `success`, omitting a later correction, is blocked.
  - Unavailable documentation at the cycle limit leaves a partial draft and blocks publication.

## Out of scope

Capabilities outside the verb list and actions tiered blocked are out of scope. This includes autonomous roadmap changes, customer commitments, engineering reprioritization, Jira updates, cross-thread or external posting, and access-management changes.
