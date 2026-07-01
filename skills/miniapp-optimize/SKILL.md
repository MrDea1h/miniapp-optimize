---
name: miniapp-optimize
description: >
  Analyze a Telegram Mini App (Next.js front-end, e.g. webapp/) for UX and performance
  problems and apply proven fixes from this optimization playbook. Use this
  whenever the user reports or asks to improve Mini App smoothness/perf — e.g. "optimize
  the mini app", "улучшить/оптимизировать мини-апп", "лагает / мигает / дёргается",
  "resolve 429", "content flickers/pops on tab switch", "slow first load", "images
  load slowly", "no skeleton", "banner jumps", "add micro-animations", or any UX polish
  pass over the Telegram Mini App. Also trigger when reviewing webapp/ for jank, races,
  loading states, or heavy media. Not for the admin SPA or backend logic.
---

# Mini App optimization playbook

A catalog of UX/perf issues we've already diagnosed and fixed in `webapp/` (Next.js 14
Telegram Mini App), with the root cause and the exact fix pattern for each. Use it to
**scan the code, report ranked findings, and apply the fixes** — never blindly; confirm
the symptom exists before changing code.

## How to run this skill

1. **Scope.** Work only in `webapp/` (the Mini App). Ignore `admin/` and `api/` unless a
   fix needs a small backend counterpart (rate limit, mimetype, a non-gated endpoint).
2. **Analyze.** Grep/read for the anti-patterns below. Prefer reading `webapp/app/page.tsx`
   (tabs, data-loading, deep-links), `webapp/lib/api.ts` (fetch helpers), and the
   component + `*.module.css` pair for any screen the user names.
3. **Report** findings ranked by user-visible impact: symptom → root cause → proposed fix
   (cite `file:line`). If the user described a specific symptom, match it to a catalog
   entry first.
4. **Apply** the fix using the matching pattern. Keep the codebase's style (CSS modules,
   `getJsonAuthed`/`postJsonAuthed`, existing animation utilities in `app/globals.css`).
5. **Verify + ship dev-first.** `cd webapp && npm run build && npm run lint` must pass.
   Then follow the repo's flow: branch off `origin/dev`, PR to **dev**, never straight to
   `main` (see CLAUDE.md / prod rules). Backend touches also need `ruff check` + `pytest`.

## The fix catalog (our proven pool)

### 1. 429 on rapid interaction (fast catalog/tab flipping)
- **Symptom:** flipping games/categories/tabs quickly → "ошибка + Повторить" (HTTP 429).
- **Cause:** every switch fires a full fetch (no debounce); aborted requests still count;
  a transient burst surfaces as a hard error.
- **Fix:** debounce the load on switch (~220 ms `setTimeout`, cleared on change) + abort
  the in-flight request (`AbortController`); make `getJsonAuthed` swallow 429 by waiting
  the `Retry-After` (capped ~1.5 s) and retrying a few times instead of throwing. Optional
  server headroom in `shared/config.py` (`rate_limit_burst` / `rate_limit_per_minute`).

### 2. Empty-state flashes before the skeleton
- **Symptom:** opening a screen shows "в этой игре пока нет товаров" for a split second,
  then the skeleton/content.
- **Cause:** initial `loading=false` + `data=[]` renders the empty branch before the fetch
  starts.
- **Fix:** track a `loadedSlug`/`ready` marker; render the **skeleton** whenever
  `loading || activeSlug !== loadedSlug || gamesLoading`; show the empty state only after a
  real load resolved for the active selection.

### 3. Content "pops"/flickers when switching tabs (no smoothness)
- **Symptom:** returning to a tab re-shows a skeleton then content; the banner resets to
  the first slide.
- **Cause:** conditional render with `key={tab}` unmounts/remounts the view on every switch
  → refetch → skeleton flash; local state (carousel index, scroll) is lost.
- **Fix:** **keep-alive** — mount each tab once (track a `visited` set) and toggle
  visibility with `style={{ display: active ? undefined : "none" }}` instead of remounting.
  Add an `active` prop to data-heavy screens and **silently refresh on show** (refetch that
  updates state in place, without setting the loading/skeleton flag; skip the first mount
  with a `useRef` guard). Applies to bottom-nav tabs AND sub-screens (support/referral/…).

