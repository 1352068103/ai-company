# Collaboration workflow

## Task lifecycle
1. **Plan:** PM creates or updates a GitHub Issue with scope and acceptance criteria.
2. **Design:** Designer writes a handoff when UI/UX work is needed.
3. **Split:** CEO assigns independent tasks and names one owner for each.
4. **Branch:** Each implementation task uses its own branch, e.g. `feat/<issue-number>-short-name`.
5. **Build:** Developer makes focused commits and runs relevant checks.
6. **Verify:** QA tests the branch or PR and records results.
7. **Review:** CEO reviews the PR, requests changes if needed, and approves.
8. **Integrate:** An authorized human/release owner merges after checks pass.

## Parallel work rules
- Parallelize tasks only when their files/interfaces are sufficiently independent.
- Assign explicit file ownership for each concurrent task.
- If two tasks need the same file, sequence them or agree on a shared interface first.
- Use separate branches or Git worktrees; never have agents blindly commit to the same working directory.
- Rebase/update branches carefully and resolve conflicts deliberately.

## Branch and PR conventions
- Branch: `feat/<issue>-<slug>`, `fix/<issue>-<slug>`, or `docs/<slug>`.
- PR title: `<type>: <short description>`.
- PR body includes summary, issue link, test plan, screenshots for UI changes, and risks.
- Protect `main` with review and checks when project maturity warrants it.

## Initial setup checklist
- [ ] Agree on the first product idea and target user.
- [ ] PM creates the first issue with acceptance criteria.
- [ ] Inspect repository and choose the actual stack before implementation.
- [ ] Add project-specific build/test commands to README.
- [ ] Configure CI only after the stack is known.
