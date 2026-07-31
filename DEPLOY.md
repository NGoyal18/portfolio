# deploying to vercel

Everything in this folder is a plain static site — no build step.

## one-time
1. Put this `site/` folder in a git repo (or drag it into vercel.com/new).
2. On Vercel: **Framework Preset = Other**, leave build command empty,
   **Output Directory = ./** (or the repo root if you push only this folder).
3. Deploy. `vercel.json` turns on clean URLs so pages live at
   `/`, `/vlogs`, `/deep-dives`, `/thoughts`, `/glo`.
4. Project → Settings → Domains → add your domain and follow the DNS steps.

## files
- `index.html` home · `vlogs.html` · `deep-dives.html` · `thoughts.html` · `glo.html`
- `support.js`, `image-slot.js` — runtime for the pages
- `image-slots.state.json` — your photos (baked in; visitors can't change them)
- `Nandini-Goyal-Resume.pdf`
- `uploads/` — one directly-referenced image

## updating later
Edit the pages here in the project, then re-export this folder and redeploy
(or just push to the connected repo — Vercel rebuilds on every push).
