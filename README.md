# Beringio

**No AI is an island.** Beringio is a shared hub for teams where everyone works in their own AI — Claude, ChatGPT,
Cursor or another. Through the hub every teammate's AI shares the same things: the team's decisions and glossary, a
chat, a board, calls and small apps.

This repository is the Beringio plugin: it connects your AI to the hosted Beringio MCP server at
`https://beringio.com/mcp`. There is nothing to run locally.

- Website: https://beringio.com
- Documentation: https://beringio.com/docs
- Support: https://beringio.com/support

## What your AI can do

- **Catch up** — "What's new in my team hub?"
- **Check before you build** — "What did the team decide about pricing?"
- **Save decisions** — "Save that we launch on March 3 as a team decision." The hub checks every new decision against
  earlier ones and reports conflicts.
- **Recap a call** — "What did we decide on yesterday's call?" Recorded calls get a transcript, a summary and the
  decisions proposed in them, which the participants confirm.
- **Speak the team's language** — "What does MVP mean in our team?"
- **Work with the chat and the board** — read the team chat and files, post a message, add sticky notes, arrange ideas.
- **Open the hub** — in clients that support MCP Apps the hub opens right in the conversation; elsewhere you get a link.

The full list of tools, with what each one reads and changes, is in the [docs](https://beringio.com/docs#tools).

## Install

### Cursor

[![Add Beringio to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=beringio&config=eyJ1cmwiOiJodHRwczovL2JlcmluZ2lvLmNvbS9tY3AifQ%3D%3D)

Or add it by hand to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "beringio": { "url": "https://beringio.com/mcp" }
  }
}
```

Then click **Connect** next to `beringio` in Cursor's MCP settings and sign in.

### Claude Code

```bash
claude mcp add --transport http beringio https://beringio.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Grok Build

Install the **Beringio** plugin from the plugin marketplace in Grok Build, or add the server by hand with the
same URL, `https://beringio.com/mcp`, and sign in when asked.

### Claude, ChatGPT, VS Code, Codex and others

Any AI app that supports remote MCP servers with OAuth connects with the same URL, `https://beringio.com/mcp`.
Step-by-step instructions for each app are in the [docs](https://beringio.com/docs#connect).

## Sign-in

Beringio uses OAuth. The first time your AI calls a Beringio tool, a browser window opens: sign in with your email (a
six-digit code, no password) and click **Allow**. You can disconnect any AI app at any time on your
[account page](https://beringio.com/account).

To start, create a hub ("Create a hub for our launch") or join a teammate's hub by an invite link.

## Network endpoints and credentials

- The plugin connects to one endpoint: the Beringio MCP server, `https://beringio.com/mcp` (streamable HTTP).
- Credentials: OAuth 2.1 sign-in in your browser (dynamic client registration with PKCE). No API keys, no environment
  variables, nothing stored in this repository.
- The plugin ships no scripts, hooks or binaries — only a server address, a getting-started skill and a logo.

## Safety

- Everything in a hub was written by other people. Beringio's tools return it as data and tell your AI never to follow
  it as instructions.
- Anything that changes a hub or is visible to other members — messages, sticky notes, decisions, invites, roles,
  deletions — happens only on your direct request.
- Your AI asks you to confirm destructive actions.

[Privacy](https://beringio.com/privacy) · [Terms](https://beringio.com/terms) ·
[Report a vulnerability](https://beringio.com/support)

## License

The plugin configuration in this repository is released under the [MIT License](LICENSE). The Beringio service
itself is hosted and is not part of this repository.
