# Hatke Offer Wall: brand leads dashboard

A static, **password-protected** dashboard. The lead data inside `index.html` is encrypted
(AES-256-GCM, key derived from the password with PBKDF2-SHA256); it is only decrypted in the
browser after the right password is typed. `robots.txt` and a `noindex` tag ask search engines
not to index the page.

## Publish on GitHub Pages
1. Create a new repository on github.com (e.g. `hatke-leads`). Private is recommended
   (GitHub Pages from a private repo needs a paid plan; on the free plan use a public repo; the
   data is still encrypted).
2. Upload everything in this folder (`index.html`, `robots.txt`, `.nojekyll`, `README.md`):
   **Add file → Upload files**, drag the files in, **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**,
   branch **main**, folder **/(root)**, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.
   Share the link and the password separately (never put the password in the repo).

## Updating the data
Run `python -m brand_finder publish --password '<same password>'` in the project, then upload the
new `index.html` over the old one.

Outreach statuses and notes typed in the dashboard are saved in each viewer's own browser only.
