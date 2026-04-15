# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `yarn dev` — Next.js dev server on **port 4321** (not 3000).
- `yarn build` — production build.
- `yarn start` — runs the production build, also on port 4321.
- `yarn lint` — ESLint (flat config, extends `eslint-config-next`). `@typescript-eslint/no-explicit-any` is disabled.
- No test runner is configured.

Package manager is **Yarn 4** with `nodeLinker: node-modules` (set in `.yarnrc.yml`). Required because Turbopack (Next 16's default builder) does not support Yarn PnP, and the Netlify Next.js runtime relies on standard Node resolution for file tracing.

## Required environment variables

`sanity/env.ts` throws at import time if these are missing:

- `NEXT_PUBLIC_SANITY_PROJECT_ID`
- `NEXT_PUBLIC_SANITY_DATASET`
- `NEXT_PUBLIC_SANITY_API_VERSION` (optional, defaults to `2025-11-02`)
- `NEXT_PUBLIC_SITE_URL` — used by `metadataBase`, `sitemap.ts`, `robots.ts`. Anything that builds absolute URLs assumes this is set.
- `SANITY_CACHE=off` — opt-out for the local fetch cache (see below).

## Architecture

Next.js 16 App Router + React 19 + Tailwind v4 (PostCSS plugin, no `tailwind.config`) + Sanity v4 Studio embedded in the same Next app + styled-components.

### Path aliases (tsconfig.json)
- `@/*` → repo root (use for `@/sanity/...`)
- `~/*` → `app/*` (use for `~/components/...`, `~/modules/...`)

Both are used in existing code; match the surrounding file's convention.

### Routing & i18n

The site is bilingual Swedish/English using **duplicated route trees**, not Next i18n routing:

- `app/page.tsx`, `app/contact/`, `app/project/...` → Swedish (default)
- `app/en/page.tsx`, `app/en/contact/`, `app/en/project/...` → English

Each pair imports the same component from `app/modules/` and passes a `locale` prop (`"sv"` or `"en"`). The module then uses helpers from `app/components/helpers/helpers.tsx`:

- `Locale` — picks one of two ReactNodes
- `textByLocale(locale, sv, en)` — picks one of two strings
- `pathByLocale(locale, path)` — prefixes `/en` for English

When adding a new page, you must create **both** the Swedish and English route files, and add both URLs to `app/sitemap.ts`.

### Pages → modules → components

- `app/<route>/page.tsx` — thin Next.js page: sets metadata, exports `dynamic = 'force-static'`, renders a module.
- `app/modules/*.tsx` — server components that fetch from Sanity and compose the page (Header, content, Footer).
- `app/components/*.tsx` — reusable building blocks (`img.tsx`, `header.tsx`, `videoWithFallback.tsx`, etc.).

Pages are statically generated (`force-static`). For dynamic routes, `generateStaticParams` calls Sanity for slugs (see `app/project/[slug]/page.tsx`).

### Sanity layer

- Studio is mounted at `/studio` via `app/studio/[[...tool]]/page.tsx` using `sanity.config.ts`.
- Schema lives in `sanity/schemaTypes/` and is registered in `sanity/schemaTypes/index.ts`.
- Two kinds of documents:
  - **Singletons**: `home`, `film`, `event`, `casting`, `book-and-picture`, `contact`, `footer`. Defined as document types but pinned in `sanity/structure.ts` with a fixed `documentId` matching the type name. Always queried via `*[_type == "x"][0]`.
  - **Collection types**: `project` (with `slug` and `projectType` discriminator), `person`.
- `sanity/lib/queries.ts` is the canonical place for GROQ — queries inline `asset->{ _id, url, metadata { dimensions } }` so the `Img` component can compute `width`/`height` and `srcSet` on the client.
- `sanity/lib/client.ts` wraps `next-sanity`'s client with a **filesystem fetch cache** at `.tmp/sanity-cache/<sha256>.json`. Cache hits skip the network entirely. To force-refresh during development, delete `.tmp/sanity-cache/` or set `SANITY_CACHE=off`. The cache is keyed only by `(query, params)` — it never expires on its own.
- `sanity/lib/live.ts` exports a `defineLive` setup, but it is not currently mounted (no `<SanityLive />` in the layout). The cached `client.fetch` is what actually runs.

### Project pages and theming

`projectType` on a project document is one of `film | event | casting | book-and-picture`. `app/modules/project.tsx` maps it to a CSS class (`theme-green`, `theme-yellow`, `theme-orange`, `theme-blue`) which sets `--main-color` in `app/globals.css`. Anything that should adapt to the section color uses `text-(--main-color)` / `var(--main-color)`.

### Image handling

Always use `app/components/img.tsx` (`Img`) for Sanity images — it builds responsive `srcSet` from `@sanity/image-url` and reads `image.asset.metadata.dimensions` to set width/height (avoids CLS). Pass `maxWidth` + `sizes` for responsive images; pass `skipDimensions` only when the source lacks metadata; pass `zoomable` for lightbox behavior. `next/image` is **not** used — `next.config.ts` only whitelists `cdn.sanity.io` for the rare case it is.
