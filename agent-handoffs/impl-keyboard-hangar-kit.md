# Implement #51: Hangar and kit controls operable by keyboard

Goal: Keyboard parity for hangar spin/highlight and kit signal-chain highlight. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/51

Verified current state: hangar drawings (`.craft` li) and spec cards (`.spec-card` li) respond only to pointerenter/leave/down — not focusable, no keyboard equivalent. Kit tags highlight only via pointerover/touch-tap on the stage. The Agrifly card already does this correctly with focusin/focusout — mirror that pattern. #40 (touch spin-down on scroll-away/outside-tap via IntersectionObserver + document pointerdown) just landed in the hangar block — build on it, do not change its behaviour. All underlying content is plain text, so nothing is hidden today; this ticket is operability of the interactive effects.

Acceptance criteria:
- [ ] Every hangar aircraft (drawing and its spec card) is Tab-reachable; focusing one spins it up and highlights the pair exactly like hover
- [ ] Focus moving between an aircraft's drawing and its own spec card keeps the pair lit (no flicker-off between partners); blur to elsewhere turns it off
- [ ] Every kit device tag is Tab-reachable; focusing a tag sets the same stage highlight as hovering it; blur clears it
- [ ] Focus is visibly styled on these controls (global :focus-visible outline exists — verify it actually shows on these elements, add minimal CSS only if it does not)
- [ ] Pointer/touch behaviour unchanged (incl. #40 scroll-away/outside-tap stop); reduced-motion still suppresses spin
- [ ] Asset version bumped to exactly `20261121v` in both index.html hrefs

Constraints: script.js hangar + kit sections (plus minimal styles.css focus rules only if needed) + version lines. Do not touch #40's stopAll/observer logic or the dialog. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, browser keyboard-evidence (Tab/focus sequence showing hangar pair lit+spinning and kit dataset.on set, blur clears, pointer regression spot-check), reduced-motion note, residual risks.
