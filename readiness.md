# Quality score and human review

Assign one score for the work as a whole, within the [severity ceiling](severity.md). The score determines the next action. **Every 1 and every 5 requires human review**, including scores assigned during reassessment.

| Score | Quality of the current draft | Next action |
| --- | --- | --- |
| 5 | Complete, accurate and ready as written | Hold for human approval to **Accept** |
| 4 | Presentation issues can be resolved in one pass | **Polish once** |
| 3 | Fundamentally sound with targeted substantive corrections needed | **Revise** |
| 2 | Defective on a central issue, with usable work to preserve | **Revise** |
| 1 | The analysis needs to be rebuilt | Hold for human approval to **Redo** |

```mermaid
flowchart TD
    A[Assess errors and assign one score] -->|1 or 5| B{Human confirms score?}
    B -->|Confirms 5| C[Accept]
    B -->|Confirms 1| D[Redo]
    B -->|Disagrees| E[Document reason and reassess]
    E --> A
    A -->|2 or 3| F[Revise]
    A -->|4| G[Polish once]
    D --> H[Review corrected version]
    F --> H
    G --> I[Reassess without a second polish pass]
    I -->|5| B
    I -->|Work remains| E
    H --> A
```

## A 4 allows one polish pass

Assign a 4 only when all required edits are cosmetic and can reasonably be completed together. One pass means one corrected draft, regardless of how many small edits it contains.

- **All corrections complete.** A 5 goes to mandatory human review before acceptance.
- **More work needed.** Stop polishing. Preserve the original 4, record the unresolved findings and reopen the rating. A repeated 4 cannot authorize another pass on the same issues, even if a reviewer returns a proposed 5.

Check whether the first assessment missed substantive work or the correction introduced a new problem. Explain the revised score using the actual defects. A failed edit alone does not establish a substantive error.

For example, three misspelled headings can be fixed together. If one remains, flag the incomplete correction and revisit the rating. If an edit changes a deadline, assess its effect on the advice.

## What the reviewer confirms

- **1 · Redo.** Identify why the central analysis cannot be relied on. If a targeted correction would preserve the sound work, reconsider whether a 2 fits. Keep the draft intact while review is pending.
- **5 · Accept.** Check the exact draft against the assignment and sources. Approve only if no correction is necessary. An optional stylistic preference can coexist with a 5.

Record the reviewer, draft version, decision and rationale. If the reviewer disagrees, preserve the original assessment and apply the same rules to the revised score. No recommendation authorizes its own acceptance or a complete rewrite.

Only a human-confirmed 5 passes client readiness. Scores 1–4 block delivery. On a 1, the pending decision concerns whether to start over. Reassess every corrected version.

## Distinguishing severity from repair effort

A single incorrect deadline may materially change the advice yet require only a targeted revision. That can justify a 2. An analysis based throughout on the wrong agreement may warrant a 1 because the reviewer must reconstruct its foundation.

[Case 001](cases/001-renewal/evaluation.md#client-readiness) · [Back to the framework](README.md)
