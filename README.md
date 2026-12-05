# Tianyue Wang — Academic Homepage

A clean, static academic homepage inspired by [AcadHomepage](https://github.com/MCZhi/MCZhi.github.io), built with plain HTML/CSS so it works on GitHub Pages without any build step.

## Deploy to GitHub Pages

Your GitHub username is **`twang253`**, so the repository **must** be named exactly:

```
twang253.github.io
```

### Fix the repository you already created

1. In your repo `twang253/tiany.github.io`, go to **Settings → General**.
2. Under **Repository name**, change it from `tiany.github.io` to `twang253.github.io`.
3. Click **Rename**.

### Upload the site files

In the renamed repo (`twang253/twang253.github.io`):

1. Click **Add file → Upload files** (or drag files onto the page).
2. Upload these 4 files from your local `tiany.github.io` folder:
   - `index.html`
   - `style.css`
   - `favicon.svg`
   - `README.md`
3. Commit message: `Initial commit`, then click **Commit changes**.

Alternatively via Git:

```bash
cd <path-to>/tiany.github.io
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/twang253/twang253.github.io.git
git push -u origin main
```

### Enable Pages

1. Go to **Settings → Pages**.
2. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)**
3. Click **Save**.

Your site will be live at **https://twang253.github.io** within a minute or two.

## Customize

- **Content**: edit `index.html` — all text lives there.
- **Colors / layout**: edit `style.css` (the `:root` variables at the top control the accent color).
- **Google Scholar**: replace `YOUR_GOOGLE_SCHOLAR_ID` in `index.html` with your real Scholar ID from your profile URL.
- **Photo**: this version has no photo. To add one, place an image in the folder and insert an `<img>` tag inside the `.about-header` div.
- **Last updated**: change the date in the footer.

## Files

| File | Purpose |
|---|---|
| `index.html` | All page content and structure |
| `style.css` | Styling and responsive layout |
| `favicon.svg` | Browser tab icon |
| `README.md` | This file |
