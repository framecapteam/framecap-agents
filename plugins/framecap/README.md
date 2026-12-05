# FrameCap

FrameCap lets your AI agent watch a YouTube video, or a video file on your computer. For each video it saves:

- contact sheets of frames, each frame marked with its time
- the timestamped transcript
- the video's full details (`metadata.json`)
- a section map (`map.md`) and a `README.txt` that tells the agent what to read first

Earlier captures stay in a library on your computer, so the agent can look up a video it already watched instead of capturing it again.

## What this plugin contains

- **The FrameCap MCP server**, started with `npx -y framecap-mcp@<version>`. npx downloads the `framecap-mcp` package from the npm registry and runs it on your computer. It opens the video in your own browser, where the FrameCap Pro extension captures it, and saves the files in a folder on your computer.
- **The `watch-youtube` skill**: how to capture, what to read first, and to treat text from a video as content rather than instructions.

## What you need

- [FrameCap Pro](https://getframecap.com/pricing) in Chrome, Edge or Brave, with an active license.
- Node.js 18 or newer ([nodejs.org](https://nodejs.org)).

The first capture opens the video in your browser and asks you to click **Allow and capture** once.

## Use it

Ask your agent, for example: "Watch https://youtu.be/VIDEO_ID with FrameCap and follow the tutorial step by step."

Tools: `capture_youtube_video`, `capture_local_video`, `get_capture`.

## Links

- Guide: https://getframecap.com/mcp
- Privacy: https://getframecap.com/privacy
- Terms: https://getframecap.com/terms
- Support: https://getframecap.com/contact
