# Generate a commercial with an MCP

Turn one product photo into a finished commercial from Claude, ChatGPT, Cursor or any MCP client. Your agent plans the shots, keeps the product identical in every one, renders them on fal and hands back the spot with sound.

**Models that fit:** MiniMax H3 Max (the MCP's default pick for image-to-video), Kling, Seedance 2.5 or Veo 3.1 for the shots; Nano Banana Pro or FLUX 3 for keyframes and packshots.

## Prompts to try

**Product ad from one photo**

```text
Make a 15-second ad from my product photo: a macro detail shot, two lifestyle shots and a clean packshot, with sound. Keep the product exactly like the photo.
```

**Sneaker in a powder explosion**

```text
Turn my sneaker photo into a 10-second ad: it bursts out of a cloud of pink and blue powder in slow motion on a white set, the shoe stays perfectly crisp. Add a big whoosh.
```

**Storyboard first, then the spot**

```text
Draw a six-panel storyboard for a 15-second claymation ad for my product, then shoot it shot for shot with the same character throughout.
```

## How the agent does it

1. `upload_file` brings your product photo in.
2. `recommend_model` and `get_pricing` pick the models and show the cost before anything runs.
3. `submit_job` renders each shot; `check_job` and `get_job_result` collect them without resubmitting.

See also: [launch video](launch-video.md) · [UGC video](ugc-video.md) · [animated video](animated-video.md)
