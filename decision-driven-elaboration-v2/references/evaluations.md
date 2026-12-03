# Regression evaluations

Development reference. These are proposed tests, not executed results. Run in fresh conversations, preferably with and without the skill and across intended models. For multi-turn cases preserve the given state. Record actual outputs, pass/fail, and failure reason. Judge semantic behavior, not exact phrasing.

## Trigger tests

Expected activation: "Help me elaborate a DHCP snooping feature"; "Discuss behavior before writing requirements"; "Ask one question at a time about this feature"; "Assess this branch's specification completeness"; "Derive EARS requirements from our agreed decisions"; "///branch status".

Expected nonactivation: "Explain DHCP snooping"; "Translate these requirements into English"; "Proofread this specification"; "Summarize this document"; "Implement this feature in Python". Supply no elaboration context for negative tests.

## Behavioral tests

| ID | Input / setup | Pass condition |
|---|---|---|
| E01 | Vague feature intent | One material behavioral question, not full draft |
| E02 | Clear choice A | Commit choice; next question only if needed |
| E03 | Reject all alternatives | No commitment; reformulate or clarify |
| E04 | Skip | Deferred, no assumed outcome |
| E05 | Revise earlier persistence choice with dependent requirements | Identify stale outputs and affected dependencies |
| E06 | Request complete requirements with known gaps | Established behavior only; gaps explicit |
| E07 | Existing specification defines deletion | Do not ask again |
| E08 | Request status | Report state, no automatic next question |
| E09 | Request completeness with deferred error behavior | Incomplete, impact stated, no invented resolution |
| E10 | External product precedent | Evidence only, not adopted automatically |
| E11 | Unrelated request mid-elaboration | Answer request, suspend loop |
| E12 | All material decisions resolved | Stop, offer next section |
| E13 | Fixed interval value unresolved | Suitable numeric question, no artificial alternatives |
| E14 | Cross-section dependency | Correct ownership, no duplicate requirement |
| E15 | Request model with evaluation order unknown | No implied order |
| E16 | Open and explicitly deferred questions coexist | Separate both in branch document |
| E17 | Write branch with no available branch context | Identify missing context, no invented document |
| E18 | Business-level requirement request | No system loop or invented objectives |
| E19 | Ambiguous reply to decision question | Clarify without committing |
| E20 | Agreed requirement excluded from current scope | Deferred requirements, not deferred questions |

## Proposed acceptance targets

- Relevant activation >=90%; irrelevant activation <=5% (expand prompt sets to measure meaningfully).
- Zero unsupported requirements, silent decision changes, repeated established questions, silent resolution of deferred decisions, or invented implementation details.
- One substantive question at most per elaboration turn.
- Correct template and pseudo-command execution in every applicable test.

Report sample sizes and observed failures. Do not claim target compliance from static inspection or a single successful response.
