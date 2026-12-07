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

## Known placeholders (need real content before this is public-facing)

- Brand: logo, color palette, and domain are placeholders — swap `styles.css`
  `:root` colors and add a real logo to `assets/` once provided.
- Portfolio section: no child companies/products listed yet — add a `.card`
  per company as they ship.
- Team section: founder/team bios are placeholders — replace with real names,
  roles, and bios.
- Hosting: not yet deployed — pending confirmation of which infra to target
  (see TUN-6).

## Deploying

This is static output, so it will run on virtually any host (Vercel, Netlify,
S3 + CloudFront, GitHub Pages, nginx, etc.) with no changes. No framework was
chosen yet pending confirmation of existing infra to use.
