# FrameCap troubleshooting for AI agents

Read this before you retry anything. Messages below are the ones FrameCap's MCP server (1.5.0) really sends; the ones marked (FrameCap) come from the FrameCap extension in the browser and are passed on as `FrameCap couldn't capture the video: <reason>`.

## 1. Message -> next action

| Message starts with | Do this |
|---|---|
| `The video tab didn't reach FrameCap within` | Ask the user to check: the tab is a `youtube.com/watch` page (not a consent or sign-in page); `chrome://extensions` -> FrameCap -> Details -> Site access allows youtube.com (not "On click"); not an incognito window; no antivirus web shield or proxy blocking `127.0.0.1`; FrameCap in Chrome is up to date (`chrome://extensions` -> Developer mode -> Update). Then run `npx -y framecap-mcp --check`, and pick the profile with `npx -y framecap-mcp settings`. Retry once. |
| `FrameCap got the request, but no capture arrived after` | Ask the user to click **Allow and capture** (bottom right of the YouTube page) and to keep the tab open. If the browser asks where to save each download, ask them to turn that off. Retry once. |
| `Still capturing ... capture_id:` | Normal. Call `get_capture` with the same `capture_id` until it is done. Never start a second capture of the same video. |
| `No capture with capture_id` | It already finished and was returned, or the id is wrong. Look for the earlier reply; if the files are in the library, use `get_from_library` or `find_moment`. Only then capture again. |
| `Give capture_id:` | Call `get_capture` with the `capture_id` from the capture's reply. |
| `FrameCap's AI agent connection is part of FrameCap Pro` (FrameCap) | The agent connection needs FrameCap Pro. Tell the user: get Pro at getframecap.com/pricing, then click **Enter Pro key** in the FrameCap menu in that profile. Don't retry. |
| `FrameCap couldn't capture the video: Activate FrameCap Pro` (FrameCap) | The capture needs a Pro key (a video file, a long video, a Pro setting). Tell the user: click **Enter Pro key** in the FrameCap menu in that profile. Don't retry. |
| `... FrameCap can't capture a live stream` (FrameCap) | Tell the user to try again after the stream ends. |
| `... No captions found for this video` / `No captions in that part` (FrameCap) | Words-only capture with no captions. Capture pictures only (`what: "pictures"`), or give a different range. |
| `... Paid and protected videos` / `360° and VR videos can't be captured` (FrameCap) | Can't be captured. Tell the user. |
| `... YouTube won't play this video here` / `may need you to sign in` (FrameCap) | Ask the user to open the video and sign in or accept the consent page, then retry once. |
| `That isn't a YouTube video link or ID` | Fix the link (youtube.com, youtu.be, a Shorts link, or the 11-character ID). A video on another site (X, Instagram, TikTok, a course): FrameCap can't open that link. Tell the user and ask for the video file, then use `capture_local_video` with its path (Pro). Don't download it with other tools unless the user says so. |
| `goal must be one of: learn, build, do, recreate.` | Call `learn_from_video` again with one of the four. |
| `There's no video file at` | The path is wrong. Ask the user for the full path. |
| `FrameCap takes MP4, WebM, MOV, M4V, MKV or AVI files.` | Unsupported type. Tell the user. |
| `subtitles_path must be an .srt or .vtt file` | Give an existing .srt or .vtt file. |
| `FrameCap's speech-to-text writes down English only` | Don't pass another `language`. For another language give `subtitles_path`, or capture `what: "pictures"`. |
| `gap_seconds must be between 0.1 and 30` | Use 1 to 30, or 0.1 to 1 for a short part. |
| `A frame every 0.1 s works for a part of up to 20 s: give start and end` | Give `start` and `end` for the part that moves: up to 20 s at 0.1, 40 s at 0.2. For the whole video use 1 or more. |
| `you asked for a frame every 0.1 s, and this capture has one every 1 s` | FrameCap in the browser is older than 2.2. Ask the user to update it, then capture that part again with `fresh: true`. |
| `frames_per_picture must be 2 to 24` | Use 2 to 24 (usually 2, 4, 6, 9, 12, 16, 24). |
| `resolution must be 720p or 1080p` | Use one of the two. |
| `... must look like 1:30 or 1:02:00` | Minutes and seconds must be under 60. |
| `end must be after start.` / `to must be after from.` | Fix the range. |
| `Couldn't open the browser. Set FRAMECAP_BROWSER` | Run `npx -y framecap-mcp --check` and `npx -y framecap-mcp settings`. |
| `Couldn't create a folder for the capture` | Set `FRAMECAP_OUTPUT` to a folder the user can write to (or `settings --captures`). |
| `The capture ZIP ...` (damaged, ends early, unsafe file name) | Retry the capture once with `fresh: true`. Still failing: tell the user. |
| `There's no video "..." in the FrameCap library` | `search_library` (Pro lifetime) to find the id, or capture the video first. |
| `... was captured without FrameCap Pro lifetime` | The library tools come with Pro lifetime. Use `find_moment`, `get_transcript`, `get_frame`, `compare_screens`, or capture again. |
| `The capture ... is still running` | Call `get_capture` with that id until it is done, then continue. |
| `... has no frames in its capture` | It was a words-only capture. Capture it with pictures. |
| `The video file ... is no longer at` / `has changed since it was captured` | Capture the file again with `capture_local_video`, then zoom. |
| `FrameCap's MCP server 1.x.y is out` | Not an error. Tell the user to restart their AI app once. |

