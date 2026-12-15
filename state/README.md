# State of interrupted workflows

One `<workflow-id>-<period>.md` file per run that was left half-way or is about to change assistant. Delete it when the workflow is complete and the result is in the source records.

| Field | Content |
| --- | --- |
| Identification | Workflow ID and period or event |
| Status | Pending, running, blocked, partial or complete |
| Freshness | Git base, sources read, date of the last check |
| Result | What was delivered, effects already verified, local changes not yet published |
| Resumption | Blocker, owner, next action and condition for trying again |
