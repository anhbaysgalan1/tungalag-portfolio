# Tungalag AI — Portfolio Site (v1)

Static marketing page for Tungalag AI (the holding company): mission, portfolio
of child companies/products, and team. No build step — plain HTML/CSS.

## Structure

- `index.html` — all page content/sections (hero, mission, portfolio, team, contact)
- `styles.css` — placeholder brand palette and layout
- `assets/` — images/logos go here once provided

## Running locally

Any static file server works, e.g.:

```
python3 -m http.server 8000
```

or via the Node server used for deploys (see below):

```
npm start
```

## Known placeholders (need real content before this is public-facing)

- Brand: logo, color palette, and domain are placeholders — swap `styles.css`
  `:root` colors and add a real logo to `assets/` once provided. Design specifics
  are being gathered on TUN-6.
- Portfolio section: no child companies/products listed yet — add a `.card`
  per company as they ship.
- Team section: founder/team bios are placeholders — replace with real names,
  roles, and bios.

## Deploying (Railway)

Content is static, but Railway's Nixpacks builder expects a runnable app, so
`server.js` is a zero-dependency Node static file server (honors `$PORT`), and
`package.json` declares `npm start` → `node server.js`. No build step, no
external packages.

To deploy: push this repo to GitHub, then in Railway create a new project from
that repo — Railway auto-detects the Node app and runs `npm start`. Connecting
the repo to a Railway project/account is a CEO-side step (no Railway or GitHub
org access from here).
