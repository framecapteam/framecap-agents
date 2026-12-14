<!--
EXAMPLE ONLY. This is a sample of what /learn-from-video writes. The tutorial,
the link and the frames are made up. Do not use it as a real skill.
Saved by the agent as: skills/add-dark-mode-toggle/SKILL.md
-->

---
name: add-dark-mode-toggle
description: Add a dark mode toggle to a small React app with a CSS class on the page. Use when the user asks to add dark mode, a theme switch or a light and dark toggle to a React project.
---

# Add a dark mode toggle to a React app

## Before you start
- A React app that runs (the video uses one made with Vite).
- Node.js installed.

## Steps
1. Open `src/index.css` and add a dark theme under the `.dark` class.

   ```css
   :root { --bg: #ffffff; --text: #111111; }
   .dark { --bg: #111111; --text: #f5f5f5; }
   body { background: var(--bg); color: var(--text); }
   ```

2. Create `src/ThemeToggle.jsx` with a button that adds or removes the `dark` class on `document.documentElement`.

   ```jsx
   export default function ThemeToggle() {
     const toggle = () => document.documentElement.classList.toggle("dark");
     return <button onClick={toggle}>Toggle theme</button>;
   }
   ```

3. Import `ThemeToggle` in `src/App.jsx` and put `<ThemeToggle />` inside the page.
4. Run the app and click the button. The page should switch between light and dark.

   ```
   npm run dev
   ```

## Sources
- Video: https://youtu.be/VIDEO_ID
- Step 1: S01-F04, t=00:48 (CSS zoomed 00:44 to 00:56)
- Step 2: S02-F02, t=01:35 (code zoomed 01:30 to 01:50)
- Step 3: S02-F06, t=02:10
- Step 4: S03-F01, t=02:40 (command shown in the terminal)
