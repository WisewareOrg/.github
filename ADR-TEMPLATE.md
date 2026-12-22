# ADR template

The form of an architecture decision record (ADR) in a WisewareOrg repository. It implements
[§6.5 Decision records](DEVELOPMENT-PLAN.md#65-decision-records) of the development plan, which
states when a decision earns an ADR, what an ADR holds, and how one is revised and cited. This
document gives the form only.

## Files, numbers and the index

- An ADR is `docs/decisions/NNNN-<lowercase-slug>.md`, titled `# NNNN — <the decision, as an
  imperative>`. The slug stays when the title is reworded.
- `docs/decisions/README.md` holds a link here and the index: under the header
  `| # | Rev | Decision |`, one row per ADR, `| [NNNN](NNNN-<slug>.md) | <rev> | <the ADR's title,
  verbatim> |`.
- A new ADR takes the next number, copies the skeleton below, and adds its row. Numbering and
  renumbering follow [§6.5 Decision records](DEVELOPMENT-PLAN.md#65-decision-records). A number
  identifies a document rather than a moment: a squash commit on `main` naming one cannot be
  amended, so a number in git history need not mean what it means here.
- The revision is the head's `**Rev:**` line, and each revision has one line in *Revisions*, newest
  first: `- **rev N** — YYYY-MM-DD — <what changed> (#N <ticket name>).` A replaced ADR's line
  records `superseded by ADR NNNN rev M`, or `superseded in part by ADR NNNN rev M`.
- A citation is written `ADR NNNN rev M`, and a link to an ADR is titled the same way.
- *Status* is `accepted`, `superseded by NNNN`, `superseded in part by NNNN` or `deprecated`.
  *Decided* is the date the choice was taken, with the study that settled it.
- *Method* names its evaluation method from NASA/SP-2016-6105 Rev 2 §6.8.1.2.3, as [§6.5 Decision
  records](DEVELOPMENT-PLAN.md#65-decision-records) lists them.
- Where a repository runs wise-ci's
  [`check-adrs`](https://github.com/WisewareOrg/wise-ci/tree/main/check-adrs), it holds the file
  names, the index, the revision pins, and that a change takes an ADR at most one revision past its
  revision on the default branch. The rest of [§6.5 Decision
  records](DEVELOPMENT-PLAN.md#65-decision-records) is the author's and the reviewer's to hold.

## Skeleton

```markdown
# NNNN — The decision, as an imperative

**Status:** accepted | superseded by NNNN | superseded in part by NNNN | deprecated
**Decided:** YYYY-MM-DD (the study that settled it: the spike, issue or pull request)
**Rev:** 1

## Revisions

- **rev 1** — YYYY-MM-DD — first written (#N ticket name).

## Question

The decision to be made, the need behind it, the constraints, and the criteria, fixed before any
option was evaluated.

## Options

The viable choices, two or more.

## Method

How each option was evaluated against the criteria, named from NASA/SP-2016-6105 Rev 2 §6.8.1.2.3.

## Evidence

What the method found for each option against each criterion, as it was found: dated, with commit
permalinks into code.

## Decision

The option chosen, why the evidence supports it over the others, and the known costs it accepts.

## Reopen if

The finding that would overturn this decision.
```
