# Design Spec: Gazette GSAP, Motion & Micro-Interactions

**Date:** 2026-11-29  
**Approach:** Editorial Ink-Press & Tactile Broadsheet (Approach 1)  
**Target Files:**
- `src/components/SmoothScroll.jsx`
- `src/components/gazette/GazetteContent.jsx`
- `src/index.css` (minor utility/reduced-motion support if needed)

---

## 1. Intent & Why
Bring *The Daily Gazette* portfolio (`GazetteContent.jsx`) to life with purposeful, theme-authentic motion without sacrificing the readability of its dense editorial typography. Every animation should feel like **1930s broadsheet printing, mechanical typewriters, and telegraph apparatus**—crisp, tactile, and grounded.

## 2. Goals, Non-Goals & Anti-Goals
- **Goals:**
  - Sync Lenis smooth scrolling (`SmoothScroll.jsx`) with GSAP `ScrollTrigger` so scroll-driven animations are frame-accurate.
  - Use **GSAP + ScrollTrigger** for editorial page-load masthead/headline reveals, section rule-divider draws, vital-figure count-ups, and subtle press-photo parallax.
  - Use **Motion (`framer-motion`)** for declarative UI state transitions, staggered card entrances, active navigation indicator (`layoutId`), and telegraph transmission stamp feedback (`AnimatePresence`).
  - Add **tactile micro-interactions** across buttons, Dispatch Index links, project cards, patent cards, and form inputs—synced cleanly with `soundFx` where appropriate.
  - Respect `prefers-reduced-motion` via `<MotionConfig reducedMotion="user">` and `gsap.matchMedia()`.
- **Non-Goals:**
  - Redesigning the Gazette layout, color palette (`#f4ecd8`, `#fdfaf3`, `#181512`, `#b91c1c`), or typography.
  - Replacing `GazetteStamper.jsx` or `soundFx.js` logic.
- **Anti-Goals:**
  - Floaty/bouncy SaaS animations, heavy 3D tilt cards, or distracting continuous motion over long-form article text.
  - Layout-shifting hover/press states that cause text reflow or jitter.

## 3. Architecture & Motion Breakdown

### A. Lenis + GSAP ScrollTrigger Sync (`SmoothScroll.jsx`)
- Register `ScrollTrigger` with `gsap.registerPlugin(ScrollTrigger)`.
- Hook `lenis.on('scroll', ScrollTrigger.update)` and drive `lenis.raf` via `gsap.ticker.add` (with `gsap.ticker.lagSmoothing(0)`) so GSAP ScrollTrigger and Lenis share a single RAF loop without desync.
- Scroll-to-section helper / anchor jumps continue working smoothly.

### B. GSAP Editorial Scroll Choreography (`GazetteContent.jsx`)
Inside a `gsap.context()` + `gsap.matchMedia()` (gated on `(prefers-reduced-motion: no-preference)`):
1. **Masthead & Front Page Entrance (Timeline on mount):**
   - Top ear/weather bar fades in, masthead title (`THE DAILY GAZETTE`) reveals via crisp vertical `clipPath` / press-in, edition bar & Dispatch Index stagger in cleanly.
   - Massive headline & subheading reveal with tight editorial easing (`power3.out`).
2. **Vital Figures Count-Up (`ScrollTrigger` once):**
   - `listProyek.length+` and `100%` animate from `0` to target value when the stats strip enters the viewport.
3. **Section Rule Dividers (`ScrollTrigger` once):**
   - The three `◆ ◆ ◆ SECTION TWO / THREE / FOUR ◆ ◆ ◆` dividers animate `scaleX` from `0` to `1` (`transformOrigin: 'center'`) as they enter view, mimicking a printing press rule stamp.
4. **Press Photo Subtle Parallax (`ScrollTrigger` scrub):**
   - The `FIG. 1 — CHIEF SYSTEM ARCHITECT` press photo applies a subtle vertical `yPercent` parallax (`-6%` to `6%`) inside its `overflow-hidden` frame.

### C. Motion (`framer-motion`) State & Layout Transitions (`GazetteContent.jsx`)
Wrap `GazetteContent` in `<MotionConfig reducedMotion="user">`:
1. **Active Dispatch Index Indicator:**
   - Track the active section (`headline`, `commercial`, `patents`, `wire`) via `IntersectionObserver`.
   - Highlight the active nav button with a shared `motion.span` (`layoutId="dispatch-active-pill"`) or crisp ink inversion transition.
2. **Commercial Project Cards (`listProyek`):**
   - `motion.article` with `whileInView` (`viewport={{ once: true, amount: 0.15 }}`) staggered entrance (`y: 18 -> 0`, `opacity: 0 -> 1`).
   - Subtle tactile press on `whileTap={{ y: 2 }}`.
3. **Patent Gazette Cards (`listTools`):**
   - Staggered `whileInView` grid reveal (`opacity`, `y: 12 -> 0`) with crisp hover border/ink highlight and subtle icon lift.
4. **Telegraph Wire Form & Receipt (`AnimatePresence mode="wait"`):**
   - Smooth transition between `<form>` and the "TELEGRAPH TRANSMISSION LOGGED & DISPATCHED" receipt card, with a rubber-stamp scale/rotate-in badge animation.

### D. Tactile Micro-Interactions
- **Mechanical Press Buttons:** Primary ink buttons (`TELEGRAPH ARYA KUSUMA`, `INSPECT BLUEPRINT`, `TRANSMIT TELEGRAPH WIRE`, `RETURN TO FRONT PAGE`, Dispatch Index buttons) get crisp `whileHover` / `whileTap` tactile feedback (sharp shadow/offset press, 100–150ms, zero layout shift).
- **Wire Station Links (`GITHUB WIRE REPOSITORY`, `POSTAL EMAIL SERVICE`):** Animated arrow nudge (`x: 3, y: -3`) + background ink sweep on hover.
- **Form Keystroke Pulse:** Subtle border/indicator pulse on the `● MORSE SOUND ACTIVE` badge when typing in the Telegraph form.
- **Scroll Progress Reading Rule:** A thin 2px `#b91c1c` editorial ink progress bar at the top of the viewport driven by `useScroll` + `useSpring` (`scaleX`).

## 4. Verification Plan
- Run `npm run build` and `npm run lint` to ensure zero build/lint errors.
- Visually inspect in the browser (desktop & mobile widths), verify scroll-to-section, form submit receipt transition, and `prefers-reduced-motion` behavior.
