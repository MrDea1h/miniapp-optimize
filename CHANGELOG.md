# Changelog

## 0.2.0

- **Copy-ready patterns** — every catalog entry now ships a minimal before→after code/CSS
  snippet, plus an **impact** tag (high/med/low) for ranking.
- **Deterministic scan** — a ready ripgrep block that surfaces each anti-pattern, so the
  analysis is repeatable rather than by-eye.
- **New Telegram-specific patterns** — viewport / safe-area / keyboard (`100dvh`,
  `viewportStableHeight`, `env(safe-area-inset-*)`), theme sync (`themeParams`/`colorScheme`/
  header+background colors), native `BackButton`/`MainButton`, and haptics discipline.
  (Catalog grew from 12 → 16 patterns.)
- **New skill: `miniapp-optimize-review`** — a read-only audit that reports ranked findings
  without changing any code (pre-release reviews).
- Added a post-fix verification matrix (fast-flip, tab-return, cold load, reduced-motion,
  throttled network, keyboard/safe-area).

## 0.1.0

- Initial release: `miniapp-optimize` skill with a 12-pattern UX/performance playbook
  (429/debounce, empty-state flash, keep-alive tabs, skeletons, image fade-in, banner
  overflow, WebP media, micro-animations, flex-text bug, hardcoded config, modal fit,
  deep-links) + plugin manifest.
