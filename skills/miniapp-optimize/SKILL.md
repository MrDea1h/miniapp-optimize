---
name: miniapp-optimize
description: >
  Analyze a Telegram Mini App (Next.js front-end, e.g. webapp/) for UX and performance
  problems and apply proven fixes from this optimization playbook. Use this whenever the
  user reports or asks to improve Mini App smoothness/perf — e.g. "optimize the mini app",
  "улучшить/оптимизировать мини-апп", "лагает / мигает / дёргается", "resolve 429",
  "content flickers/pops on tab switch", "slow first load", "images load slowly",
  "no skeleton", "banner jumps", "keyboard covers input", "theme doesn't match Telegram",
  "add micro-animations", or any UX polish pass over the Telegram Mini App. Also trigger
  when reviewing webapp/ for jank, races, loading states, or heavy media. For a report-only
  pass (no edits) use the sibling skill `miniapp-optimize-review`. Not for the admin SPA or
  backend logic.
---

# Mini App optimization playbook

A catalog of UX/perf issues we've diagnosed and fixed in a Next.js 14 Telegram Mini App
(`webapp/`), each with root cause, an **impact** tag, and a **copy-ready pattern**. Use it to
**scan → report ranked findings → apply the matching fix**. Never change code you haven't
confirmed is the problem.

## How to run this skill

1. **Scope:** only the Mini App front-end (`webapp/`). Touch `api/`/`admin/` only for a small
   backend counterpart (rate limit, `image/webp` mimetype, a non-gated endpoint).
2. **Scan** with the block below (deterministic, repeatable).
3. **Report** findings ranked by impact: symptom → cause → fix (`file:line`). Match a
   user-described symptom to a catalog entry first.
4. **Apply** using the entry's pattern; keep the repo's style (CSS modules, `getJsonAuthed`/
   `postJsonAuthed`, the animation utilities already in `app/globals.css`).
5. **Verify + ship dev-first:** `cd webapp && npm run build && npm run lint` must pass; then
   branch off `origin/dev`, PR to **dev**, never straight to `main`. Backend edits also need
   `ruff check` + `pytest`.

## Deterministic scan

Run these from the repo root (ripgrep). Each hit is a *candidate* — confirm before fixing.

```bash
# 3  remount churn: a whole screen keyed by the active tab/selection
rg -n "key=\{tab\}|key=\{active" webapp/app webapp/components
# 1  fetch on a fast control without debounce/abort (inspect the effect around each hit)
rg -n "useEffect\(|AbortController|setTimeout|debounce" webapp/app/page.tsx
# 2  empty-state that can render before the first load resolves
rg -n "length === 0|\.length\s*\?|Загрузка|нет товаров|пусто" webapp/components webapp/app
# 5  images without a load-fade in cards/banners
rg -n "<img" webapp/components | rg -v "onLoad"
# 6  translateX carousel wrapper — check the .wrap has overflow:hidden
rg -n "translateX|carousel|slide" webapp/components/*.module.css
# 10 hardcoded values that also live in settings (percent/limit literals in JSX)
rg -n "[0-9]{1,3}%|₽|min_|_pct|limit" webapp/components | rg -v "\.module\.css"
# 13 viewport / safe-area / keyboard
rg -n "100vh|100dvh|safe-area-inset|viewportStableHeight|resize" webapp
# 14 telegram theme sync
rg -n "themeParams|colorScheme|setHeaderColor|setBackgroundColor" webapp/lib/telegram.ts
# 15 native Back/Main button usage
rg -n "BackButton|MainButton" webapp
# perf: heavy screens/modals imported statically (candidates for dynamic import)
rg -n "^import .*(ProductDetail|Cases|Modal|Chart)" webapp/app/page.tsx
```

## The fix catalog

### 1. 429 on rapid interaction · impact: high
Fast flipping fires a fetch per switch; a transient burst surfaces as an error screen.
**Fix:** debounce the load + abort in-flight; make `getJsonAuthed` swallow 429 (honor
`Retry-After`, capped, retry a few times).

```tsx
// debounce + abort per selection change
useEffect(() => {
  if (!activeSlug) return;
  const id = setTimeout(() => void loadProducts(activeSlug), 220);
  return () => { clearTimeout(id); abortRef.current?.abort(); };
}, [activeSlug, loadProducts]);

// lib/api.ts — soft-retry 429 instead of throwing
if (res.status === 429 && attempt < 3) {
  const ra = Number(res.headers.get("Retry-After"));
  await sleep(Math.min(Number.isFinite(ra) && ra > 0 ? ra * 1000 : 700, 1500), signal);
  return getJsonAuthed<T>(path, signal, attempt + 1);
}
```

