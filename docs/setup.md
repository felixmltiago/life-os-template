# Setup checklist

What the owner needs connected, in order. The assistant runs this check at the start of the quick start and whenever something fails: it looks at which tools it actually has in the session, then answers with a short table (connector · status · why · how to connect), essential ones first. It never pretends a missing connector worked and never asks for a password or token in the chat.

## Essential

| What | Why | How (Claude) | Check |
| --- | --- | --- | --- |
| GitHub account | The Life OS lives in a private repository | github.com | — |
| GitHub connected to Claude | Claude reads and writes the repository | claude.ai/connect-github | The assistant can clone and push the repository |
| Claude GitHub App with access to the Life OS repository | Without it, pushes are refused | Install from the same page (github.com/apps/claude). If it was installed on "selected repositories", add the new `life-os` repository there | A test push works |

A session's repositories are chosen when it starts. After creating the private copy, start a **new session with `life-os` selected** if the assistant can't attach it to the current one.

## Recommended (add after the first briefing)

| What | Why | How (Claude) |
| --- | --- | --- |
| Google Calendar | The briefing sees today's commitments; read-only is enough to start | claude.ai/customize/connectors |
| Gmail | Finds deadlines and bills, prepares drafts; never sends without OK | claude.ai/customize/connectors |
| Claude app on the phone | Read the briefing and react in one word on the go | App store |

Connectors are read when a session starts: after connecting one, start a new session.

## Optional (only when there is a need)

| What | When it is worth it |
| --- | --- |
| Google Drive | Documents and photos that never go into Git ([integrations](integrations.md#optional-connectors)) |
| Scheduled tasks for the briefing and the weekly review | After two weeks of useful manual briefings ([workflows](../workflows/README.md#activation)) |
| A chat bot on the phone with repository access | Team mode only ([the team](../agents/README.md)) |

## Never

Passwords, bank access, codes or tokens pasted into a chat or a file. Tokens live only in a platform's secrets store, scoped to the one repository.
