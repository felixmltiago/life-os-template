# Workflows

[Schedules](schedules.toml) lists each workflow, who runs it and its declared state. Every workflow can also run manually: just ask. Schedule a workflow only after it has been useful manually for a couple of weeks.

- **Daily briefing:** checks "Now", open loops and dates, sends a short summary and records the reaction ([daily-briefing](../.agents/skills/daily-briefing/SKILL.md)).
- **Daily close** (team mode): records what closed, what opened and any feedback.
- **Weekly review:** numbers, goals, portfolio and the feedback loop: one change to how the assistant works ([life-review](../.agents/skills/life-review/SKILL.md)).
- **System retrospective** (every two to four weeks): remove what nobody uses; anything new pays the toll first ([feedback loop](../docs/feedback-loop.md#the-loops)).

## Request routing

| Request or signal | Check | Result |
| --- | --- | --- |
| «Faz o meu briefing» | [Operations](../operations/index.md) and the [briefing log](../operations/briefing-log.md) | [Briefing](../templates/daily-briefing.md) |
| «Como vão os meus objetivos?» | [Goals](../goals/index.md) | Per goal: target, evidence, next step |
| «Revê a minha semana» | Goals, operations, [done-log](../operations/done-log.md), briefing log, feedback captures | [Weekly review](../templates/weekly-review.md) |
| «Fechei X» | The loop in operations | Loop leaves the table; row in the done-log |
| A reaction or comment about the assistant | — | Captured as feedback; reviewed weekly |
| A confirmed lasting change | Canon, goals and affected projects | A proposal or a direct update, propagated |

## Activation

Pick the platform, time zone, time, destination and permissions. Trial once manually. Configure only one schedule per workflow and check its next run on the platform. Change the state in the TOML file only after that check.

## Notifications

| Priority | Delivery |
| --- | --- |
| P0 · Critical | Immediately, if the authorised channel is available |
| P1 · Important | As soon as possible, outside quiet hours |
| P2 · Informative | Daily briefing |
| P3 · Improvement | Weekly review |
| P4 · Context | Silent log, if worth keeping |

State what happened, the impact, the proposed action, the decision needed and the preparation already done. Respect quiet hours ([preferences](../canon/preferences.md#assistant-cadence)). Use a stable ID per topic; alert again only when the impact, deadline or decision changes.

## Execution and failures

For interrupted work, or work that will change assistant, create a short record in [state/](../state/README.md) only when useful. Before repeating a run, check whether it already completed and what a partial attempt changed. Never mark as done what was only proposed.
