# fal MCP Server

**Generate AI video, images, audio and 3D from Claude, ChatGPT, Cursor, Codex, VS Code and any MCP client.**

The fal MCP server connects your AI assistant to 1,000+ generative media models on [fal](https://fal.ai). Your agent can search models, check schemas and pricing, upload inputs and run generations, then hand back finished media with download links.

It is a hosted remote server. Sign in with your fal account in the browser. You don't need an API key, and nothing runs on your machine.

```
https://mcp.fal.ai/mcp-relay
```

Transport: Streamable HTTP · Auth: OAuth (browser sign-in)

<p align="center"><img src="docs/fal-mcp-demo.gif" width="720" alt="An agent connected to the fal MCP uploads a product photo, picks Seedance 2.5, submits the job and returns a 15-second launch film with sound"></p>

<p align="center"><sub>One product photo to a 15-second launch film. The film excerpt is real model output from the TERRA example on <a href="https://fal.ai/mcp">fal.ai/mcp</a>; the chat is a recreation.</sub></p>

## Quick start

### Coding agents: one command (macOS and Linux)

```bash
curl -fsSL https://fal.ai/mcp/install.sh | bash
```

The installer adds fal to every supported agent it finds: Claude Code, Codex CLI, Cursor, VS Code, Devin Desktop (formerly Windsurf), Gemini CLI, Grok Build and opencode. It skips agents that already have fal and never writes an API key. Sign in once in each agent afterwards.

### Claude Code

```bash
claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay
```

Then run `/mcp` and sign in.

### Codex CLI

```bash
codex mcp add fal --url https://mcp.fal.ai/mcp-relay
codex mcp login fal
```

### Cursor

Install the fal plugin from the [Cursor Marketplace](https://cursor.com/marketplace/fal) (`/add-plugin fal-ai`), or add the server to `~/.cursor/mcp.json` ([config](configs/cursor.mcp.json)).

### VS Code

```bash
code --add-mcp '{"name":"fal","type":"http","url":"https://mcp.fal.ai/mcp-relay"}'
```

Or add it to your user `mcp.json` ([config](configs/vscode.mcp.json)). Then open the MCP Servers view, start fal and sign in.

### Gemini CLI

```bash
gemini mcp add --scope user --transport http fal https://mcp.fal.ai/mcp-relay
```

### More clients

| Client | Setup |
| --- | --- |
| ChatGPT | Install the [fal plugin](https://chatgpt.com/plugins/fal) and connect your account |
| Claude (web and desktop) | Add a custom connector with the server URL and sign in |
| Grok Bot | Add the fal plugin and sign in |
| Replit | Open the install link on [fal.ai/mcp](https://fal.ai/mcp) and sign in |
| Grok Build | `grok mcp add --transport http fal https://mcp.fal.ai/mcp-relay` |
| Devin Desktop / Windsurf | [mcp_config.json](configs/devin-desktop.mcp_config.json) |
| opencode | [opencode.json](configs/opencode.json), then `opencode mcp auth fal` |
| Codex (config file) | [config.toml](configs/codex.config.toml) |
| Anything else | Any Streamable HTTP client with OAuth: point it at `https://mcp.fal.ai/mcp-relay` |

Full setup guides for each client: [fal MCP docs](https://fal.ai/docs/documentation/setting-up/mcp).

## Check the connection

Ask your assistant:

```text
Use fal to search for image generation models. Do not run a model.
```

You should get a list of models back. If authentication fails, finish the browser sign-in in your client. Never paste an OAuth token or API key into chat.

## What you can make

| Use case | Example prompt |
| --- | --- |
| [Commercial](examples/commercial.md) | Make a 15-second ad from my product photo, with sound |
| [Launch video](examples/launch-video.md) | Make a 15-second launch film for our trail shoe from this photo |
| [UGC video](examples/ugc-video.md) | A vertical, handheld skincare review with a spoken line |
| [Short film](examples/short-film.md) | A 20-second, four-shot short with the same character in every shot |
| [Animated video](examples/animated-video.md) | A 3D family-film scene, or a claymation ad from a storyboard |
| [Explainer video](examples/explainer-video.md) | A 30-second narrated explainer for an app |
| [Music video](examples/music-video.md) | Make a lo-fi track, then a music video cut on the beat |
| [Video editing](examples/video-editing.md) | Change the season in a clip, reframe 16:9 to 9:16, lip-sync new lines |
| [Images and editing](examples/images.md) | A campaign shoot with the same model in every frame |
| [3D models](examples/3d-models.md) | Turn a product photo into a textured 3D model |
| [Audio and voice](examples/audio.md) | Voiceovers, music beds and sound effects |
| [In ChatGPT](examples/chatgpt.md) | `@fal` videos, images and product photos right in ChatGPT |
| [In Claude Code](examples/claude-code.md) | Make site assets and save them into your project |
| [Many models, one connection](examples/many-models.md) | Kling, Veo, Seedance, FLUX and Nano Banana through one sign-in |

Your agent picks the models, or you can name one. All video work goes through one hub: [AI video generation](examples/video.md).

## Tools

| Tool | What it does |
| --- | --- |
| `search_models` | Search the model catalog by keyword or category |
| `recommend_model` | Find models for a task |
| `get_model_schema` | Check a model's input and output parameters |
| `get_pricing` | Check model pricing before generating |
| `run_model` | Run a model with a bounded wait; returns the result or a request ID |
| `submit_job` | Submit a long-running job (video, 3D, training) and return its request ID |
| `check_job` | Check an existing job |
| `get_job_result` | Fetch a completed job's output |
| `cancel_job` | Cancel a queued or running job |
| `upload_file` | Upload an input from a public URL or base64 data |
| `search_docs` | Search fal documentation |

Tool availability can change. Your client's tool list is always current. Full reference: [tool docs](https://fal.ai/docs/documentation/setting-up/mcp#available-tools).

## Billing and accounts

Generations use fal credits from your **active MCP account**, which is your personal account by default. Switch to a team account in [MCP & connectors](https://fal.ai/dashboard/ai-tools) without reconnecting. The example prompts ask your assistant to show the estimated cost and wait for approval before generating.

## Related

- **Documentation MCP** at `https://fal.ai/docs/mcp`: searches fal's public docs without signing in or using credits.
- [fal-client (Python)](https://pypi.org/project/fal-client/) and [@fal-ai/client (JavaScript)](https://www.npmjs.com/package/@fal-ai/client): call the same models from your own code.
- [fal.ai/mcp](https://fal.ai/mcp): demos, workflows and videos made with the fal MCP.

## Support

[fal Discord](https://discord.gg/fal-ai) · [Documentation](https://fal.ai/docs) · [Open an issue](../../issues)

This repository holds setup guides, client configs and examples. The server itself is hosted by fal.
