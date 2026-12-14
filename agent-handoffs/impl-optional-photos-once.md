# Implement #41: Optional photos requested once, drawing retired on swap

Goal: Dedupe optional-photo probes and clean up replaced drawings. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/41 (note: issue text says 7 requests — stale; now 15 attempts / 14 unique URLs per load: portrait, 5 drone photos with Agrifly requested twice, 7 NURA, Skypro logo. None of the files exist yet.)

Verified current weakness: tryPhoto() has no cache. When assets/drones/agrifly.jpg eventually exists, the project card's art.replaceWith(img) leaves its spin set registered (shared rAF keeps updating detached blades) and hover/focus listeners attached to the detached SVG. Note the same Image node cannot live in two places — hangar spec photo and project card both use the Agrifly URL with different alt text, so sharing must be at the load-result level (probe once, then per-callsite img), not a shared DOM node.

Acceptance criteria:
- [ ] Each photo URL network-requested at most once per page load; result (loaded or missing) shared by all callsites for that URL
- [ ] When a photo replaces a drawing: spin stopped AND unregistered from the shared set, hover/focus listeners removed (no detached-node animation)
- [ ] Layout with photos missing unchanged; verified by screenshot with a temporary test photo present (then test photo deleted, not committed)
- [ ] Asset version bumped to exactly `20261121u` in both index.html hrefs

Constraints: script.js tryPhoto + its callsites (portrait, hangar, Agrifly card, NURA, Skypro logo) only (+ version lines). Preserve each callsite's alt text and existing DOM behaviour. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, request-count evidence (performance entries or server log showing ≤1 per URL), missing-photos regression (placeholders intact), test-photo screenshot evidence + spin-stop observation, confirmation test photo removed (`git status` clean of it), residual risks.
