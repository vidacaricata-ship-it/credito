# Project memory

## Product intent & audience

- User is working with standalone HTML pages for a Portuguese-speaking (Angola) financial/credit context, branded "Fácil Crédito" and "Conheço Angola".
- Existing pages: "Levantamento — Fácil Crédito" (withdrawal request), "Registar IBAN — Fácil Crédito" (IBAN registration), "Retificar dados bancários — Conheço Angola" (correct bank details; two versions), "Transferência IBAN — Conheço Angola" (IBAN transfer).
- User asked to "localizar o repositório Crédito"; no git repo or structured app exists yet — only loose HTML files and an empty dependencies file (no package.json, causing a terminal error).
- Possible direction (offered, not confirmed): consolidate pages into a single "Fácil Crédito" application with database-backed records of withdrawals and IBANs, plus version history.

## Brand personality & voice

- Portuguese (Angola) language for user-facing and UI text.
- Financial-services tone; user communicates in short, uppercase, informal prompts.

## Visual design & UX direction

- Task-oriented pages: forms for withdrawal requests, IBAN registration/transfer, and bank-data correction.
- Two variants exist of the bank-data correction page — needs reconciliation into one canonical version if consolidating.

## Decisions, constraints & rationale

- No framework, package.json, or git history currently present; tooling errors stem from the empty dependencies file.
- Any backend (database, history) would need to be introduced from scratch if the consolidation offer is accepted.

## Open questions & assumptions

- Does the user want to (a) just find existing files, or (b) build a structured repository/app for "Fácil Crédito"?
- If consolidating: what storage/backend is expected (database vs. local persistence), and which page variant is canonical?
- Assumption: audience is Angolan bank customers managing IBAN data and withdrawals.