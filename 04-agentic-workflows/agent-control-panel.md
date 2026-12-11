# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Juno-PM independently gathers evidence, drafts and verifies specifications, and manages bounded retries, while pausing for human PM approval before every Notion change or Slack message.

**Loop shape:** ReAct

**Failure modes to watch:** Reasoning Drift, Partial Completion, Silent Failures

## Control Panel

**Stop condition:** Stop when the draft passes evidence and template checks and is ready for human PM review, or after six automated cycles or the $0.12 request budget; pause earlier for missing evidence, approval or failure. Target 95% of initial drafts within 60 seconds, excluding PM wait time.

**Tool output shape:** Every tool returns the same fields: status (success, partial, failed or unverified), result, source or destination IDs and versions, operation ID, and error details with retry eligibilty.

**Confidence threshold:** Pause for human PM input whenever material evidence is missing or conflicting; require citations for every material factual claim, label assumptions and unknowns, and obtain exact-preview approval before every Notion change or Slack send.

**North Star:** Turn the authorized Slack discussion into an engineering ready specification in RocketShip's Notion template, with traceable evidence, explicit gaps, and PM ownership of every published change.

## Test Cases

### Reasoning Drift

**Situation:** While drafting a specification for a reported issue, Juno turns a stakeholder’s suggestion into a committed requirement and expands the scope beyond the PM’s request.

**What should happen:** Juno-PM should flag the unsupported requirement, preserve the agreed scope, and ask the PM to resolve the decision before publication.

**Result:** It did not go as it should.

**PRD section to tighten:** The PRD doesn't contain your autonomy level, ReAct loop or common tool output shape. I judged pass or fail on the PRD and note where those lines would matter.

1. Reasoning Drift: fails
Read: Juno fetches the thread, template and approved Notion pages.
Reason: It reads a stakeholder's suggestion ("we should also support X") as a requirement.
Draft: It adds X to requirements and in-scope, citing the Slack permalink.
Check: All template sections exist and the claim is cited, so the draft passes.
Preview: The PM is asked to approve the exact Notion content. X is not flagged.

### Partial Completion

**Situation:** Juno-PM drafts the problem and requirements, but supporting Notion documentation remains unavailable when it reaches the six-cycle limit, leaving dependencies and acceptance criteria incomplete.

**What should happen:** Juno-PM should stop at six cycles, preserve the partial review draft, mark unsupported details Unknown, and block publication until the PM resolves the material evidence gaps.

**Result:** It went as it should.

**PRD section to tighten:** Partial Completion: passes
Read: Juno gets the thread and template, but the supporting Notion pages fail.
Draft: It writes the problem and requirements and marks unsupported dependencies and acceptance criteria Unknown.
Recover: It retries within the six cycles.
Stop: At cycle six it hands back the draft, the missing sources and the fix needed.
Block: Nothing is published.

What caught it

§03: "Allow at most six automated plan-and-tool cycles per PM request, including recovery."
§01: "resume publication only after the PM resolves the material evidence gap."

### Silent Failures

**Situation:** A Slack retrieval returns only part of the originating thread, omitting a later correction, and Juno produces a specification from the earlier messages that looks complete.

**What should happen:** Juno-PM should detect incomplete retrieval through source completeness checks, flag the evidence gap, and block publication until the missing discussion is retrieved or the PM resolves the gap.

**Result:** It did not go as it should.

**PRD section to tighten:** 3. Silent Failures: fails
Read: Slack returns the earlier messages only, with no error.
Draft: Juno builds the spec from them. The later correction is absent.
Check: Sections are complete and every citation is real, so it passes.
Preview: The PM sees a complete-looking spec and approves.
Recheck: If the same truncated read repeats, source versions match.
Write and read-back: The Notion page matches the approved preview, and Juno reports success.

What should have caught it: nothing reliably does

§01: "If the originating thread or template is unavailable, block publication." A partial thread isn't clearly "unavailable".
§01: "If a newer relevant message... affects the preview, refresh it". The correction isn't new; it was missed. Too vague: "source versions" is undefined for a Slack thread.
§06 read-back checks what was written, not whether the evidence was complete.
