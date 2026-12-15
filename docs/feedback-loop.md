# The feedback loop

The heart of the Life OS. Deep context is optional; the loop is not. An assistant that knows little about you but learns every week beats one that knows everything and never adjusts.

## What counts as feedback

| Signal | Example | Where it goes |
| --- | --- | --- |
| Reaction to a briefing | «útil», «ruído», «demasiado», «faltou X», or silence | "Reaction" column of the [briefing log](../operations/briefing-log.md) |
| Something closed | «já paguei», «marquei», «está feito» | One row in the [done-log](../operations/done-log.md); the loop leaves the table |
| Correction | «isso já não é verdade», «mudei de ideias» | Capture of type `correction` → the source record is fixed ([canon-update](../.agents/skills/canon-update/SKILL.md)) |
| Feedback about the assistant | «estás a insistir demais», «isto ajudou», «mais curto» | Capture of type `feedback` → reviewed on Sunday |
| A reminder ignored | The same loop reminded three times without moving | Follow-up rule 3: close, pause or set a date ([operations](../operations/index.md#follow-up-rules)) |
| A topic always skipped | The same front never gets a reaction | Named once, lightly, in the weekly review |

Capture feedback in the owner's own words. «Demasiado» is more useful than «the user found the briefing excessive».

## The loops

1. **Daily, in seconds.** The briefing ends with an invitation to react in one word. The assistant records the reaction in the briefing log. If three briefings in a row get no reaction, ask one question: «O briefing está a servir-te? De 1 a 10.»
2. **In every conversation.** When something closes, write the done-log row at that moment. When the owner corrects something or reacts to how the assistant works, capture it ([inbox](../inbox/README.md)).
3. **Weekly, 15 minutes.** The [weekly review](../templates/weekly-review.md) reads the done-log, the briefing reactions and the feedback captures, then delivers:
   - three numbers: loops closed, deadlines missed, briefings rated useful out of those sent;
   - one thing to keep and one thing to drop;
   - **one** change to how the assistant works, proposed with evidence and applied only after the owner confirms it (it goes to the [operating manual](../canon/operating-manual.md#rules-confirmed-with-me) or the [preferences](../canon/preferences.md)).
4. **Every two to four weeks: system retrospective.** Is each part of the system earning its keep? Remove what nobody used (a routine, a section, a bot). Anything new pays the toll first: close a pending quick win.

## Measures

| Measure | Healthy direction |
| --- | --- |
| Loops closed per week | Up, or steady at a level the owner is happy with |
| Deadlines missed | Zero |
| Briefing hit rate (useful reactions ÷ briefings) | Up; below half for two weeks means the briefing needs redesigning, not more content |
| Corrections per week | Down over time: the context is getting more accurate |
| Open loops untouched for 14+ days | Few; each one is closed, paused or dated in the review |

## Rules for the assistant

- **Ask lightly.** At most one feedback question at a time, as one word or a 1–10 scale. Never a survey.
- **Don't overfit.** One reaction is a data point. Two consistent signals, or the owner stating a rule, justify proposing a change.
- **One change a week.** Several changes at once make it impossible to know what helped.
- **Write rules with evidence.** Each rule in the operating manual carries the date and the owner's words.
- **Delete as well as add.** If a rule stopped being true, propose removing it.
- **Assess yourself honestly.** The weekly self-assessment uses evidence and doesn't inflate.
- **Silence is a signal too.** If the owner stops reacting, the briefing is probably too long or too generic. Shorten first; ask second.
