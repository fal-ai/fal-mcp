# AI video generation with the fal MCP

Use the fal MCP server as an AI video generator in Claude, ChatGPT, Cursor or any MCP client: text-to-video, image-to-video and reference-to-video with native sound. MiniMax H3 Max, Kling, Seedance 2.5, Veo 3.1 and Wan all run through one connection, and `recommend_model` picks one for the job.

Video jobs run longer than a chat turn. Your agent submits them with `submit_job`, checks them with `check_job` and fetches the result with `get_job_result`, so a long render doesn't time out. `get_pricing` shows the cost before anything runs.

## Example output

<p align="center"><img src="../docs/examples/terra-h3-max.gif" width="320" alt="AI-generated product shot: a macro pass along a trail shoe's lugged sole, then the shoe on a mossy rock in forest mist"></p>

One product photo to a 5-second shot, run through the fal MCP with MiniMax H3 Max at 768P ($0.40). The original MP4 has native forest sound; this GIF is silent and resized. Prompt:

```text
Launch film shot for the TERRA trail shoe: a slow macro pass along the lugged sole, then the shoe resting on a mossy rock in drifting mist. Keep the shoe exactly like the photo. Natural outdoor sound.
```

## By use case

| Make a… | Guide |
| --- | --- |
| Commercial or product ad | [commercial.md](commercial.md) |
| Launch video | [launch-video.md](launch-video.md) |
| UGC video | [ugc-video.md](ugc-video.md) |
| Short film | [short-film.md](short-film.md) |
| Animated or claymation video | [animated-video.md](animated-video.md) |
| Explainer video | [explainer-video.md](explainer-video.md) |
| Music video | [music-video.md](music-video.md) |
| Edit existing footage | [video-editing.md](video-editing.md) |
| Video in ChatGPT | [chatgpt.md](chatgpt.md) |

## First test

```text
Use fal to create a short cinematic video of ocean waves at sunset. Choose a suitable model. Show the estimated cost. Ask for approval before generation. After approval, wait for completion. Return the video with a download link.
```
