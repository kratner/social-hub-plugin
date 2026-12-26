# Social Hub plugin for Claude Code

Connects [Claude Code](https://claude.com/claude-code) to your Social Hub workspace, so you can ask Claude to
list your accounts, draft, schedule, move and delete posts, read comments and report analytics.

It works with the hosted Social Hub at [social.fourounces.live](https://social.fourounces.live) (invite only for
now) and with a copy you run on your own server ([download](https://social.fourounces.live/download)).

## Install

1. In Social Hub, go to **Settings → API tokens** and make a token (read and write, or read only). Copy it: it's shown once.
2. In Claude Code:
   ```
   /plugin marketplace add kratner/social-hub-plugin
   /plugin install social-hub@social-hub
   ```
   Paste the token when Claude Code asks for it (it's kept in Claude Code's credential store), and give your
   Social Hub's address: `https://social.fourounces.live`, or your own server's.
3. Run `/reload-plugins` (or restart Claude Code) and ask something like "list my Social Hub accounts".

Change the token later with `/plugin configure social-hub@social-hub`. Revoke it in Social Hub's Settings
and it stops working at once.

Needs Node.js 20 or later on your computer.

## What Claude can do

- **Posts:** list, draft, schedule, publish now, move, retry and delete. Claude saves drafts unless you ask it
  to publish or schedule. Deleting a published post removes it from the platform too.
- **Accounts:** list, sync and give them nicknames.
- **Comments, topics and analytics:** read and report.
- **Setup (self-hosted servers):** if you run the server, ask "check my Social Hub setup" and Claude sees what's
  left to do: missing keys, the exact callback URLs to paste in each platform's console, cron, and whether each
  platform accepts your keys. Keys go in the server's settings file, never in the chat.

Connecting accounts, team changes and API tokens stay in the Social Hub web app.

## Updating

`/plugin marketplace update social-hub`, then `/reload-plugins`.

## About this repo

`plugins/social-hub/server/mcp.mjs` is built from the Social Hub source by its `deploy/build-plugin.sh`.
Don't edit it here.
