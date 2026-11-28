# Shankar Links

Personal Linktree-style website for Shankar Dalei Bio.

## Included
- Personal website and social links
- Search and category filters
- Share, copy profile URL, and QR code
- Add/edit/delete/reorder links in local browser storage
- Responsive design and basic PWA/offline shell

## Deploy on GitHub Pages
1. Create a public repository named `shankar-links`.
2. Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to the repository root.
3. Open repository **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for deployment. Your expected URL is:
   `https://shankardaleibio.github.io/shankar-links/`

## Important limitation
This is a static GitHub Pages website. The Manage Links editor stores changes only in the current browser/device. To change the public links for every visitor, update the source file in GitHub and redeploy. Shared account login and cloud syncing would require a backend.

## QR code
The QR display uses an online QR image service, so QR generation requires an internet connection.
