# Software development plan

How software is developed in WisewareOrg: what is written down, in what order, and what each
written thing must be. Every repository follows it. Its practices are taken from published
standards, named at the end of each section, and from decisions the organization has made, marked
as such. It uses the standards as method and claims conformance to none.

The aim is good, simple software, built quickly. Where two ways of working give the same quality,
this plan takes the lighter one.

## Principle

**What will be built is written down before it is built.** Each step of the work produces a written
record. That record is the input to the next step and the thing the result is checked against.

## Terms

| Term | Meaning |
|---|---|
| Need | What a user wants of the product, and why |
| Requirement | One thing the product shall do so that a need is met |
| Process requirement | One thing a repository or a change shall meet. The PROC items under Change control are process requirements, and a check enforces each |
| Verification item | A test case that shows a requirement is met |
| Requirements tree | The needs, requirements and verification items of a product, with the trace between them |
| Design | The parts of a product, what each is responsible for, and how they connect |
| Test case | For one objective: the conditions, the inputs and the expected results. It says what is shown, not how the test is carried out |
| Tier | A level at which tests run |
| Kind of test | What a test looks for, such as function, load or security |
| Check | Anything automation runs against a change and that passes or fails: a test, or an analysis of the code or the repository |
| Mock | Anything that stands in for a real part in a test |
| Defect | Behaviour of the product that contradicts an accepted requirement, or that is wrong and that no requirement covers; or a repository's shortfall against this plan |

## The order of work

| Step | What is written down | It is checked against |
|---|---|---|
| 1. Need | What a user wants of the product, and why | The user |
| 2. Requirement | What the product shall do to meet the need | Its need |
| 3. Design | The change to the product's design | Its requirements |
| 4. Test cases | The cases that will show each requirement is met and each part of the design works | Its requirements and its design |
| 5. Tests | The test cases as tests, seen to fail | The test cases |
| 6. Code | The least code that makes the tests pass | Its tests and its design |
| 7. Review | Findings, and how each was resolved | This plan |

- **ORD-1.** A step starts from the record of the step before it.
- **ORD-2.** The needs and requirements a change adds or alters are reviewed and accepted before
  design or code proceeds against them. An item is accepted when its status in the tree says so
  and it carries the record of its review.
- **ORD-3.** A change to behaviour a requirement states changes the requirement first, then the
  test cases, then the tests, then the code.
- **ORD-4.** Code is written only to make a failing test pass, and only as much as that takes.

Source: NPR 7150.2D chapter 4 (the life cycle); ECSS-E-ST-40C Rev.1, ECSS-E-ST-40_0860036 (the
requirements are approved at a review of their own); ISTQB Foundation Level Syllabus v4.0.1 §2.1.3
(tests defined before the code); Beck, "Canon TDD". Organization decisions: ORD-2's timing, ORD-3.

## Requirements

### What the requirements tree holds

- **REQ-1.** The requirements tree holds the needs of the product itself: what it does for its
  user, including its function, its performance, how it is operated and the protection it gives
  its user. It is kept light.
- **REQ-2.** The tree has three levels, each traced to the one above: needs, requirements and
  verification items.
- **REQ-3.** Other obligations are written in the document that owns them, and not in the tree:

| Obligation | Where it is written |
|---|---|
| The security process: the threats named, and how the product is kept up to date | `SECURITY.md` |
| Data and interfaces, between parts and to the outside | The interface definition in the source, named in `docs/ARCHITECTURE.md` |
| How the product is structured | `docs/ARCHITECTURE.md` |
| What the repository's checks enforce | `docs/CI.md` |
| How code in a language is written | The organization's standard for that language |

### How a requirement is written

These rules govern the needs and requirements in a product's tree.

- **REQ-4, one obligation.** A requirement is one *shall* statement with one subject and one
  verifiable obligation.
- **REQ-5, what, not how.** A requirement says what is needed, never how it is provided. No
  requirement says "use a linked list".
