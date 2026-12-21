# Changelog

All notable changes to California Trek are listed here. The version follows `package.json`.

## [1.0.0] - 2026-12-21

First public version.

### Added
- The complete game in `index.html`: a self-contained first-person 3D voxel covered-wagon trek from Fort Memphis, TN to California. Three.js, procedural textures, and Web Audio sound effects are bundled inline. No backend and no external CDN.
- Inline SVG voxel wagon favicon, description meta, `theme-color`, and Open Graph / Twitter card tags in the page head. The game code, canvas sizing, pointer-lock controls, and audio are unchanged.
- `vercel.json` for static hosting on Vercel: clean URLs, `/` routed to `/index.html`, security headers, a Content-Security-Policy that permits the inline script and style, and a short cache for `index.html`.
- `package.json` with `npm run dev` (and `npm start`) to serve the game locally on port 3000 with `serve`.
- `.gitignore` for dependencies, Vercel files, logs, and OS files.
- `README.md` with local run steps, Vercel deploy steps, and a file list.
