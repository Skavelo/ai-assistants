# Skavelo for AI assistants: MCP server, skills and Claude Code plugin

[![mcptry](https://mcptry.com/badge/com.skavelo/skavelo)](https://mcptry.com/servers/com.skavelo/skavelo)

[Skavelo](https://skavelo.com) is an AI guide for web products: it learns your app on its own, answers your users' questions inside it, and shows them the way on their own screen.

This repository connects your AI assistant to Skavelo and teaches it the common setup jobs.

- **The MCP server:** `https://api.skavelo.com/mcp`, with OAuth sign-in. The first time you use it, Skavelo opens in your browser so you can approve the connection.
- **Six skills:**

| Skill | What it does |
| --- | --- |
| `skavelo-setup` | Sets up Skavelo in a web app from the codebase: creates the agent, adds the app and docs, gets the test account through a link, adds the widget to the code, creates lookups, actions and offers, and starts learning |
| `skavelo-needs-attention` | Works through answers users rated not helpful, questions Skavelo couldn't answer and reported problems, and fixes each with a note, walkthrough or playbook |
| `skavelo-skills-from-openapi` | Turns an OpenAPI or Swagger spec into lookups and actions, created switched off |
| `skavelo-walkthroughs` | Writes and improves walkthroughs from the product map, and offers them at the right moment |
| `skavelo-playbooks` | Turns support macros and runbooks into troubleshooting playbooks |
| `skavelo-agent-review` | Reviews an agent's setup and suggests what to improve |

## Claude Code

```
/plugin marketplace add skavelo/ai-assistants
/plugin install skavelo@skavelo
```

Then run `/mcp`, choose **skavelo** and sign in. Ask "Set up Skavelo in this app", or something like "Review my Skavelo agent."

## Cursor

**The plugin, with the skills and the connection:** in Cursor, open **Customize**, choose **From GitHub Repository** and enter `https://github.com/Skavelo/ai-assistants`, then install **skavelo**.

**Just the connection:**

[![Add Skavelo to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=skavelo&config=eyJ1cmwiOiJodHRwczovL2FwaS5za2F2ZWxvLmNvbS9tY3AifQ%3D%3D)

Either way, open Cursor's MCP settings, click **Needs login** next to skavelo and approve the connection in Skavelo.

## VS Code

GitHub Copilot in VS Code reads this plugin as it is. Run **Chat: Install Plugin from Source** from the command palette and enter `https://github.com/Skavelo/ai-assistants`, then sign in to skavelo when VS Code asks.

## Gemini CLI

```
gemini extensions install https://github.com/Skavelo/ai-assistants
```

Then start Gemini CLI and run `/mcp auth skavelo` to sign in. Gemini CLI needs a Google Workspace or Google Cloud account; with a personal Google account, use Antigravity below.

## Antigravity

In the Antigravity CLI:

```
agy plugin install https://github.com/Skavelo/ai-assistants
```

In the Antigravity app or IDE, add Skavelo as an MCP server instead: put this in `~/.gemini/config/mcp_config.json`, then open Settings, Customizations, and click **Authenticate** next to skavelo.

```json
{
  "mcpServers": {
    "skavelo": { "serverUrl": "https://api.skavelo.com/mcp" }
  }
}
```

Antigravity shows a code after you approve the connection in Skavelo; paste it back into Antigravity to finish signing in.

## Codex

```
codex plugin marketplace add Skavelo/ai-assistants
codex plugin add skavelo@skavelo
codex mcp login skavelo
```

The plugin adds the skills and the connection. To connect without the skills, run `codex mcp add skavelo --url https://api.skavelo.com/mcp` instead of the first two commands. The Codex CLI, IDE extension and the ChatGPT desktop app share this setup.

## Windsurf (Devin Desktop)

In Cascade's MCP settings, choose **Open MCP config file** and add:

```json
{
  "mcpServers": {
    "skavelo": { "serverUrl": "https://api.skavelo.com/mcp" }
  }
}
```

Save, and Windsurf starts the sign-in.

## GitHub Copilot CLI

```
copilot plugin install Skavelo/ai-assistants
```

Then sign in when Copilot CLI asks, or run `/mcp auth skavelo`.

## Other assistants

Add `https://api.skavelo.com/mcp` as a remote MCP server; the [setup guide](https://help.skavelo.com/docs/developers/mcp-server) has the steps for Claude, ChatGPT, Cursor and VS Code. Assistants that support skills in the `SKILL.md` format can use each folder in `skills/` as it is; each folder's name matches its skill's name, as the format requires.

## What an assistant can and can't do

It acts as the person who connected it, with their role, and can be connected read only. It can't delete anything, skills it creates start switched off, and test accounts, the handoff email address, file uploads and the widget icon stay in the Skavelo dashboard. Everything it creates is labelled with its name in the dashboard.

## License

MIT
