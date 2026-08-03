# nandini goyal — portfolio

Static site. No build step, no dependencies.

Pages: `/` · `/vlogs` · `/deep-dives` · `/thoughts` · `/glo` · `/melli`

## first-time setup (once)

```bash
cd site
git init
git add .
git commit -m "portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Create the empty repo at github.com/new first (no README, no .gitignore —
this folder already has one).

Then on Vercel: **Add New → Project → Import** that repo.
Framework Preset **Other**, build command empty, output directory `./`.
Add your domain under Settings → Domains.

## every update after that

```bash
cd site
git add .
git commit -m "what changed"
git push
```

Vercel redeploys automatically in about 30 seconds.

## files

- `index.html`, `vlogs.html`, `deep-dives.html`, `thoughts.html`, `glo.html`, `melli.html`
- `support.js`, `image-slot.js` — page runtime
- `image-slots.state.json` — your photos, baked in (visitors can't change them)
- `vercel.json` — clean URLs
- `Nandini-Goyal-Resume.pdf`, `uploads/`
