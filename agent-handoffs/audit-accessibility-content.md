# Audit: accessibility, content consistency, SEO/perf — rokith-fpv

Goal: Read-only audit. Do not edit files.

Acceptance criteria:
- Inspect `index.html` and `cv.html` fully; cross-check against open GitHub issues (#32–#49) via `gh issue list` — confirm which are still present in code, do not duplicate closed/fixed claims.
- Accessibility: contrast (compute ratios for primary button / accent text on their backgrounds from styles.css), focus visibility, accessible names vs visible labels, tap-target sizes (<44px on touch), aria-hidden on interactive/focusable elements, heading order, alt text, `prefers-reduced-motion`, keyboard operability of menu/dialog/hangar/kit controls.
- Content: site vs CV agreement (skills list, WRC 2024 month, Vadiva ₹5,00,000 prize context, Agrifly "AI-powered" claim, CleanSight description), hard-coded age (meta description/hero lede vs JS-computed `#age`).
- SEO/perf/meta: OG/canonical/Person schema/sitemap/icons presence, font loading, image sizes/formats in `assets/skypro/`.
- Every finding: severity, `file:line`, evidence (quote or computed ratio), suggested fix. Mark unverified items explicitly.

Constraints: Read-only. No edits, no commits, no GitHub issues/comments.

Deliverable/reporting: Final message as Markdown: (1) checks run, (2) findings sorted by severity with file:line, (3) open-issue cross-check table (#32–#49: confirmed still present / already fixed / not verifiable), (4) what you did NOT check.
