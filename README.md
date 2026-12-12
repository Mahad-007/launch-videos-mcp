<p align="center">
  <img src=".claude-plugin/icon.png" width="96" height="96" alt="Launch Videos logo">
</p>

<h1 align="center">Launch Videos: plugin and MCP server</h1>

<p align="center">
  Direct a launch video for your software product from its website, inside Claude, Claude Code, ChatGPT, Cursor, VS Code, Gemini CLI or any MCP client.
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=app.launchvideos"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP_Registry-app.launchvideos%2Flaunch--videos-0B0D12"></a>
  <img alt="Transport" src="https://img.shields.io/badge/transport-streamable_HTTP-FFD23F">
  <img alt="Auth" src="https://img.shields.io/badge/auth-none-2ea44f">
  <a href="https://mcptry.com/servers/app.launchvideos/launch-videos"><img alt="mcptry" src="https://mcptry.com/badge/app.launchvideos/launch-videos"></a>
  <a href="https://mcpservers.org/servers/mahad-007/launch-videos-mcp"><img alt="Listed on mcpservers.org" src="https://mcpservers.org/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-M[Launch Videos](https://launchvideos.app) makes product launch videos from a product's real website. This plugin makes Claude the director of yours. Give it your product's URL and it writes a **launch film brief** in about 15 seconds: the one sentence the film serves, a music brief with the tempo and where the drop lands, the visual direction, a timed shot plan with the exact words on screen, a sound plan, a pilot passage to build first, build rules and checks for a coding agent, and a prompt per shot for AI video tools. In Claude Code you can then ask Claude to build the film from the brief. No account, no API key.

**In Claude** (claude.ai and the desktop app), the brief shows as a card with a copy button while it is being written. **In Claude Code**, the plugin also adds three director skills: `product-launch-video` (script, storyboard, then the brief), `product-hunt-launch-video` (video, gallery and upload checklist for a Product Hunt day) and `feature-announcement-video` (a 20 to 30 second feature video and its post).

## What you can ask

- "Write a launch video brief for https://my-product.com"
- "Write a vertical brief for Reels announcing our new calendar view, aimed at busy freelancers."
- "Write a 45-second script and storyboard for my product launch video."
- "Plan my Product Hunt launch video and gallery."
- "Show me some examples of product launch videos."

## Tools (Claude endpoint, `https://launchvideos.app/mcp/claude`)

| Tool | What it does | Read-only |
| --- | --- | --- |
| `create_launch_brief` | Reads a public product website and writes the launch film brief. Options: `format` (`landscape` 16:9 or `vertical` 9:16), `launch_type` (`product` or `feature`, with `feature` describing it) and `notes` (audience, tone, length, what to lead with). The same request again returns the same brief. | no |
| `get_launch_brief` | Fetches a brief that was still being written. | yes |
| `show_launch_brief` | Shows a brief as a card (an [MCP App](https://modelcontextprotocol.io/docs/extensions/apps)) in clients that support it. | yes |
| `list_example_launch_films` | A gallery of finished launch films made for real products, with video links. | yes |

## What it runs and what it sends

- **No local code.** The plugin is three skills (Markdown) and one remote MCP server, `https://launchvideos.app/mcp/claude` (streamable HTTP, no authentication). Nothing is installed or run on your machine, and no hooks or commands are added.
- **Sent to the server:** only the tool arguments above: the website address, format, kind of launch and the direction you give. Never your conversation, memory or files.
- **What the server does:** reads the public pages of that website, writes the brief with Claude through Anthropic's API, and keeps the brief at its own unlisted link on launchvideos.app so you can open it later. Links back to launchvideos.app carry `utm_source=claude-plugin`.
- **Building the film in Claude Code** is optional and happens only when you ask: Claude follows the brief's build rules in your project (HTML, Playwright and ffmpeg) and asks before installing anything.

The general endpoint for other clients, `https://launchvideos.app/mcp`, has the same brief tools.

**Using Claude?** [Launch Videos in the Claude directory](https://claude.ai/directory/launch-videos). **Using ChatGPT?** [Install the Launch Videos plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b17c87725808191be656777da845eb5) from its directory.

 launchvideos.app.

## Install

The server is remote (streamable HTTP) and needs no authentication.

<details open>
<summary><b>Claude (claude.ai, Claude Desktop)</b></summary>

Add **[Launch Videos from the Claude directory](https://claude.ai/directory/launch-videos)**, or Settings → Connectors → Add custom connector → URL `https://launchvideos.app/mcp/claude`.
</details>

<details open>
<summary><b>Claude Code</b></summary>

As a plugin (the connector plus the three skills):

```bash
claude plugin marketplace add Mahad-007/launch-videos-mcp
claude plugin install launch-videos@launch-videos
```

Or the connector alone:

```bash
claude mcp add --transport http launch-videos https://launchvideos.app/mcp/claude
```
</details>

<details open>
<summary><b>ChatGPT and Codex</b></summary>

Install it from ChatGPT's plugin directory: **[Launch Videos in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b17c87725808191be656777da845eb5)**. No custom server to add. The same listing works in Codex. [What to ask and what you get](https://launchvideos.app/chatgpt).
</details>

<details>
<summary><b>Cursor</b></summary>

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=launch-videos&config=eyJ1cmwiOiJodHRwczovL2xhdW5jaHZpZGVvcy5hcHAvbWNwIn0=), or put this in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "launch-videos": { "url": "https://launchvideos.app/mcp" } } }
```
</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

```bash
code --add-mcp '{"name":"launch-videos","type":"http","url":"https://launchvideos.app/mcp"}'
```
</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini extensions install https://github.com/Mahad-007/launch-videos-mcp
```
</details>

<details>
<summary><b>OpenAI Codex CLI</b></summary>

In `~/.codex/config.toml`:

```toml
[mcp_servers.launch-videos]
url = "https://launchvideos.app/mcp"
```
</details>

<details>
<summary><b>Windsurf, Cline and other clients</b></summary>

```json
{ "mcpServers": { "launch-videos": { "serverUrl": "https://launchvideos.app/mcp" } } }
```

Clients that only speak stdio can bridge with `npx -y mcp-remote https://launchvideos.app/mcp`.
</details>

## Limits

- The product needs a public website that can be visited without signing in.
- The brief is the plan and the build instructions: the film itself is rendered by your coding agent or video tool.
- A limited number of new briefs are written each day.

Want to see finished films first? [Launch films made for real products](https://launchvideos.app/films), and [how Launch Videos makes them](https://launchvideos.app/how-we-make-films).

## What's in this repo

This repo holds the listing manifests for the hosted server. The server itself runs at `launchvideos.app`.

| File | For |
| --- | --- |
| `server.json` | [Official MCP Registry](https://registry.modelcontextprotocol.io) (`app.launchvideos/launch-videos`) |
| `.claude-plugin/`, `.mcp.json`, `skills/` | Claude plugin (Claude Directory and Claude Code marketplace) |
| `gemini-extension.json` | Gemini CLI extension |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) format (Cursor and other clients) |

## Privacy and support

The server reads the public pages of the website you give it, and keeps the brief it writes so you can open it later. No account or email is collected. See the [privacy policy](https://launchvideos.app/privacy) and [terms](https://launchvideos.app/terms). Questions: [launchvideos.app/contact](https://launchvideos.app/contact) or films@launchvideos.app. Bugs in these manifests: open an issue.

Launch Videos is a product of [BetterfindAI](https://betterfind.ai).
