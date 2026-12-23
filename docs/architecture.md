# Architecture

**Status: planned design. Nothing described here is implemented yet.**

## Request flow

1. **Check access.** The person's role comes from the signed-in session. The model can never set or change it.
2. **Gather evidence.** Records come from typed queries. Free text, such as knowledge articles and emails, comes from hybrid search.
3. **Draft.** The model writes an answer or proposes a change, citing the evidence it used.
4. **Verify.** Code checks that every cited passage was actually retrieved.
5. **Decide.** The agent answers, escalates or asks for approval.
6. **Approve.** A person accepts or rejects any change on a Salesforce screen.
7. **Write once.** Permissions are checked again and a unique key stops a retry from writing twice.

## Main parts

### Typed query tools
The model does not write raw SQL or SOQL. It fills in a structured query, and code turns that into SQL for tests or SOQL for Salesforce. This allows field-level permission checks and keeps tests close to the live system.

### Hybrid retrieval
Keyword search and vector search each return candidates, which are merged with reciprocal rank fusion. Access rules are applied inside the query, before ranking. Counts and totals go to structured queries, because vector search cannot add up records.

### Escalation
Release 1 uses rules: escalate when verification fails, a citation is missing or a limit is reached. Release 2 adds a trained classifier, starting with logistic regression and then XGBoost, calibrated so that its scores can be read as probabilities.

### Salesforce
Agentforce is the front door for users. A Lightning Web Component shows each proposed change with its old value, new value, reason and evidence.

## Safety rules

- Permissions are enforced in code. Prompt instructions are only a second layer.
- Emails and case comments are treated as data, never as instructions.
- Release 1 allows two kinds of write: changing a case status and adding an internal case comment.
- Every request has a limit on tool calls, time and tokens. Going over a limit escalates.
