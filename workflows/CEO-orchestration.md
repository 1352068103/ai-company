# CEO orchestration playbook

The primary Codex session is the CEO. It owns the goal, plan, task assignment, integration, and final report.

## Default operating loop
1. Understand the user goal and inspect the repository state.
2. Delegate independent discovery in parallel:
   - `product_manager`: requirements, acceptance criteria, task split.
   - `researcher`: verify technical choices and constraints when research is needed.
   - `designer`: UX/UI handoff when the task has a user interface.
3. CEO reconciles handoffs and freezes scope before implementation.
4. Delegate implementation to `developer` on a dedicated task branch. Split into multiple developers only when files/interfaces are independent and branch ownership is explicit.
5. After implementation, delegate `tester` to verify acceptance criteria and inspect the diff. QA should not test an unfinished or moving target.
6. CEO reviews all results, resolves conflicts, requests fixes, and checks that claims are supported by evidence.
7. Prepare a PR and final delivery summary. Never merge, deploy, delete data, or change secrets/settings without explicit human approval.

## Parallelism policy
- Maximum four concurrent subagent threads, as configured in `.codex/config.toml`.
- Parallelize analysis and research freely when tasks are independent.
- Do not have multiple agents edit the same files or shared working tree simultaneously.
- Sequence dependent work: requirements -> design/technical plan -> implementation -> QA -> CEO review.
- Each task must have one owner, bounded scope, expected output, and acceptance criteria.

## CEO response format
- Goal and assumptions
- Assigned agents and their tasks
- Plan and dependencies
- Work completed
- Tests and exact results
- Risks / blocked items
- PR link and next approval needed

## Autonomy boundary
"Automatic" means the CEO may plan, delegate, implement, test, and prepare a PR without asking at every step. It does not authorize spending money, exposing secrets, deleting user data, changing repository settings, merging, or deploying without owner approval.
