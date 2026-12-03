# AI video generation with the fal MCP

Use the fal MCP server as an AI video generator in Claude, ChatGPT, Cursor or any MCP client. Text-to-video, image-to-video and reference-to-video, with native sound. Models include Seedance, Kling and more on fal.

Video jobs run longer than a chat turn. Your agent submits them with `submit_job`, checks them with `check_job` and fetches the result with `get_job_result`, so a long render doesn't time out.

## Prompts to try

**Product shot to launch film**

```text
Here's our new trail shoe, TERRA. Make a 15-second launch film: the lugged sole hitting mud in slow motion, a runner on a misty ridge at sunrise, splashing through a stream, a drone shot over the clouds, then a packshot on a mossy rock. Keep the shoe exactly like the photo.
```

**Storyboard to claymation ad**

```text
Here's our storyboard and our mascot. Make a 15-second claymation ad for CRUMBLY'S oat bars that follows the six panels. Real stop-motion feel, fingerprints in the clay.
```

**3D animated scene with dialogue**

```text
Make a 15-second 3D animated family-film scene with dialogue: a tiny, nervous yellow snowplow named Bertie clears a snowed-in mountain road so a stuck school bus can get down. He says "Okay. I can do this." and a girl on the bus shouts "Thank you, Bertie!"
```

**Simple first test**

```text
Use fal to create a short cinematic video of ocean waves at sunset. Choose a suitable model. Show the estimated cost. Ask for approval before generation. After approval, wait for completion. Return the video with a download link.
```
