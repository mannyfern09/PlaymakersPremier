# Playmakers Premier — Fundraising Site

Static site for the Miami Playmakers Premier 8U travel baseball team. Goal: raise $15,000 to compete at the PG Houston Astros Fest (June 17–21, 2026).

## Structure

```
playmakers-site/
├── index.html          Main page
├── styles.css          Styles (team colors + responsive)
├── assets/images/      Logos and photos go here
└── README.md           This file
```

## Required logo files (save into assets/images/)

- `logo-p.png` — the blue "P" logo (used in header and favicon)
- `logo-circle.png` — the "Miami Playmakers Baseball" circular logo (used in hero)
- `logo-script.png` — the "Playmakers" script logo (optional, not yet wired up)

## How to update the raised amount

Open `index.html` and find:

```js
const RAISED = 0;
const GOAL = 15000;
```

Change `RAISED` to the current total (e.g. `2500`) and save. Commit + push to update the live site.

## How to add photos later

1. Drop photos into `assets/images/`
2. Open `index.html`, add an image gallery section wherever you want it
3. Push changes

## Local preview

From inside `playmakers-site/`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Deploy to GitHub Pages

1. Create a new repo on GitHub (e.g. `playmakers-premier`)
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "Initial fundraising site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/playmakers-premier.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `root` → Save**
4. Your site will be live at `https://<your-username>.github.io/playmakers-premier/` within a minute.

## Optional: custom domain

- Buy a domain (Namecheap/Cloudflare, ~$12/yr). Suggested: `playmakerspremier.com` or `miamiplaymakers.com`.
- In the repo: create a file named `CNAME` with your domain name inside (e.g. `playmakerspremier.com`).
- At your domain registrar, create a CNAME record pointing to `<your-username>.github.io`.
- GitHub Pages settings → Custom domain → enter the domain → Enforce HTTPS.

## Contact on the site

- **Zelle:** MiamiPlaymakersPremier@gmail.com
- **Venmo:** @Mannyfern09
- **Email:** MiamiPlaymakersPremier@gmail.com
