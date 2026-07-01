# miniapp-optimize

A [Claude Code](https://claude.com/claude-code) **skill** that analyzes a Telegram Mini App
(Next.js 14 front-end) for UX and performance problems and applies proven fixes from a
curated playbook.

It grew out of a real optimization pass on a production Telegram Mini App: resolving 429s
from rapid interaction, killing content flicker on tab switches, adding proper skeletons and
image fade-ins, shrinking media (WebP), and layering in tasteful, GPU-friendly
micro-animations.

## What it does

When invoked, it makes Claude:

1. **Scan** the Mini App front-end (`webapp/` or your equivalent) for known anti-patterns.
2. **Report** ranked findings — symptom → root cause → proposed fix (`file:line`).
3. **Apply** the fix using the exact pattern from the playbook.
4. **Verify** (build + lint) and ship **dev-first** (PR to `dev`, not `main`).

### The catalog (12 patterns)

429 on rapid flipping (debounce + abort + soft retry) · empty-state flash before skeleton ·
content "pop"/flicker on tab switch (**keep-alive** + silent refresh) · bare "Loading…" vs
skeleton · image fade-in on load · banner carousel (`overflow:hidden` + preserved index) ·
heavy media → WebP + correct mimetype + immutable cache + resize · micro-animations
(press + haptic, cascade, reduced-motion, GPU-only) · flex text rendering as broken "blocks"
· hardcoded server-config values in the UI · modal fit on small screens · deep-links /
`start_param` capture.

See [`skills/miniapp-optimize/SKILL.md`](skills/miniapp-optimize/SKILL.md) for the full
playbook.

## Install

### As a project skill (recommended)

Copy the skill folder into your project's `.claude/skills/`:

```bash
mkdir -p your-project/.claude/skills
cp -r skills/miniapp-optimize your-project/.claude/skills/
```

### As a user (global) skill

```bash
mkdir -p ~/.claude/skills
cp -r skills/miniapp-optimize ~/.claude/skills/
```

Restart Claude Code (or start a new session) so the skill is discovered, then invoke it with
`/miniapp-optimize` — optionally with a hint, e.g. `/miniapp-optimize profile screen janks`.

### As a plugin

This repo ships a `.claude-plugin/plugin.json`, so it can also be added through the Claude
Code plugin system if you use a marketplace/plugin flow.

## Notes

- The playbook is opinionated toward a Next.js + CSS-modules Mini App with a
  Telegram WebApp bridge, but the patterns generalize to most SPA front-ends.
- It is deliberately conservative: it confirms a symptom before changing code, keeps diffs
  minimal, honors `prefers-reduced-motion`, and never ships straight to production.

## License

MIT — see [LICENSE](LICENSE).
