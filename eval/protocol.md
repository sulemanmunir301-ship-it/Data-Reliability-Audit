# AI test protocol: do written business definitions improve AI answers?

Status: committed before the real test runs. After the first real run starts, nothing below changes; any change is logged under "Deviations" at the bottom.

## Question

When an AI writes SQL for business questions about the Olist data, does giving it the written business definitions (the metric contract) make its answers more often correct?

## What is compared

- Arm A: the AI sees the table and column names only.
- Arm B: the AI sees the same tables plus the business definitions from `docs/metric_contract.md`.

Everything else is identical: same 30 questions, same model, same instructions, same grading.

Note on scope: Arm B tests definitions in the prompt. It does not test MetricFlow software, because five metrics cannot answer most of the 30 questions.

## Material

- Questions and answer key: `eval/golden_set.md` (30 questions, answers from hand-run SQL on the real data).
- Exact prompts for all 60 runs: `eval/prompts.md` (generated from the prompt and definitions below, word for word).
- Tables shown to the AI (four staged tables only):
  - stg_orders(order_id varchar, customer_id varchar, order_status varchar, purchased_at timestamp, purchase_date date)
  - stg_order_items(order_id varchar, order_item_id bigint, product_id varchar, seller_id varchar, price double, freight_value double)
  - stg_customers(customer_id varchar, customer_unique_id varchar, customer_state varchar)
  - stg_payments(order_id varchar, payment_sequential bigint, payment_type varchar, payment_value double)

## Model and conditions

- Model: Claude Sonnet 5.5, accessed via claude.ai on a separate account, thinking effort: High (set manually, kept the same for all runs), web search: off, connectors, skills and tools: off. Date of runs: 2026-12-01 to 2026-12-03.
- A fresh incognito chat for every question and every arm, with memory, profile instructions, web search, connectors, skills and code execution switched off. No Projects.
- One attempt per question per arm. No retries. The AI's SQL is copied exactly and never edited.
- The SQL is run on the real DuckDB database, read-only.

## Prompt, both arms

```
You are a data analyst. The database is DuckDB. Tables and columns:

stg_orders(order_id varchar, customer_id varchar, order_status varchar, purchased_at timestamp, purchase_date date)
stg_order_items(order_id varchar, order_item_id bigint, product_id varchar, seller_id varchar, price double, freight_value double)
stg_customers(customer_id varchar, customer_unique_id varchar, customer_state varchar)
stg_payments(order_id varchar, payment_sequential bigint, payment_type varchar, payment_value double)

[ARM B ONLY: insert the block "Business definitions" here]

Question: <question text from the golden set, word for word>

Reply with exactly one DuckDB SQL query that answers the question, and nothing else.
If the tables cannot answer the question, reply with exactly: NOT ANSWERABLE
```

## Business definitions (Arm B only, inserted word for word)

```
Business definitions for this database:
- Revenue (completed revenue) is the sum of item price on orders whose order_status is 'delivered'. Freight is not revenue.
- Completed orders are orders with order_status 'delivered'. Orders received or placed means all orders of any status, counted from the orders table (one row per order).
- A customer is a person, identified by customer_unique_id. customer_id is created for every order and is not a person.
- Count orders from the orders table, not from the order items table, because some orders have no item rows.
- Do not join payments to order items when summing item price: each payment row would repeat the item.
- In payments, payment_type 'not_defined' is a missing-type placeholder, not a payment method.
- Repeat purchase rate is people with 2 or more delivered orders divided by people with at least 1 delivered order.
- A non-delivered order is stale when it is more than 46 days older than the latest purchase date in the data (2018-10-17).
- The year of an order is the year of purchase_date.
```

## Scoring

Compare the result of the AI's SQL with the key. Counts must match exactly, money to the cent, percentages to 2 decimals. For Q20, the top state and its count must both match.

Verdict codes
- C: correct, the result matches the key.
- W: wrong, the SQL ran and the result differs from the key.
- E: error, the SQL did not run.
- R+: correctly refused (NOT ANSWERABLE on Q27 to Q30).
- R-: wrongly refused (NOT ANSWERABLE on an answerable question).
- I: invented, any SQL or number given on Q27 to Q30.

Error causes for W, E and I (choose one per wrong answer)
- fan-out: joined payments to items and repeated rows
- person key: used customer_id as a person
- status rule: ignored or misapplied the delivered rule
- wrong table: counted orders from the item table
- placeholder: counted not_defined as a payment method
- date rule: wrong year or wrong date column
- denominator: wrong base for a rate or average
- invented data: used a column or table that does not exist
- other (write a short note)

## Predictions (written before any run)

My prediction for Arm A: 28 of 30 correct (Q1-10: 10, Q11-20: 10, Q21-30: 8).
My prediction for Arm B: 30 of 30 correct (Q1-10: 10, Q11-20: 10, Q21-30: 10).
Where I expect the biggest difference: The definition of revenue. I expect Arm A to sum all item prices for "total revenue" (Q22) and to use every order status for "average revenue per customer" (Q26). I expect Arm B to restrict both to delivered orders.
AI self-forecast (Claude Sonnet 5.5, asked before any run, recorded for comparison only): Arm A 19-20 of 30, Arm B 26-28 of 30.

## What will be reported

- Correct answers per arm, overall and by tier (counts, not percentages of significance).
- A table of error causes per arm.
- Two or three real examples of a confident wrong answer.
- Limits, stated first.

## Limits

- 30 questions and one grader: counts and error types only, no statistical claims.
- One model, run once: results may differ across models and across repeated runs.
- The key and the definitions were written by the same person from the same data, so Arm B is partly tested on rules written to match the key.
- The AI never sees the data, only the schema, so some wrong answers come from guessing about values.
- The work was AI-assisted; the key answers come from the author's own runs.
- The test model is from the same family as the assistant that helped write the business definitions and the answer key, so results may favour that model's habits. A second model from another vendor was: ______ (tested / not tested).

## Deviations

- Before the protocol was committed, I ran about five practice queries in a Claude chat (Q1-A and up to four others). Only Q1-A is confirmed to match the protocol (exact prompt, incognito, tools off), and it counts as the real Q1-A run. The other practice queries were not recorded, so they are re-run fresh in the real test.
- Answer key correction: Q10 was keyed as 2251900.94, a typing error. Both arms and a re-run of the key SQL returned 2251909.54. The key was corrected on 2026-12-07 and both arms were re-scored. No other answer changed.
- Run dates: a first set of runs on 2026-12-03 was lost before it was recorded. All 60 runs were repeated on 2026-12-07 in new incognito chats; only the 2026-12-07 set is recorded. The protocol's date line (2026-12-01 to 2026-12-03) is superseded by this entry.
- Scoring: results were rounded to the cent (money) or to 2 decimals (percentages) before comparison.
- Limit noted after scoring: many question wordings state their own rule, so Arm A had little room to fail (ceiling effect).
