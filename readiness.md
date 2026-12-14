# Client readiness and remediation

**Would you send this version to the client unchanged?**

Client readiness is the only pass/fail decision. A model can recommend acceptance. **Only a human reviewer can approve the current version for delivery.**

```mermaid
flowchart TD
    A[Evaluate the draft and classify errors] --> B{AI recommendation}
    B -->|Ready| C{Human reviewer approves this version?}
    C -->|Yes| D[Accept]
    B -->|Needs work| E[Polish, Revise or Redo]
    C -->|No| E
    E --> F[Correct the draft]
    F --> A
```

## Who decides?

- **AI recommends acceptance.** Hold the draft for human review, including when no errors were found. Pending review is a workflow status. There is no pass while approval is outstanding.
- **Human review.** Check the actual draft against the assignment and source material. Record the reviewer, version and decision. Approval records **Accept** in one step. If the reviewer disagrees, document the reason and select one remediation action.
- **Correction required.** A major error always takes the needs-work path. Reassess each revised draft. Approval of an earlier version never carries forward.
- **Human-only evaluation.** A human who directly reviews the draft can decide readiness without a second approval step.

## Outcomes

| Gate | Outcome | How to decide | Example |
| --- | --- | --- | --- |
| Pass | **Accept** | No change is necessary. Optional stylistic preferences do not block delivery. | The memo is sound. You would personally phrase the opening differently. |
| Fail | **Polish** | Correct presentation without changing meaning, reasoning or advice. | Fix a conspicuous typo in a heading. |
| Fail | **Revise** | Correct a specific substantive issue while retaining the independently sound work. | The memo accurately explains the holding but misstates dicta in one paragraph. |
| Fail | **Redo** | Reconstruct the analysis because the existing foundation cannot be relied on. | The memo relies throughout on a provision from the wrong agreement. |

## How to choose the scope of work

Identify what you can safely keep. If the answer needs both proofreading and a targeted change to the reasoning, choose **Revise** and include the proofreading in the instructions. Use **Redo** when the reviewer must start the analysis over, even if some wording can be reused.

[Severity](severity.md) describes the effect of an error. Remediation describes the work required to fix it. A major error automatically fails the client-readiness gate. It does not automatically require **Redo**. A single mistyped deadline can change the advice and require **Revise**, even if correcting it takes seconds.

A failed readiness gate alone does not establish a major error. Record the reason for withholding delivery and what must change. Reassess the corrected version before accepting it.

[See the Case 001 example](cases/001-renewal/evaluation.md#client-readiness) · [Back to the framework](README.md)
