# Implement #52: Compose dialog keeps focus inside while open

Goal: Fix the one-Tab focus leak to `<body>` in the compose dialog. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/52

Verified current behaviour (browser-tested): dialog opens via native showModal (background inert, no background control reachable), close returns focus to opener — but tabbing past the last control lands focus on BODY for one stop before re-entering the dialog, in both Tab and Shift+Tab directions.

Acceptance criteria:
- [ ] With dialog open, Tab/Shift+Tab cycle only within dialog controls — focus never reaches `<body>` or background
- [ ] All dialog controls remain reachable in order; skip disabled/hidden controls if any exist
- [ ] Close by any route (Escape, close button, send/copy actions) still returns focus to the opener (existing behaviour, keep)
- [ ] Mouse/touch behaviour unchanged
- [ ] Asset version bumped to exactly `20261121u` in both index.html hrefs

Constraints: script.js compose-panel section only (+ version lines). Smallest change (e.g. a Tab keydown handler on the dialog wrapping first/last focusable). Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, browser keyboard-evidence (recorded focus sequence over ≥2 full cycles in both directions showing no BODY stop, plus close-returns-focus check), residual risks.
