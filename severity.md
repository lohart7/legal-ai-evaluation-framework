# Error severity

**One major error automatically fails the client-readiness gate.** Preserve credit for correct work in the individual findings. Correct findings cannot offset a major error.

## Start with the assignment

Before rating an error, identify what the user needed the answer to accomplish. Quote the relevant instruction, point to the error and explain its effect on that task.

| Tier | Decision rule | Example |
| --- | --- | --- |
| **Major** | The model gets an essential part of the main task wrong in a way that makes the outcome defective. | The answer states the right renewal deadline but advises a step that could cause the tenant to miss it. |
| **Moderate** | The main result remains sound, but the response needs substantive correction or gets a non-material point wrong. | Asked to explain a case’s holding, the model states the holding correctly but mischaracterizes dicta in a supporting paragraph. |
| **Minor** | The issue is cosmetic, stylistic or otherwise inconsequential to the reasoning and result. | A heading contains a spelling error that leaves the meaning clear. |

Use the highest severity to cap the [quality score](readiness.md). A major error caps it at 2, a moderate error at 3 and a minor error requiring correction at 4. A 5 requires no corrections. Explain any lower score in terms of cumulative impact or the work needed. No fixed cumulative threshold has been set.

## Same mistake, different assignment

Suppose a fictional opinion holds that a notice arrived late. In dicta, the court questions whether email would have sufficed. A model correctly explains the late arrival but says the court endorsed email.

- **Summarize why the court ruled against the sender.** The explanation of the holding is sound. The inaccurate aside needs substantive correction. **Moderate.**
- **Explain what the court said about email and distinguish it from the holding.** The response reverses the very point the user asked about. **Major · automatic failure.**

The same test applies to typos. A misspelled heading can be minor. A mistyped deadline in an answer about when to act can be major.

## When the conclusion is correct

Ask whether the requested reasoning can still support the result. If the assignment requires a defensible analysis and the central rationale is wrong, a correct final answer can still leave the main task defective. If the error is confined to a side issue and the analysis holds without it, a moderate rating may fit.

## Record one finding per underlying error

In [Case 001](cases/001-renewal/evaluation.md), confusing dispatch with receipt affected four criteria. Record all four missed criteria and one major error. Explain the causal link in plain language.

> The answer advises waiting until June 30 because it treats handoff as sufficient. The amendment requires receipt by then. Following that advice could cost the tenant the renewal option.

[Return to the framework](README.md)
