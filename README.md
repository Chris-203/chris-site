# chris-site

My personal site: projects, experience, and skills on one page.

- All content lives in `src/data/profile.ts`. Edit projects, roles, skills, and links there.
  A project with a `shot` (a screenshot in `src/assets/projects/`) gets a full entry; the rest go in the short list.
- **Resume:** `public/resume.pdf`. It's public, so leave your phone number off it.
- **Link-preview card and icons:** edit `scripts/og-card.html` or `public/favicon.svg`, then run `npm run icons`.

Built with Astro as static HTML and CSS, with no JavaScript. The font (Archivo) is bundled with the site.

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # type check + static build to dist/
```

## Deploys

The site is hosted on Vercel at https://christophercortazo.vercel.app (project `christophercortazo`).
Every push to `main` deploys it, and every pull request gets a preview.

**Custom domain:** buy the domain, add it under the Vercel project's **Settings → Domains** and follow the DNS
steps, then set the project's `SITE` environment variable to the full address, e.g. `https://christophercortazo.com`,
and redeploy.