- **REQ-6, measurable.** A requirement that states a quantity states it with its unit and
  tolerance.
- **REQ-7, unambiguous.** A requirement uses no open-ended term ("as appropriate", "etc.",
  "and/or") and no unverifiable term ("fast", "robust", "easy", "sufficient").
- **REQ-8, rationale.** Every need and every requirement carries its rationale: why it exists,
  apart from the statement.
- **REQ-9, verifiable.** A requirement that no test can show to be met is rewritten until one can.
- **REQ-10, identified.** Every item has a unique identifier.

### Traceability

- **TRC-1.** Every need has a requirement, every requirement a verification item, and every
  verification item a test that exists and runs. Inside the tree each item also traces back to its
  parent.
- **TRC-2.** A verification item's test runs at the lowest tier that shows the requirement is met.
- **TRC-3.** Between the tree and the tests the trace runs one way. A requirement must reach a
  test; a test need not reach a requirement. A test of how the product is built, such as a unit
  test of a data structure, has no item in the tree.
- **TRC-4.** When an item changes, the items traced from it are read again against it.

Source: ECSS-E-ST-10-06C §8 (how a technical requirement is formulated); NASA/SP-2016-6105 Rev 2
Appendix C, which is the review checklist for a requirement; NPR 7150.2D §4.1.2 (SWE-050) and
§3.12.1 (SWE-052). Organization decisions: REQ-1, REQ-3, TRC-2 and TRC-3.

## Design

- **DES-1.** The design of a product is a maintained record in its repository,
  `docs/ARCHITECTURE.md`. A change that alters the design alters that record.
- **DES-2.** The design worked out for one change, beyond what DES-1 holds, is a working aid. It is
  reviewed before code is written from it, the findings are recorded on the change, and the design
  itself is not kept.
- **DES-3.** An interface is defined in the source, in a form the parts on both sides are built or
  checked from. The design record says where each one is.
- **DES-4.** A decision that shapes the design is recorded with the alternatives it rejected, as
  [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) states.

Source: NPR 7150.2D §4.2.3 (SWE-057) and §4.3.2 (SWE-058), on recording and maintaining the
architecture and design; ECSS-E-ST-40C Rev.1, ECSS-E-ST-40_0860059; Nygard, "Documenting
Architecture Decisions"; NASA/SP-2016-6105 Rev 2 §6.8. Organization decisions: DES-2, DES-3.

## Tests

### Method

- **TST-1.** Every requirement is verified by test. Analysis, inspection and demonstration are not
  used, because a test runs unattended and the others do not.
- **TST-2.** A test is fixed to what it verifies. When a test and the requirement it verifies
  disagree, the test is wrong, or the requirement is changed first under ORD-3.

### Tiers

Every repository uses these four tiers, by these names.

| Tier | What runs | Verified against |
|---|---|---|
| **unit** | One part in isolation | Its design |
| **integration** | The product's own parts working together across their interfaces | The design and the interface definitions |
| **contract** | The product's code against a real outside system, service or tool it depends on | That outside interface |
| **system** | The built product as a whole | The requirements |

- **TST-3.** A test belongs to the tier that matches what it runs. A test at any tier may be the
  one a verification item points at (TRC-2). A kind of test (function, load,
  fuzzing, security) runs at one of the four tiers and is not a tier.
- **TST-4.** Each fact is proven once, at the lowest tier that can show it.
- **TST-5.** There is no acceptance tier. Acceptance is the product in use by the person it was
  built for. It has no test cases and no trace.
- **TST-6.** `docs/TESTING.md` says what each tier covers in that repository, and when each of
  its tests runs: on a change, when the change is merged, or before a release.
- **TST-7.** Every check is run by automation. A change is merged only when every check due by
  then has passed on it. A release is cut only from a revision on which every check, including
  every test of every tier, has passed.

### Test cases

