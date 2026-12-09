---
name: money-checkup
description: A quick money checkup across a family's household, businesses, rentals and kids in Stackyard. Use when the person asks how they're doing with money, for a money summary or checkup, where they stand this month, or what to work on next.
---

# Money checkup

Goal: in under a minute of reading, the person knows where they stand this month and the one or two things worth doing next.

## Steps

1. **Gather** (these only read):
   - `income_and_spending` for this month so far, and for last month.
   - `budget_status` for this month.
   - `upcoming` with `days: 14`.
   - `accounts_and_debts` for cash, debts and goals.
   - `financial_score` for the money habits score and its best next step.
   - `review_queue` with `limit` 1, only to read `waiting_total`.
2. **Report** in this order, short:
   - **This month so far:** income, spending, and the difference, next to last month at the same point if it's clear.
   - **Budget:** total spent of budgeted, and any categories over budget. If there's no budget, say so and offer to help set one up in Stackyard.
   - **Coming up:** bills and dates in the next two weeks, with the total.
   - **Cash and debts:** cash on hand, total debt, and progress toward goals.
   - **Score:** the money habits score and the step worth the most points.
   - **Books:** if transactions are waiting for review, say how many and offer the weekly cleanup.
3. **Next steps:** at most three, each tied to a number above.

## Rules

- Use only numbers from the tools; never estimate.
- The money habits score is Stackyard's own score, not a credit score. Say so if it comes up.
- Don't recommend specific investments, trades or financial products. For those, suggest a licensed advisor.
- Keep it encouraging and plain. No lecturing about spending.
