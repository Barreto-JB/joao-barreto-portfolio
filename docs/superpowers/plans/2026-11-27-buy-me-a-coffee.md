# Buy Me a Coffee CTAs Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add bilingual, visually integrated Buy Me a Coffee calls to action near the start and end of João Barreto's portfolio, linking safely to the existing creator page.

**Architecture:** Keep the external support URL in the central portfolio data object, keep user-facing labels in the existing translation system, and render the same destination through the existing button/link primitives in `Hero` and `Contact`. Reuse the current turquoise design language and responsive layout; do not add third-party scripts, checkout code, or a floating widget.

**Tech Stack:** React 19, TypeScript, Vite, Lucide React, Playwright, Axe.

**Spec:** `docs/superpowers/specs/2026-11-27-buy-me-a-coffee-design.md`

## Global Constraints

- Use `https://buymeacoffee.com/barretomendes` as the single canonical destination.
- Open the external page in a new tab with `target="_blank"` and `rel="noopener noreferrer"`.
- Use the existing `InteractiveButton`, `.action`, `.contact-link`, and responsive styles wherever possible.
- Keep Portuguese and English labels equivalent: `Apoiar o meu trabalho` / `Support my work`.
- Use a small Lucide `Coffee` icon with `aria-hidden="true"`; the visible label remains the accessible name.
- Preserve keyboard access, reduced-motion behavior, layout at 320–1440 px, and the current Axe baseline.
- Do not add Buy Me a Coffee scripts, Stripe credentials, payment forms, analytics, or new dependencies.

## Review Focus

- Confirm both CTAs use the same canonical URL and safe external-link attributes.
- Confirm both languages render the correct label after switching and reloading.
- Confirm the extra hero action and contact card do not create horizontal overflow at any tested viewport.
- Confirm the CTA reads as part of the portfolio rather than an official yellow Buy Me a Coffee embed.

---

### Task 1: Add a failing acceptance test for both support links

**Files:**
- Modify: `tests/portfolio.spec.ts`

- [ ] Add a Playwright test that visits `/`, locates exactly two links named `Apoiar o meu trabalho`, and asserts that each has the canonical `href`, `target="_blank"`, and `rel` containing both `noopener` and `noreferrer`.
- [ ] In the same test, switch to English and assert that the same two links are named `Support my work` while retaining the same destination and external-link attributes.
- [ ] Run `npm test -- --grep "apoio externo"` and confirm it fails because the two links do not exist yet.
- [ ] Commit the red test with `git add tests/portfolio.spec.ts && git commit -m "test: cover portfolio support links"`.

### Task 2: Add the canonical support data and bilingual labels

**Files:**
- Modify: `src/data/portfolio.ts`
- Modify: `src/i18n/translations.ts`

- [ ] Add `support: { href: 'https://buymeacoffee.com/barretomendes' }` to the central `portfolio` object.
- [ ] Add a `supportWork` translation key to both locale objects with `Apoiar o meu trabalho` and `Support my work`.
- [ ] Run `npm run build` and confirm TypeScript accepts the new shared data and translation shape.
- [ ] Commit with `git add src/data/portfolio.ts src/i18n/translations.ts && git commit -m "feat: add portfolio support copy and destination"`.

### Task 3: Render the CTA in the hero and contact sections

**Files:**
- Modify: `src/sections/Hero.tsx`
- Modify: `src/sections/Contact.tsx`
- Modify only if visual verification proves necessary: `src/styles/layout.css`
- Modify only if visual verification proves necessary: `src/styles/stack-contact.css`

- [ ] Import the Lucide `Coffee` icon in `Hero.tsx` and add an `InteractiveButton` within `.hero-actions` using `portfolio.support.href`, `t.supportWork`, `target="_blank"`, and `rel="noopener noreferrer"`.
- [ ] Keep the existing projects button as the hero's sole primary action; render the support link with the integrated outline treatment so it complements rather than competes with the portfolio's main navigation.
- [ ] Import `Coffee` in `Contact.tsx`, extend the local contact copy only if a short supporting line is needed, and add a `.contact-link` support action using the same URL, translated accessible label, safe external-link attributes, and `Buy Me a Coffee` as the small service label.
- [ ] Reuse existing button and card styles first. Add the smallest targeted CSS adjustment only if screenshots show wrapping, misalignment, or overflow.
- [ ] Run `npm test -- --grep "apoio externo"` and confirm the new acceptance test passes.
- [ ] Commit with `git add src/sections/Hero.tsx src/sections/Contact.tsx src/styles/layout.css src/styles/stack-contact.css && git commit -m "feat: add support calls to action"`, omitting unchanged CSS files from `git add`.

### Task 4: Verify behavior, accessibility, responsiveness, and production output

**Files:**
- Verify: `tests/portfolio.spec.ts`
- Verify: generated application only; do not commit `dist/` or `.prerender/`

- [ ] Run `npm run build` and require exit code 0.
- [ ] Run `npm test` and require the complete Playwright suite to pass, including existing responsive-width and Axe tests.
- [ ] Start the production preview and visually inspect PT and EN at 390×844 and 1440×960, checking both hero and contact CTAs, focus states, wrapping, and horizontal overflow.
- [ ] Click one support CTA in a controlled browser context and confirm it resolves to the Buy Me a Coffee page without navigating the portfolio tab away.
- [ ] Review `git diff --check`, `git status --short`, and the final diff for accidental generated files, unrelated changes, secrets, or duplicated URLs.
- [ ] Commit any verification-driven adjustment with a focused message, then confirm the branch is clean.

### Task 5: Publish and verify GitHub Pages

**Files:**
- No source changes expected.

- [ ] Push the completed commits to the repository's current publishing branch.
- [ ] Monitor the repository's GitHub Pages workflow until it succeeds; if it fails, diagnose and fix only issues caused by this change.
- [ ] Open `https://barreto-jb.github.io/joao-barreto-portfolio/` with a cache-busting query and confirm both live CTAs, both languages, and the external destination.
- [ ] Report the commit hash, build/test results, deployment result, and the live URL.
