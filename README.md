# direct-hire-newsletters

Static-site host for [direct-hire.app](https://direct-hire.app) internal docs + dev newsletters.

Served via GitHub Pages from `main` at https://hotavocado.github.io/direct-hire-newsletters/.

## Publishing

Add a markdown file, push to `main`, it's live.

- Newsletters: `newsletters/YYYY-MM-DD.md`. Add a link to `index.md`.
- Docs: top-level `.md`. Link from `index.md`.

No CI gate, no build step — Jekyll renders on push.
