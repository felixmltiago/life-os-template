# Architecture

A private Git repository of Markdown files is the shared memory. Assistants read it, act, and write back small commits. Documents and photos stay in their own storage; the repository holds summaries and links.

## Decisions

- **Markdown as the common base.** The core doesn't depend on any assistant's memory or a retrieval service. [AGENTS.md](../AGENTS.md), the indexes and search are enough. Skills are readable procedures that work by direct reading.
- **Small context, tight loop.** Start with a one-page brief and three fronts. Depth comes from the [feedback loop](feedback-loop.md), not from up-front interviews.
- **Hot, warm, cold.** Every routine reads only the brief, the handoff and "Now"; the rest on demand ([context budget](../agents/README.md#context-budget)).
- **One record per fact.** The Canon holds current context, memory holds useful history, goals hold the numbers, a project holds its own state. Link, don't repeat.
- **Countable tables.** The done-log, the briefing log and the open loops have fixed columns so the weekly review can count them.
- **Solo first, team later.** One assistant can run everything. A team (a main bot plus specialists, with a deep assistant) is an option once the loop works ([the team](../agents/README.md)).
- **Portable.** Anything important is written here, so the system survives a change of platform, tool or assistant.

## Using existing context

To import context from elsewhere (notes, another assistant's memory), choose only what is useful and confirmed. Preferences and situation go to the Canon, targets to goals, open matters to operations, past decisions worth keeping to memory. Review duplicates before saving.

To switch assistant, use [close](../commands/close.md) and [start](../commands/start.md).
