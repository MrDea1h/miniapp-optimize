---
name: miniapp-optimize-review
description: >
  Read-only UX/performance audit of a Telegram Mini App (Next.js front-end, e.g. webapp/):
  scan for known anti-patterns and produce a ranked report WITHOUT changing any code. Use
  this for a pre-release review or when the user wants findings first — e.g. "review the mini
  app", "проверь/отревьюь мини-апп", "audit webapp for jank/perf", "what could be optimized
  (don't change anything yet)". It is the report-only counterpart of `miniapp-optimize`;
  switch to that skill to actually apply fixes.
---

# Mini App optimization — review (report only)

A safe, non-mutating audit. **Do not edit, build, branch, or open PRs.** Only read and report.

## What to do

1. **Scope:** the Mini App front-end (`webapp/`). Note backend counterparts (rate limit,
   `image/webp` mimetype, media weight) but don't change them.
2. **Scan** using the deterministic block and the fix catalog in the sibling skill
   `miniapp-optimize` (`skills/miniapp-optimize/SKILL.md`) — same anti-patterns and impact
   tags. Read the relevant `component + *.module.css` pairs to confirm each candidate.
3. **Confirm** each finding actually exists (don't report a grep hit you didn't verify).
4. **Report** — nothing else.

## Report format

Group findings and sort by impact (high → low). For each:

- **[impact] Title** — `file:line`
- **Symptom:** what the user sees.
- **Cause:** the mechanism (1 sentence).
- **Fix:** the catalog pattern to apply (name it; a 1–3 line sketch is fine — but do NOT
  apply it).
- **Effort:** XS / S / M.

End with a short **"Recommended order"** (which fixes to do first for the biggest UX win) and
a one-line note on anything that needs a backend change or a device-only test (keyboard,
safe-area, throttled network).

## Guardrails

- Read-only. No file writes, no `npm run build`, no git, no PRs.
- Verify before reporting; prefer a few high-confidence findings over a long noisy list.
- If the user then says "apply" / "fix it", hand off to the `miniapp-optimize` skill (which
  applies fixes dev-first).
