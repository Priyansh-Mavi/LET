# Lakshya Educational Trust — Professional Website

A responsive static website using a royal green, forest green and antique-gold palette. The page structure is inspired by the general presentation of a professional foundation website, with original copy and styling.

## Publish to GitHub Pages

1. Download and extract this ZIP.
2. Open https://github.com/Priyansh-Mavi/LET
3. Back up the existing repository before replacing files.
4. Upload the contents of this folder into the repository root (not the enclosing folder).
5. Commit to `main`.
6. In Settings → Pages, keep deployment set to `main` and `/ (root)`.
7. Keep the custom domain `lakshyaeducationaltrust.in`. The included `CNAME` file contains this domain.

## Replace before public launch

- Replace the temporary LET monogram in `index.html` with the Trust's official logo.
- Replace sample stock images with approved Trust photographs. Obtain consent before publishing identifiable people, especially children.
- Replace generic descriptions with verified information about the Trust, its programmes and work.
- Add verified public contact details in the footer.
- Add the Trust's public email in `assets/js/main.js` as `TRUST_CONTACT_EMAIL`; the form uses the visitor's email app to prepare a message and is not a server-side form.
- Add authorised donation links and registration/compliance information only after confirming the details.

## Technical notes

- Static HTML/CSS/JavaScript; compatible with GitHub Pages.
- Mobile navigation and responsive layouts included.
- No database, login, CMS, admin panel or server-side form processing.
- Google Fonts and sample Unsplash images are externally hosted.
