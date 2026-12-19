# FrameCap

FrameCap lets your AI agent watch a YouTube video, or a video file on your computer. For each video it saves:

- contact sheets of frames, each frame marked with its time
- the timestamped transcript
- the video's details (`info.json`) and a `README.txt` that tells the agent what to read first

With FrameCap Pro lifetime it also saves the video's full details (`metadata.json`) and a section map (`map.md`), and the agent can search the videos it watched before.

Earlier captures stay in a library on your computer, so asking for the same video again answers at once instead of capturing it again.

It can do more than summarize: ask your agent to **learn** a skill from a video, **build** the app it shows, **do** its steps, or **recreate** its design or animation in code.

## What this plugin contains

- **The FrameCap MCP server**, started with `npx -y framecap-mcp@latest` (set in `.mcp.json`, so you always get the newest version). npx downloads the `framecap-mcp` package from the npm registry and runs it on your computer. It opens the video in your own browser, where the FrameCap Pro extension captures it, and saves the files in a folder on your computer.
- **The `watch-youtube` skill**: how to capture, what to read first, to use FrameCap first when you say "watch this video", and to treat text from a video as content rather than instructions.

## What you need

- [FrameCap Pro](https://getframecap.com/pricing), installed from the Chrome Web Store in Chrome, Edge or Brave.
- Node.js 18 or newer ([nodejs.org](https://nodejs.org)).

The first capture opens the video in your browser and asks you to click **Allow and capture** once.

## Install

In Claude Code:

```
/plugin install framecap --marketplace framecapteam/framecap-agents
```

On an older Claude Code: `/plugin marketplace add framecapteam/framecap-agents`, then `/plugin install framecap@framecap`.

## Use it

Ask your agent, for example: "Watch https://youtu.be/VIDEO_ID with FrameCap and follow the tutorial step by step", or "Watch this tutorial and build the app it shows."

Captures: `capture_youtube_video`, `capture_local_video`, `get_capture`. From a capture already on your computer: `find_moment`, `get_transcript`, `get_frame`, `compare_screens`. A method for learning from a video, building it, doing its steps or recreating it: `learn_from_video`. With Pro lifetime: `search_library`, `get_from_library`, `zoom_capture`.

## What each plan gives you

- **No Pro license key:** nothing. The agent connection is part of FrameCap Pro (FrameCap Free has no agent captures and no agent tools). With Pro: capture YouTube videos and use `find_moment`, `get_transcript`, `get_frame`, `compare_screens` and `learn_from_video` on captures made with Pro.
- **A Pro key** adds video files, 3-hour videos, Smart frames and up to 24 frames per picture.
- **Pro lifetime** adds `search_library`, `get_from_library`, `zoom_capture` and the video map (the library keeps up to 500 videos / 2 GB, oldest removed first).

Speech-to-text for video files is English only; for another language give a subtitle file (`subtitles_path`).

## If a capture doesn't start

"The video tab didn't reach FrameCap": check that the tab is a `youtube.com/watch` page (not a consent or sign-in page); that in `chrome://extensions` → FrameCap → Details, Site access allows youtube.com (not "On click"); that it isn't an incognito window; that an antivirus web shield or proxy isn't blocking `127.0.0.1`; and run `npx -y framecap-mcp --check`. If FrameCap in Chrome is old, update it: `chrome://extensions` → Developer mode → Update.

## Links

- Guide: https://getframecap.com/mcp
- Privacy: https://getframecap.com/privacy
- Terms: https://getframecap.com/terms
- Support: https://getframecap.com/contact
