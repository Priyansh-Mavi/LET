# Lakshya Educational Trust — GitHub Pages website

A responsive, static website for **Lakshya Educational Trust**, styled with a blue + green palette and inspired by the broad section structure of the Pentapolis Foundation reference (hero, overview, focus areas, approach, impact, stories, gallery and contact). It uses original copy and does not reuse the reference site's branding or proprietary assets.

## Files
- `index.html` — all website sections and content
- `assets/css/style.css` — responsive layout and visual design
- `assets/js/main.js` — mobile navigation, year and contact-form email handoff
- `CNAME` — custom domain for GitHub Pages

## Publish to the existing repository

1. Download and unzip this package.
2. Open https://github.com/Priyansh-Mavi/LET
3. Before replacing files, download a backup of the current repository contents.
4. Upload the contents of this folder to the repository root (not the enclosing folder).
5. Commit to the `main` branch.
6. Keep GitHub Pages configured to deploy from `main` / root.
7. The existing custom domain is `lakshyaeducationaltrust.in`; the included `CNAME` file contains that domain.

## Important: personalize before public launch

This is a polished starter website, not a statement of verified Trust operations. Please review and replace all generic descriptions with approved facts.

- Replace the LET monogram in `index.html` with the Trust's official logo when supplied.
- Replace sample stock photographs with authentic Trust photographs. Obtain consent before publishing identifiable people, especially children.
- Add the Trust's verified registered address, public phone number, email, registration details and social links.
- Add approved programme descriptions and real achievements only. No impact figures or partner logos have been invented.
- Add the public contact email in `assets/js/main.js` as `TRUST_CONTACT_EMAIL`. Until configured, the form intentionally displays a setup message rather than pretending to send an enquiry.
- Add a real donation/payment link only after the Trust confirms its authorised donation channel and required compliance information.

## Notes
- Google Fonts and the sample photos are loaded from external providers, so an internet connection is needed for those assets.
- This is a static GitHub Pages site; it does not include a database, admin dashboard, user login, or server-side form processing.
- The site is mobile responsive and uses semantic HTML, accessible navigation labels, and descriptive image alt text.
