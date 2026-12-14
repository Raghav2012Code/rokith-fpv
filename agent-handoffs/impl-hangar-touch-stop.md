# Implement #40: Touch-spun aircraft stops when scrolled away or tapped outside

Goal: Hangar spin lifecycle on touch. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/40

Verified current state: touch tap toggles via the hangar's pointerdown handler (tapping same aircraft already toggles off; tapping another switches). Nothing stops the spin on scroll-away or outside tap; the shared spin rAF keeps redrawing blades while any set is on (spinTick already goes idle when all sets are off). Hero/kit/landing-pad already pause offscreen via IntersectionObserver; hangar does not. Keyboard support is a separate ticket (#51) — do not do it here.

Acceptance criteria:
- [ ] When the hangar leaves the viewport, the active aircraft spins down and the shared loop stops (nothing else spinning)
- [ ] Touch tap outside the hangar (lineup + spec sheet) spins the active aircraft down
- [ ] Tap same aircraft still toggles off; tap another still switches
- [ ] Mouse hover behaviour unchanged; reduced-motion still suppresses spin entirely
- [ ] Asset version bumped to exactly `20261121u` in both index.html hrefs

Constraints: script.js hangar section only (+ version lines). Reuse the existing pair()/setSpin() machinery; smallest change. Work in your assigned worktree/branch only; commit there; do not push/PR or touch GitHub issues (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff stat, browser touch-evidence (tap spins → scroll away stops → tap outside stops → toggle/switch still work; blade `d` attribute or class as observable), mouse-hover regression check, residual risks.
