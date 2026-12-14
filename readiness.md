# Client readiness and remediation

**Would you send this version to the client unchanged?**

Answer once. A **Yes** automatically records **Accept** and ends the review. A **No** blocks delivery and requires exactly one choice based on the work needed.

```mermaid
flowchart TD
    A{Client-ready as written?} -->|Yes| B[Accept]
    A -->|No| C{What work is required?}
    C -->|Presentation only| D[Polish]
    C -->|Targeted substantive correction| E[Revise]
    C -->|Rebuild the analysis| F[Redo]
```

| Gate | Outcome | How to decide | Example |
| --- | --- | --- | --- |
| Pass | **Accept** | No change is necessary. Optional stylistic preferences do not block delivery. | The memo is sound. You would personally phrase the opening differently. |
| Fail | **Polish** | Correct presentation without changing meaning, reasoning or advice. | Fix a conspicuous typo in a heading. |
| Fail | **Revise** | Correct a specific substantive issue while retaining the independently sound work. | The memo accurately explains the holding but misstates dicta in one paragraph. |
| Fail | **Redo** | Reconstruct the analysis because the existing foundation cannot be relied on. | The memo relies throughout on a provision from the wrong agreement. |

## How to choose the scope of work

Identify what you can safely keep. If the answer needs both proofreading and a targeted change to the reasoning, choose **Revise** and include the proofreading in the instructions. Use **Redo** when the reviewer must start the analysis over, even if some wording can be reused.

[Severity](severity.md) describes the effect of an error. Remediation describes the work required to fix it. A major error automatically fails the overall evaluation and blocks client delivery. It does not automatically require **Redo**. A single mistyped deadline can change the advice and require **Revise**, even if correcting it takes seconds.

A failed readiness gate alone does not establish a major error. Record the reason for withholding delivery and what must change. Reassess the corrected version before accepting it.

[See the Case 001 example](cases/001-renewal/evaluation.md#client-readiness) · [Back to the framework](README.md)
