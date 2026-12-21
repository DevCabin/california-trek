# California Trek

**Version 1.0.0**

A self-contained first-person 3D voxel web game: drive a covered wagon from Fort Memphis, TN to California. Three.js, textures, and audio are bundled inside `index.html`. There is no backend and no external CDN.

## Run locally

You need Node.js 18 or newer.

```bash
npm install
npm run dev
```

Then open <http://localhost:3000>. You can also open `index.html` directly in a browser.

## Deploy on Vercel

The repo is a static site. No build step is needed.

1. Push the repo to GitHub.
2. In Vercel, choose **Add New → Project** and import the repo.
3. Keep the defaults: Framework Preset **Other**, Root Directory `.`, no build command, no output directory.
4. Click **Deploy**. Vercel serves `index.html` at `/`.

`vercel.json` adds security headers (including a Content-Security-Policy), allows inline script and style because the game is one file, sets a short cache for `index.html`, and rewrites `/` to `/index.html`.

From the CLI instead:

```bash
npx vercel --prod
```

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: page meta and favicon, CSS, HUD markup, bundled Three.js, and game code |
| `vercel.json` | Static hosting config: headers and routing |
| `package.json` | Project name, version, and local dev server script (`npm run dev`) |
| `package-lock.json` | Locked versions for the dev server dependency |
| `CHANGELOG.md` | Version history |
| `.gitignore` | Keeps `node_modules`, `.vercel`, logs, and OS files out of git |
| `README.md` | This file |

## Version history

See [CHANGELOG.md](CHANGELOG.md). The version number lives in `package.json`.