### 2. Empty-state flashes before the skeleton · impact: high
Initial `loading=false` + `data=[]` renders the empty branch before the fetch starts.
**Fix:** gate the empty state on a `loadedSlug` marker; show the skeleton until data matches.

```tsx
const [loadedSlug, setLoadedSlug] = useState<string | null>(null);
// in the loader's success AND error paths: setLoadedSlug(slug)
const pending = gamesLoading || productsLoading || activeSlug !== loadedSlug;
return pending ? <Skeleton/> : error ? <Retry/> : items.length === 0 ? <Empty/> : <Grid/>;
```

### 3. Content "pops"/flickers on tab switch · impact: high
`key={tab}` around a screen unmounts/remounts it every switch → refetch → skeleton flash;
local state (carousel index, scroll) is lost.
**Fix:** keep-alive — mount once (`visited` set), toggle visibility; refresh silently on show.

```tsx
const [visited, setVisited] = useState<Set<Tab>>(() => new Set(["home"]));
useEffect(() => { setVisited(v => v.has(tab) ? v : new Set(v).add(tab)); }, [tab]);
// render each tab as a persistent pane
{visited.has("cart") && (
  <div style={{ display: tab === "cart" ? undefined : "none" }}>
    <Cart active={tab === "cart"} />
  </div>
)}
// inside a screen: silent refresh on (re)show, skip first mount → no skeleton
const first = useRef(true);
useEffect(() => {
  if (!active) return;
  if (first.current) { first.current = false; return; }
  const c = new AbortController();
  fetchData(c.signal).then(setData).catch(() => {});
  return () => c.abort();
}, [active]);
```

### 4. Bare "Loading…" instead of a skeleton · impact: med
**Fix:** render skeleton blocks (shimmer) mirroring the final layout; only on first load.

```tsx
data === null
  ? <div className={s.skelWrap}>{[...Array(6)].map((_,i)=><div key={i} className={`${s.skel} ${s.skelStat}`}/>)}</div>
  : <RealContent data={data}/>
```
```css
.skel{background:linear-gradient(100deg,var(--skeleton) 30%,var(--skeleton-hi) 50%,var(--skeleton) 70%);
  background-size:200% 100%;animation:shim 1.2s ease-in-out infinite;border-radius:14px}
@keyframes shim{to{background-position:-200% 0}}
```

### 5. Images pop in · impact: med
**Fix:** fade in on load; reserve height to avoid layout shift (CLS).

```tsx
const [ok, setOk] = useState(false);
<img src={url} loading="lazy" onLoad={() => setOk(true)}
     style={{ opacity: ok ? 1 : 0, transition: "opacity .3s ease" }} />
```

