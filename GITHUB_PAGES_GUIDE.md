# Publishing Your Privacy Policy on GitHub Pages & Uploading Play Store Assets

Folder location: `~/Desktop/BubbleShooter-PlayStore-Assets/`

---

## Contents of This Folder
- `index.html` — Clean landing page for **Bubble Shooter Pop** (`com.bubble.shooter.san`) linking to your Privacy Policy.
- `privacy-policy.html` — Google Play & AdMob compliant Privacy Policy page.
- `app-ads.txt` — AdMob verification file (`pub-5850196282515306`).
- `store-graphics/app-icon-512x512.png` — Play Store App Icon (`512 × 512` px).
- `store-graphics/feature-graphic-1024x500.png` — Play Store Feature Graphic (`1024 × 500` px).
- `store-graphics/screenshots/` — 4 Phone Screenshots (`1080 × 1920` px):
  - `01_gameplay_bankshot.png`
  - `02_boosters_ice_stone.png`
  - `03_unlimited_levels.png`
  - `04_victory_3stars.png`

> **Before publishing `privacy-policy.html`:** Open it in any text editor and replace `support@yourdomain.com` (near the bottom) with your real developer support email.

---

## Step-by-Step: Publish on GitHub Pages (Free HTTPS URL)

### Option A — Using the GitHub Website (No Git Commands Needed)
1. Sign in to **[github.com](https://github.com)** and click **+ > New repository**.
2. Name the repository `bubble-shooter-pop` (make sure it is **Public**) and click **Create repository**.
3. Click **uploading an existing file** on the empty repo page.
4. Drag and drop **everything inside `~/Desktop/BubbleShooter-PlayStore-Assets/`** (`index.html`, `privacy-policy.html`, `app-ads.txt`, and the `store-graphics/` folder) and click **Commit changes**.
5. Open your repository's **Settings > Pages** (left sidebar).
6. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)` → click **Save**.
7. Wait ~1 minute and refresh **Settings > Pages**. GitHub will show your live HTTPS URL:
   - Site URL: `https://<YOUR-GITHUB-USERNAME>.github.io/bubble-shooter-pop/`
   - **Privacy Policy URL for Play Console:** `https://<YOUR-GITHUB-USERNAME>.github.io/bubble-shooter-pop/privacy-policy.html`

### Option B — Using Terminal (`git`)
```bash
cd ~/Desktop/BubbleShooter-PlayStore-Assets
git init
git add .
git commit -m "Add Bubble Shooter Pop site, privacy policy, and store assets"
git branch -M main
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/bubble-shooter-pop.git
git push -u origin main
```
Then enable **Settings > Pages > Branch: `main` / `/ (root)`** on GitHub.

---

## Where to Use These in Google Play Console & AdMob
1. **Play Console > Policy > App content > Privacy policy:**
   - Paste `https://<YOUR-GITHUB-USERNAME>.github.io/bubble-shooter-pop/privacy-policy.html`
2. **Play Console > Grow users > Store presence > Main store listing:**
   - **App icon:** Upload `store-graphics/app-icon-512x512.png`
   - **Feature graphic:** Upload `store-graphics/feature-graphic-1024x500.png`
   - **Phone screenshots:** Upload the 4 PNGs from `store-graphics/screenshots/`
   - *(Optional)* **Store listing contact details > Website:** Paste `https://<YOUR-GITHUB-USERNAME>.github.io/bubble-shooter-pop/` (note: for `app-ads.txt` verification, AdMob checks the root domain of your developer website; if you use a custom domain or `https://<username>.github.io/app-ads.txt` on a `<username>.github.io` user repo, AdMob reads `app-ads.txt` directly from the root).
