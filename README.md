# INEX website

One page, plain HTML and CSS. No build step and nothing to install: open `index.html`.

- `index.html`: the words. `style.css`: the look, using the INEX app's colours and fonts.
- `img/`: logo and app screenshots. `fonts/`: Bricolage Grotesque, IBM Plex Sans and Mono (SIL Open Font License).

- `privacy/`, `terms/`, `delete/`: made from the app's own legal text by `node scripts/legal/website.mjs` in the
  INEX app's repository. Don't edit them here.

Live at https://inex.mrhill.in/ through GitHub Pages: pushing to `main` updates it.

When INEX is on Google Play, change "Coming soon to Google Play" in `index.html` to a link.
Keep the privacy claims in step with the app's privacy policy.
