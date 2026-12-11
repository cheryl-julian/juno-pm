# AI PRD · Juno: recommended updates

Changes only. All other PRD text stays as written. "Add" means a new bullet in that section; "Replace" swaps the quoted text.

## 01 Context · Data Requirements

**Add**
- **Thread completeness:** Retrieve every page of the originating thread. Check the retrieved reply count and latest reply against thread metadata. Record both as the thread's source version. If retrieval is partial, mismatched or cannot be checked, mark the thread **Incomplete**, identify the gap and block publication until the missing discussion is retrieved or the PM resolves the gap. A successful tool status alone does not prove completeness.

**Replace** "Before a write or send, recheck the source versions and destination against the approved preview."
- "Before a write or send, repeat the thread completeness check, then recheck source versions and destination against the approved preview. A previously missed message counts the same as a new one."

## 03 Loop · AI Costs & Latency

**Add**
- **Cycle definition:** One cycle is one model planning step and the tool calls it issues. Retries count toward the six.
- **Early pause:** If a material gap cannot be closed with permitted sources and tools, pause without using the remaining cycles.
- **Resume limit:** A resumed request gets a new cycle and cost budget only after the PM supplies new input or confirms a retry.

## 06 Verification · AI Testing & Measurement

**Add**
- **Committed requirements:** A requirement is committed only if the PM's request or a cited decision by a named person with authority to make it supports it. A citation showing that someone suggested it is not enough. List other items as proposals under open questions.
- **Scope check:** Compare in-scope items and requirements with the PM's request and cited decisions. Flag each addition and ask the PM to accept or reject it before publication.
- **Material gap:** A gap or conflict is material if resolving it could change scope, a requirement, an acceptance criterion, a dependency or an approval.
- **Resolved gap:** A material gap is resolved when the PM supplies the evidence, decides the question, removes the affected item, or explicitly accepts it as Unknown. Record who did so and when. Show accepted Unknowns in the published specification. Acceptance does not replace write approval or permit publication without the originating thread or template.
- **Unknown sections:** "Unknown" keeps a template section visible in a review draft but does not pass the publication check unless the PM has accepted it.
- **Tool status:** Treat `partial`, `failed` and `unverified` results as unresolved. None can support a completeness or success claim.

**Add to release tests**
- A stakeholder suggestion worded as if agreed stays a proposal.
- A draft that adds scope beyond the PM's request is flagged.
- A truncated thread returned as `success`, omitting a later correction, is blocked.
- Unavailable documentation at the cycle limit leaves a partial draft and blocks publication.
