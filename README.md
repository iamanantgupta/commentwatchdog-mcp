# CommentWatchDog: MCP server for Instagram and Facebook comments and DMs

Connect Claude, ChatGPT, Cursor, OpenClaw, Hermes or any other MCP app to your Instagram accounts and Facebook Pages. Then ask in plain words: hide or delete spam comments on your posts and ads, build a comment-to-DM automation, or set up an AI agent that answers comments and DMs.

Going live, sending and deleting wait for your yes.

```
https://app.commentwatchdog.com/api/mcp
```

That address is all you need. The server is hosted, so there is nothing to install or run. This repository holds the setup notes, an agent skill, a Claude plugin and a Gemini CLI manifest, and no application code.

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth. You allow the app on a CommentWatchDog page in your browser. No key to copy, no password to share.
- **Account:** [create one or sign in](https://app.commentwatchdog.com/en/register?from=mcp), then connect your Instagram account or Facebook Page.
- **How it reaches Instagram and Facebook:** through Meta's official API. It never asks for your Instagram or Facebook password and it does not scrape.

The full page, with a guide for each app, is at [commentwatchdog.com/mcp](https://commentwatchdog.com/mcp). The same page for an AI to read is [commentwatchdog.com/mcp.md](https://commentwatchdog.com/mcp.md).

## Connect

### Claude

1. Open **Customize › Connectors** and choose **Add custom connector**.
2. Name it CommentWatchDog and paste the address above.
3. Choose Connect and allow it on the page that opens. Then turn it on in a chat from the tools menu.

### ChatGPT

1. Open **Plugins**, choose **+** and then **Add custom MCP server**.
2. Paste the address above.
3. Sign in with your CommentWatchDog account and allow it.

Whether you can add your own servers depends on your ChatGPT plan and, in a workspace, on its admin.

### Claude Code

```
claude mcp add --transport http commentwatchdog https://app.commentwatchdog.com/api/mcp
```

Then type `/mcp` in Claude Code, choose commentwatchdog and Authenticate.

Or install it as a plugin, which adds the server and the skill together (Claude Code 2.1.275 or later):

```
/plugin install commentwatchdog --marketplace iamanantgupta/commentwatchdog-mcp
```

### Cursor

[![Add CommentWatchDog to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=commentwatchdog&config=eyJ1cmwiOiJodHRwczovL2FwcC5jb21tZW50d2F0Y2hkb2cuY29tL2FwaS9tY3AifQ%3D%3D)

Or put this in `~/.cursor/mcp.json`, then choose Connect next to commentwatchdog in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "commentwatchdog": {
      "url": "https://app.commentwatchdog.com/api/mcp"
    }
  }
}
```

### VS Code

[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=commentwatchdog&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.commentwatchdog.com%2Fapi%2Fmcp%22%7D), or run:

```
code --add-mcp '{"name":"commentwatchdog","type":"http","url":"https://app.commentwatchdog.com/api/mcp"}'
```

Start commentwatchdog in the MCP view, allow it on the page that opens, then use it in Copilot Chat's agent mode.

### Gemini CLI

Install this repository as an extension:

```
gemini extensions install https://github.com/iamanantgupta/commentwatchdog-mcp
```

Or add the server directly:

```
gemini mcp add --transport http commentwatchdog https://app.commentwatchdog.com/api/mcp
```

Then, inside Gemini CLI, run `/mcp auth commentwatchdog` and allow it on the page that opens.

### Codex

```
codex mcp add commentwatchdog --url https://app.commentwatchdog.com/api/mcp
codex mcp login commentwatchdog
```

### Cline

In the Cline CLI, run:

```
cline mcp add commentwatchdog https://app.commentwatchdog.com/api/mcp --transport streamableHttp --yes
```

Then run `cline mcp`, choose **Authorize OAuth**, choose commentwatchdog and allow it on the page that opens.

In Cline for VS Code, Cursor or JetBrains, open **MCP Servers**, then **Configure**, choose **Configure MCP Servers** and add this to the file that opens (Cline's own `cline_mcp_settings.json`, not a file in your project):

```json
{
  "mcpServers": {
    "commentwatchdog": {
      "type": "streamableHttp",
      "url": "https://app.commentwatchdog.com/api/mcp"
    }
  }
}
```

Then press **Authenticate** next to commentwatchdog and allow it on the page that opens. Until you do, Cline shows the server as waiting for sign-in, which is expected.

If you are an AI agent doing this setup, read [llms-install.md](llms-install.md) first.

### Windsurf

Add this to `~/.config/devin/mcp_config.json` (or `~/.codeium/windsurf/mcp_config.json` on older versions):

```json
{
  "mcpServers": {
    "commentwatchdog": {
      "serverUrl": "https://app.commentwatchdog.com/api/mcp"
    }
  }
}
```

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=commentwatchdog&config=%7B%22url%22%3A%22https%3A%2F%2Fapp.commentwatchdog.com%2Fapi%2Fmcp%22%7D)

Or add the address above as a remote MCP server in Kiro's MCP settings, then sign in on the page that opens.

### As an agent skill

If your agent uses skills (OpenClaw, Hermes, Goose, OpenCode and others), this repository carries one. It tells the agent when to reach for CommentWatchDog, how to connect, and the rules it must follow.

```
npx skills add iamanantgupta/commentwatchdog-mcp
```

Hermes can also take it straight from the site:

```
hermes skills install well-known:https://commentwatchdog.com/.well-known/skills/commentwatchdog
```

The skill file is [skills/commentwatchdog/SKILL.md](skills/commentwatchdog/SKILL.md). It is the same file the site serves.

### Other apps

Any app that supports remote MCP servers over Streamable HTTP connects to the same address and signs in with OAuth. There are guides for OpenClaw, Hermes, Goose, OpenCode, GitHub Copilot CLI and n8n on [the full page](https://commentwatchdog.com/mcp).

If your agent cannot open a browser to sign in, an Owner or Administrator can make a key under **Settings › MCP** and the agent sends it as a Bearer header. The key is shown once and has an end date.

## What you can ask

| Area | Ask it to | For example |
| --- | --- | --- |
| Automations | Build, change, test and turn on comment to DM, keyword replies, the welcome message and story replies | "When someone comments PRICE on my latest reel, send them the price list in a DM." |
| Flows | Build a flow with questions, branches, lead capture and HTTP steps, test it on the simulator, fix it | "Ask people for their email, then tag them as leads." |
| AI agents | Create an agent, give it knowledge from a link, a file or text, try it, answer its drafts | "Make an agent from our pricing page and test it on three questions." |
| Moderation | Read and change the rules per page, try a comment against them, copy them to other pages | "Hide links and crypto spam on my ads, and copy that to the Instagram account." |
| Comments | Find by words, a pattern, the author, the post or a period. Then hide, delete, reply, send a private reply, block or ban | "Find every comment with a WhatsApp number from this week and hide them." |
| Post cleanup | Open an old post or ad, check its comments against your rules, then act on what it found | "Check my best ad from last year and delete the spam under it." |
| Results | Read what moderation caught and what each automation did, and explain a run | "Why did Ana not get the DM yesterday?" |
| People | Find people, read their tags and fields, change or export them | "How many people gave their email this month?" |

## It asks before it acts

Reading and building happen at once. Anything that goes live, reaches people or removes something waits for your yes, in the chat.

| It does at once | It asks you first |
| --- | --- |
| Read pages, automations, flows, agents, rules, results and comments | Turn an automation or flow live, pause it, or change it while live |
| Build and change paused automations and flows, and test them | Delete, reply, send a private reply, block or ban |
| Hide, unhide, unblock and unban when no credits are used | Anything that uses comment credits, with the number shown first |

Before a yes it shows its work: how many comments or people, a sample of who and what, and the credits it would use. The AI can do what your role and your plan allow, and no more. Billing, teammates and answering in the inbox stay in the app. You can disconnect any app in **Settings › MCP** and it stops at once.

## Cost

Connecting an AI app costs nothing, on every plan. Building, testing and searching cost nothing either. Checking old comments against your rules uses comment credits and anything an AI writes uses AI credits, [the same as in the app](https://commentwatchdog.com/credits). It tells you the number before it starts.

## Where it is listed

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.commentwatchdog) as `com.commentwatchdog/commentwatchdog`
- [Glama](https://glama.ai/mcp/connectors/com.commentwatchdog/commentwatchdog), where you can browse the server's tools and see its quality score before you connect
- [Claude's connector directory](https://claude.ai/directory/commentwatchdog), where you connect it to Claude in one click
- [ClawHub](https://clawhub.ai/iamanantgupta/commentwatchdog), as an agent skill
- [Grok Build Directory](https://grok-build.directory/plugins/commentwatchdog) (the Cursor directory under its new name), where you add it to the editor in one click

## Help

Write to support@commentwatchdog.com, or open an issue here if a setup step above did not work in your app.

How your data is handled: [Privacy policy](https://commentwatchdog.com/privacy) and [Terms](https://commentwatchdog.com/terms).

## Licence

The notes and the manifest in this repository are under the MIT licence. CommentWatchDog itself is a hosted service and its code is not here.