### 4. Bare "Загрузка…" instead of skeleton
- **Fix:** render skeleton blocks (shimmer via the shared `.skel` gradient/keyframes) that
  mirror the final layout; show them only on the first load, not on keep-alive refresh.

### 5. Images pop in abruptly
- **Fix:** fade in on load — `onLoad={() => setLoaded(true)}` +
  `style={{ opacity: loaded ? 1 : 0, transition: "opacity .3s ease" }}` (product cards,
  banner slides). Reserve height so there's no layout shift.

### 6. Banner carousel: neighbor slides flash / jumps to first
- **Cause:** the carousel `.wrap` had no `overflow: hidden`, so off-screen slides show on
  first paint; and remount (see #3) reset the index.
- **Fix:** `overflow: hidden` (+ matching `border-radius`) on the track wrapper; keep the
  carousel mounted (keep-alive) so its index persists.

### 7. Heavy media (slow first load)
- **Cause:** large PNG/JPEG uploads.
- **Fix:** convert referenced images to **WebP** (see `scripts/optimize_media.py` +
  the "Optimize media" workflow) and repoint DB refs; ensure the API serves `image/webp`
  (mimetype registration in `api/app/main.py`); immutable `Cache-Control` on `/v1/media`;
  cap dimensions to ~1024 and resize on upload (`shared/media_store.py`).

### 8. Micro-animations (make it feel premium without jank)
- Press feedback: `.press` scale (~0.96) + Telegram `HapticFeedback` (`haptic("tick")`).
- Cascade-in for lists: `.animIn` with a per-item `--i` delay, **capped** so deep rows
  don't lag.
- Reveal-on-scroll via `useReveal` (IntersectionObserver) for reviews/rows.
- Rules: GPU-only (`transform`/`opacity`/`filter`), durations 100–300 ms, honor
  `prefers-reduced-motion`, no constant glows/spins (use a periodic one-shot sweep).

### 9. Flex text renders as separated "blocks"
- **Cause:** a `<b>`/inline element inside a `display:flex` `<li>` becomes its own flex
  item, so the sentence breaks into chunks.
- **Fix:** wrap the whole text (with its inline tags) in a single `<span>`; give it
  `flex: 1; min-width: 0`.

### 10. Hardcoded server-config values in the UI
- **Symptom:** UI shows a stale % after admin changes it.
- **Fix:** never hardcode values that live in settings (percentages, limits) — expose them
  in the relevant API response and read from there; or drop the number from static copy.

### 11. Modal doesn't fit small screens
- **Fix:** OTP/segmented inputs → `display:grid; grid-template-columns: repeat(N, 1fr)`
  (never rely on flex-basis to fit); action buttons `flex-wrap` + `min-width: 0` +
  wrappable labels; modal `max-height: calc(100dvh - 32px); overflow-y:auto` and an
  overflow-y scrollable overlay for short viewports.

### 12. Deep-links / first-touch capture
- Read the launch param from `getStartParam()` (Telegram `start_param`) with a
  `?startapp`/`?ref`/`?tab=` query fallback; route it (e.g. `?tab=referral` opens a screen).
- For antifraud/attribution, capture a lightweight `deviceFingerprint()` + server-side IP on
  first open via a dedicated POST, idempotently.

## Anti-patterns to grep for
- `key={tab}` (or any `key={activeThing}`) around a whole screen → remount churn (#3).
- A view whose data effect runs on mount with no debounce/abort while a fast control feeds
  it → 429 risk (#1).
- `loading ? skeleton : items.length === 0 ? empty : list` with `loading` starting `false`
  → empty flash (#2).
- `<img>` with no `onLoad` fade in a card/banner (#5).
- `.wrap`/track of a translateX carousel without `overflow: hidden` (#6).
- Literal percentages/limits in JSX that also exist in `settings_store` DEFAULTS (#10).

## Guardrails
- Confirm the symptom before editing; don't "optimize" code that isn't the problem.
- Keep changes minimal and match surrounding style; reuse `app/globals.css` animation
  utilities rather than adding new ones.
- Respect `prefers-reduced-motion`; never add rotation/heavy particles/constant glow.
- Dev-first always: PR to `dev`, verify on the dev deploy, promote to `main` only when the
  user confirms. Build + lint (+ ruff/pytest for backend) must be green before the PR.
