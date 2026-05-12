Academia-Industry Collaboration — Local demo

This is a small static demo for an event (Education track): "Collaboration between academia and industry remains weak".

Quick start

1. Open `index.html` in your browser (no server needed).
2. Use the "AI Assistant" button to open a local generative helper. It runs entirely in-browser by default.

Optional: configure remote LLM (OpenAI)

- Add a meta tag in `index.html` inside `<head>`:
  <meta name="openai-key" content="YOUR_OPENAI_KEY">

OR set a global in the console before opening the assistant:

```js
window.OPENAI_API_KEY = 'YOUR_OPENAI_KEY';
```

If configured, the assistant will call the OpenAI Chat Completions API. Use responsibly and watch your usage.

Optional: run a local proxy (recommended)

- Copy `.env.example` to `.env` and set `OPENAI_API_KEY`.
- Install dependencies and start the proxy server:

```bash
npm install
npm start
```

This will start a small Express proxy at `http://localhost:3000/api/ai`. The frontend will prefer using a proxy if `meta[name="ai-proxy"]` is set or the global `window.AI_PROXY_URL` is defined.

Keyboard shortcuts

- Press `Esc` to close the AI modal.
- Press `Ctrl/Cmd+K` to open the AI Assistant quickly.

Files changed

- `index.html` — added AI assistant modal and event banner, fixed stylesheet link
- `style.css` — styles for AI UI and modal
- `react.js` — client-side helpers + optional OpenAI wiring

Notes

- The AI helpers fall back to local template-based generation if no API key is provided or remote calls fail.
- This demo intentionally avoids build tools and runs entirely in the browser.

GitHub Pages automatic deploy (via Actions)

1. Commit and push this repository to GitHub (create a repo if you don't have one).
2. Ensure your default branch is named `main` (the workflow runs on `main` or `master`).
3. The workflow in `.github/workflows/deploy.yml` will run on push and publish the repository root to GitHub Pages.
4. After the workflow completes, go to your repository Settings → Pages to confirm the site URL. It may take a minute to become active.

Notes about the workflow

- The workflow uploads the repository contents and uses the official Pages deploy action. For static HTML sites no build step is required. If you add a build step (e.g., webpack/Vite), add that step before uploading the artifact.
- If you prefer Netlify or Vercel, you can also deploy by connecting the repo there — Netlify supports drag & drop or direct repo builds.
