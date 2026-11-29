# eddievo.co

Marketing site for Eddie Vo Company (EddieVo), a digital agency. Live at https://eddievo.co.

## Where to work

- Work in this local clone: `~/Github/EVOCO`.
- Don't use the copy on the `/Volumes/FileBrowser` network drive. It lags behind GitHub, and `pnpm install` fails there.

## Stack

- Next.js 16 (App Router) with Turbopack and Tailwind. Components follow shadcn conventions; `components/ui` holds the primitives.
- Static export: `next.config.mjs` sets `output: 'export'`. There is no server runtime, so don't use API routes, server actions or middleware.
- Package manager: pnpm.
- Dev server: `pnpm dev` (http://localhost:3000).
- Build: `pnpm build`.

## Deploy workflow

- Pushing to `main` on GitHub deploys the live site. The Cloudflare Pages project `evoco` is Git-connected: it runs `npx next build` and serves `out/`.
- Pushes to other branches get preview URLs at `<branch>.evoco.pages.dev`.
- A failed build leaves the previous version live.
- Don't commit build output. `out/` is tracked in Git, but Cloudflare builds its own copy.
- After a local build, run `git checkout -- out next-env.d.ts && git clean -fdq out` before committing.
- Commit or push only when the user asks.
- Other committers push to `main` too (for example, VoSuite publishes blog posts), so pull or rebase before pushing.

## Environment variables

These are read at build time, so changing one needs a rebuild or redeploy.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_GA_ID` | Google Analytics 4 measurement ID. GA only loads when this is set. |
| `NEXT_PUBLIC_FORMSPREE_ID` | Formspree form for the contact and hire pages. |

- Locally, set them in `.env.local`, which is gitignored. `.env.local.example` lists them.
- For the live site, set them in the Cloudflare Pages `evoco` project settings (production environment variables).
- A new variable must be added in both places.

## Content and key files

- Blog posts live in `content/blog/<slug>.json`, with images in `public/blog/`.
  - The format is in `content/blog/README.md` and is validated by `lib/blog-post.mjs`.
  - Posts are usually published automatically by VoSuite (`scripts/import-vosuite-post.mjs`).
- Case studies are in `lib/case-studies.ts`.
- `components/site-footer.tsx` holds the address: 473 Main Street, 3rd Floor, Fitchburg, MA 01420.
- `app/layout.tsx` holds the site metadata and Google Analytics.
- The favicon and app icons are `app/favicon.ico`, `app/icon.png` and `app/apple-icon.png`, made from `public/ev-logo.png`.

## Policies

- `app/privacy/page.tsx` names the third parties: Cloudflare (hosting), Google Analytics and Formspree.
- When you add a tracker or a service that handles visitor data, update the privacy policy and its "Last updated" date.
