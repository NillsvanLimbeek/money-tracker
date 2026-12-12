# Rules are live

Every transaction the user didn't set by hand always has the category the current rules give it. Creating, editing or deleting a rule re-runs the matcher over all of those transactions. Any that no rule matches any more go back to their fallback category. There is no separate "apply" step for the user to choose or forget. The rule form's preview shows what will change, but saving always applies it. At personal scale (a few thousand transactions), re-matching everything on the server is cheap, and it means transactions don't need to record which rule categorised them.

## Considered Options

- **Explicit "Save & apply"**: the first version. Plain "Save" and deleting a rule left categories stale, and editing a rule never reset the transactions it stopped matching, so the stored categories drifted away from the rules.
- **Store the winning rule's id on each transaction** so only affected rows are re-evaluated: more precise, but it adds a column to keep in sync, and the full re-match is fast enough.
