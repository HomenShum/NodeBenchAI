## Summary

-

## Validation

- [ ] `npx tsc -p convex --noEmit --pretty false`
- [ ] `npx tsc --noEmit --pretty false`
- [ ] `npm run build`
- [ ] Browser or API smoke for changed surface:

## Release Notes

- Required checks expected: `Typecheck`, `Runtime smoke`, `Build`, `Tier B vs preview URL`
- If checks do not attach, follow `docs/runbooks/GITHUB_ACTIONS_OPERATIONS.md`.

<!-- BEGIN portfolio-visual-evidence -->
## Visual evidence

- **Task / reviewer decision:** <!-- Link the task-board card and name what the reviewer should decide. -->
- **Before → after:** <!-- For UI, embed the two actual running-app captures here and explain what changed. Use [UI] in the title. Same role, fixture, route, state and viewport; give the exact before/after builds. Label a mockup Illustrative and an absent capture Unverified. -->
- **Proof:** <!-- Link a correlated assertion, trace, or reproducible receipt, with environment and result. For backend/docs-only, say “No product UI impact” and supply the relevant check instead. -->
- **Remaining gap:** <!-- Write any unverified state and the next owner/action. Keep private evidence out of public PRs. -->

[Visual handoff standard](https://github.com/HomenShum/BetterPRHandoff/blob/c05e7919ec261bd92071a56840577eb282720c9e/references/visual-handoff.md)
<!-- END portfolio-visual-evidence -->
