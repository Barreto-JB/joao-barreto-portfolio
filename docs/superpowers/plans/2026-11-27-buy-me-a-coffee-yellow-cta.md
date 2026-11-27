# Buy Me a Coffee Yellow CTA Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make both existing Buy Me a Coffee calls to action immediately visible with the official yellow brand treatment.

**Architecture:** Add a dedicated `support` button variant to the existing primitive and style it through shared design tokens. Apply the variant only to the two support links; keep their layout, copy, destination, accessibility, and external-link behavior unchanged.

**Tech Stack:** React 19, TypeScript, CSS, Vite, Playwright, Axe.

**Spec:** `docs/superpowers/specs/2026-11-27-buy-me-a-coffee-design.md`

## Global Constraints

- Use `#FFDD00` for the support background and a dark foreground with WCAG AA contrast.
- Keep the yellow treatment limited to the two Buy Me a Coffee links.
- Preserve the existing hover, active, keyboard-focus, responsive, bilingual, and safe external-link behavior.
- Do not add third-party scripts, dependencies, widgets, or embedded checkout.

## Review Focus

- Both support links must render the same yellow background in PT and EN.
- The dark text, icons, and secondary label must remain legible against yellow.
- Hover and keyboard focus must remain visually distinct.
- The extra prominence must not cause wrapping or horizontal overflow at 320–1440 px.
- No non-support action may inherit the yellow treatment.

---

### Task 1: Add and publish the yellow support variant

**Files:**
- Modify: `tests/portfolio.spec.ts`
- Modify: `src/components/Primitives.tsx`
- Modify: `src/sections/Hero.tsx`
- Modify: `src/sections/Contact.tsx`
- Modify: `src/styles/tokens.css`
- Modify: `src/styles/layout.css`

**Interfaces:**
- Consumes: existing `InteractiveButton` variant system and the two support links.
- Produces: `variant="support"`, `.action--support`, and shared coffee color tokens.

- [ ] Extend `expõe o apoio externo em PT e EN` to assert that both support links compute to `rgb(255, 221, 0)` and that a normal outline action does not.
- [ ] Run `npm test -- --grep "apoio externo"`; expect failure because the current links use the outline background.
- [ ] Add `support` to the `InteractiveButton` variant union, use it in the Hero, apply `.action--support` in Contact, and define `--coffee-yellow`, `--coffee-yellow-hover`, and `--coffee-ink` tokens plus base/hover styles.
- [ ] Run the focused test; expect one pass.
- [ ] Run `npm run build` and `npm test`; expect a successful build and all tests passing, including Axe and responsive checks.
- [ ] Inspect PT and EN at 390×844 and 1440×960, including hover and keyboard focus.
- [ ] Commit, push to `main`, dispatch the Pages workflow, and verify both live CTAs after deployment.
