# loomvale.design — static site

Plain HTML/CSS, no build step. Upload the whole folder to the web root (or the repo root for GitHub Pages).

- `index.html` — homepage (design direction A · Broadcast)
- `imprint.html`, `privacy.html`, `terms.html` — legal pages. Company details (address, UID, trade licence, liability, governing law) still need to be added for the final version.
- `assets/styles.css` — all styles
- `assets/fonts/` — self-hosted Inter Tight and JetBrains Mono (SIL OFL, licences included). No Google Fonts requests, so no cookie banner is needed.
- `assets/img/` — logo, Kl1k mascot, case images, favicons, social preview image

"Book a call" buttons open https://calendly.com/loomvale-design/15min in a new tab.

The brief form opens the visitor's email app addressed to ivan@loomvale.design with their answers filled in. To receive submissions without the email app, point the form at a form service (e.g. Formspree) and remove the small script at the bottom of `index.html`.
