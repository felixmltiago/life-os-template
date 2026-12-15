# Integrations

What to connect, in order: [setup checklist](setup.md). Beyond GitHub, none is required. The Life OS works with one assistant that can read and write the repository, and manual briefings.

## The assistant

| Option | Good for | Notes |
| --- | --- | --- |
| Claude Code (web, desktop or terminal) | Quick start, weekly review, Canon upkeep, scheduled tasks | Connect GitHub and open the private repository; it reads `CLAUDE.md` → `AGENTS.md` |
| Codex | Same as above | Reads `AGENTS.md`; roles in `.codex/agents/` |
| A chat bot with repository access on your phone | Daily briefings and capture on the go; the COO in team mode | Give it a **fine-grained GitHub token scoped to this one repository only** (contents: read and write), stored in the bot's secrets, never in a message or file |

Whatever you pick: one assistant writes at first. Add another only when the first one's loop works.

## Optional connectors

- **Calendar:** lets the briefing see today's commitments. Reading is fine; creating events needs the owner's OK.
- **Email:** for finding deadlines and preparing drafts. Never sends without the owner's OK.
- **Document storage (e.g. Google Drive):** for documents and photos that never go into Git. A simple structure: `00 Inbox`, then one folder per area (`Finances`, `Health`, `Home`, `Career`), and `Archive`. The weekly review can triage `00 Inbox`: summarise into the right record, file the original, list what needs a decision. Keep a link in [resources](../registry/resources.md), not a copy.

## Validation

After connecting anything, run one manual briefing and check: did it read what it should? Did it write only in its zone? Is the commit signed and small? Fix before scheduling.
