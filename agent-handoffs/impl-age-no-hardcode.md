# Implement #32: Stop hard-coding the age

Goal: No stale age anywhere on the page. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/32

Verified facts (do not re-derive): today the JS facts panel computes 17 (born 2009-12-12, script.js) while meta description + hero lede say "16-year-old". Site podium count is 15 (7 gold + 3 silver + 5 bronze) — the issue text says 14, which is stale; use 15.

Acceptance criteria:
- [ ] No hard-coded age number in meta description or hero lede (remove the number from copy — simplest — do not add new JS age-fillers)
- [ ] No-JS fallback cannot show a wrong age either (the facts-panel age fallback must be age-neutral text that JS replaces when present); page reads correctly with JS disabled, no empty gap
- [ ] Meta description ≤155 characters (compute and report exact length) and still mentions FPV pilot, robotics builder, Chennai, 15 podium finishes
- [ ] Age in facts panel still computed correctly by JS when JS is on

Constraints: HTML copy only. Do NOT touch styles.css/script.js or the `?v=` asset-version lines. Do not change any other copy. Work in your assigned worktree/branch only; commit there; do not push or open a PR (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, exact meta description + character count, grep evidence that no hard-coded age remains in meta/lede/fallback, how you verified no-JS reading, residual risks.
