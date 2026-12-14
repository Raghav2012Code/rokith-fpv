# Implement #39 + #35: Stylesheet hygiene and one mono type scale

Goal: Token/class/dead-rule cleanup (#39) and mono type scale + real weights (#35), no visual change except stats-row alignment and the intended mono-size consolidation. Issues: https://github.com/abivan100-stack/rokith-fpv/issues/39 and https://github.com/abivan100-stack/rokith-fpv/issues/35

Verified current state:
- `--top: 56px` token exists but is bypassed: hard-coded `top:56px` (sticky build stage), `calc(100svh - 56px)` (contact), script scroll maths (`innerHeight - 56`, `56 - rect.top` in build), plus magic `top:76px` (year tag) and `scroll-padding-top:72px` — preserve the same computed values via calc(var(--top) + …).
- Class collision: header `class="top"` vs SVG drone top faces `.qa .top` (emitted by prism()). Rename the HEADER class (e.g. `.site-head`) in index.html + CSS + the one JS selector `querySelector('.top')` in the menu code. Keep inner `.top-in` name unless it collides (it does not).
- Stats row collapses only ≤700px; 701–780px labels wrap unevenly (unverified visually — measure first).
- Dead/duplicate: two `.sr-only` definitions, no-op `counter-reset:none`, a no-op margin reset, two consecutive duplicate `@media (max-width:759px)` blocks, redundant button font-family. No `color-scheme` anywhere.
- Mono sizes in use: 10/10.5/11/11.5/12/13px, tracking .04–.2em; IBM Plex Mono loaded 400/500 only but weight 600 requested at ~4 sites (browser-faked bold). Heading-rule comment exceptions exist (.fl-stage h4 mono, .result h4, .sky-group h4, .nura-pod h4).

Acceptance criteria:
- [ ] Every top-bar-dependent CSS offset derives from var(--top) (same computed px); build scroll maths reads the token value from CSS instead of hard-coding 56 (fallback 56 if unreadable)
- [ ] Header and SVG top faces share no class name; mobile menu still works (JS selector updated)
- [ ] Stats numbers aligned at every width 320–1440px (measure dd tops at several widths incl. 760)
- [ ] Listed dead/duplicate rules removed or merged (grep-prove duplicates gone)
- [ ] Light colour scheme declared in CSS (`color-scheme: light`) and a meta tag
- [ ] Mono uppercase labels: at most two size custom properties + one tracking custom property, defined once in :root; NO half-pixel font-size values remain anywhere in styles.css
- [ ] Every mono weight used is actually loaded (add 600 to the Google Fonts request — preferred, preserves design — or drop rules to 500; state which)
- [ ] Heading-rule comment matches the CSS (bring exceptions in line OR document them as deliberate in the comment)
- [ ] Screenshots: #39 visual check at 375/760/1280 (no other change) and #35 before/after hero/results/hangar/contact desktop+phone
- [ ] Asset version bumped to exactly `20261121v` in both index.html hrefs

Constraints: styles.css + index.html (header class, meta colour-scheme, font link, version lines) + ONE selector line in script.js (menu querySelector). Nothing else. This is a wide mechanical refactor: keep every computed value identical except stats alignment and mono label sizes/weights. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, per-criterion evidence (grep counts, measured stats tops, font-request line), screenshot file paths (F:\Temp\opencode) for the sets above, menu/header browser check, residual risks.
