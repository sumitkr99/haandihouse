# HaandiHouse – Kitchen Accounts

Phone-first app for HaandiHouse cloud kitchen: take orders from the menu, record expenses, and see earnings, profit and item-sales reports. Works offline and installs on your phone's home screen.

## Put it live on GitHub Pages (one time)

1. Sign in at github.com → **New repository** → name it `HaandiHouse` → keep it **Public** (free GitHub Pages needs a public repo) → **Create repository**.
2. On the new repo page click **uploading an existing file**, drag in **all files from this folder** (`index.html`, `manifest.webmanifest`, `sw.js`, `logo.png`, all `icon-*.png`, `README.md`, `.nojekyll`) → **Commit changes**.
   - `.nojekyll` is hidden in Windows Explorer; turn on *View → Show → Hidden items* to see it. (The app works without it.)
   - Don't upload `HaandiHouse-Manager.html` — that is the old single-file version.
3. Repo **Settings → Pages** → *Source: Deploy from a branch* → Branch **main**, folder **/ (root)** → **Save**.
4. After 1–2 minutes your app is live at:
   `https://YOUR-GITHUB-USERNAME.github.io/HaandiHouse/`

## Install on your phone

- **Android (Chrome):** open the link → tap **Install app** in Settings, or Chrome menu ⋮ → **Add to Home screen / Install app**.
- **iPhone (Safari):** open the link → **Share** → **Add to Home Screen**.

It then opens full-screen like an app and keeps working without internet.

## Your data

- Orders and expenses are stored **only on the phone** (in the browser). They are **not** uploaded to GitHub, so the public repo contains no business data.
- Each phone keeps its own data. Use **Settings → Download backup** regularly, and **Restore backup** to move data to another phone.
- Uninstalling the app or clearing Chrome/Safari site data deletes the entries — keep backups.

## Updating the app later

Upload the new `index.html` to the repo (replace the old one). The app picks up the change the next time it is opened with internet.
If you replace `logo.png` or the icon files, also change `VERSION` in `sw.js` (e.g. `haandihouse-v2`) so phones download the new images.

## Logo & tagline

Change them inside the app: **Settings → Branding**. An uploaded logo is saved on that phone only.
The home-screen icon comes from the `icon-*.png` files in the repo — replace those to change the installed icon.
