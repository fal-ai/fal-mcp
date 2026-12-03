# Generate images and media from Claude Code

Add fal to Claude Code with one command, then ask for images, videos, audio and 3D assets right in your terminal. The agent saves the files into your project.

```bash
claude mcp add --transport http --scope user fal https://mcp.fal.ai/mcp-relay
```

Run `/mcp` once to sign in. Codex CLI, Cursor, VS Code, Gemini CLI and others work the same way: see [Quick start](../README.md#quick-start).

## Prompts to try

**Site assets**

```text
Use fal to make a hero image and three feature icons for this landing page, matching the colors in tailwind.config.js. Save them in public/images and update the components to use them.
```

**App store screenshots backgrounds**

```text
Use fal to make five 1290x2796 gradient backgrounds for App Store screenshots in our brand colors, and save them in assets/store.
```

**Game sprites**

```text
Use fal to make a 64x64 pixel-art sprite sheet for a slime enemy with idle and jump frames, transparent background, saved into assets/sprites.
```

See also: [images](images.md) · [3D models](3d-models.md)
