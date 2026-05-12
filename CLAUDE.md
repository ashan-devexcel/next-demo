# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm run dev       # Start dev server (Turbopack, outputs to .next/dev)
npm run build     # Production build (Turbopack)
npm run start     # Start production server
npm run lint      # Run ESLint directly (next lint no longer exists)
```

To use Webpack instead of Turbopack: `next dev --webpack` / `next build --webpack`.

## Architecture

**Next.js 16.2.6 · React 19.2.4 · TypeScript 5 · Tailwind CSS v4**

App Router only — no `pages/` directory. Routes live under `app/`, following file-system conventions: `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx`, etc.

**CSS**: Tailwind v4 uses `@import "tailwindcss"` (not `@tailwind` directives). Theme tokens are defined with `@theme inline` in `app/globals.css`. CSS variables `--background` / `--foreground` drive light/dark via `@media (prefers-color-scheme: dark)`.

**Path alias**: `@/*` resolves to the project root (configured in `tsconfig.json`).

**Fonts**: Geist Sans and Geist Mono loaded via `next/font/google` in `app/layout.tsx`, exposed as CSS variables `--font-geist-sans` / `--font-geist-mono`.

## Next.js 16 Breaking Changes

Always read `node_modules/next/dist/docs/` before writing Next.js-specific code. Key changes from earlier versions:

**Async Request APIs (fully async — no sync fallback)**
`cookies()`, `headers()`, `draftMode()`, `params`, and `searchParams` are all async. Every page/layout/route receiving these must be `async`:
```tsx
export default async function Page(props: PageProps<'/blog/[slug]'>) {
  const { slug } = await props.params
  const query = await props.searchParams
}
```
Run `npx next typegen` to generate `PageProps`, `LayoutProps`, `RouteContext` helpers.

**`middleware` → `proxy`**: Rename `middleware.ts` → `proxy.ts` and the export to `proxy`. The proxy runtime is `nodejs` only (not `edge`). If you need `edge`, keep using `middleware.ts`.

**Linting**: `next lint` is removed. Use `npm run lint` (runs `eslint` directly). `next build` no longer lints automatically.

**Caching APIs**:
- `revalidateTag('tag', 'max')` — second `cacheLife` argument is now required.
- `updateTag('tag')` — new Server Actions–only API for immediate cache invalidation (read-your-writes).
- `cacheLife` / `cacheTag` are stable; drop the `unstable_` prefix.
- `cacheComponents: true` in `next.config.ts` replaces `experimental.ppr` for Partial Prerendering.

**Parallel routes**: All `@slot` directories require an explicit `default.js`/`default.tsx`; builds fail without them.

**Runtime config removed**: `serverRuntimeConfig` and `publicRuntimeConfig` are gone. Use `process.env` in Server Components and `NEXT_PUBLIC_` prefix for client-accessible values.

**Images**: `next/legacy/image` is deprecated (use `next/image`). `images.domains` is deprecated (use `images.remotePatterns`). Default `minimumCacheTTL` is now 4 hours; default `qualities` is `[75]`; `16` removed from default `imageSizes`.

**Turbopack config**: Move `experimental.turbopack` to top-level `turbopack` in `next.config.ts`.

**Output dirs**: Dev server writes to `.next/dev`; production build writes to `.next`. Both can run concurrently.
