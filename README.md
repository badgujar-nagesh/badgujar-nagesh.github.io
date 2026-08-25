# Nagesh Badgujar — Portfolio

A static, single-page portfolio site. No build step, no framework — just
`index.html`, `css/style.css`, and `js/script.js`, so it's a drop-in fit for
GitHub Pages.

## Design direction

The visual language is borrowed from the actual work: system architecture
diagrams, layered stack diagrams, service-uptime dashboards, and a terminal
for the contact section — because that's the world this profile lives in
(microservices, RBAC, RAG pipelines, API gateways). Palette is a dark
"blueprint" navy with amber and teal signal accents; type pairs Space
Grotesk (display), IBM Plex Sans (body), and IBM Plex Mono (labels, data,
tags).

## File structure

```
index.html
css/style.css
js/script.js
assets/Nagesh_Badgujar_Resume.pdf   ← linked from the "Resume" buttons
```

## Deploy on GitHub Pages (3 steps)

1. Create a new GitHub repository (e.g. `nagesh-portfolio`), or use one
   named `<your-github-username>.github.io` if you want it at the root of
   your GitHub domain.
2. Push these files to the repository's default branch:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Build and deployment → Source
   → Deploy from a branch**, choose `main` and `/ (root)`, then save. Your
   site will be live at `https://<your-username>.github.io/<repo-name>/`
   (or `https://<your-username>.github.io/` if you used the special repo
   name) within a minute or two.

## Customizing

- **Resume file**: replace `assets/Nagesh_Badgujar_Resume.pdf` with an
  updated export any time — the filename is what's linked in `index.html`,
  so keep the name or update the two `href` references.
- **Colors / fonts**: everything is driven by CSS custom properties at the
  top of `css/style.css` (`:root { --ink, --amber, --teal, ... }`) — change
  values there rather than hunting through individual rules.
- **Content**: all copy lives directly in `index.html`, organized by
  section (`#overview`, `#stack`, `#work`, `#log`, `#contact`) — search for
  the project or role you want to edit.
- **Email/contact**: update the `mailto:`, `tel:`, and LinkedIn links in the
  contact section, and the `data-copy` value on the copy button.

## Notes for freelance-platform use

- The résumé download and the "Email me directly" button are the two
  primary conversion points — keep both current.
- If you want a custom domain later, add a `CNAME` file at the repo root
  containing the domain, and configure the DNS records GitHub Pages
  documents for apex/subdomain setups.
