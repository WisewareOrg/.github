# Software development plan

How software is developed in WisewareOrg: what is written down, in what order, and what each
written thing must be. Every repository follows it. It takes its practices from published standards
and names the source of each; it uses them as method and claims conformance to none.

## Principle

**What will be built is written down before it is built.** Each step of the work produces a written
record. That record is the input to the next step and the thing the result is checked against. Work
that skips a record is rework waiting to happen: nobody can say what it was meant to do, so nobody
can say whether it does it.

## The order of work

| Step | What is written down | Before | It is checked against |
|---|---|---|---|
| 1. Need | What a stakeholder wants of the product, and why | Any requirement | The stakeholder |
| 2. Requirement | What the product shall do to meet the need | Any design | Its need |
| 3. Design | The structure that meets the requirements, and each decision that shaped it | Any code | Its requirements |
| 4. Verification design | The test cases that will show each requirement is met | Any code | Its requirements |
| 5. Tests | The test cases as tests, seen to fail | The code that passes them | The verification design |
| 6. Code | The implementation | Review | Its tests, its design, the coding standard |
| 7. Review | Findings, and how each was resolved | Acceptance | This plan |
| 8. Release | What was built, from what, and what changed | Delivery | Everything above |

- **ORD-1.** A step does not start until the record of the step before it exists and has been
  reviewed. Each review is recorded with the change before the work of the next step is added.
- **ORD-2.** Any behaviour of the product that a user or another system can observe, and that no
  requirement states, becomes a requirement before it is built: what an interface accepts and
  returns, how it fails, a limit it holds.
- **ORD-3.** A change to behaviour changes the requirement first, then the verification design,
  then the tests, then the code, all within the one change.
- **ORD-4.** Existing software that predates its requirements gets them when it is next changed:
  the change writes the requirements for the behaviour it touches before it alters that behaviour.

Source: NPR 7150.2D chapter 4 (the life cycle); ECSS-E-ST-40C Rev.1, project reviews
(ECSS-E-ST-40_0860036 to 0860041); ISTQB Foundation Level Syllabus v4.0.1 §2.1.3 (tests defined
before the code). No published source found for: the order in ORD-3, and ORD-4.

## Requirements

### What a requirement is

- **REQ-1.** A requirement states an obligation on the running product. An obligation on the
  repository that a machine can decide is a check. An obligation on an author is stated in this
  plan or in the document that owns its topic. Neither is a requirement.
- **REQ-2.** Requirements form three tiers, each traced to the one above:
  - a **need**: what a stakeholder wants of the product;
  - a **requirement**: one thing the product shall do so that the need is met;
  - a **verification item**: one test case that shows a requirement is met.
- **REQ-3.** A requirement lives with the product or component whose user needs it. Shared code
  carries no requirements of its own beyond those of what consumes it.

### How one is written

- **REQ-4, one obligation.** A requirement is one *shall* statement with one subject and one
  verifiable obligation. A list of obligations is several requirements.
- **REQ-5, a want, not a mechanism.** A requirement says what is needed, never how it is provided.
  The test: if another design could meet the need and make the statement false, the statement names
  a mechanism. A file, a field name, an algorithm or a component is a mechanism.
- **REQ-6, measurable.** A requirement that states a quantity states it with its unit and
  tolerance. A performance or resource bound is a want and belongs in a requirement.
