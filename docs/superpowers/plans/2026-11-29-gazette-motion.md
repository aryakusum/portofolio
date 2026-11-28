# Gazette GSAP, Motion & Micro-Interactions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add GSAP ScrollTrigger choreography, Framer Motion layout/state transitions, and tactile micro-interactions to *The Daily Gazette* portfolio while preserving readability and `prefers-reduced-motion` accessibility.

**Architecture:** Sync Lenis smooth scroll with GSAP `ScrollTrigger` inside `SmoothScroll.jsx` using a single `gsap.ticker` loop. Implement editorial GSAP entrance/scroll animations (`gsap.context` + `gsap.matchMedia`) and Motion (`<MotionConfig reducedMotion="user">`, `useScroll`, `AnimatePresence`, `layoutId`, `whileInView`, `whileTap`) in `GazetteContent.jsx`.

**Tech Stack:** React 19, Vite, Tailwind CSS v4, GSAP 3.13 (`ScrollTrigger`), Framer Motion 12, Lenis 1.3.

**Spec:** `docs/superpowers/specs/2026-11-29-gazette-motion-design.md`

## Global Constraints
- Respect `prefers-reduced-motion` via `<MotionConfig reducedMotion="user">` and `gsap.matchMedia()`.
- Preserve existing Gazette palette (`#f4ecd8`, `#fdfaf3`, `#ede4ce`, `#181512`, `#b91c1c`) and typography.
- Avoid layout-shifting hover/press states that cause text reflow.
- Keep `soundFx` integration intact.

## Review Focus
- Lenis + GSAP ScrollTrigger desync or memory leak on unmount (must remove `gsap.ticker` callback and revert `gsap.context()`).
- Reduced-motion users seeing stuck invisible elements (`opacity: 0` or `clipPath` hidden) if GSAP `from` tweens aren't wrapped in `gsap.matchMedia("(prefers-reduced-motion: no-preference)")`.
- Active Dispatch Index pill `layoutId` flickering or wrong active section at page bottom.
- Telegraph receipt `AnimatePresence` not animating cleanly when switching between form and receipt.
- `npm run build` and `npm run lint` passing with zero errors.

---

### Task 1: Sync Lenis & GSAP ScrollTrigger in `SmoothScroll.jsx`

**Files:**
- Modify: `src/components/SmoothScroll.jsx`

- [ ] **Step 1: Update `SmoothScroll.jsx` to register `ScrollTrigger` and bind Lenis to `gsap.ticker`**
  - Register `ScrollTrigger` via `gsap.registerPlugin(ScrollTrigger)`.
  - Call `lenis.on('scroll', ScrollTrigger.update)`.
  - Add ticker callback `(time) => lenis.raf(time * 1000)` and `gsap.ticker.lagSmoothing(0)`.
  - Clean up `gsap.ticker.remove(update)` and `lenis.destroy()` in `useEffect` cleanup.
- [ ] **Step 2: Verify `npm run build` compiles cleanly**

---

### Task 2: Add GSAP Choreography, Motion & Micro-Interactions in `GazetteContent.jsx`

**Files:**
- Modify: `src/components/gazette/GazetteContent.jsx`

- [ ] **Step 1: Add imports (`useEffect`, `useRef`, `gsap`, `ScrollTrigger`, `MotionConfig`, `useScroll`, `useSpring`) and register `ScrollTrigger`.**
- [ ] **Step 2: Add Reading Progress Rule (`useScroll` + `useSpring`) fixed at top of viewport.**
- [ ] **Step 3: Add Active Section `IntersectionObserver` state (`activeSection`) for Dispatch Index `layoutId="dispatch-active-pill"`.**
- [ ] **Step 4: Add `gsap.context()` + `gsap.matchMedia()` editorial animations:**
  - Masthead & Headline timeline reveal on mount.
  - Vital figures count-up (`listProyek.length`, `100`) on scroll.
  - Section rule dividers `scaleX` draw on scroll.
  - Press photo subtle vertical parallax (`yPercent`).
- [ ] **Step 5: Upgrade interactive cards, buttons, links, and Telegraph form/receipt with `motion.*`, `AnimatePresence`, tactile `whileTap`/`whileHover`, and Morse keystroke pulse.**
- [ ] **Step 6: Run `npm run lint` and `npm run build` to verify zero errors.**

---

### Task 3: Live Browser & Visual Verification

- [ ] **Step 1: Start Vite dev server (`npm run dev`) and inspect in browser via `browser` subagent.**
- [ ] **Step 2: Verify masthead reveal, scroll dividers, active Dispatch Index, project/patent card animations, and Telegraph form submission.**