### 6. Banner carousel: neighbors flash / jumps to first · impact: med
`.wrap` had no `overflow:hidden` (off-screen slides show on first paint); remount reset index.
**Fix:** clip the wrapper; keep the carousel mounted (see #3).

```css
.wrap{ overflow:hidden; border-radius:18px } /* + keep-alive preserves idx */
```

### 7. Heavy media (slow first load) · impact: high
**Fix:** convert PNG/JPEG → WebP + repoint DB refs (`scripts/optimize_media.py` + workflow);
register `image/webp` (`api/app/main.py`); immutable `Cache-Control` on `/v1/media`; cap
dimensions ~1024 and resize on upload (`shared/media_store.py`).

```python
mimetypes.add_type("image/webp", ".webp")   # api/app/main.py (import time)
resp.headers["Cache-Control"] = "public, max-age=31536000, immutable"  # media static files
```

### 8. Micro-animations (premium feel, no jank) · impact: med
Press-scale + Telegram haptics; staggered cascade-in; reveal-on-scroll; GPU-only; 100–300 ms;
honor `prefers-reduced-motion`; no constant glow/spin.

```tsx
onClick={() => { haptic("tick"); onOpen(); }}   // + className "press"
<Card style={{ ["--i"]: Math.min(index, 11) }} className="animIn" />
```
```css
.press{transition:transform .13s} .press:active{transform:scale(.96)}
.animIn{opacity:0;animation:cardIn .26s cubic-bezier(.22,.61,.36,1) forwards;animation-delay:calc(var(--i,0)*50ms)}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
```

### 9. Flex text renders as separated "blocks" · impact: low
A `<b>`/inline element inside `display:flex` becomes its own flex item → sentence breaks.
**Fix:** wrap the whole text (with inline tags) in one `<span>` (`flex:1;min-width:0`).

```tsx
<li><span className={s.no}>3</span><span className={s.text}>Когда заказ <b>оплачен</b>, …</span></li>
```

### 10. Hardcoded server-config values in the UI · impact: med
UI shows a stale % after admin changes it. **Fix:** expose the value in the API response and
read it; or drop the number from static copy.

```tsx
// bad:  «получай 8% / 4%»          good:  «получай {data.pct_first}% / {data.pct_next}%»
```

### 11. Modal doesn't fit small screens · impact: med
Segmented/OTP inputs must not rely on flex-basis; buttons must wrap.
```css
.otp{display:grid;grid-template-columns:repeat(6,1fr);gap:7px}      /* always fits */
.actions{display:flex;flex-wrap:wrap;gap:10px} .actions button{flex:1 1 130px;min-width:0}
.modal{max-height:calc(100dvh - 32px);overflow-y:auto}             /* short viewports */
```

### 12. Deep-links / first-touch capture · impact: med
Read `getStartParam()` (Telegram `start_param`) with `?startapp`/`?ref`/`?tab=` fallback and
route it; capture a lightweight fingerprint + server-side IP on first open, idempotently.

```tsx
const raw = getStartParam() || qp.get("startapp") || qp.get("ref") || "";
if (raw.toLowerCase().startsWith("ref_")) void bind(raw.slice(4), deviceFingerprint());
```

### 13. Viewport / safe-area / keyboard · impact: high
`100vh` is wrong in the Telegram WebView (includes chrome); the on-screen keyboard covers
bottom-pinned inputs; content hides under the iOS home indicator.
**Fix:** use `100dvh` (or Telegram's `viewportStableHeight`), pad with
`env(safe-area-inset-bottom)`, and lift pinned input bars when the keyboard opens.

```css
.app{ min-height:100dvh }
.tabbar{ height:calc(56px + env(safe-area-inset-bottom)); padding-bottom:env(safe-area-inset-bottom) }
.replyBar{ padding-bottom:calc(10px + env(safe-area-inset-bottom)) }
```
```ts
// react to Telegram viewport changes (keyboard / expand)
wa?.onEvent?.("viewportChanged", () =>
  document.documentElement.style.setProperty("--tg-vh", `${wa.viewportStableHeight}px`));
```

### 14. Telegram theme sync · impact: low/med
The app can clash with the user's client theme, or the header/background bars don't match.
**Fix:** read `colorScheme`/`themeParams`; set the native header/background colors to your
surface. (If you deliberately ship one fixed theme — like a dark brand — do it consistently
and still set the header/background so the native bars match.)

```ts
const wa = window.Telegram?.WebApp;
wa?.setBackgroundColor?.("#0e0e10");
wa?.setHeaderColor?.("#0e0e10");
// or adopt the client theme: document.documentElement.dataset.theme = wa?.colorScheme ?? "dark";
```

### 15. Native BackButton / MainButton · impact: low/med
Custom back buttons feel non-native and duplicate the platform affordance.
**Fix:** drive Telegram's native `BackButton`/`MainButton` for sub-screens and primary CTAs;
keep them in sync with your navigation/validation state; hide on the root screen.

```ts
const bb = window.Telegram?.WebApp?.BackButton;
useEffect(() => {
  if (!bb) return;
  if (canGoBack) { bb.show(); bb.onClick(onBack); } else bb.hide();
  return () => bb.offClick(onBack);
}, [canGoBack, onBack]);
```

### 16. Haptics discipline · impact: low
Over-firing haptics (on scroll, on every render, on hover) feels noisy and drains battery.
**Fix:** haptic only on deliberate user actions (tap-to-commit, success, error); one impulse
per action; never in effects/loops. Prefer `impactOccurred('light')` for taps and
`notificationOccurred('success'|'error')` for outcomes.

## Guardrails
- Confirm the symptom before editing; keep diffs minimal; match surrounding style.
- Reuse `app/globals.css` animation utilities; honor `prefers-reduced-motion`; no
  rotation/heavy particles/constant glow.
- Dev-first: PR to `dev`, verify on the dev deploy, promote to `main` only on user confirm.
  Build + lint (+ ruff/pytest for backend) green before the PR.
- After fixing, sanity-test the matrix: fast-flip a control, leave-and-return to a tab, cold
  first load, `prefers-reduced-motion` on, throttled network (Slow 3G), and (on device) the
  keyboard-open + safe-area cases.
