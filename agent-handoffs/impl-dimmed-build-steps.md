# Implement #34: Dimmed content readable, build steps available to screen readers

Goal: Fix fleet build-step dimming/mobile hiding and kit hover dimming. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/34

Verified current state (computed): inactive build-step body text (muted at opacity .38) = 1.73:1, done (.62) = 2.61:1 — both fail 4.5:1. At ≤860px with JS, non-active steps are display:none (out of the a11y tree); with reduced-motion + JS they never get `.on`, so ALL steps vanish visually too (`.no-build` rules restore opacity/expansion but never display). Kit hover dims whole tags to opacity .25 (text ≈1.41–1.70:1).

Acceptance criteria:
- [ ] Inactive steps distinguished by colour/weight/non-text cue, text ≥4.5:1 vs background in upcoming, active, and done states (report computed ratios)
- [ ] At ≤860px all 7 steps are in the accessibility tree (visually-hidden technique for inactive steps — NOT display:none/visibility:hidden), while phone/tablet visual behaviour (one step shown at a time during scroll) is unchanged
- [ ] Reduced-motion at ≤860px: all steps visible/expanded (no-build expands), as on desktop
- [ ] Kit hover: tag text stays ≥4.5:1; only borders/badges/backgrounds dim
- [ ] Desktop build scroll animation and step highlighting still work
- [ ] Asset version bumped to exactly `20261121u` in both index.html hrefs (parallel agents share this value)

Constraints: styles.css fleet-build + kit rules and the two version lines in index.html ONLY. Do not change script.js step-toggling logic or class names. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, computed contrast table (before/after), browser evidence at 390px (a11y-tree/display state of all 7 steps) and 390px+reduced-motion (all visible), desktop build still animates, residual risks.
