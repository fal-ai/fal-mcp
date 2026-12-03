# AI image generation and editing with the fal MCP

Use the fal MCP server as an AI image generator and image editor from your assistant: text-to-image, image editing, upscaling, product shots and consistent characters. Models include FLUX, Nano Banana Pro and Seedream on fal.

Drop in a photo and your agent uploads it with `upload_file`, picks an editing model and keeps your product or character consistent across every shot.

<p align="center"><img src="../docs/examples/coffee-hero.jpg" width="720" alt="AI-generated hero image: a kraft coffee bag, shipping boxes and a ceramic cup on a sunlit oak table, with empty space on the left"></p>

<p align="center"><sub>Real output from the fal MCP: Nano Banana 2.1, about $0.05. Prompt: “A warm, minimal hero image for a coffee subscription website, 16:9, with space on the left for a headline.”</sub></p>

## Prompts to try

**Campaign shoot, behind the scenes included**

```text
Plan a summer campaign shoot in a sunlit warehouse studio: a model in a cream linen dress on a sand set. Give me behind-the-scenes photos and three final campaign images, same model throughout.
```

**Storefront product shots (coding agents)**

```text
Build a product page for SOLA skincare: a 21:9 hero image of the serum on travertine with palm shadows, plus matching shots for the night cream and SPF. Save the images into this project.
```

**Simple first test**

```text
Use fal to create a warm, minimal image for a coffee subscription website. Choose a suitable model. Show the estimated cost. Ask for approval before generation. After approval, wait for completion. Return the image with a download link.
```
