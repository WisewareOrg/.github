# WisewareOrg process

These requirements apply to every repository in WisewareOrg. Each restates, in a form a gate can
check, a rule of the [development plan](DEVELOPMENT-PLAN.md), names the plan section it derives
from, and names the gate that enforces it. Where a requirement and the plan differ, the plan
governs. The branch prefixes `renovate/` and `dependabot/` stand, for the gates, for a pull request
opened by an automated dependency-update tool; a branch with such a prefix that no such tool opened
is still bound by every requirement. How to take part is [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Branches, tickets and pull requests

### PROC-001 — Branch name

The head branch of a pull request shall be named `<type>_<number>-<name>`: `<type>` one of the
ticket types (PROC-010); `<number>` its issue's number, a positive integer with no leading zero;
`<name>` one or more words, each made up of lowercase letters and digits, joined by single
underscores.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-003 — Open issue

A branch's number shall name an open issue — not a pull request — in the same repository.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-004 — Type label

The branch's issue shall carry exactly one label from the ticket types (PROC-010), the one named by
the branch's type. Labels outside the ticket types are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-005 — Milestone

The branch's issue shall carry an open milestone.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control); [§4.3 Milestones and
tracking](DEVELOPMENT-PLAN.md#43-milestones-and-tracking)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-006 — Development link

A pull request shall have its head branch's issue among the issues recorded in its Development
field. Other linked issues are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-007 — Default-branch parent

A pull request targeting the default branch shall come from a head branch whose issue has no parent
issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control); [§4.2 Stages and
transition criteria](DEVELOPMENT-PLAN.md#42-stages-and-transition-criteria)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-008 — Integration-branch parent

A pull request targeting a branch other than the default branch shall target a branch named per
PROC-001, and its head branch's issue shall be a sub-issue, in the same repository, of the target
branch's issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control); [§4.2 Stages and
transition criteria](DEVELOPMENT-PLAN.md#42-stages-and-transition-criteria)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### PROC-009 — Pull-request title

A pull-request title shall be a Conventional Commits 1.0.0 subject (`type: subject` or
`type(scope): subject`, as the gate checks it with `@commitlint/config-conventional`), and shall not
be a `fixup!`, `squash!` or merge subject. A pull request whose head branch begins with
`dependabot/` is exempt.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [pr-title](https://github.com/WisewareOrg/wise-ci/tree/main/pr-title)

### PROC-010 — Ticket types

The ticket types are `task`, `bug`, `design` and `process`.

Derives from: [§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

## Repository settings

### PROC-011 — Repository floor

Each repository's settings shall meet at least those stated in
[`repository-floor.yml`](repository-floor.yml).

Derives from: [§11.3 Levels of control and change
authority](DEVELOPMENT-PLAN.md#113-levels-of-control-and-change-authority)

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

### PROC-012 — Default-branch pull requests

Changes shall reach the default branch only by pull request.

Derives from: [§11.3 Levels of control and change
authority](DEVELOPMENT-PLAN.md#113-levels-of-control-and-change-authority)

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

### PROC-013 — Default-branch deletion

The default branch shall not be deleted.

Derives from: [§11.3 Levels of control and change
authority](DEVELOPMENT-PLAN.md#113-levels-of-control-and-change-authority)

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

### PROC-014 — Default-branch force-push

The default branch shall not be force-pushed.

Derives from: [§11.3 Levels of control and change
authority](DEVELOPMENT-PLAN.md#113-levels-of-control-and-change-authority)

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

## Repository contents

### PROC-020 — Organization contributing guide

A repository other than WisewareOrg/.github shall carry no contributing guide of its own: no file
named `CONTRIBUTING`, with any extension and in any letter case, at its root or in `docs/` or
`.github/`. GitHub then serves [`CONTRIBUTING.md`](CONTRIBUTING.md) from this repository to it.

Derives from: [§14.1 The document set](DEVELOPMENT-PLAN.md#141-the-document-set)

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)
