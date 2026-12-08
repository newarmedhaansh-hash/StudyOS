# StudyOS: put it online

This folder is the whole website. `index.html` is the app.

## Free hosting (about 2 minutes)
- Netlify Drop: go to https://app.netlify.com/drop and drag this folder onto the page. You get a public link at once. You can add your own domain later.
- GitHub Pages: upload these files to a GitHub repository, then Settings > Pages > Deploy from branch (main, root).
- Cloudflare Pages or Vercel also work: choose "static site", no build command, output folder = this folder.

The site must be served over https for install-to-home-screen and offline mode.

## Before you publish
- Edit the page title and the "About" text in index.html if you want your own name on it.
- Keep the disclaimer: StudyOS is not affiliated with Cambridge, the IB or CISCE.
- No server, database or sign-in is needed. Each visitor's data stays in their own browser.
- AI features are optional: visitors paste their own Claude API key in Settings (stored on their device).

## When you update
Replace the files and change the cache name in sw.js (`studyos-v2-12`) so visitors get the new version.
