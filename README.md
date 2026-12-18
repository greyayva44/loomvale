# loomvale.design — static site

Plain HTML/CSS, no build step. Upload the whole folder to the web root (or the repo root for GitHub Pages).

- `index.html` — homepage (design direction A · Broadcast)
- `work.html` — all cases with details. The four cases on the homepage link here (`work.html#wallet-app` and so on). To add a case, copy one `<article class="project">` block, change its `id`, texts and images.
- `imprint.html`, `privacy.html`, `terms.html` — legal pages. Company details (address, UID, trade licence, liability, governing law) still need to be added for the final version.
- `assets/styles.css` — all styles
- `assets/fonts/` — self-hosted Inter Tight and JetBrains Mono (SIL OFL, licences included). No Google Fonts requests, so no cookie banner is needed.
- `assets/img/` — logo, Kl1k mascot, case images, favicons, social preview image
- `assets/img/work/` — images for the cases on `work.html`

"Book a call" buttons open https://calendly.com/loomvale-design/15min in a new tab.

Package prices on the homepage (€7,900 / €3,900 / €1,900) mirror `CONFIG.PRICES` in the calculator (`loomvale-app`, intro.loomvale.design). Change both together.

The footer is repeated in every page (`index.html`, `work.html` and the three legal pages). When you change a footer link, change it in all five.

## Brief form

By default the form opens the visitor's email app addressed to ivan@loomvale.design with their answers filled in.

To receive briefs without the email app, create a form at a form service (e.g. Formspree), copy the form address it gives you and paste it between the quotes in this line near the bottom of `index.html`:

    var FORM_ENDPOINT = '';

The form then sends the brief straight from the page and falls back to the email app only if sending fails. Before you do this, update the "Contact form and email" section of `privacy.html`: it says the form sends nothing to a server, and it has to name the form service instead.
