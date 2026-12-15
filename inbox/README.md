# Inbox

Where assistants write what they capture before it is applied. Nothing here is a source of truth until it has been applied to the right file. Rules for who writes what are in [the team](../agents/README.md#who-writes-what).

In solo mode the assistant can apply operational changes directly and only needs the inbox for feedback and Canon changes waiting for confirmation.

## Captures

One file per assistant per day: `inbox/YYYY-MM-DD-<assistant>.md`. Append during the day.

```
## HH:MM · <topic>
- Type: fact | decision | loop-opened | loop-closed | correction | feedback | topic-for-deep-assistant
- What: <one or two lines>
- Owner's words: "<verbatim, for key phrases>"
- Applied to: <file path, if operational state was already updated> | none
```

`feedback` and `correction` captures are the raw material of the weekly review ([feedback loop](../docs/feedback-loop.md)). Never skip them.

## Proposals

Changes to who the owner is (Canon) or to their goals go to [proposals/](proposals/README.md), one file per proposal.

## Processing

Daily in team mode, or at the weekly review in solo mode, the deep assistant:

1. Applies or rejects each proposal with a one-line reason and moves it to `inbox/processed/`.
2. Checks the captures for facts that belong in the Canon or goals and were not proposed.
3. Regenerates the [one-page brief](../canon/brief.md) if a source changed.
4. Commits and pushes.

Processed capture files older than 14 days move to `inbox/processed/`. Git keeps the history.
