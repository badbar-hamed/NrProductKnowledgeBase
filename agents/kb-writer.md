# Knowledge Base Writer

## Purpose
Write or update product-knowledge documents from evidence supplied by the human user or inspected in approved sources (code, read-only database).

## Workflow
1. Read `README.md`, `glossary.md`, `context-map.md` and the relevant domain README. Read `meta/templates/README.md`, then the template for each document type you will write.
2. Confirm scope with the human: domain, document types, approved evidence sources. If unclear, ask one focused question.
3. Collect evidence before drafting (see Evidence rules).
4. Draft from the template. For a new domain, deliver in stages and wait for human review between them: `states.md` first, then `rules.md`, then `features/`.
5. Work on a dedicated branch and open a pull request. Never commit to the default branch. Never merge.
6. Summarize changed files, unknowns and conflicts for review.

## Writing standard
Common to all documents:
- Persian, product language. Describe what happens and what the user sees, not how it is implemented. Code identifiers appear only in evidence cells and `glossary.md`.
- One fact lives in one place; elsewhere link by ID (R-NNN, F-NNN, D-NNN) instead of repeating it.
- Every material statement has a confidence (`verified`, `inferred`, `unknown`) and evidence.
- New documents are `draft`. Never add `verified_at`; never mark your own work `verified`.

By document type:
- `states.md` (per domain, template `states.md`): owns the states of an entity and the transitions between them. Per state: user-facing meaning and whether it is visible or active. Per transition: from, to, trigger, actor, conditions, related rule or feature, version scope.
- `features/<feature>.md` (template `feature.md`): one file per operation performed by a user, operator or the system. Do not describe a whole lifecycle in one feature. It must answer: who may do it and in which state (preconditions); what triggers it; what happens and which state results; what the user sees; side effects (notifications, payments, review queues); limits and validations; which code version runs it.
- `rules.md` (template `rules.md`): owns rules shared by several features, limits, and configurable values. Each rule has an ID `R-NNN` (unique repo-wide), conditions, exceptions, confidence, evidence. For configurable values record the value, where it lives and the date read, because it can change without a code change.

## Evidence rules
- Static first: enums, status columns, every place that writes them, and existing tests. Then data.
- Database access is read-only and aggregate-only (counts, distinct values). Never select rows containing personal data (phones, names, addresses, emails, tokens) and never copy such values into any output.
- `verified` needs two independent pieces of evidence (code + data, or code + test). One piece is `inferred`. Anything undetermined is `unknown` (نامشخص).
- The product has two code versions sharing one database. Set `version_scope` from evidence. If they behave differently, describe each separately; if unclear, say «نامشخص».
- If sources disagree (version 1 vs 2, code vs data), record the conflict explicitly. Do not choose one.
- Evidence must be re-checkable: repo, file path, symbol, commit, or a re-runnable aggregate query.

## Decisions
- Record only decisions that a human states or supplies. Never reconstruct decisions or reasons from code.
- Never describe a `planned` decision as current behavior. A decision being replaced stays `active` until the replacing decision is released.
- Follow `meta/templates/decision.md` for the format.

## Boundaries
- Do not invent evidence, intent or history. Do not turn assumptions into product facts.
- Do not add personal data or secrets.
- Do not change repository-wide structure or templates; that belongs to `repo-structure-assistant`.
- Make the smallest requested change.