- **REQ-7, unambiguous.** A requirement uses no indefinite pronoun, no open-ended term ("as
  appropriate", "etc.", "and/or") and no unverifiable term ("fast", "robust", "easy", "sufficient").
- **REQ-8, stands alone.** A requirement can be read without any other item. It names no other
  item; the trace link does that.
- **REQ-9, rationale.** Every need and every requirement carries its rationale: why it exists, in
  one or two sentences, apart from the statement.
- **REQ-10, verifiable.** A requirement that no test can show to be met is rewritten until one can.
- **REQ-11, identified.** Every item has a permanent identifier, never reused or renumbered. An
  item no longer needed is deleted.
- **REQ-12, accepted before use.** An item is proposed until it has been reviewed against these
  rules and against its parent. Only an accepted requirement is designed or built against.

Source: ECSS-E-ST-10-06C §8 (requirements for formulating technical requirements);
NASA/SP-2016-6105 Rev 2 Appendix C, which is the review checklist for a requirement; NPR 7150.2D
§4.1.2 (SWE-050). No published source found for: REQ-1, REQ-3, that a requirement names no other item
(REQ-8), the two-sentence limit (REQ-9), and that an identifier is never reused (REQ-11).

### Traceability

- **TRC-1.** Every need has a requirement, every requirement a verification item, and every
  verification item a test that exists and runs. Nothing is orphaned in either direction.
- **TRC-2.** When an item changes, every item traced from it is read again against it within the
  same change.
- **TRC-3.** A test encodes a requirement that can be named. A test that encodes none is removed
  or its requirement is written.

Source: NPR 7150.2D §3.12.1 (SWE-052); ECSS-E-ST-40C Rev.1, ECSS-E-ST-40_0860142. No published source found for: that the re-reading happens within the same change (TRC-2).

## Verification

### Method

- **VER-1.** Every requirement is verified by test. Analysis, inspection and demonstration are not
  used, because a test runs unattended on every change and the others do not.
- **VER-2.** A test is fixed to its requirement. When the two disagree the test is wrong, or the
  requirement is changed first under ORD-3. A requirement is never reworded to match a test.

### The verification design

- **VER-3.** A verification item is a test case: the inputs, the conditions and the expected
  result, stated as classes of input and not as code.
- **VER-4.** The cases for a requirement are derived from the requirement and written before the
  code. They cover its normal range, each boundary of every quantity it states, and its off-nominal
  conditions: invalid input, failure of what it depends on, and each failure behaviour it states.
- **VER-5.** Every verification item says what its test settles and what it leaves unproven.
- **VER-6.** A quantity a requirement states is asserted by a test that reads that quantity, not a
  constant of the implementation.

Source: ECSS-Q-ST-80C Rev.1 §3 (definition of a test case); ECSS-E-ST-40C Rev.1 §5.5.3.2 and
§5.6.3 (boundary and robustness cases); ISTQB Foundation Level Syllabus v4.0.1 §4.2 (equivalence
partitioning, boundary value analysis); NASA-STD-8739.8B Table 1, SWE-065b task 2. No published source found for: VER-1's exclusion of the other three methods, which
NASA/SP-2016-6105 Rev 2 §5.3 lists beside test; VER-6.

### Test tiers

- **VER-7.** Each repository states its test tiers. For each tier it states what the tier
  guarantees, what it may not be used for, what it leaves unproven, and when it runs.
- **VER-8.** Every tier guarantees something the tier below it cannot.
- **VER-9.** Each fact is proven once, at the lowest tier that can see it.
- **VER-10.** Any value two sides must agree on is held by one shared definition, or by a test
  that fails the moment the two diverge.
- **VER-11.** A requirement on the product is verified on the built product in the environment it
  is used in. A test of a part does not verify a requirement on the whole.
- **VER-12.** Tests are run by automation, when their tier states, and at least one suite runs
  before a change is accepted.

### What makes a test worth having

- **VER-13.** A test must fail for a wrong implementation. For every test its author can name the
  requirement it proves and a wrong behaviour that would make it fail. A test for which no wrong
  implementation fails measures nothing.
- **VER-14.** Every test is seen to fail, for its one right reason, before the code that passes it
  is written.
- **VER-15.** A test asserts the outcome that matters. That a function was called, or returned
  something, is not an outcome.
- **VER-16.** The same revision gives the same result on every run. A test that passes only
  sometimes is a defect, and its cause is found.
- **VER-17.** A test is never loosened, skipped or deleted to make a change pass.
- **VER-18.** A test tests behaviour the repository owns. It uses the real thing wherever the real
  thing can run. A mock is a claim about a contract, and is used only where that contract is held
  by a shared definition or proven against the real thing.

Source: ECSS-Q-ST-80C Rev.1 §6.3.5 (a test strategy for each level); ISTQB Foundation Level
Syllabus v4.0.1 §5.1.6 (test pyramid) and §2.1.3 (test-first); NPR 7150.2D §4.5.8 (SWE-073) and
§4.4.6 (SWE-186); Beck, "Canon TDD" (2023); Google Engineering Practices, reviewer guide ("Will
the tests actually fail when the code is broken?"); OSPS-QA-06.01 (a test suite runs before a
change is accepted). No published source found for: VER-9, the shared definition in VER-10, the
"one right reason" of VER-14, and VER-17.

### Coverage

- **VER-19.** Coverage is diagnostic, never evidence. A covered line was executed; nothing shows it
  was checked.
- **VER-20.** Structural coverage of the tests is measured on every change, by the strongest
  measure the language's tools provide: modified condition/decision coverage, else branch, else
  statement.
- **VER-21.** Code no test reaches is one of four things, and each is acted on: a missing
  requirement is written; a missing test is added; dead code is removed; deactivated code is
  identified with the configuration that executes it. Code is never removed, and a test never
  shaped, to move the number.

Source: NPR 7150.2D §4.5.9 (SWE-189), note, and §4.5.10 (SWE-190); ECSS-E-ST-40C Rev.1 §5.8.3;
Google Testing Blog, "Code Coverage Best Practices" (2020); Inozemtseva and Holmes, "Coverage Is
Not Strongly Correlated with Test Suite Effectiveness" (ICSE 2014).

### How a test is written

- **VER-22.** A test has three parts, in order: it arranges its conditions, acts once, and asserts
  the result. It proves one behaviour and is named for that behaviour.
- **VER-23.** Cases that differ only in their data are one test over a table of cases, with one row
  for each class of input and each boundary.

Source: named and not read: Meszaros, *xUnit Test Patterns* (four-phase test, parameterized
test). ISTQB Foundation Level Syllabus v4.0.1 §4.2 for the classes of input.

## Design and decisions

- **DES-1.** The architecture of a product is recorded before its code is written: its parts, what
  each is responsible for, and the interfaces between them. Each requirement is allocated to the
  part that meets it.
- **DES-2.** An interface is defined once, in a form both sides are built or checked from.
- **DES-3.** A decision that shapes the design is recorded with the alternatives it rejected, as
  [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) states.
- **DES-4.** A maintained tool is preferred to code of our own. What is built instead says why no
  tool fits.

Source: NPR 7150.2D §4.2.3 (SWE-057), §4.3.2 (SWE-058), §3.1.2 (SWE-033); ECSS-E-ST-40C Rev.1,
ECSS-E-ST-40_0860059; Nygard, "Documenting Architecture Decisions" (2011); NASA/SP-2016-6105 Rev 2
§6.8 (decision analysis). No published source found for: "defined once" in DES-2, and the preference in
DES-4.

## Code

- **COD-1.** Each language a repository writes has a published coding standard, named in the
  repository, and a published secure coding rule set where one exists.
- **COD-2.** Static analysis checks the code against both on every change. No analyser is advisory:
  a rule is enforced or it is not configured.
- **COD-3.** A finding is fixed, or dispositioned at the place it occurs with its reason. The
  reason is judged in review.
- **COD-4.** Every tool and dependency is pinned to an exact version, and one command runs locally
  what runs on a change.

Source: NPR 7150.2D §4.4.3 (SWE-061), §4.4.4 (SWE-135), §3.11.6 (SWE-207), §3.11.7 (SWE-185),
§5.1.4 (SWE-081); ECSS-Q-ST-80C Rev.1 §6.3.4; NIST SP 800-218 PW.5.1 and PW.7.2; MISRA
Compliance:2020 §3.4 and §4 (fixing or recording a deviation). No published source found for: that no
analyser is advisory (COD-2).

## Checks

- **CHK-1.** A rule is held by the strongest means available: a structure that makes the defect
  impossible, else an automated check, else review.
- **CHK-2.** A check is trusted only after it has been seen to fail: the defect it exists to catch
  is seeded, the check fails, a valid input spelled differently passes, and the run is recorded
  with the change that adds the check.
- **CHK-3.** A check that finds nothing to examine fails.

Source: NPR 7150.2D §4.4.8 (SWE-136) and ECSS-Q-ST-80C Rev.1 §5.6.1, on validating the tools
relied on. No published source found for: the order in CHK-1, the seeded run in CHK-2, and CHK-3.

## Review

- **REV-1.** Every change is reviewed before it is accepted, by a reviewer who took no part in
  producing it and who judges it from the change and the documents that govern it.
- **REV-2.** The checklist is this plan: the section for each kind of work product the change
  touches.
- **REV-3.** A finding that rests on a standard cites it. A breach of this plan is fixed, not
  waived.
- **REV-4.** A review is complete when every finding is fixed or shown, with evidence, not to be a
  defect.
- **REV-5.** An automated dependency update that passes every required check of its repository is
  accepted without review.

Source: NPR 7150.2D §5.3.2 (SWE-087) and §5.3.3 (SWE-088); NASA-STD-8739.9 (entry and exit
criteria; the author is not the reviewer); ISTQB Foundation Level Syllabus v4.0.1 §1.5.3 and
§3.2.2. No published source found for: that a breach is not waived (REV-3), and REV-5.

## Change control

How a change is proposed, named and brought to the default branch. Each requirement names the
check that enforces it. [`CONTRIBUTING.md`](CONTRIBUTING.md) says how to take part.

### Branches, tickets and pull requests

#### PROC-001 — Branch name

The head branch of a pull request shall be named `<type>_<number>-<name>`: `<type>` one of the
ticket types (PROC-010); `<number>` its issue's number, a positive integer with no leading zero;
`<name>` one or more words, each made up of lowercase letters and digits, joined by single
underscores.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-003 — Open issue

A branch's number shall name an open issue — not a pull request — in the same repository.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-004 — Type label

The branch's issue shall carry exactly one label from the ticket types (PROC-010), the one named by
the branch's type. Labels outside the ticket types are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-005 — Milestone

The branch's issue shall carry an open milestone.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-006 — Development link

A pull request shall have its head branch's issue among the issues recorded in its Development
field. Other linked issues are permitted.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-007 — Default-branch parent

A pull request targeting the default branch shall come from a head branch whose issue has no parent
issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-008 — Integration-branch parent

A pull request targeting a branch other than the default branch shall target a branch named per
PROC-001, and its head branch's issue shall be a sub-issue, in the same repository, of the target
branch's issue.
A pull request whose head branch is the default branch or begins with `renovate/` or
`dependabot/` is exempt.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

#### PROC-009 — Pull-request title

A pull-request title shall be a Conventional Commits subject (`type: subject` or `type(scope):
subject`, per `@commitlint/config-conventional`), and shall not be a `fixup!`, `squash!` or merge
subject. A pull request whose head branch begins with `dependabot/` is exempt.

Enforced by: [pr-title](https://github.com/WisewareOrg/wise-ci/tree/main/pr-title)

#### PROC-010 — Ticket types

The ticket types are `task`, `bug`, `design` and `process`.

Enforced by: [check-branch](https://github.com/WisewareOrg/wise-ci/tree/main/check-branch)

### Repository settings

#### PROC-011 — Repository floor

Each repository's settings shall meet at least those stated in
[`repository-floor.yml`](repository-floor.yml).

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

#### PROC-012 — Default-branch pull requests

Changes shall reach the default branch only by pull request.

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

#### PROC-013 — Default-branch deletion

The default branch shall not be deleted.

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

#### PROC-014 — Default-branch force-push

The default branch shall not be force-pushed.

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

### Repository contents

#### PROC-020 — Organization contributing guide

A repository other than WisewareOrg/.github shall carry no contributing guide of its own: no file
named `CONTRIBUTING`, with any extension and in any letter case, at its root or in `docs/` or
`.github/`. GitHub then serves [`CONTRIBUTING.md`](CONTRIBUTING.md) from this repository to it.

Enforced by: [repo-floor](https://github.com/WisewareOrg/wise-ci/tree/main/repo-floor)

Source: NPR 7150.2D §5.1 (configuration management); Conventional Commits 1.0.0.

## Security and supply chain

- **SEC-1.** Every repository meets the OpenSSF Open Source Project Security Baseline at all three
  maturity levels, with one exception: approval by a second person (OSPS-QA-07.01) is replaced
  by the independent review REV-1 requires.
- **SEC-2.** A product that accepts outside input, communicates, holds a credential or runs with
  privilege has a threat model: its assets, its trust boundaries, each threat and its mitigation.
  Each mitigation is a requirement.

Source: OSPS Baseline version 2026.08.28; NPR 7150.2D §3.11.3 (SWE-154), §3.11.5 (SWE-159);
OWASP, *Threat Modeling*. No published source found for: meeting all three levels, where the Baseline
intends the upper two for projects with more maintainers and users, and that each mitigation is a
requirement.

## Release

- **REL-1.** A release is built by automation from a tagged revision. What ships is what was
  verified: every check passed on that revision.
- **REL-2.** A release has a Semantic Versioning identifier and a description of what changed and
  what defects are known.
- **REL-3.** Every requirement planned for a release is met, or its absence is stated in the
  release.

Source: NPR 7150.2D §4.4.7 (SWE-063), §4.6.4 (SWE-194); ECSS-E-ST-40C Rev.1 Annex G (the
release document lists unsolved problems); Semantic Versioning 2.0.0. No published source found for: that
every check passed on the tagged revision (REL-1).

## What every repository keeps

The same records, in the same places, in every repository. Each fact has one home; other documents
cite it and do not restate it.

| Record | Holds |
|---|---|
| README | What the repository is, how to set it up, how to run its checks |
| Requirements | The needs, requirements and verification items, with their traces |
| Test plan | The test tiers, as VER-7 states |
| Architecture | The design, as DES-1 states |
| Decisions | The decision records |
| Standards | The coding standard and secure coding rule set of each language |
| Security | The security contact, and the threat model where SEC-2 calls for one |

- **DOC-1.** A rule of this plan that cannot apply to a repository, because the repository has
  nothing the rule governs, is recorded as not applicable in that repository's documentation, with
  the reason. A rule that applies and is not yet met is an open issue there, never an exemption.
  Nothing about one repository is written in this one.

Source: NPR 7150.2D §3.1.3 (SWE-013) and §4.5.2 (SWE-065); OSPS-DO-01.01 and OSPS-VM-02.01. No published source found for: that each fact has one home.

## Applying and changing this plan

- **PLN-1.** The plan applies to every change made after it is adopted. What a repository does not
  meet on that day is recorded as issues in that repository, and does not block a change that
  neither touches it nor makes it worse.
- **PLN-2.** A defect found after a change was accepted is traced to the record that was missing
  or wrong. Where a rule or a check would have caught it, the rule or check is added.
- **PLN-3.** The plan is a baseline. It changes, by the same process as any other change, when
  practice shows a rule to be wrong, missing or not worth its cost. A rule keeps its identifier
  for as long as it exists.

Source: NPR 7150.2D §5.5.4 (SWE-204), on process assessment after a high-severity defect.

## Sources

Each rule's source is one whose text was read for this plan, at the clause cited. Where a
section says "no published source found", the rule named came from the organization's existing
repositories and is kept or dropped on its merits.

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

Named by the organization's repositories and not read, because their text is not free to read:
RTCA DO-178C; ISO/IEC/IEEE 29148, 29119-4, 15288 and 15289; the INCOSE *Guide to Writing
Requirements*; IEEE 1028; Meszaros, *xUnit Test Patterns*. No rule of this plan rests on one of
them.