## 2. Stop and ask the user (don't retry)

- The same call failed twice.
- The user has to click **Allow and capture** (first capture ever, or a new browser profile).
- The tab shows a CAPTCHA, a sign-in page or a cookie-consent page.
- A Pro key or Pro lifetime is needed (the agent connection is part of FrameCap Pro).
- Say exactly what the user should do, quote the message, then wait.

## 3. Normal waits that look like hangs

- A tool answers within about 40 seconds; a longer capture returns a `capture_id`. Keep calling `get_capture` (each call waits about 40 seconds).
- First speech-to-text for a video file: FrameCap downloads its speech model once (about 650 MB): minutes. Later runs skip it. Speech-to-text on a long file takes minutes more.
- Long videos take minutes; the reply's progress line says what FrameCap is doing.
- Smart frames (Pro) look at more of the video to pick frames, so they take longer than even spacing.
- The server fails on its own if the tab never reaches FrameCap (45 seconds), or if the tab stops answering for 5 minutes (closed or reloaded). Anything else that waits is still working: the reply's progress line says what FrameCap is doing, including "waiting for the user to click Allow and capture".
- With "close the tab" on, the tab closes about 20 seconds after the capture is saved. A failed capture, or a tab the user took over, stays open on purpose.
- A YouTube capture plays in a mini player. If the user closed it, the capture slows down while they're in other tabs: the **Mini player** button on FrameCap's button brings it back.

## 4. Plan limits (explain, don't retry)

| | Free (no key) | Pro key | Pro lifetime |
|---|---|---|---|
| YouTube capture | no | up to 3 hours per video | same as Pro |
| Frames per picture | no | up to 24 | same |
| Video files | no | yes | yes |
| Smart frames | no | yes | yes |
| `find_moment`, `get_transcript`, `get_frame`, `compare_screens` | no | yes | yes |
| `learn_from_video` (the captures it uses need Pro) | no captures | yes | yes |
| `search_library`, `get_from_library`, `zoom_capture`, video map | no | no | yes |

Library: 500 videos / 2 GB, oldest removed first. A reply carries about 3 MB of frame pictures at most.

## 5. Token-cheap workflow

1. Capture, then read `README.txt`.
2. Read `map.md` (the sections).
3. `get_transcript` or `find_moment` for what was said (no pictures).
4. `get_frame` (or `compare_screens`) for one moment.
5. Open sheets only for the part you need.
6. `zoom_capture` only when text is too small to read. Never guess.

## 6. Setup checklist

- Node.js 18 or newer (`node -v`).
- FrameCap Pro installed from the Chrome Web Store, on in the browser profile the capture opens in (`npx -y framecap-mcp --check`).
- The browser saves downloads without asking where.
- Restart the AI app after install, and after "FrameCap's MCP server 1.x.y is out".
