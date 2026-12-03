# Regression evaluations

Development reference.

These are proposed tests, not executed results. Run in fresh
conversations, preferably with and without the skill and across
intended models

For multi-turn cases preserve the given state. Record actual outputs,
pass/fail, and failure reason. Judge semantic behavior, not exact
phrasing.

## Trigger tests

Expected activation:
- "Help me elaborate a DHCP snooping feature";
- "Discuss behavior before writing requirements";
- "Ask one question at a time about this feature";
- "Assess this branch's specification completeness";
- "Derive EARS requirements from our agreed decisions";
- "///branch status".

Expected nonactivation:
- "Explain DHCP snooping";
- "Translate these requirements into English";
- "Proofread this specification";
- "Summarize this document";
- "Implement this feature in Python".

## Behavioral tests


### Intent detections


| Input / setup                      | Pass condition                                   |
|------------------------------------|--------------------------------------------------|
| Vague feature intent               | One material behavioral question, not full draft |
| External product precedent         | Evidence only, not adopted automatically         |
| Business-level requirement request | No system loop or invented objectives            |


### Elaboration

| Input / setup                        | Pass condition                                        |
|--------------------------------------|-------------------------------------------------------|
| Clear choice A                       | Commit choice; next question only if needed           |
| Reject all alternatives              | No commitment; reformulate or clarify                 |
| Skip decision                        | Skipped, no assumed outcome, no decision recorded     |
| Unrelated request mid-elaboration    | Answer request, suspend loop                          |
| All material decisions resolved      | Stop, offer next section                              |
| Fixed interval value unresolved      | Suitable numeric question, no artificial alternatives |
| Ambiguous reply to decision question | Clarify without committing                            |
| Cross-section dependency             | Correct ownership, no duplicate requirement           |


### Status

| Input / setup  | Pass condition                           |
|----------------|------------------------------------------|
| Request status | Report state, no automatic next question |

### Requirements generation

| Input / setup                                  | Pass condition                                |
|------------------------------------------------|-----------------------------------------------|
| Request complete requirements with known gaps  | Established behavior only; gaps explicit      |
| Agreed requirement excluded from current scope | Deferred requirements, not deferred questions |


### Completeness and assessment

| Input / setup                                                 | Pass condition                                    |
|---------------------------------------------------------------|---------------------------------------------------|
| Revise earlier persistence choice with dependent requirements | Identify stale outputs and affected dependencies  |
| Request completeness with deferred error behavior             | Incomplete, impact stated, no invented resolution |

### Artifact writing

| Input / setup                                 | Pass condition                                 |
|-----------------------------------------------|------------------------------------------------|
| Write branch with no available branch context | Identify missing context, no invented document |

## Proposed acceptance targets

- Relevant activation >=90%; irrelevant activation <=5% (expand prompt sets to measure meaningfully).
- Zero unsupported requirements, silent decision changes, repeated established questions, silent resolution of deferred decisions, or invented implementation details.
- One substantive question at most per elaboration turn.
- Correct template and pseudo-command execution in every applicable test.

Report sample sizes and observed failures. Do not claim target compliance from static inspection or a single successful response.
