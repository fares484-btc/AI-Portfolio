# Illustrative walkthrough — supervised AI work

This is a synthetic, non-executable example explaining intended system roles. It is not a recording of a live run, a performance benchmark, or evidence of a completed production integration.

**Scenario:** A user requests a summary of a fictional supplier quotation, without sending a message or changing any external system.

1. **VARKON** represents the user's request and the human control surface.
2. **FED** evaluates whether the proposed read-only work is within the permitted scope and identifies any required approvals.
3. **MemoryOS** supplies relevant, approved context, where available, with provenance.
4. **NexAura** coordinates the permitted work, returning a result and associated evidence.
5. **ProofGate** evaluates the evidence against the applicable requirements; missing evidence must not be treated as proof of success.
6. **VARKON** presents the result and any unresolved findings to the user.

If the user subsequently requests an external action, the action is not implied by the earlier read-only request. Its authorization must be evaluated separately.

## Example output (fictional)

| Field | Example |
| --- | --- |
| Request | Summarize fictional quotation |
| External mutation | None |
| Result | Summary prepared for review |
| Evidence | Example only; no real execution evidence |
| Assurance | Not evaluated — illustrative walkthrough |

The example intentionally does not include real customer information, provider credentials, actual transactions, executable integrations or invented test results.

[Back to portfolio](../README.md)
