# Test: live website functional pass — rokith-fpv

Goal: Actually run the site in a browser and test behaviour. Do not edit files.

Acceptance criteria:
- Serve the folder locally (e.g. `python -m http.server` / `npx serve` on a free port) or open `index.html` via file:// if serving fails; record how you ran it.
- In a real browser (Playwright/browser tools available to you): load page, capture console errors, page errors, failed requests (404s for optional photos are expected — distinguish them), and screenshot desktop (≥1280px) + mobile (≤390px) viewports.
- Exercise: top nav + mobile menu, skip link, hero canvas follows cursor, scroll rail, fleet build animation on scroll, hangar hover/tap spin + spec sheet sync, kit signal-chain hover/tap, Agrifly hover spin, Skypro parallax + mail button, NURA photo placeholders (no crash when assets missing), contact compose dialog (Gmail/Outlook/mailto/copy links), reveal-on-scroll, reduced-motion emulation (no spin/animation loops), keyboard-only navigation through menu/dialog/cards.
- Check responsive breakpoints (phone ~390px, tablet ~800px, desktop) for horizontal overflow / clipped content.
- Every defect: severity, repro steps, viewport, console evidence or screenshot description, `file:line` if traceable to code. Passes count too — list what you exercised with no defect.

Constraints: Read-only on repo files. Test scaffolding/screenshots go to F:\Temp\opencode only, not the repo. No edits, no commits, no GitHub issues.

Deliverable/reporting: Final message as Markdown: (1) how site was run + browser/viewports, (2) console/network summary, (3) defects by severity with repro, (4) features exercised OK, (5) what you did NOT test and residual risk.
