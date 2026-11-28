# Lucas Castro Flores — Portfolio

Production source for the portfolio website.

## Files

- `index.html` — public portfolio site.
- `images/` — 14 photos and seminar posters referenced by the site.
- `Lucas_Castro_Flores_Portfolio.pdf` — downloadable portfolio PDF.
- `_headers` — Netlify header configuration so the PDF downloads as an attachment.

## Netlify deployment

1. In Netlify, open the existing site currently published at `https://resilient-starlight-85a314.netlify.app/`.
2. Go to **Site configuration → Build & deploy → Continuous deployment** (the labels may vary slightly).
3. Choose **Link repository** / **Connect to Git provider** and select GitHub.
4. Authorize Netlify if prompted, then choose `apertaoccultis-debug/Portfolio`.
5. Set the production branch to `main`.
6. Set the **Base directory** and **Package directory** to the repository root. Leave the **Build command** empty because this is a static HTML site.
7. Save and trigger the first deploy.

After this, commits pushed to `main` will automatically publish to Netlify. Keep the PDF and `images/` beside `index.html`; the download and image paths are relative to the site root.

## Source sync

The GitHub Actions workflow in `.github/workflows/initialize-portfolio.yml` can be run manually to refresh the repository from the currently published Netlify website, including its images and PDF. Normally, edit and commit the files in this repository after the Git/Netlify link is established.
