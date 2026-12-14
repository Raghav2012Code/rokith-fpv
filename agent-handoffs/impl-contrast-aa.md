# Implement #33: Primary buttons and accent labels pass WCAG AA

Goal: Every text-on-accent pair ≥4.5:1. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/33

Verified computed ratios (recompute yours and report): white on --accent #f04a00 = 3.69:1 (FAIL, current .btn.primary light theme); white on --accent-ink #b83800 = 5.83:1; ink on #f04a00 = 4.86:1 (Skypro primary already passes via .sky token override — do not break it). Also failing today: FP-02 brief-code hover #f04a00 on surface = 3.51:1; brief "File" stamp ≈3.73:1; white-on-accent small fills (flight-log WASTE tags, callout numerals).

Acceptance criteria:
- [ ] Every primary button (hero CTA, Agrifly CTA, Skypro (already passing), NURA, contact, dialog send buttons) ≥4.5:1 in default, hover, and focus states — state each changed pair's computed ratio in your report
- [ ] Small text on accent fills (flight-log tags, callouts) and brief-code accent hover + File stamp ≥4.5:1
- [ ] Brand orange still reads as the accent (non-text accent uses unchanged; medal discs untouched — they already pass)
- [ ] Asset version bumped per README cache-busting rule: change `20261121s` to `20261121t` in BOTH the styles.css and script.js hrefs in index.html (exact value `20261121t` — parallel agents use the same value to avoid conflicts)

Constraints: styles.css colour-token/usage changes + the two version hrefs in index.html ONLY. Do not touch other CSS rules or HTML. Work in your assigned worktree/branch only; commit there; do not push or open a PR (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, table of every changed pair with before/after computed ratios (script used), confirmation Skypro button still passes, residual risks.
