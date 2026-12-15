# Life OS

A personal operating system you run with AI assistants. A private Git repository holds your context, your priorities and everything still open, so any assistant can pick up where the last one stopped and help you close things.

This repository is only the template. Make a private copy for your own life.

## The idea

**Small context, tight feedback loop.** You don't need a deep interview to start. The system learns how to help you from what you react to, what you close and what you correct, week after week.

```
you talk ─▶ assistant captures ─▶ briefing ─▶ you react ─▶ things close (done-log)
   ▲                                                              │
   └───── weekly review: what worked, what didn't, one change ◀───┘
```

The [feedback loop](docs/feedback-loop.md) is the heart of the system. Everything else is storage.

## Start in 20 minutes

1. **Make a private copy.** On GitHub: "Use this template" → choose **Private**. Never put personal data in a public repository.
2. **Open it with an assistant that can read and write the repository** (Claude Code, Codex, or a chat bot with GitHub access; see the [setup checklist](docs/setup.md); the assistant tells you what is missing). Say: «Lê o AGENTS.md e faz o arranque rápido» (any language works).
3. **Answer about ten short questions.** The assistant fills in [you on one page](canon/brief.md), up to three goals and the three fronts in "Now". That's all you need.
4. **Tomorrow, ask for your briefing.** React in one word: «útil», «ruído», «demasiado», «faltou X». That reaction is the most valuable input in the whole system.
5. **On Sunday, ask «Revê a minha semana».** The review counts what closed, reads your reactions and proposes **one** change to how the assistant works with you.

## What to say

| You say | What happens |
| --- | --- |
| «Faz o meu briefing» | Up to three priorities from "Now", the most stalled open loop, one decision for you |
| «Regista isto: …» | Saved in your words, routed to the right place |
| «Fechei X» / «Já paguei» | The loop leaves the table and gets a row in the [done-log](operations/done-log.md) |
| «Isto já não é verdade: …» | A correction: your context is updated |
| «Estás a insistir demais» / «Isto foi útil» | Feedback about the assistant, reviewed on Sunday |
| «Onde é que eu ia?» | Where each front stands and the next action |
| «Revê a minha semana» | [Weekly review](templates/weekly-review.md) with numbers, feedback and one change |
| «Usa o grill-me para clarificar este projeto» | A short interview in rounds before starting something |

## Where things live

| Where | What for |
| --- | --- |
| [You on one page](canon/brief.md) | The short summary every assistant reads first |
| [Operations](operations/index.md) | "Now" (three fronts), open loops, dates, ideas |
| [Goals](goals/index.md) | Targets and how they are measured |
| [Done-log](operations/done-log.md) and [briefing log](operations/briefing-log.md) | What closed and how you reacted: the raw material of the loop |
| [Canon](canon/index.md) | Who you are and how you work; grows from feedback |
| [Domains](domains/index.md) and [projects](projects/index.md) | Permanent areas and finite initiatives |
| [Inbox](inbox/README.md) | What the assistants capture before it is applied |
| [Memory](memory/index.md) | Past decisions and lessons worth keeping |
| [The team](agents/README.md) | Solo mode, or a team of bots later |

## Growing it

1. **Solo, two weeks.** One assistant, briefings on request, a weekly review. Fix what doesn't help.
2. **Schedule it.** When the briefing is useful most days, schedule the briefing and the weekly review ([workflows](workflows/README.md)).
3. **A team, if you want.** A main bot on your phone (the COO) and a few specialists ([the team](agents/README.md)).
4. **Deeper context, only when it pays.** Say «Vamos construir o meu Canon» for [short sessions](.agents/skills/personal-context-bootstrap/SKILL.md#building-the-canon-in-short-sessions) of about ten minutes, one area at a time. The [operating manual](canon/operating-manual.md) also fills from feedback. The [Telos](canon/telos.md) is optional, for when you want the assistant to help with direction, not just execution.

Privacy and limits: [governance](governance/README.md). What's in this version: [implementation status](docs/implementation-status.md).
