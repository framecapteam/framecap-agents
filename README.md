# FrameCap for AI agents

Let your AI agent watch YouTube videos and video files with [FrameCap](https://getframecap.com): frames with their time on each one, plus the transcript. It can also learn a skill from a video, build the app it shows, do its steps, or recreate its look in code.

## Set it up in one step

You need FrameCap Pro from the Chrome Web Store in your browser (Chrome, Edge or Brave) and Node.js 18 or newer. Paste this line into your AI agent (Claude Code, Codex, Cursor, Gemini CLI, Windsurf, Antigravity, VS Code or any other):

```
Set up FrameCap for me: read https://raw.githubusercontent.com/framecapteam/framecap-agents/main/AGENTS.md and follow every step.
```

Your agent then:
1. checks that Node.js is installed
2. finds the browser profile with FrameCap (it asks if there's more than one)
3. asks you three things once: mute the video while it captures, close its tab when done, and where captures go
4. adds FrameCap to every AI app on your computer, for all your projects
5. learns when to use FrameCap
6. runs a test with a short video (click **Allow and capture** in your browser once)
7. tells you in plain English when it's ready

You do this once. After that, paste a YouTube link into your agent and ask, for example: "Watch this video and list the steps", or "Watch this tutorial and build the app it shows."

## Or install the plugin

**Claude Code**

```
/plugin marketplace add framecapteam/framecap-agents
/plugin install framecap@framecap
```

**Any agent that supports Agent Skills (Claude Code, Codex, Cursor and others)**

```
npx skills add framecapteam/framecap-agents
```

This adds the watch skill and the learn-from-video skill.

**Codex**

```
codex plugin marketplace add framecapteam/framecap-agents
```

Then open `/plugins` in Codex and install FrameCap.

## What's in here

| File | What it is |
|---|---|
| [AGENTS.md](AGENTS.md) | The setup steps your agent follows |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Every error message and the next action; when to stop and ask; plan limits; a token-cheap workflow |
| [skills/watch-youtube/SKILL.md](skills/watch-youtube/SKILL.md) | Tells your agent when and how to use FrameCap |
| [skills/framecap/SKILL.md](skills/framecap/SKILL.md) | The same skill, as `framecap-mcp install` adds it to Claude Code, Codex, Cursor and Antigravity |
| [skills/learn-from-video/SKILL.md](skills/learn-from-video/SKILL.md) | Turns a tutorial video into a reusable skill (/learn-from-video <link or file>), with two examples |
| [plugins/framecap](plugins/framecap) | The FrameCap plugin for Claude Code, Codex and Antigravity |

## What you get

- **FrameCap Free:** no agent captures and no agent tools. The agent connection is part of FrameCap Pro.
- **FrameCap Pro (monthly, yearly or lifetime):** your agent captures YouTube videos and video files (up to 3 hours each, no daily limit) and uses `find_moment`, `get_transcript`, `get_frame`, `compare_screens` and `learn_from_video`. Every capture has contact sheets, every frame at full size (`frames/`), the transcript and a README. Your agent sees live progress while it waits.
- **Pro lifetime** also adds `search_library`, `get_from_library`, `zoom_capture`, and in every capture the video map, an agent guide and the video's details.
- **More than a summary:** `learn_from_video` gives your agent a step-by-step method to **learn** a skill from a video, **build** what it shows, **do** its steps, or **recreate** its design or animation.
- **Nothing is uploaded:** FrameCap runs in your own browser, and captures stay on your computer.

The 11 tools: `capture_youtube_video`, `capture_local_video`, `get_capture`, `find_moment`, `get_transcript`, `get_frame`, `compare_screens`, `search_library`, `get_from_library`, `zoom_capture`, `learn_from_video`. Speech-to-text for video files is English only (for another language, give a subtitle file). The library keeps up to 500 videos / 2 GB, oldest removed first.

If a capture doesn't start, [AGENTS.md](AGENTS.md) has a short checklist (the tab must be a `youtube.com/watch` page, FrameCap's Site access must allow youtube.com, no incognito window, no antivirus or proxy blocking `127.0.0.1`, `npx -y framecap-mcp --check`, and update FrameCap in Chrome if it is old).

## Or run one command

```
npx -y framecap-mcp@latest install
```

It adds FrameCap to every AI app on your computer (Claude Code, Codex, Cursor, Antigravity, VS Code, Windsurf, Gemini CLI, Claude Desktop). It asks a few things once: the browser profile with FrameCap, whether to mute the video and close its tab when done, and where captures go. It also adds the FrameCap skill to Claude Code, Codex, Cursor and Antigravity, so "watch this video" uses FrameCap. `npx -y framecap-mcp settings` changes them later; `npx -y framecap-mcp uninstall` takes FrameCap out again. The commands for each app one by one are in FrameCap's Settings, under **Connect your AI agent**, and at https://getframecap.com/mcp.

## Help

framecap.team@gmail.com · https://getframecap.com/contact
