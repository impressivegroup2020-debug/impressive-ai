# Impressive AI – website version

The daily Dubai real estate market briefing from SAM (Impressive Real Estate's AI marketing assistant), as a free website you can open on any phone and add to your Home Screen. No Claude app needed.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The website (SAM's briefing, market news, content library) |
| `data.json` | The research and posts shown on the site – the only file that changes each day |
| `manifest.webmanifest`, `icon-*.png` | Home Screen name and icon |
| `render.yaml` | Settings for Render (static site, free) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Option A – GitHub Pages (free, simplest)

1. Sign in at github.com and click **New repository**. Name it `impressive-ai`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in **all the files from this folder**, then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your site is live at `https://<your-github-name>.github.io/impressive-ai/`.

## Option B – Render (free static site)

1. Do steps 1–2 of Option A first (Render deploys from GitHub).
2. Sign in at render.com with GitHub, click **New → Static Site** and pick the `impressive-ai` repository.
3. Leave **Build Command** empty and set **Publish Directory** to `.` then click **Create Static Site**.
4. Your site is live at `https://impressive-ai.onrender.com` (or a similar address Render shows you).

## Add it to your iPhone Home Screen

Open the site in **Safari** → tap **Share** → **Add to Home Screen** → **Add**. It opens full-screen with its own icon.
(Android: open in Chrome → ⋮ menu → **Add to Home screen**.)

## Updating the news each day

Replace `data.json` in the GitHub repository with the newest one (repository → `data.json` → pencil/upload → **Commit changes**). GitHub Pages and Render update the site automatically within a minute or two.

## Good to know

- A public GitHub repository can be seen by anyone. This site only contains published market research and your captions – no client data.
- Approving or rejecting news for content, and chatting with SAM, stay in Impressive AI inside Claude (those need Claude's storage and AI).
- "Read it to me" uses your phone's built-in voice, so it's free.