- **TST-8.** A verification item is a test case, written as what is given, what is applied and
  what is observed, over classes of input. A requirement has one or more. Each item points at the
  tests that carry it out, and how they do so is the tests' own.
- **TST-9.** The test cases for a requirement are derived from the requirement and written before
  the code. They cover its normal range, both sides of each boundary of every quantity it states,
  and its off-nominal conditions: invalid input and the failure of what it depends on. The test
  cases for a part of the design are derived from the design in the same way.
- **TST-10.** Inputs the requirement or the design treats alike are one class, and one case
  covers the class. Cases that differ only in their data are one test over a table of cases.

### What makes a test worth having

- **TST-11.** A test must fail when the code is broken. A test that would pass for a wrong
  implementation measures nothing.
- **TST-12.** A test is seen to fail, because the behaviour it tests is missing, before the code
  that passes it is written.
- **TST-13.** The same revision gives the same result on every run. A test that passes only
  sometimes is broken, and its cause is found and fixed.

### Coverage

- **TST-14.** Coverage is a measurement, never evidence. It shows that code was executed, not that
  it was checked. It is measured by line, and by branch where the language's tools measure
  branches, over the unit, integration and contract tests. The system tier tests the product as
  built for release and is not measured; code is built so that the other three tiers can reach
  all of it.
