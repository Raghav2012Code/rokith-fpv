# Implement #53: One failing JS feature cannot blank the page

Goal: Fault isolation in script.js so any single feature failure leaves all content visible and other features working. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/53

Verified current weakness: `.js .reveal` content starts at opacity 0; the code that adds `.in` sits near the end of the script after many unguarded feature IIFEs. One throw early (e.g. `$('age').textContent` on a missing id, at the very top) halts everything below → permanently blank reveal sections. Guards exist on some features, inconsistently.

Acceptance criteria:
- [ ] If any single feature initializer throws, every other feature still initializes (each feature isolated — e.g. its own try/catch — with errors surfaced to console, not swallowed silently into nothing)
- [ ] Reveal sections become visible regardless of failures in unrelated features (registration independent of other features' success)
- [ ] Age/year lookups fail silently when their element is absent instead of aborting the script
- [ ] Behaviour otherwise unchanged for all features (no visual/event changes)
- [ ] Asset version bumped per README: change `20261121s` to `20261121t` in BOTH hrefs in index.html (exact value — parallel agents share it)

Constraints: script.js structure/guards + the two version hrefs ONLY. Smallest change that achieves isolation — no refactors of feature internals, no behaviour tweaks. Work in your assigned worktree/branch only; commit there; do not push or open a PR (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, `node --check` result, AND forced-failure evidence: copy the site to F:\Temp\opencode, break one early feature there (e.g. remove an id it needs), serve it, and show reveal content still becomes visible + another feature (menu or dialog) still works (screenshot description / DOM assertions). Residual risks.
