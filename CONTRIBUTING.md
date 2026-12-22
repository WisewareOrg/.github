# Contributing to WisewareOrg

This is the contributing guide for every repository in WisewareOrg
([§14.1 The document set](DEVELOPMENT-PLAN.md#141-the-document-set)). It says how to carry out the
[development plan](DEVELOPMENT-PLAN.md), which states every rule the work is held to; this guide
adds none. What a repository is, how to set up a clone and how to run its checks are in that
repository's README.

## Start from an issue

Open an issue in the repository and name your branch from it, as
[§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control) says. The gates check the branch,
its issue and its pull request against [`PROCESS.md`](PROCESS.md) on every pull request.

A closing keyword such as `Closes #N` records the issue in the pull request's Development field only
when the pull request targets the default branch. A pull request into any other branch has its issue
linked by hand ([PROC-006](PROCESS.md#proc-006--development-link)).

## Getting a change merged

- Size the change as [§4.1 Model](DEVELOPMENT-PLAN.md#41-model) says, and split a larger one into
  sub-issues as [§4.2 Stages and transition
  criteria](DEVELOPMENT-PLAN.md#42-stages-and-transition-criteria) says.
- State the change's reach in the pull request's description
  ([§3.2 Reach of a change](DEVELOPMENT-PLAN.md#32-reach-of-a-change)).
- Write the reasoning for the change in the branch's commit messages: the pull request lands as one
  squash commit whose body they become
  ([§11.4 Change control](DEVELOPMENT-PLAN.md#114-change-control)).
- A reviewer judges the pull request against
  [§10.3 What a review judges against](DEVELOPMENT-PLAN.md#103-what-a-review-judges-against); read
  it before asking for review.

## Decisions and documentation

- When a decision is made, [§6.5 Decision records](DEVELOPMENT-PLAN.md#65-decision-records) says
  whether it earns a decision record, and [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) gives the form.
- Before writing a piece of your own, look for a maintained tool
  ([§6.4 Design principles](DEVELOPMENT-PLAN.md#64-design-principles), *Reuse before writing*).
- Before trusting a check you add or change, run it once against a seeded defect and once against
  a valid variant, and keep the record of that run with the change
  ([§8.10 Mocks, test code and test
  environments](DEVELOPMENT-PLAN.md#810-mocks-test-code-and-test-environments)).
- Cite issues, pull requests, requirements, sections and decision records as
  [§14.2 Rules](DEVELOPMENT-PLAN.md#142-rules) says.

## Public repositories

Every WisewareOrg repository is public. Keep identifiers of real devices, networks and sites out of
tracked files, and use a documentation address in tests, as
[§13.3 Secrets and identifiers](DEVELOPMENT-PLAN.md#133-secrets-and-identifiers) says.
