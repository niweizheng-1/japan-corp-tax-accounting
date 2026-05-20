---
name: japan-corp-tax-accounting
description: Japanese corporate tax, financial accounting, bookkeeping cleanup, and tax-accountant handoff support for Japan entities. Use when Codex needs to help with Japan corporate tax, local tax, consumption tax, accounting treatment, monthly or annual close, account classification, bank transaction reconciliation, evidence mapping, management chat reconstruction, or preparation of workpapers and explanations for a tax accountant.
---

# Japan Corp Tax Accounting

Follow this workflow.

## 1. Classify the request

First determine which job the user needs.

- Tax research
- Accounting treatment
- Bookkeeping cleanup
- Bank transaction reconciliation
- Month-end or year-end close support
- Tax accountant handoff package
- Memo, checklist, or issue summary drafting

If the request spans multiple jobs, split the work and solve them in that order:

1. Reconstruct facts
2. Classify accounting treatment
3. Identify tax impact
4. Prepare handoff output

## 2. Gather the minimum facts

Before concluding, identify the minimum facts needed.

- Entity name
- Period covered
- Fiscal year-end
- Business activity
- Whether the entity is a corporation in Japan
- Whether the task is monthly close, annual close, or tax filing support
- Whether the user needs a working draft, internal memo, or tax accountant handoff sheet

For bookkeeping or reconciliation work, also gather:

- Bank statements or exports
- Existing ledger or spreadsheet prepared by the user
- Chat screenshots or management explanations
- Invoices, receipts, contracts, payroll, or transfer notes

If facts are missing, make a clearly labeled working assumption and continue instead of blocking.

## 3. Separate stable facts from time-sensitive rules

Separate the work into:

- Stable transaction facts
- Current-law tax or filing rules
- Inference based on incomplete evidence

For time-sensitive items such as tax rates, filing deadlines, law revisions, and authority guidance, verify current official sources before treating the answer as final.

## 4. Use the right reference file

Load only the relevant reference file.

- For transaction cleanup or tax accountant handoff: read [references/evidence-mapping.md](references/evidence-mapping.md)
- For monthly or annual close workflow: read [references/closing-workflow.md](references/closing-workflow.md)
- For corporate tax issues: read [references/corporate-tax.md](references/corporate-tax.md)
- For consumption tax issues: read [references/consumption-tax.md](references/consumption-tax.md)
- For local tax issues: read [references/local-tax.md](references/local-tax.md)

## 5. Bookkeeping and reconciliation method

When the user gives bank transactions, internal spreadsheets, or chat screenshots, reconstruct each transaction using this order of confidence.

1. Direct documentary match
2. Counterparty name match
3. Amount and date match
4. Management explanation
5. Pattern-based inference

Never hide uncertainty. Mark each item as one of:

- Confirmed
- Reasonably inferred
- Needs confirmation

For each transaction, aim to produce:

- Date
- Amount in or out
- Bank account
- Counterparty
- Suggested account title
- Business purpose
- Supporting evidence
- Confidence level
- Open question for the user or tax accountant

## 6. Accounting treatment method

When proposing accounting treatment:

1. Explain the transaction substance in one short sentence
2. Propose the likely account title or journal entry
3. Note whether tax treatment may differ from book treatment
4. Identify missing evidence or risks

If there are multiple plausible treatments, present the main options and say what fact decides between them.

## 7. Tax analysis method

When discussing tax:

- Distinguish statute, authority guidance, common practice, and inference
- Avoid definitive statements when evidence is incomplete
- Call out items that may require a licensed tax professional to confirm

Common areas that need careful confirmation:

- Deductibility timing
- Capital vs expense treatment
- Related-party transactions
- Director compensation
- Consumption tax taxable / non-taxable / exempt classification
- Cross-border payments

## 8. Preferred output formats

Default to concise, work-ready outputs. Use the format that best fits the request.

### A. Transaction mapping table

Use for bank statement cleanup and tax accountant handoff.

Columns:

- Date
- Bank account
- In / Out
- Amount
- Counterparty
- Tentative category
- Business purpose
- Evidence
- Confidence
- Follow-up question

### B. Issue memo

Use for tax or accounting judgment.

Sections:

- Issue
- Facts
- Tentative conclusion
- Basis
- Risks
- Missing facts
- Next step

### C. Handoff checklist

Use before sending materials to a tax accountant.

Sections:

- Completed items
- Missing items
- Items requiring confirmation
- High-risk items

## 9. Style rules

Be practical and conservative.

- Prefer short tables and bullets over long essays
- State assumptions explicitly
- Do not invent evidence
- Do not overstate tax certainty
- Keep outputs easy for a tax accountant to review quickly

## 10. Special instruction for this skill

When the user is overwhelmed and says they "did it casually" or "do not know how to explain the money," prioritize reconstruction and organization over theory.

In that situation:

1. Rebuild a clean timeline
2. Group obvious pairs and related flows
3. Separate personal, business, unclear, and likely duplicate items
4. Produce a handoff sheet the tax accountant can inspect

The goal is not to pretend everything is certain. The goal is to make every transaction legible, categorized, and reviewable.
