# ADR template

Every WisewareOrg repository follows this document. Read it when a decision is made: it says
whether the decision earns an architecture decision record (ADR), what an ADR holds, and how one is
revised and cited.

## What earns an ADR

An ADR records a decision about the system the repository builds. Which standards, processes and
development tools a repository uses is not such a decision. The organization's software development
plan ([`PROCESS.md`](PROCESS.md)) states the standards and processes, the organization's standard
for each language states its tools, and neither gets an ADR.

A decision about the system earns an ADR when it took a trade study, a spike, industry research, or
design work of that order, beyond the scope of an ordinary requirement. Nothing else asks for one.

- A choice with one viable option is a constraint, not a decision. It is stated in the document that
  governs its subject.
- A choice that an ordinary requirement would surface as a user need is a requirement. It is written
  in the repository's requirements, not in an ADR.
- A choice made without that work is a convention. It is written in the document that governs its
  subject (a README, a contract) and gets no ADR.
- A code change, a renamed file or flag, or a bumped version is none of these. It changes no ADR
  unless it changes what an ADR decided.

An ADR is written down before the code that carries it out.

## What an ADR holds

An ADR is the report of one decision analysis. **One decision**: if one part of it could change
while the rest stands, it is two decisions and two ADRs. It has six sections, in this order:

- **Question**: the decision to be made, the need behind it, the constraints, and the criteria every
  option is judged against. The criteria are fixed here, before any option is evaluated.
- **Options**: the viable choices, two or more.
- **Method**: how each option was evaluated against the criteria, named from the evaluation methods
  of NASA/SP-2016-6105 Rev 2 §6.8.1.2.3: simulation, a weighted trade-off matrix, a trade study
  (engineering, manufacturing, cost or technical opportunity), a survey, human-in-the-loop testing,
  extrapolation from field experience or a prototype, user review and comment, or testing.
  Qualitative evaluation and engineering judgement are methods too, scaled to the decision.
- **Evidence**: what the method found for each option against each criterion, written as it was
  found when the study was done. A version, a count or a measurement carries its date or its commit.
  A pointer into code is a commit permalink
  (`https://github.com/<org>/<repo>/blob/<sha>/<path>#L<n>`), never a path and line on a branch that
  moves.
- **Decision**: the option chosen, why the evidence supports it over the others, and the known costs
  it accepts.
- **Reopen if**: the finding that would overturn the decision.

**Not in an ADR**, because each of these changes when the code changes and the decision does not:

- how the choice is built or operated now: names of files, modules, classes, functions, flags,
  options and variables, and inventories, file lists and counts of the code as it stands. That
  belongs to the document that governs the code. Evidence about code *as the study found it* is
  different: it is dated or permalinked, and it stays.
- a later decision this one prompted. It is its own ADR if it meets the bar above, otherwise a
  sentence in the document that governs its subject.
- the state of work: ticket status, what is not built or not proven yet, "until X lands".
- behaviour another document specifies (a requirement, a README, a contract). The ADR names that
  document and does not restate it.

The test for a line: would it change if the code changed and the decision did not? Then it is not
in the ADR. Evidence written as found passes the test, because it changes only when the study is
redone. A *Revisions* line is history and is exempt.

**This repository's decision only.** Another repository appears only as the interface this one
relies on, stated in plain prose. An ADR never cites another repository's ADR.

**Stated plainly, with no attribution:** no marker naming who decided, and no quote of what someone
said. The record is the analysis and the decision.

## Revisions and citations

**An ADR is versioned, not frozen.** Merged text is revisable, and a change is a new rev rather than
a block appended to the old text. The rev is in the ADR's head, with one line per rev in its
*Revisions* section, newest first, saying what changed and the ticket that changed it. Prior text is
in git.

**A rev is a re-decision**: what was chosen, or the basis it rests on (the question, the options,
the method or the evidence), changed. A typo or a broken link is amended in place, with no rev. A
rev is burned once it reaches the default branch. While the current rev exists only off it, a change
amends that rev in place rather than adding the next, and a new ADR is rev 1 until it lands.

