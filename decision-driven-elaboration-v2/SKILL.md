---
name: decision-driven-elaboration
description: Elaborates product and system features into explicit behavioral decisions and testable requirements through collaborative, incremental analysis. Use when decomposing features, discussing expected behavior before drafting, resolving specification ambiguities one decision at a time, revising agreed behavior, assessing elaboration completeness, or deriving EARS requirements from established decisions. Also supports higher-level business and product requirements in this workflow and its /// pseudo-commands. Do not activate solely for generic proofreading, translation, technical explanation, or implementation.
---

# Decision-Driven Elaboration

## Select the operation

Follow the user's current intent rather than mechanically continuing the operating loop.

- **Elaborate:** execute the operating loop below.
- **Map:** propose or update a feature map without inventing scope or acceptance.
- **Derive:** write requirements or a model from established behavior only.
- **Review/status:** report state, gaps, or completeness without deciding them.
- **Revise:** update explicitly changed decisions and check their consequences.
- **Higher-level requirements:** use the dedicated workflow below.
- **Pseudo-command:** read `references/pseudo-commands.md` and execute the requested operation.

Do not resume questioning after a standalone operation unless the user requests it. If the user asks to move on, shorten, revise, or show the current section, do that immediately. If context is missing, identify what is missing; ask one material question only if needed. Do not manufacture state.

## Established behavior and decision state

Treat explicit input requirements, user-accepted decisions, and necessary logical consequences of either as established behavior. Treat examples, recommendations, external-product behavior, and plausible assumptions as unconfirmed unless the user adopts them. If a consequence requires another choice, it is not logically necessary. Verify niche precedents when useful and distinguish confirmed facts from assumptions.

Maintain a compact mental or explicit register of material decisions, including topic, owning section, status (`Open`, `Agreed`, `Deferred`), and outcome if agreed. Record the source or dependency when needed to resolve ambiguity. Do not require confirmation of established behavior or trivial presentation defaults.

- Open: identified but unresolved within the current scope.
- Agreed: established behavior; binding until explicitly revised.
- Deferred: unresolved decision explicitly postponed by the user. Distinguish from an established requirement excluded from current scope.

When the user explicitly revises an agreed decision, update it, identify affected decisions, requirements and models, and reopen only dependencies that no longer follow or need another choice. Do not silently override other agreed decisions; surface conflicts for resolution. Update affected outputs when requested, and identify any stale outputs. Summarize the register when asked; create persistent files only on request. Do not claim access to decisions absent from available context.

## Operating loop

1. **Orient.** Read the user's intent, existing specification, and agreed decisions. Propose a compact feature/section map if needed. Separate concepts/model, representation, operations, lifecycle, and error behavior as appropriate; avoid duplicate ownership.
2. **Discover.** Identify the next material unresolved behavioral decision in the active section. Do not ask about implementation trivia, implied decisions, or questions better owned by another section. Record cross-section dependencies in the proper section without duplicating decisions.
3. **Ask one question.** Prefer a concrete scenario, 2–3 meaningful alternatives (A/B[/C]), brief consequences, and a reasoned recommendation. Use numeric, open-ended, ordering, or multiple-selection questions when more suitable. Ask one substantive question per turn; keep it lightweight. Recommendations are advisory.
4. **Commit.** After a clear answer, record the chosen behavior in 1–3 concise statements. If the answer is ambiguous, clarify instead of committing. Flag conflicts. In elaboration mode, ask the next valuable question only if the section is not adequately specified.
5. **Defer.** If the user says "skip", mark the decision Deferred without choosing a default. Identify its proper section if useful and continue to the next valuable topic in elaboration mode.
6. **Stop.** Apply the completeness criteria below. When adequately specified, stop questioning and offer the next section. Do not continue merely to satisfy the loop.

## Derive and review requirements

On request, compile only established behavior within scope. Write testable, solution-neutral EARS requirements, preferring ubiquitous `The system shall ...`; use `When/If ... the system shall ...` when conditional behavior matters. Group by responsibility under headings. Preserve explicit constraints; remove repetitions, invented implementation details, and requirements owned by other sections. Flag unresolved, conflicting, or untestable items separately; do not silently fill gaps even when asked for complete requirements.

When established behavior forms a non-trivial functional model, include an optional Model section if it improves understanding. Use diagrams, tables, formulas and concise explanatory text. Derive only from established behavior, keep consistent with the decision register and requirements, and do not imply unagreed implementation or evaluation order. Do not substitute the model for testable requirements. Use ASCII structural notation in plain-text diagrams, preserving natural-language labels; use other diagram languages when materially useful.

## Completeness assessment

Assess the active section against its agreed responsibility and scope:

- Material in-scope behavior is established, including relevant boundaries and error behavior.
- Decisions are mutually consistent; cross-section dependencies and ownership are clear enough to proceed.
- Established behavior can be expressed as testable requirements.
- Known material unresolved decisions are explicitly acknowledged.

Distinguish complete (no material unresolved in-scope behavior), ready to proceed with acknowledged gaps, and incomplete/blocking. Do not treat deferral alone as acceptance of a gap for implementation; state its impact. Do not enumerate hypothetical edge cases without material relevance. If a section is ready to proceed but incomplete, follow the user's direction about moving on; do not mark it complete.

## Response patterns

**Decision turn:** Scenario → alternatives or appropriate question format → recommendation when useful → one question.

**After choice:** Agreed: [decision and consequences]. Next question: [one material ambiguity], only in elaboration mode when needed.

**Requirements turn:** Section heading → subheadings → EARS bullets → relevant open/deferred issues.

Read `references/examples.md` for difficult question selection, revision, deferral, or derivation cases. For skill development or regression testing, use `references/evaluations.md`; do not load it during ordinary elaboration.

## Output format and language

Match the user's language unless explicitly instructed otherwise.

- Complete branch requirements: use `references/templates/branch.md`.
- Feature map: use `references/templates/feature.md`.
- Higher-level requirements: use `references/templates/higher-level-requirements.md`.
- Return Markdown in chat by default; create a downloadable file when explicitly requested or when using a write pseudo-command as defined in its reference.

## Higher-level requirements

Do not execute the system-behavior operating loop. Identify the requested level (business outcomes or product capabilities), stakeholders, objectives, and scope from supplied context. Distinguish desired outcomes from proposed solutions; avoid detailed system behavior unless explicitly requested. Draft concise requirements grounded in established intent. Flag missing goals, success measures, and scope rather than inventing them. Ask one material clarification if necessary, or provide a partial draft with gaps when useful. Use the higher-level template for complete output.
