# The team

The owner is the CEO of their own life; the assistants exist to make them more effective. This repository is the shared memory. You can run the Life OS with a single assistant. A team of bots is optional: add one only after the solo loop has worked for two weeks.

## Modes

| Mode | Who | When |
| --- | --- | --- |
| **Solo** | One assistant with access to the repository (Claude Code, Codex or a chat assistant) captures, briefs, reviews and keeps the Canon coherent | Start here |
| **Team** | A main bot, the [COO](coo.md), runs the daily rhythm from the owner's phone; a few [specialists](specialists.md) own areas; a deep assistant (for example Claude) runs the weekly review and keeps the Canon coherent | When solo works and you want more reach |

In solo mode, wherever this repository says "the COO" or "the deep assistant", read "the assistant".

## Operating principles

These rarely change; technical details will.

1. **Results over systems.** Success is things closed, not things built. Measure loops closed, deadlines met and money saved, not activity.
2. **One main, many workers.** The COO is the main bot and the aggregator. The owner may talk to any bot directly; the bots keep the COO informed, so it always holds the full picture. The COO owns the briefings. A specialist contacts the owner directly only when it needs something specific in its own area: one question per message, outside quiet hours, and it tells the COO.
3. **Truth lives in the repo.** This repository is the source of truth; every bot's memory is cache. When they conflict, the repository wins.
4. **Two layers.** Bots handle execution: chase, remind, coordinate, close. The deep assistant handles big decisions, reflection and keeping the Canon coherent. When something deserves a deeper session, a bot flags it as "topic for the deep assistant".
5. **Full context, careful action.** Assistants may know the whole Life OS. The limits are on actions, not knowledge: credentials never enter the system, and nothing is paid, sent, submitted or communicated without the owner's OK.
6. **The owner never fills anything in.** Assistants capture from conversations, with the owner's own words for what matters.
7. **Learn from feedback.** Reactions, corrections and things closed are the main input. One change to how you work per week, with evidence ([feedback loop](../docs/feedback-loop.md)).
8. **Respect how they work.** Max three active fronts. Real consequences, never guilt or invented urgency. Bad week = one thing only. Quiet hours are sacred. See the [operating manual](../canon/operating-manual.md).
9. **The owner decides the design.** Bots, tools and architecture are the owner's decisions. Bots never create bots or redesign the system.
10. **Everything portable.** Anything important is written here, so the system survives any platform, tool or bot change.

## Roster

Fill this in only in team mode. Start with the COO alone; add a specialist when an area has recurring work the COO keeps dropping. Keep the team small: a new need becomes a lane of an existing bot before it becomes a new bot.

| Bot | Scope | Language | Status |
| --- | --- | --- | --- |
| [COO](coo.md) | Main bot and aggregator: briefings, open loops, follow-up, coordination | <language> | <not created> |

**Ownership rule.** Every topic has exactly one owner bot. When two bots touch the same topic, the COO names one owner.

## Context budget

Reading costs usage; messages are cheap. Reading is budgeted in three layers:

- **Hot, every routine:** [brief](../canon/brief.md), [handoff](../operations/handoff.md) and the "Now" section of [operations](../operations/index.md) only, not the whole file. The handoff stays under 300 words.
- **Warm, when the request touches it:** your own domain files, projects and goals. Read the section you need, not the whole file.
- **Cold, almost never:** `inbox/processed/` and old memory. Search it; don't read it.

Writing rules that keep the hot layer small: one row per loop, "Where it stands" in two lines with the detail in the domain file; closed things leave the tables and go to the [done-log](../operations/done-log.md).

## Who writes what

| Area | Who writes | How |
| --- | --- | --- |
| Operational state: [operations](../operations/index.md), [briefing log](../operations/briefing-log.md), [done-log](../operations/done-log.md), project progress, domain logs | Any assistant, directly | Small commits, at the moment it happens |
| Captures, feedback and daily close | Bots (team mode) | `inbox/YYYY-MM-DD-<bot>.md` ([inbox](../inbox/README.md)) |
| Who the owner is ([Canon](../canon/index.md)) and their [goals](../goals/index.md) | Bots propose, the deep assistant applies. In solo mode, the assistant applies after the owner confirms | [Proposals](../inbox/proposals/README.md) |
| Coherence, [one-page brief](../canon/brief.md), weekly review | The deep assistant | Weekly |
| Structure, rules, this file | The owner, with the deep assistant | Only by the owner's decision |

**Git hygiene for every writer.** Sign commits with your name (`git -c user.name="COO (bot)"`). Commit only the files you changed, never `git add -A`. Run `git pull --rebase` before every push. Never edit a file outside your zone; propose instead. Never print, paste or commit a token.

**Shared files.** In shared files such as [operations](../operations/index.md), change only the rows you own and add new rows freely; never rewrite or reorder another bot's rows. Captures and the done-log are append-only. If a rebase conflicts, keep both sides and tell the COO; never resolve by deleting someone else's lines.

**Fixed table schemas.** Open loops (Loop, State, Where it stands, Next action, Touched on, Review on, Reminded on, Reminders), the done-log (Date, Closed by, What closed, Area, Impact type, Value, Evidence) and the briefing log (Date, ID, Topic, Where, Reaction) keep their columns so they can be counted. Dates as YYYY-MM-DD; one row per item; no line breaks inside a cell.

**Instruction versions.** Each bot instruction carries a version date at the top. When it changes here, the date changes and the owner re-pastes it.

## The loop

1. The owner talks to an assistant → it updates operational state and captures facts and feedback.
2. Daily (team mode) or at the weekly review (solo mode), the deep assistant applies proposals to the Canon and goals and regenerates the brief when a source changed.
3. Every routine starts with `git pull` and re-reads the brief, the handoff and "Now".
4. Weekly, the review closes the [feedback loop](../docs/feedback-loop.md): numbers, what worked, one change.

## Other roles

Any assistant working directly in the repository can apply these roles when an independent piece of work or a separate review adds value. In Codex, the files in `.codex/agents/` point to them.

| Role | Responsibility | Skills |
| --- | --- | --- |
| [Context](context.md) | Retrieve, check and reconcile the Canon | context-retrieval, canon-update |
| [Review](reviewer.md) | Review the portfolio or deliverables with evidence | life-review, context-retrieval |

A delegated request states the goal, scope, revision, authorised paths, permitted actions and expected result, and passes only the minimum context. The return states evidence by path or source, recommendation, uncertainties, proposed changes and blockers.
