# Contributing to WisewareOrg

This is the contributing guide for every repository in WisewareOrg. No repository carries one of its
own ([PROC-020](PROCESS.md#proc-020--organization-contributing-guide)). What a repository is, how to
set up a clone and how to run its checks are in that repository's README. The standards the work is
held to are in the [development plan](DEVELOPMENT-PLAN.md).

## Start from an issue

Open an issue in the repository before you branch: the branch is named from it. The requirements a
branch, its issue and its pull request must meet are in [`PROCESS.md`](PROCESS.md) § "Branches,
tickets and pull requests", and the gates check them on every pull request.

A closing keyword such as `Closes #N` records the issue in the pull request's Development field only
when the pull request targets the default branch. A pull request into any other branch has its issue
linked by hand
([PROC-006](PROCESS.md#proc-006--development-link)).

## Getting a change merged

Size a change by what a reviewer can read in one sitting, and keep the diff to the files the change
intends.

A pull request lands as one squash commit: its subject is the pull request's title, and its body is
the branch's commit messages. Put the reasoning for a change in its commit messages.

Reviewers judge a pull request against the
[reviewer mandates](https://github.com/tjwise99/dotfiles/tree/main/claude/reviews); read them before
asking for review.

## Decisions and documentation

When a decision is made, read the [ADR template](ADR-TEMPLATE.md): it says whether the decision
earns a decision record, what one holds, and how one is revised and cited. A maintained tool is
preferred to code of our own; a piece built instead says why no tool fits.

A check is trusted only after it has been seen to fail: seed the defect it exists to catch, confirm
the seed landed, and confirm a valid input spelled differently still passes. A check stands in for
a human review, which is why tool qualification exists (RTCA DO-178C § 12.2.1; RTCA DO-330).

Cite an issue, pull request or requirement by its number and its name, and a decision record as
the ADR template says. Cite a section by its heading, never by line number, with a link that
resolves.

## Public repositories

Every WisewareOrg repository is public. No tracked file — document, test fixture or comment — holds
an identifier of a real device, network or site: an address, hostname, SSID, MAC, serial number,
machine-id, or key material or its hash. Real values stay in gitignored files, and a test that needs
an address uses a documentation address.
