# Lancaster Carving website

Portfolio website for a wood carver, Lancaster Carving Limited. It shows finished carvings, projects, the carving process and services, and has shop, blog, commission and contact pages.

## Built with

- Next.js 15 (App Router) and React 18
- TypeScript
- Tailwind CSS 4
- Framer Motion, GSAP and Lenis for animation and scrolling
- Three.js with React Three Fiber
- Jest and Playwright for tests

## Run it locally

Node 20 and [Git LFS](https://git-lfs.com) are required. Many of the photos are stored in Git LFS, so run `git lfs pull` after cloning if images are missing.

```bash
npm ci
npm run dev
```

The site opens at http://localhost:3000.

Other commands:

| Command | What it does |
| --- | --- |
| `npm run build` | Production build. Also regenerates `public/curated-manifest.json` |
| `npm run lint` | ESLint |
| `npm test` | Jest tests |
| `npm run analyze` | Build with the bundle analyzer |

## Environment variables

None are needed for local development. Set these to change how the site is built:

- `GITHUB_PAGES=true`: static export under a repository subpath
- `GITHUB_REPOSITORY`: supplies the repository name for that subpath
- `CUSTOM_DOMAIN=true`: static export for a custom domain
- `ANALYZE=true`: turns on the bundle analyzer

`NEXT_PUBLIC_BASE_PATH` is set by `next.config.mjs` and should not be set by hand.

## Project layout

- `src/app`: pages and API routes
- `src/components`: interface components
- `src/lib`: site content, project data and helpers
- `public`: images and other static files
- `tests`: Jest and Playwright tests
- `.github/workflows`: deployment and test workflows

## Deployment

`deploy.yml` builds a static export for the custom domain and publishes it to the `gh-pages` branch. `deploy-gh-pages.yml` builds one for the repository subpath and publishes it through GitHub Pages. `qa.yml` runs the linter, type check, tests and a build.

## Known limitations

- The form on the contact page is not connected to anything yet, so submitting it does not send a message.
- The shop basket is held in page state only.
- API routes do not run on a static host such as GitHub Pages.

## Licence

MIT. See [LICENSE](LICENSE).
