# Implement #38: 44px tap targets on coarse pointers

Goal: Every interactive control ≥44×44px hit area on touch screens. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/38

Verified current state: no `(pointer: coarse)` rule exists anywhere. Undersized today: email copy button (min-height 32px), compose-dialog close (40×40), back-to-top link ≈30px, "Used in" proof links ≈30px, flight-log superscript reference links ≈21–22px. Passing already: brand/nav/menu, mobile nav links, contact comms links, briefs. `.btn` exact rendered height is unverified — measure it.

Acceptance criteria:
- [ ] Under `@media (pointer: coarse)`, every link/button hit area ≥44×44px (invisible padding/expanded hit area is fine where visuals must stay small)
- [ ] Desktop (fine pointer) visual layout pixel-unchanged
- [ ] No two hit areas overlap (verify by rectangles, including inline/prose links if you enlarge them)
- [ ] Asset version bumped to exactly `20261121u` in both index.html hrefs

Constraints: styles.css only (one coarse-pointer block preferred) + the two version lines. Do not restyle anything for fine pointers. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, inventory table of controls measured (selector, before→after px under coarse emulation, how measured — Playwright touch/coarse context preferred), overlap check result, desktop-unchanged evidence, residual risks. If any control genuinely cannot reach 44px without overlap/layout damage, report it with measurements instead of forcing it.
