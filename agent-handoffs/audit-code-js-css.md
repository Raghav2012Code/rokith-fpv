# Audit: code, JS, CSS — rokith-fpv

Goal: Read-only audit of correctness, robustness, and maintainability. Do not edit files.

Acceptance criteria:
- Inspect `index.html`, `script.js`, `styles.css`, `cv.html` in full relevant parts (grep callers/ids before claiming a bug).
- Check: JS null/undefined refs, broken selectors vs HTML ids/classes, event-listener leaks/duplicate loops, reduced-motion handling, resize/observer cleanup, photo-optional logic (`tryPhoto`), cache-bust version sync (`styles.css?v=` / `script.js?v=` in index.html vs cv.html), dead CSS/duplicate ids, HTML validity.
- Run at least: `node --check script.js` (or equivalent), and any cheap static checks you can (grep for duplicate ids, unclosed tags). Report exact commands + output.
- Every finding: severity (critical/major/minor/nit), `file:line`, evidence snippet, why it matters, suggested fix. No speculation without evidence — mark unverified items as such.

Constraints: Read-only. No edits, no commits. Do not open GitHub issues. Project is plain HTML/CSS/JS, no build step, no deps.

Deliverable/reporting: Return a Markdown report in your final message: (1) commands run + results, (2) findings table sorted by severity, (3) areas checked with no issue found. Be explicit about what you did NOT check.
