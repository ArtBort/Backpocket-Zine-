# Backpocket zine site

Static website (plain HTML) with a small admin page for editing text and uploading photos.

## Files
- `index.html` – the public site
- `read.html` – the subscriber zine reader (code box + page viewer)
- `artists.html` – the artist submission form
- `signup.html` – the "Get your copy" email signup
- `content.json` – all editable text + photo list (written by the admin page)
- `images/` – uploaded photos
- `admin/index.html` – the admin page (`yoursite/admin/`)

## Publish for free with GitHub Pages
1. Push this folder to a new GitHub repository.
2. Repo → Settings → Pages → Deploy from a branch → `main` / root.
3. Your site appears at `https://<username>.github.io/<repo>/`.

## Use the admin page
1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token.
   Repository access: only this repo. Permissions: Contents → Read and write.
2. Open `https://<username>.github.io/<repo>/admin/`, paste the token, press Connect.
3. Edit text, add photos, press Publish. The site updates in about a minute.

## Zine issues (admin page → "Zine issues")
Issues and their codes live in the Google Sheet (Issues tab) and the pages in Google Drive, not in this
public repo, so codes stay private. The admin page reaches them through the Google Apps Script
(kept locally in `google-script/Code.gs`, not published). One-time setup:
1. Paste `google-script/Code.gs` into the Apps Script project and save.
2. Project Settings → Script properties → add `ADMIN_PASSWORD` with a long password.
3. Deploy → Manage deployments → edit → Version: "New version" → Deploy (the address stays the same).

Then open /admin/, type the password under "Zine issues", and add or edit issues there.

The token is stored only in your browser. Anyone can open /admin/, but nobody can save without the token.
