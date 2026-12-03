# Sukhdeep Singh & Ishika Azad — Royal Wedding Website (`#SukhDaIshq`)

Digital Sikh wedding invitation & one-tap venue directions website for **Sukhdeep Singh & Ishika Azad** (27 Dec 2026 – 03 Jan 2027, Faridabad), structured for **GitHub Pages + Custom Domain** version control (just like `ramleen-wedding-site`).

## Functions Included
- **Sun, 27 Dec 2026** — Sangeet Night (Residence, Faridabad — update easily in `index.html` if venue changes)
- **Fri, 01 Jan 2027** — Shagun Night · The Colossal Banquet
- **Sat, 02 Jan 2027** — Haldi & Mehndi · Crown Ceremony
- **Sun, 03 Jan 2027** — Wedding Morning (Baraat & Anand Karaj) · Mosaic · Klyde Banquet

## How to Publish on GitHub Pages + Custom Domain
1. Create a new public GitHub repository (e.g., `sukhdeep-wedding-site` or `sukhdaishq-wedding`).
2. Push this local Git repo:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In GitHub → **Settings → Pages**:
   - Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → Save.
4. Once you buy your `.in` domain (e.g. `sukhdaishq.in` or `sukhishq2027.in`):
   - Create a file named `CNAME` containing just your domain (e.g. `sukhdaishq.in`).
   - Update the `og:url` and `og:image` absolute URLs in `index.html` (e.g. `https://sukhdaishq.in/preview.jpg`) so WhatsApp previews render at full size!
   - Point your domain DNS `A` records to GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and enable **Enforce HTTPS**.

## Quick Customizations
- **Change Hashtag**: Find & replace `#SukhDaIshq` in `index.html`.
- **Update Event Timings / Sangeet Venue**: Edit the `events` section and `EV` calendar object near the bottom of `index.html`, then `git commit` & `git push`!
