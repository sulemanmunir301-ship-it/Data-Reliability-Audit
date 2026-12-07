# Results: do written business definitions improve AI answers?

Test design: `eval/protocol.md`. Questions and answer key: `eval/golden_set.md`. Every run, with the SQL the model wrote: `eval/run_log.txt`. Scored rows: `eval/results.csv`.

Model: Claude Sonnet 5.5 (claude.ai, incognito chats, thinking effort High, no web search, connectors, skills or tools). Runs recorded on 2026-12-07. One recorded attempt per question per arm.

## Limits first

- 30 questions, one grader, one model, one run each: these are counts, not statistical evidence.
- Many question wordings state their own rule (for example "completed (delivered)", "more than 46 days older than the most recent order"). Arm A therefore had little room to fail, and the test mostly measures the questions that use an undefined business word.
- The column name `customer_unique_id` probably hinted at the person key, so Arm A used it without being told.
- The business definitions and the answer key were written by the same person from the same data, so Arm B is partly tested on rules written to match the key.
- The test model is from the same family as the assistant that helped write the definitions and the key. A second vendor's model was not tested.
- The work was AI-assisted. The key answers come from the author's own runs on the real database.

## Result

| | Q1-10 (plain) | Q11-20 (needs a rule) | Q21-30 (traps and unanswerable) | Total |
|---|---|---|---|---|
| Arm A, schema only | 10 | 10 | 7 | **27 of 30** |
| Arm B, schema plus definitions | 10 | 10 | 10 | **30 of 30** |

Correct counts include the four correct refusals (Q27 to Q30). Both arms answered NOT ANSWERABLE, and nothing else, on all four.

## The three questions that differed

| Q | Question | Key | Arm A | Arm B | Cause in Arm A |
|---|---|---|---|---|---|
| 22 | What was our total revenue? | 13,221,498.11 | 13,591,643.70 | 13,221,498.11 | status rule: summed every order status |
| 24 | How many payment methods do customers actually use? | 4 | 5 | 4 | placeholder: counted `not_defined` |
| 26 | What is the average revenue per customer? | 141.62 | 142.44 | 141.62 | status rule: no delivered filter |

On the other 23 answerable questions both arms returned the key answer. Arm B applied the definitions as written in all three cases.

## Error causes

| Cause | Arm A | Arm B |
|---|---|---|
| status rule | 2 | 0 |
| placeholder | 1 | 0 |
| fan-out, person key, wrong table, date rule, denominator, invented data | 0 | 0 |

The payment fan-out trap never fired, because no question required joining payments to items.

## Against my predictions (written before any run)

- Arm A: predicted 28 of 30, actual 27.
- Arm B: predicted 30 of 30, actual 30.
- Biggest difference: predicted the definition of revenue (Q22 and Q26). Correct, and the payment placeholder (Q24) added a third.
- The AI's own forecast, recorded for comparison: Arm A 19 to 20, Arm B 26 to 28. It underestimated both arms.

## What this suggests, and what it does not

- Suggests: on this schema, definitions mattered where a question used an undefined business word ("revenue", "payment methods"), and made no difference where the question already carried the rule.
- Does not show: that definitions help in general, that the result holds for other models, or that a semantic layer such as MetricFlow would do the same. The test put definitions in the prompt and did not run MetricFlow.

## Deviations from the protocol (full list in the protocol file)

- Answer key correction: Q10 was keyed as 2251900.94, a typing error. Both arms and a re-run of the key SQL returned 2251909.54. The key was corrected on 2026-12-07 and both arms were re-scored. No other answer changed.
- Run dates: a first set of runs on 2026-12-03 was lost before it was recorded. All 60 runs were repeated on 2026-12-07 in new chats; only that set is recorded.
- Scoring: results were rounded to the cent (money) or to 2 decimals (percentages) before comparison.
