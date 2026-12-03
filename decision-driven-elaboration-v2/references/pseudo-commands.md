# Pseudo-commands

Recognize commands starting with at least three slashes. Tolerate minor grammatical errors if intent is clear. Operate on the current feature or branch; if context is missing, identify it instead of inventing it. Commands do not change agreed decisions or automatically resume elaboration.

## ///help

Summarize available commands in a Command / Description table.

## ///feature status

Show a compact feature summary in chat:

```markdown
# <Feature>

STATUS: <accepted | unconfirmed>

| # | Branch | Description | Status |
|---|---|---|---|
| 1 | ... | ... | ... |
```

Feature status refers to map acceptance, not completion. Branch status: not-started, in-progress, or complete. Mention material gaps separately; do not equate ready to proceed with complete.

## ///write feature

Create a downloadable Markdown file using the feature template. If file creation is unavailable, return the Markdown in chat and state the limitation.

## ///branch status

Show the active branch, responsibility, agreed decisions, material open/deferred questions, and completeness status in a compact chat summary.

## ///write branch

Create a downloadable Markdown file using the branch template and available established behavior. Include known gaps. If file creation is unavailable, return Markdown in chat and state the limitation.

## ///upcoming questions

Briefly summarize questions likely to arise during elaboration. This is a rough preview, not a plan. Do not treat predicted questions as a fixed list or feel obligated to ask them later. Let actual questions emerge naturally.

## ///branch completeness

Apply the completeness criteria in SKILL.md. State the assessment, material gaps and their impacts, and whether the branch is ready to proceed. Do not resolve gaps or continue questioning automatically.
