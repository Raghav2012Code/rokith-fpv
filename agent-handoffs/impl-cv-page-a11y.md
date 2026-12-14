# Implement #37: HTML CV page accessible, phone-readable, unindexed, documented

Goal: Fix cv.html accessibility/usability + docs, without changing CV content or print layout. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/37

Acceptance criteria:
- [ ] Links underlined with a thin underline that prints cleanly (screen affordance without wrecking print)
- [ ] Results table has Date / Event / Prize header cells with scope="col" (visually hidden if needed so printed design is unchanged)
- [ ] Content after the header wrapped in a `<main>` landmark
- [ ] Screen-only media query: readable at 375px, no horizontal scroll; print/PDF layout unchanged (210mm A4 print block intact)
- [ ] `<meta name="robots" content="noindex">` present
- [ ] Root README gains a CV section: PDF is generated from cv.html, and how (follow the how-to already commented in cv.html if present); assets/README.md lists Rokith-Kumaar-CV.pdf

Constraints: cv.html structure/CSS + the two READMEs only. No wording/content changes to the CV itself (content alignment is a later ticket). No external assets. Work in your assigned worktree/branch only; commit there; do not push or open a PR (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, evidence per criterion (grep lines), browser check at 375px (no horizontal scroll; how verified), confirmation print block unchanged, residual risks.
