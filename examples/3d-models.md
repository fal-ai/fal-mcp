# Generate 3D models with an MCP

Turn an image or a text prompt into a textured 3D model from Claude, Cursor or any MCP client. Your agent picks an image-to-3D or text-to-3D model, runs it as a long job and returns the files.

**Models that fit:** Hunyuan 3D Pro (the MCP's default pick), Tripo H3.1 (including multiview to 3D), Hyper3D Rodin and Trellis 2.

## Prompts to try

**Product photo to 3D**

```text
Turn this product photo into a textured 3D model I can drop into a web viewer. Show me the price of two suitable models first, then run the better one.
```

**Game asset from text**

```text
Make a low-poly 3D model of a wooden treasure chest with iron bands, game-ready, and give me the GLB download link.
```

**Character to 3D**

```text
Make a front-facing character image of a small round robot with antenna ears, then turn it into a 3D model.
```

3D jobs run longer than a chat turn, so the agent uses `submit_job`, then `check_job` and `get_job_result`.

See also: [images](images.md) · [one connection, many models](many-models.md)
