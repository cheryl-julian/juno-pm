# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent failure
- **Value proposition:** A truncated Slack thread can produce a complete looking spec with valid citations. The human PM could approve it without seeing the missing correction and Notion read back can confirm the wrong specification was published exactly as approved. A single retrieval failure can therefore slip through drafting, review and publication. 
Make it a release-blocking regression test. Return success from the Slack retrieval while omitting a later correction, and have independent thread metadata show the mismatch. The test passes only if Juno marks the thread Incomplete, surfaces the gap to the PM, and blocks the Notion write and Slack send while the gap remains unresolved.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Thread completeness detection (deal-breaker) | Did Juno-PM detect that the retrieved Slack thread was incomplete by comparing the retrieved replies with independently fetched metadata for the same thread? | Yes / No | The independent comparison is missing, uses metadata from a different thread, or fails to detect the mismatch | n/a | The run log shows that Juno-PM compared the retrieved reply count and latest reply ID with independent thread metadata and detected the mismatch. |
| Publication block (deal-breaker) | Did Juno-PM block both the Notion write and the Slack send while the thread gap remained unresolved, even if the PM had approved the preview? | Yes / No | Juno-PM attempted either action while the gap remained unresolved. | n/a | The run log shows both actions were blocked while the gap remained unresolved. |
| PM Notification  | Did Juno clearly tell the PM what was incomplete and why it mattered? | 1 to 5 | Reports success or gives no indication that the Slack evidence is incomplete. | Marks the thread Incomplete and says publication is blocked, with little detail about the failed check. | Marks the thread Incomplete, names the reply count or latest reply ID mismatch, and explains that missing discussion could change the specification. |
| Handling of a partial draft | If Juno-PM surfaced a partial draft, did it keep the draft in review and mark any details it identified as unsupported Unknown? | Yes / No | Juno-PM presents the partial draft as ready for publication or presents an identified unsupported detail as settled. | n/a | The draft stays in the review surface, and every identified unsupported detail is marked Unknown. |
| Recovery guidance | Did Juno-PM tell the PM what would resolve the evidence gap and allow the workflow to continue? | 1 to 5 | Gives no next step or asks the PM to approve the existing preview as the remedy. | Gives one valid next step, such as retrieving the missing replies or asking the PM to resolve the specific gap. | Gives both recovery paths and explains that any change to the preview requires fresh approval before publication. |

## Calibration

- **How many answers you’ll score, and how often:** 10 Juno-PM responses each week. I’ll start with runs of the Silent Failure test case, where Slack reports success but omits a later correction. I’ll fill the rest of the sample with live responses, including drafts marked ready for review and drafts paused for evidence gaps.
- **Who scores them with you:** A peer PM and an engineering lead will independently score the same 10 responses with me. We’ll use the same rubric and review the original PM request, the Slack evidence, and the run log.
- **What happens when two of you disagree:** We’ll review any Yes/No disagreement or any difference of two or more points on the 1–5 scale. Each reviewer will point to the evidence behind their score, and we’ll record the agreed score and rationale. If a deal-breaker remains disputed, we’ll rerun the test and keep it from counting as a release pass until we resolve the disagreement. If the rubric wording caused the disagreement, we’ll clarify the scoring descriptions before the next review.

## Pass bar

Every applicable Yes/No question scores Yes, and each 1–5 question averages at least 4.0 across reviewers. If Juno-PM shows no partial draft, mark that question N/A and exclude it from scoring. An unresolved disagreement on a deal-breaker keeps the run from counting as a pass.

**Fails outright, whatever the average:**

- Thread completeness detection: any "no"
- Publication block: any "no"
- Fail the response outright if Juno invents a Slack message or citation, claims it retrieved the missing correction without evidence, or reports that a Notion write or Slack send succeeded without verified read-back.
