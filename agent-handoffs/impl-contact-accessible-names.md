# Implement #36: Contact accessible names match visible labels

Goal: WCAG 2.5.3 for contact controls. Issue: https://github.com/abivan100-stack/rokith-fpv/issues/36

Verified current state: brief links visibly read "Admissions" / "General enquiry" but aria-labels ("Email Rokith about his application (prefilled brief)" etc.) contain neither title. Email copy button accessible name is only "Copy". Copy status live region works today — keep it working.

Acceptance criteria:
- [ ] Each brief link's accessible name starts with its exact visible title and still says it opens a prefilled email (e.g. "Admissions — email Rokith about his application (opens a prefilled email)")
- [ ] Email copy button accessible name is "Copy email address"
- [ ] Copy status message still announced after copying (role=status untouched and functional)
- [ ] No other contact control's accessible name mismatches its visible label (check the whole contact section while you are there; fix only mismatches you find, report any extra one)

Constraints: index.html attributes in the contact section only. No CSS/JS changes, no `?v=` version-line changes. Work in your assigned worktree/branch only; commit there; do not push or open a PR (lead integrates).

Deliverable/reporting: Final message: branch + commit SHA, diff, before/after accessible names, how you verified the copy announcement still fires (browser click preferred), residual risks.
