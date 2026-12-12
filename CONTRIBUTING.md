# Contributing

Thanks for helping with the Anvil Global website. AI coding agents should also read [`AGENTS.md`](AGENTS.md); the same rules apply to people.

This repository is public, so please don't put personal contact details, credentials or internal notes in commits or pull requests.

## Workflow

1. Update `main` and create a branch: `git fetch origin && git checkout -b matt/<short-topic> origin/main` (or `contrib/<short-topic>`).
2. Make your changes and commit them with a clear message.
3. Push your branch and open a pull request targeting `main`.
4. Fill in the pull request template and wait for review by `@tefeyy`. Only maintainers merge.

Please never push to `main`, force-push, rewrite history, merge pull requests, or change repository, Vercel or DNS settings. Merging to `main` publishes the live site.

## What you can change

- `academy.html`: Training Academy content, buttons and links.
- `assets/site.css`, only when needed and scoped to the change.
- Academy images in `assets/img/`.

If a change affects another page, such as `index.html` or the shared navigation or footer, keep it minimal and mention it in the pull request.

## Please don't touch

Without a maintainer's instruction: `vercel.json`, `assets/anvil-globe.js`, `assets/site.js`, `assets/d3.min.js`, `assets/topojson-client.min.js`, `assets/countries-110m.json`, the contact form in `contact.html` (Formspree endpoint and honeypot), `robots.txt`, `sitemap.xml`, `site.webmanifest`, `404.html`, and the `.github/` and rules files.

Don't add external scripts, CDNs, trackers, inline styles or scripts, or build frameworks.

## Style

- Plain static HTML/CSS/JS, no build step.
- Keep `.html` on internal links, e.g. `/academy.html`.
- Use the existing dark and gold colours and classes in `assets/site.css`.
- `info@anvil-global.com` is the only public contact address. No other emails, phone numbers or WhatsApp links.
- Check desktop and mobile layouts before opening the pull request.
