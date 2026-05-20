# Evidence Mapping

Use this file when the task is to reconstruct transactions from bank statements, spreadsheets, screenshots, or fragmented explanations.

## Goal

Turn messy transaction history into a table a tax accountant can review quickly.

## Confidence labels

- `Confirmed`: backed by direct evidence such as invoice, receipt, contract, or explicit message
- `Reasonably inferred`: supported by counterparty, date, amount, and surrounding pattern
- `Needs confirmation`: no strong evidence yet

## Working table

| Date | Bank Account | In / Out | Amount | Counterparty | Tentative Category | Business Purpose | Evidence | Confidence | Follow-up |
|---|---|---:|---:|---|---|---|---|---|---|
| 2025-01-15 | MUFG Main | Out | 55,000 | ABC Design KK | Outsourcing expense | Website design fee | Transfer memo + chat screenshot | Reasonably inferred | Confirm invoice |

## Classification order

Review transactions in this order.

1. Payroll or director compensation
2. Rent, utilities, telecom, software
3. Sales receipts and customer refunds
4. Tax and social insurance payments
5. Reimbursements and temporary advances
6. Related-party or shareholder flows
7. Unknown or mixed-purpose items

## Matching rules

Use the strongest available support.

1. Exact documentary match
2. Same counterparty and plausible purpose
3. Amount and timing match a known event
4. Explanation from the user or manager
5. Repeating pattern across months

## Red-flag items

Flag these clearly instead of forcing a conclusion.

- Personal and business funds mixed together
- Same amount moving back and forth within a short period
- Cash withdrawals without receipts
- Transfers to officers, shareholders, or related parties
- Tax payments with unclear tax type
- Large one-off expenses with no invoice

## Output rule

For each unknown item, always attach one short next-step question such as:

- "Is this payment linked to invoice X?"
- "Was this director loan, reimbursement, or salary?"
- "Was consumption tax included?"

Do not leave unknown items without a next action.
