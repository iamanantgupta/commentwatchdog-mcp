# Installing CommentWatchDog, for an AI agent

You are setting up the CommentWatchDog MCP server for a person. Read this whole file first. It is short.

## What kind of server this is

- It is hosted. The address is `https://app.commentwatchdog.com/api/mcp`.
- The transport is Streamable HTTP.
- Sign-in is OAuth, in the person's browser.

So there is nothing to clone, build, install or run, and there is no API key to ask for. Do not clone this repository, do not run `npm install`, and do not create a `.env` file. The only job is to add one entry to the app's own MCP settings and let the person sign in.

## Cline

Add the server to **Cline's own MCP settings**, not to a file in the project folder. A `.mcp.json`, `mcp.json` or `.cursor/mcp.json` in the workspace belongs to another app; leave it alone.

### Cline CLI

Run this one command. It writes the entry to `~/.cline/data/settings/cline_mcp_settings.json` (or the file named by `CLINE_MCP_SETTINGS_PATH`):

```
cline mcp add commentwatchdog https://app.commentwatchdog.com/api/mcp --transport streamableHttp --yes
```

Then tell the person to run `cline mcp`, choose **Authorize OAuth**, choose **commentwatchdog**, and allow it on the page that opens in their browser. You cannot do this step for them.

### Cline in VS Code, Cursor or JetBrains

Add this entry under `mcpServers` in Cline's `cline_mcp_settings.json`, keeping every entry already there. It is the file that opens from **MCP Servers › Configure › Configure MCP Servers**:

```json
{
  "mcpServers": {
    "commentwatchdog": {
      "type": "streamableHttp",
      "url": "https://app.commentwatchdog.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `"type": "streamableHttp"` exactly. Without a type, Cline falls back to the older SSE transport and the server will not connect.

Then tell the person to open **MCP Servers**, find **commentwatchdog** and press **Authenticate**, and to allow it on the page that opens in their browser.

## How to tell it worked

- Before sign-in, the server shows as needing authorization. That is the expected state, not an error. Do not try to fix it by changing the transport, adding headers or inventing a key.
- After sign-in, the server lists its tools. Call `list_channels` to confirm. If it answers that nothing is connected yet, it also gives a link the person opens to connect their Instagram account or Facebook Page.

## What the person needs

- A CommentWatchDog account. If they have none, they can make one on the sign-in page itself, or at https://app.commentwatchdog.com/en/register?from=mcp.
- An Instagram professional account or a Facebook Page they manage, connected inside CommentWatchDog.

## If the agent has no browser

An Owner or Administrator can make a key under **Settings › MCP** in CommentWatchDog. Send it as a header instead of using OAuth:

```json
{
  "mcpServers": {
    "commentwatchdog": {
      "type": "streamableHttp",
      "url": "https://app.commentwatchdog.com/api/mcp",
      "headers": { "Authorization": "Bearer THE_KEY" }
    }
  }
}
```

Ask the person for the key. Never guess one.

## Other apps

The steps for Claude, ChatGPT, Claude Code, Cursor, VS Code, Gemini CLI, Codex and Windsurf are in [README.md](README.md).
