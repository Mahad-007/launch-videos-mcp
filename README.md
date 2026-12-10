<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="Launch Videos logo">
</p>

<h1 align="center">Launch Videos MCP server</h1>

<p align="center">
  Make a launch video teaser for your software product from its website, inside Claude, ChatGPT, Cursor, VS Code, Gemini CLI or any MCP client.
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=app.launchvideos"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP_Registry-app.launchvideos%2Flaunch--videos-0B0D12"></a>
  <img alt="Transport" src="https://img.shields.io/badge/transport-streamable_HTTP-FFD23F">
  <img alt="Auth" src="https://img.shields.io/badge/auth-none-2ea44f">
  <a href="https://mcptry.com/servers/app.launchvideos/launch-videos"><img alt="mcptry" src="https://mcptry.com/badge/app.launchvideos/launch-videos"></a>
  <a href="https://mcpservers.org/servers/mahad-007/launch-videos-mcp"><img alt="Listed on mcpservers.org" src="https://mcpservers.org/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

**Using ChatGPT?** [Install the Launch Videos plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b17c87725808191be656777da845eb5) from its directory. Every other client connects to:

```
https://launchvideos.app/mcp
```

[Launch Videos](https://launchvideos.app) makes product launch videos from a product's real website. This remote MCP server lets your AI assistant make a **free teaser** of one: give it your product's URL and it reads the site, plans a launch film around what the product does, and renders the key stills, a storyboard of the whole film and the film's first seconds as a moving clip set to music. No account, no API key, no install.

## What you can ask

- "Make a launch video teaser for https://my-product.com"
- "Make a vertical teaser for Reels from my landing page, aimed at busy freelancers, leading with the calendar view."
- "Is my launch teaser ready? Show it to me."
- "Show me some examples of product launch videos."

## Tools

| Tool | What it does | Read-only |
| --- | --- | --- |
| `create_launch_teaser` | Starts a teaser from a public product website. Options: `format` (`landscape` 16:9 or `vertical` 9:16) and `notes` (audience, tone, the feature to lead with). Returns a `teaser_id`. | no |
| `get_launch_teaser` | Status of a teaser (queued, making, ready, failed). When ready: links to the clip, storyboard, stills and the film's concept. | yes |
| `show_launch_teaser` | Plays the teaser inline (an [MCP App](https://modelcontextprotocol.io/docs/extensions/apps) player) in clients that support it. | yes |
| `list_example_launch_films` | Finished example launch films with video links. | yes |

A teaser takes about 20 to 30 minutes. Your assistant tells you when it has started; ask again later to see it. Each teaser also gets its own page on launchvideos.app.

## Install

The server is remote (streamable HTTP) and needs no authentication.

<details open>
<summary><b>Claude (claude.ai, Claude Desktop)</b></summary>

Settings → Connectors → Add custom connector → URL `https://launchvideos.app/mcp`.
</details>

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http launch-videos https://launchvideos.app/mcp
```

Or as a plugin:

```bash
claude plugin marketplace add Mahad-007/launch-videos-mcp
claude plugin install launch-videos@launch-videos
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
- One teaser per website: asking again for the same site returns the teaser already made.
- A limited number of new teasers are made each day.
- A teaser is the opening seconds plus the storyboard, not a finished film.

## The full film

When you want the whole thing, Launch Videos makes the finished launch film on [launchvideos.app](https://launchvideos.app): a 40 to 60 second MP4 at 1920×1080 and 60 fps (or vertical 1080×1920), built from your real interface and cut to your song, ready within 24 hours. It is $30 per film, or a monthly plan; see [pricing](https://launchvideos.app/pricing). Examples: [launch films we made](https://launchvideos.app/films).

## What's in this repo

This repo holds the listing manifests for the hosted server. The server itself runs at `launchvideos.app`.

| File | For |
| --- | --- |
| `server.json` | [Official MCP Registry](https://registry.modelcontextprotocol.io) (`app.launchvideos/launch-videos`) |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin and marketplace |
| `gemini-extension.json` | Gemini CLI extension |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) format (Cursor and other clients) |

## Privacy and support

The server reads the public pages of the website you give it, and keeps the teaser it makes so you can view it later. No account or email is collected. See the [privacy policy](https://launchvideos.app/privacy) and [terms](https://launchvideos.app/terms). Questions: [launchvideos.app/contact](https://launchvideos.app/contact) or films@launchvideos.app. Bugs in these manifests: open an issue.

Launch Videos is a product of [BetterfindAI](https://betterfind.ai).