**A rev that changes what was chosen moves the `Decided` date with it**, because that date is when
the choice was taken, not when the work merged. A rev that changes only the basis leaves it.

**A citation pins a rev**: `ADR NNNN rev M`, never bare, and a link to an ADR is titled the same
way. Revving an ADR therefore reaches every document citing it, and each is reread and then updated
or re-decided rather than left to age silently. A *Revisions* line pins the rev it names
deliberately and keeps it when that ADR revs: it is the one citation never re-pinned. **Write an
illustrative example with `NNNN`, never a live number**: nothing distinguishes an example from a
citation.

**A citation names what the citing text relies on.** Code, a test or a document cites an ADR where
it relies on why something was chosen. It cites the requirement or the governing document for what
the code does. A rev still reaches the code through the requirement's own pin of the ADR and the
requirements tree's suspect links.

**A re-pin is not a rev.** When an ADR cites another that revs, the citing ADR's pin is updated and
the citing ADR is reread against the new rev. The re-pin alone does not rev it. If the reread
changes what the citing ADR decides, or the basis it rests on, that is a rev of its own.

**Supersession is expressed through revving.** The replacing ADR lands alongside, and the replaced
one takes a rev whose *Revisions* line records `superseded by ADR NNNN rev M`: wholly, with
`Status:` flipped, or in the named part. A decision simply gone is `deprecated`. An ADR whose
subject another document states (the development plan, a requirement, a README) is deleted.

## Files, numbers and the index

- An ADR is `docs/decisions/NNNN-<lowercase-slug>.md`, titled `# NNNN — <the decision, as an
  imperative>`. The slug stays when the title is reworded. A title never cites an ADR.
- **Numbers are contiguous from 0001.** Where ADRs merge or one is deleted, every citation of the
  removed ADR is first removed or re-pointed; then the ADRs after it are renumbered down, and every
  citation of a moved ADR is rewritten to its new number, all in the same change. A number
  identifies a document rather than a moment: a squash commit on `main` naming one cannot be
  amended, so a number in git history need not mean what it means here.
- `docs/decisions/README.md` holds a link here and the index: under the header
  `| # | Rev | Decision |`, one row per ADR, `| [NNNN](NNNN-<slug>.md) | <rev> | <the ADR's title,
  verbatim> |`.
- A new ADR takes the next number, copies the skeleton below, and adds its row.
- An ADR written to an earlier template is moved into this shape in one rev, whose *Revisions* line
  says the decision is unchanged. It is the one rev that is not a re-decision.
- Where a repository runs wise-ci's
  [`adrs`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/adrs) check, it holds the file
  names, the index, the rev pins and the one-rev-per-release rule. The rest of this document is the
  author's and the reviewer's to hold.

## Skeleton

```markdown
# NNNN — The decision, as an imperative

**Status:** accepted | superseded by NNNN | deprecated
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

## Sources

- NASA *Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2, §6.8 Decision Analysis: when a
  decision warrants formal analysis, criteria set before evaluating, the alternatives, the
  evaluation methods (§6.8.1.2.3), the selection and its report.
- ISO/IEC/IEEE 15288:2023: §6.3.3 Decision management process; §6.2.1 Life cycle model management
  process and Annex A Tailoring process, the processes an organization defines and each project
  tailors. This template reads them as the line between an ADR and the development plan.
- RTCA DO-178C: §4 Software planning process and §11.1-11.8, the plans and standards set before
  development, read the same way.
- M. Nygard, *Documenting Architecture Decisions* (2011): one decision per record.
- MADR 4.0.0: considered options and decision outcome; Consequences optional.
- AWS Prescriptive Guidance, *Using architectural decision records*: a record states the reason for
  a decision, not how it was implemented.
- O. Zimmermann, *Architectural Decisions — The Making Of* (2020): do not document everything; and
  *A Definition of Done for Architectural Decision Making* (2020): "decided between at least two
  options, and compared them (semi-)systematically".