- **TST-15.** [Product code](standards/README.md#rules-for-every-language) that no test reaches
  fails. It means one of three things. Something was overbuilt, and the code is removed.
  Something was underspecified, and the missing case is added to the requirement or the test
  cases. Or the tests cannot yet reach code that is right, and the means to reach it is built: a
  full disk is tested with a mock that reports one. Defensive code is kept, and it is tested. Code
  that runs in only one configuration is reached by running the tests in that configuration.
- **TST-16.** The gate is unreached product code itself. There is no percentage to meet.

Source for TST-15: NPR 7150.2D §4.5.9 (SWE-189), note, which says that code the tests do not cover
"means one of four things and each requires action": a missing requirement, a missing test,
extraneous or dead code, or deactivated code. ECSS-E-ST-40C Rev.1, ECSS-E-ST-40_0860097, which
requires "testing with stress, boundary, and singular inputs" and "testing the software product
for its ability to isolate and reduce the effect of errors": an error path is tested by causing
the error. Organization decision: neither source's exits are taken. The NPR's note lets coverage
be reached by inspection or analysis, and deactivated code is tested in the configuration that
runs it.

Source: ISTQB Foundation Level Syllabus v4.0.1 §2.2.1 (test levels, distinguished "to avoid
overlapping of test activities"), §2.2.2 (kinds of test), §4.2 (equivalence partitioning, boundary
value analysis); ECSS-Q-ST-80C Rev.1 §3 (test case) and §6.3.5 (a strategy for each level);
ECSS-E-ST-40C Rev.1 §5.5.3.2 and §5.6.3; NASA-STD-8739.8B Table 1, SWE-065b task 2; NPR 7150.2D
§4.4.6 (SWE-186); OSPS-QA-06.01; Beck, "Canon TDD"; Google Engineering
Practices, reviewer guide ("Will the tests actually fail when the code is broken?"); Google Testing
Blog, "Code Coverage Best Practices"; Inozemtseva and Holmes (ICSE 2014). Organization decisions:
TST-1's exclusion of the other three methods, the four tier names and what each is verified
against, TST-5, TST-7, TST-14's exclusion of the system tier, TST-15 as a gate and its limit to
product code, and TST-16.

## Code

- **COD-1.** Each language the organization accepts has an organization standard: a document
  under `standards/` in WisewareOrg/.github that names the published coding standard for the
  language and the tools that enforce it. A repository follows the standard for each language it
  writes.
- **COD-2.** Static analysis checks the code against that standard on every change.
- **COD-3.** A finding is fixed, or recorded where it occurs with its reason.
- **COD-4.** Every tool and dependency is pinned to an exact version.

Source: NPR 7150.2D §4.4.3 (SWE-061), §4.4.4 (SWE-135), §5.1.4 (SWE-081); ECSS-Q-ST-80C Rev.1
§6.3.4; NIST SP 800-218 PW.5.1 and PW.7.2; MISRA Compliance:2020 §3.4 and §4. Organization
decision: one standard per language, held by the organization.

## Checks

- **CHK-1.** A rule of this plan is enforced by an automated check wherever a check can decide
  it, as the process requirements under Change control are.
- **CHK-2.** A check is relied on only after it has been seen to fail on what it exists to catch
  and to pass on a valid input. That run is recorded on the change that adds or alters the check.

Source: NPR 7150.2D §4.4.8 (SWE-136) and ECSS-Q-ST-80C Rev.1 §5.6.1, on validating the tools that
are relied on. Organization decision: CHK-1.

## Review

- **REV-1.** Every change is reviewed before it is accepted, by a reviewer who took no part in
  producing it.
- **REV-2.** The checklist is this plan: the section for each kind of work the change touches.
- **REV-3.** The findings of a review are recorded on the change. A review is complete when every
  finding is fixed, or shown not to be a defect.
- **REV-4.** An automated dependency update that passes every check due before its merge (TST-7)
  is accepted without review.

Source: NPR 7150.2D §5.3.2 (SWE-087) and §5.3.3 (SWE-088); NASA-STD-8739.9 (the author is not the
reviewer; entry and exit criteria); ISTQB Foundation Level Syllabus v4.0.1 §1.5.3 and §3.2.2.
Organization decision: REV-4.

## Defects

- **DEF-1.** A defect is recorded as a `bug` issue that says which it is: the product contradicts
  an accepted requirement, the product is wrong and no requirement covers it, or the repository
  falls short of this plan.
- **DEF-2.** The fix of a defect in the product adds the test case and the test that would have
  caught it, at the lowest tier that shows it. Where the requirement was missing, the fix writes
  the requirement first. A shortfall against this plan gets a test where a test can show it.
- **DEF-3.** There are no severity levels. Where a defect is serious enough, the process that let
  it through is reviewed and this plan is changed.

Source: NPR 7150.2D §5.5.1 (SWE-201) and §5.5.4 (SWE-204). Organization decision: no severity
levels, where §5.5.2 (SWE-202) asks for them.

## Change control

How a change is proposed, named and brought to the default branch. Each process requirement names
the check that enforces it. [`CONTRIBUTING.md`](CONTRIBUTING.md) says how to take part.

### Branches, tickets and pull requests

#### PROC-001 — Branch name

The head branch of a pull request shall be named `<type>_<number>-<name>`: `<type>` one of the
ticket types (PROC-010); `<number>` its issue's number, a positive integer with no leading zero;
`<name>` one or more words, each made up of lowercase letters and digits, joined by single
underscores.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-003 — Open issue

A branch's number shall name an open issue — not a pull request — in the same repository.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-004 — Type label

The branch's issue shall carry exactly one label from the ticket types (PROC-010), the one named by
the branch's type. Labels outside the ticket types are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-005 — Milestone

The branch's issue shall carry an open milestone.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-006 — Development link

A pull request shall have its head branch's issue among the issues recorded in its Development
field. Other linked issues are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-007 — Default-branch parent

A pull request targeting the default branch shall come from a head branch whose issue has no parent
issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-008 — Integration-branch parent

A pull request targeting a branch other than the default branch shall target a branch named per
PROC-001, and its head branch's issue shall be a sub-issue, in the same repository, of the target
branch's issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

#### PROC-009 — Pull-request title

A pull-request title shall be a Conventional Commits subject (`type: subject` or `type(scope):
subject`, per `@commitlint/config-conventional`), and shall not be a `fixup!`, `squash!` or merge
subject. A pull request whose head branch begins with `dependabot/` is exempt.

Enforced by: wise-ci's [`pr_title`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/pr_title) check

#### PROC-010 — Ticket types

The ticket types are `task`, `bug`, `design` and `process`.

Enforced by: wise-ci's [`branch`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/branch) check

### Repository settings

#### PROC-011 — Repository floor

Each repository's settings shall meet at least those stated in
[`repository-floor.yml`](repository-floor.yml).

Enforced by: wise-ci's [`repo_floor`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/repo_floor) check

#### PROC-012 — Default-branch pull requests

Changes shall reach the default branch only by pull request.

Enforced by: wise-ci's [`repo_floor`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/repo_floor) check

#### PROC-013 — Default-branch deletion

The default branch shall not be deleted.

Enforced by: wise-ci's [`repo_floor`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/repo_floor) check

#### PROC-014 — Default-branch force-push

The default branch shall not be force-pushed.

Enforced by: wise-ci's [`repo_floor`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/repo_floor) check

### Repository contents

#### PROC-020 — Organization contributing guide

A repository other than WisewareOrg/.github shall carry no contributing guide of its own: no file
named `CONTRIBUTING`, with any extension and in any letter case, at its root or in `docs/` or
`.github/`. GitHub then serves [`CONTRIBUTING.md`](CONTRIBUTING.md) from this repository to it.

Enforced by: wise-ci's [`repo_floor`](https://github.com/WisewareOrg/wise-ci/tree/main/wise_ci/repo_floor) check

Source: NPR 7150.2D §5.1 (configuration management); Conventional Commits 1.0.0. Organization
decisions: the process requirements themselves.

## Security

- **SEC-1.** Every repository meets the OpenSSF Open Source Project Security Baseline at all three
  of its levels, with these exceptions. Approval by a second person (OSPS-QA-07.01) is replaced by
  the review REV-1 requires, and by REV-4 for an automated dependency update. A contributor's
  assertion of the right to contribute on every commit (OSPS-LE-01.01) is not required, because
  the organization's contributors commit their own work. The controls that ask only for a written
  policy or statement for outside readers are not required: OSPS-BR-07.02, OSPS-DO-03.01,
  OSPS-DO-03.02, OSPS-DO-04.01, OSPS-DO-05.01, OSPS-DO-06.01, OSPS-GV-01.01, OSPS-GV-01.02,
  OSPS-GV-04.01 and OSPS-VM-01.01. A control that governs something a repository does not have,
  such as a release, does not apply to it.
- **SEC-2.** A dependency with a known vulnerability, and a security finding from static
  analysis, each fail the change until fixed, or recorded where it occurs with the reason it
  cannot be exploited. This is the policy OSPS-VM-05.02 and OSPS-VM-06.01 ask for, and
  OSPS-VM-05.01 for vulnerabilities.
- **SEC-3.** A product that accepts outside input, communicates, holds a credential or runs with
  privilege has a threat model in `SECURITY.md`: its assets, its trust boundaries, each threat and
  its mitigation.
- **SEC-4.** A protection the product itself gives its user is a need of the product. It is a
  requirement in the tree, verified like any other, and `SECURITY.md` names it as the mitigation.
  Naming threats and keeping the product up to date are needs of the process, and are not in the
  tree.

Source: OSPS Baseline version 2026.08.28; NPR 7150.2D §3.11.3 (SWE-154) and §3.11.5 (SWE-159, each
mitigation is tested); OWASP, *Threat Modeling*.
Organization decisions: all three of the Baseline's levels, where it intends the upper two for
projects with more maintainers and users, and the exceptions.

## Release

- **REL-1.** A release is built by automation from a tagged revision of the default branch on
  which every check passed (TST-7).
- **REL-2.** A release has a Semantic Versioning identifier and a description of what changed and
  what defects are known.

Source: NPR 7150.2D §4.4.7 (SWE-063); ECSS-E-ST-40C Rev.1 Annex G; Semantic Versioning 2.0.0.
Organization decision: that the released revision is one on which every test passed.

## What every repository keeps

The same documents, by the same names, in the same places. Each fact is written in one of them.

| Document | Location | Holds |
|---|---|---|
| README | `README.md` | What the repository is, how to set it up, how to run its checks |
| License | `LICENSE` | The license |
| Security | `SECURITY.md` | The security contact, and the threat model where SEC-3 calls for one |
| Document index | `docs/README.md` | Every document, and what each one holds |
| Requirements | `docs/requirements/` | The requirements tree |
| Architecture | `docs/ARCHITECTURE.md` | The design, and where each interface is defined |
| Decisions | `docs/decisions/` | The decision records |
| Testing | `docs/TESTING.md` | What each tier covers in this repository |
| CI | `docs/CI.md` | Each check, what it enforces, and how to run it |

- **DOC-1.** A document that does not apply to a repository is absent, and the document index says
  so. Nothing about one repository is written in this one.

Source: NPR 7150.2D §3.1.3 (SWE-013) and §4.5.2 (SWE-065); OSPS-DO-01.01 and OSPS-VM-02.01.
Organization decision: the names and locations.

## Applying and changing this plan

- **PLN-1.** What a repository does not meet of this plan is a defect in that repository. It is
  fixed before any new work proceeds.
- **PLN-2.** Each repository is audited against this plan when the plan changes, and when a
  serious defect calls for a review of the process (DEF-3). Each gap the audit finds is a defect.
- **PLN-3.** The plan is a baseline. It changes, by the same process as any other change, when
  practice shows a rule to be wrong, missing or not worth its cost. A rule keeps its identifier for
  as long as it exists.

Source: NASA-STD-8739.8B Table 1, SWE-039 task 5 (audits of processes and practices); NPR 7150.2D
§5.5.4 (SWE-204). Organization decisions: PLN-1, and when an audit runs.

## Sources

Each source was read at the clause cited.

| Source | Version |
|---|---|
| NASA NPR 7150.2D, *NASA Software Engineering Requirements* | Effective 2022-03-08, expires 2027-03-08 |
| NASA-STD-8739.8B, *Software Assurance and Software Safety Standard* | 2022 |
| NASA-STD-8739.9, *Software Formal Inspections Standard* | 2013, with Change 1 |
| NASA/SP-2016-6105 Rev 2, *NASA Systems Engineering Handbook* | Rev 2 |
| ECSS-E-ST-40C Rev.1, *Space engineering: Software* | 30 April 2025 |
| ECSS-E-ST-10-06C, *Space engineering: Technical requirements specification* | 6 March 2009 |
| ECSS-Q-ST-80C Rev.1, *Space product assurance: Software product assurance* | 15 February 2017 |
| ISTQB *Certified Tester Foundation Level Syllabus* | v4.0.1 |
| NIST SP 800-218, *Secure Software Development Framework* | Version 1.1 |
| OpenSSF *Open Source Project Security Baseline* | 2026.08.28 |
| MISRA Compliance:2020 | 2020 |
| Beck, "Canon TDD" | 2023 |
| Google Engineering Practices, reviewer guide; Google Testing Blog, "Code Coverage Best Practices" | 2020 |
| Inozemtseva and Holmes, "Coverage Is Not Strongly Correlated with Test Suite Effectiveness" | ICSE 2014 |
| Nygard, "Documenting Architecture Decisions" | 2011 |
| OWASP, *Threat Modeling* | As read 2026-12 |
| Semantic Versioning; Conventional Commits | 2.0.0; 1.0.0 |

Not read, because their text is not free to read, and relied on by no rule here: RTCA DO-178C;
ISO/IEC/IEEE 29148, 29119-4, 15288 and 15289; the INCOSE *Guide to Writing Requirements*; IEEE
1028.
