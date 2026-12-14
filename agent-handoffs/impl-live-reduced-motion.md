# Implement #42: Live reduced-motion reaction + cheaper frames

Goal: Respect OS reduced-motion changes mid-session; cut per-frame costs. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/42

Verified current state: `reduceMotion` is a boolean read once (script.js top) and captured by value in closures — hero loop, build (via its own `live` var), spin sets (setSpin reads the flag at call time but already-on sets keep spinning), kit stills, Skypro parallax scroll gate, landing pad, reveal. CSS media queries already react live. Per-frame waste: hero `colors()` calls getComputedStyle every frame; build render() writes viewBox/meter then reads getBoundingClientRect (layout thrash); additionally the flight-rail scroll handler is unthrottled (reads offsetTop/scrollHeight + writes marker per scroll event, unlike the RAF-guarded build/Skypro handlers).

Acceptance criteria:
- [ ] Hero colours read once and on resize, not per frame (instrument or code-evidence)
- [ ] Build tween reads layout BEFORE writing in each frame
- [ ] Flight-rail scroll handler RAF-throttled like the other scroll handlers
- [ ] Turning OS reduced-motion ON mid-session (no reload) stops JS animations: hero loop, build assembly (shows assembled/no-build state), any spinning props, kit prop spin, Skypro parallax transforms cleared/stopped; turning it OFF resumes them (hero/build/spin functional again without reload)
- [ ] Enumerate every reduceMotion consumer in your report with how each now reacts live
- [ ] No visible animation change in normal (no-preference) mode
- [ ] Asset version bumped to exactly `20261121v` in both index.html hrefs

Constraints: script.js only (+ version lines). Keep the change minimal: a MediaQueryList with a change listener updating the shared flag and poking each feature's existing start/stop paths — no redesigns. Note the whole script is now guard()-wrapped per feature (#53): your listener registration must survive a feature failure (register it independently of feature guards). Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, consumer-by-consumer table, browser evidence toggling reduced-motion mid-session both ways (hero pixel/static sample, spinning class, build no-build on/off), hero getComputedStyle count evidence, residual risks.
