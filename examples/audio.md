# Text to speech and AI audio with the fal MCP

Use the fal MCP server for text-to-speech, voiceovers, music and sound effects from your assistant. Your agent can also add sound to a video it just made.

## Real output

Both made through the fal MCP. Press play to listen.

**Voiceover:** Eleven v4 reading “Welcome to our website.” Under $0.01.

https://github.com/user-attachments/assets/c892d235-d112-48c5-ac1d-38bd6eb6721e

**Music with vocals:** ElevenLabs Music v2.5, a 20-second lo-fi track sung from lyrics the agent wrote (“City rain on the window glass…”). About $0.20. For reliable vocals, give the model lyrics; a style prompt alone can come back instrumental.

https://github.com/user-attachments/assets/592fec8b-b781-4b28-87ab-a1f471f02910

MP3 downloads: [voiceover](../docs/examples/voiceover.mp3) · [music](../docs/examples/city-rain-lofi.mp3)

## Prompts to try

**Voiceover**

```text
Use fal to create a calm speech recording that says: Welcome to our website. Choose a text-to-speech model. Show the estimated cost. Ask for approval before generation. After approval, wait for completion. Return the audio with a download link.
```

**Sound effects for a clip**

```text
Turn my sneaker photo into a 10-second ad: it bursts out of a cloud of pink and blue powder in slow motion on a white set. Add a big whoosh.
```

**Music bed**

```text
Make a 30-second warm acoustic music bed for a product video. Instrumental, no vocals. Show the estimated cost first.
```
