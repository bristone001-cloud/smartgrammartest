# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Start dev server at http://localhost:3000
npm run build      # Production build (outputs to dist/)
npm run lint       # TypeScript type-check only (tsc --noEmit) — no ESLint configured
npm run clean      # Remove dist/
```

There is no test suite. `npm run lint` is the only automated correctness check.

## Environment

Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY` to a valid Gemini API key. Vite injects it into the client bundle as `process.env.GEMINI_API_KEY` via the `define` config in `vite.config.ts`. The `APP_URL` variable is for the deployed Cloud Run URL and is not needed for local dev.

## Architecture

This is a **single-file React app**: all UI lives in `src/App.tsx`. There are no separate component files, no routing library, and no state management library — just React `useState` at the root.

**Page structure** (sections rendered top to bottom):
- `Navbar` — sticky nav with scroll-aware styling, mobile menu, and cart icon with item count badge
- `Hero` — headline, CTAs, social proof
- `SeriesStructure` — grid of 24 individual book buttons (Vol.1–12 Basic, Vol.13–24 Standard), each calls `onAddToCart`
- `Features` — 4 feature cards
- `Preview` — side-by-side text + images
- `Testimonials` — 3 review cards
- `Pricing` — 3 purchase tiers (Basic set, Standard set, Full 24-book set)
- `Footer`

**Overlay UI** (rendered outside `<main>`, managed by root App state):
- `CartDrawer` — slides in from the right, quantity controls, checkout button
- `PurchaseModal` — appears after "checkout" is clicked, shows order summary and payment options (UI only, no real payment integration)

**Cart state** lives entirely in root `App` via `useState<CartItem[]>`. The `CartItem` interface is `{ id, name, price, priceDisplay, quantity }`. Adding a duplicate ID increments quantity rather than duplicating.

## Key conventions

- **Tailwind CSS v4** is used via the `@tailwindcss/vite` Vite plugin — there is no `tailwind.config.js` and no PostCSS config. All styling is utility-class-only in JSX.
- **`motion/react`** (from the `motion` package, not `framer-motion`) is used for entrance animations and hover effects.
- **`@` path alias** resolves to the project root (not `src/`). Import as `@/src/...` for files under `src/`.
- The UI is in **Korean**. All user-facing strings (labels, buttons, section headings) are Korean; keep that consistent when adding content.
- `express` and `dotenv` are listed as dependencies but there is currently no server-side code. If adding a backend, place it separately and do not mix it into the Vite build.
- This app originates from **Google AI Studio** and is deployed on Cloud Run. The `metadata.json` file declares the app name and Cloud Run permissions — do not remove it.
