# Static export prepared for GitHub Pages

Source ZIP: `elkheta.com.zip`  
Probable original domain: `elkheta.com`

What I did:
- Extracted all files from the uploaded ZIP.
- Sorted static assets into `assets/css`, `assets/js`, `assets/images`, `assets/fonts`, `assets/media`, and `assets/other`.
- Placed HTML files at the repository root.
- Rewrote common absolute paths:
  - `https://elkheta.com/...` → `./...`
  - `src="/path"` and `href="/path"` → `src="./path"` and `href="./path"`
  - `url("/path")` in CSS → `url("./path")`
- Created `manifest.csv` mapping original paths → new paths.

IMPORTANT:
- This is a **static** export. Server-side code (PHP, Node, databases) **are not included** or converted.
- Dynamic API calls or form handlers will not work unless you:
  1. Provide the backend, or
  2. Replace those calls with local JSON mock files, or
  3. Use serverless functions on Netlify/Vercel.
- Test locally with `python -m http.server 8000` from the repo root.
- For SPAs using history API, GitHub Pages may return 404 for subroutes; use Hash routing or add a `404.html` redirect to `index.html`.

How to deploy:
1. Initialize git in this folder, commit, push to GitHub.
2. Enable GitHub Pages (Settings → Pages → branch `main` / root).
3. Or connect repo to Netlify/Vercel for automatic deploys.

