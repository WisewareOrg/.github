# Software development plan

What every WisewareOrg repository must meet, and what proves it. The plan adopts published
requirements by their own identifiers. For each one it states what must be true in a repository,
which published assurance task confirms it, and whether a gate, an independent review, an audit or
the owner performs that task. Practice is measured against this plan; the plan is not written from
practice.

## 1. Scope and claim

- The plan covers every repository in WisewareOrg and every work product in it: code, tests,
  requirements, designs, decision records, documentation, and the configuration that builds, checks
  and releases them.
- It is the organization's software development plan, configuration management plan and software
  assurance plan in one document (NPR 7150.2D §3.1.3, SWE-013; §5.1.2, SWE-079; NASA-STD-8739.8B
  Table 1, SWE-013 task 2).
- It claims conformance to no standard. NPR 7150.2D and NASA-STD-8739.8B bind NASA projects and
  name NASA authorities. An organization outside NASA can adopt their requirements, as this plan
  does, and cannot claim compliance with them.
- A repository that falls short of a row is nonconforming. The shortfall is an issue in that
  repository, open until it is fixed ([section 9](#9-keeping-practice-true-to-the-plan)). No row is
  weakened because a repository does not meet it.

## 2. Adopted standards

| Standard | What is adopted |
|---|---|
| NASA NPR 7150.2D, *NASA Software Engineering Requirements* | Every requirement Appendix C marks for Class D software, and the peer review requirements §5.3.2 and §5.3.3 |
| NASA-STD-8739.8B, *Software Assurance and Software Safety Standard* | The Table 1 assurance tasks for each adopted NPR requirement; the definitions in §3 of *confirm*, *assess*, *analyze*, *perform*, *audit* and *safety-critical software* |
| OpenSSF *Open Source Project Security Baseline* (OSPS Baseline), version 2026.08.28 | Every Maturity Level 1 requirement |
| NASA/SP-2016-6105 Rev 2, *NASA Systems Engineering Handbook* | Appendix C, how to write a requirement; §5.3, product verification, tailored to test as the only method; §6.8, decision analysis, as [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) applies it |
| Semantic Versioning 2.0.0; Conventional Commits 1.0.0 | Release numbers; pull request titles |

- A requirement is cited by its identifier (`SWE-135`, `OSPS-BR-07.01`). The standard's own text
  governs. The matrix says how the organization meets it and never replaces it.
- The scaling is the standard's own. NPR 7150.2D Appendix C invokes fewer requirements for a lower
  software class: "the number of applicable requirements and their associated rigor are scaled back
  for lower software classes" (Appendix D, D.1). This plan adds no scaling of its own.
- A departure from a requirement's wording is made only where the organization does not have the
  thing the requirement governs, or by a recorded decision of the owner. Each is listed with its
  reason in [section 8](#8-tailoring).

## 3. Classification

- **No WisewareOrg software is safety-critical.** None causes or contributes to a hazard, controls
  a hazardous function, mitigates a hazard or its damage, or detects and corrects a hazardous state
  (NASA-STD-8739.8B §3, *safety-critical software*; NPR 7150.2D §3.7.1, SWE-205).
- **Every repository that holds software is Class D.** Class D is "Basic Science/Engineering Design
  and Research and Technology Software": ground software tools that support engineering
  development, tools used for informal testing of software systems, and software that operates a
  research, development, test or evaluation laboratory (NPR 7150.2D Appendix D). Class E is
  excluded because it "does not support ground tests, flight tests, or operations", and the
  organization's products are built to be operated. Where a product fits no class by name, "assign
  the higher of the classes" (Appendix D, D.2).
- One class is used for the whole organization, as §2.2.2 allows: requirements "can be tailored
  more broadly across ... an organization".
- This section is the classification record (§3.5.1, SWE-020; §3.5.2, SWE-176).
- Before a product is put to a use that would make it safety-critical or Class C or higher (it
  flies, operates a vehicle, or controls equipment whose failure could injure a person or damage
  property), this plan is revised to cover it first (§2.2.8, SWE-021).

## 4. Assurance

Software assurance is the "set of activities that assess adherence to, and the adequacy of the
software processes used to develop and modify software products" (NASA-STD-8739.8B §3). For each
adopted requirement, Table 1 of that standard states the assurance tasks. This plan assigns every
task to a performer.

### Roles

- **Owner**: the one person who owns WisewareOrg. The owner stands where the NPR says *project
  manager* and where it names an approving authority (NPR 7150.2D §2.2.3).
- **Author**: the person or agent that produced a work product.
- **Assurance**: whatever performs an assurance task. It is never the author of the work product it
  judges.

### Who performs an assurance task

The strongest performer that can decide the task performs it, in this order.

| Performer | When it is used | Evidence it leaves |
|---|---|---|
| **Gate** | A machine can decide the task. A gate is a required status check: a pull request cannot merge, and a release cannot publish, while it fails | The check run on the exact revision that merged or was released |
| **Review** | The task takes judgement on one change. A reviewer independent of the author reads the change against a checklist | The findings and how each was resolved, on the pull request |
| **Audit** | The task takes judgement across a repository or over time. An auditor independent of the practice reads the records | An issue stating the audit's scope, with each shortfall filed as its own issue |
| **Owner** | The task is an approval | The merge, the release, or the owner's comment on the issue or pull request |

- **A task a gate can decide is never left to a review.** A requirement that a machine could
  decide and no gate decides is a nonconformance, even where a review covers it meanwhile.
- **Evidence is on what crossed.** A gate's result counts only on the revision that merges or is
  released. A change made during review is checked and reviewed again.
- **A gate is trusted only after it has been seen to fail.** The change that adds or alters a gate
  records a run in which the defect it exists to catch was seeded and the gate failed, and a run in
  which a valid input passed. A gate replaces an assurance task a person would perform, so it must
  show it can do what that task does: "Check to see that activities ... are adequately done and
  evidence of the activities exists as proof" (NASA-STD-8739.8B §3, *confirm*).
- **Independence comes from context.** Assurance judges a work product from the work product and
  the documents that govern it, never from the author's account. An agent that shares its author's
  working context is not independent of it. The owner's approval is approval, not assurance.
- **A review uses a checklist and completion criteria, and its actions are tracked to closure**
  (NPR 7150.2D §5.3.3, SWE-088, items a to c). The checklist for a kind of work product is the list
  of Table 1 tasks this plan assigns to Review for that kind. A review starts when the gates pass
  and ends when every finding is fixed, answered with evidence the reviewer accepts, or decided by
  the owner.

### The gates

Each repository that holds software runs every gate below that applies to it. What each gate must
decide is stated here; which tool does it is the repository's choice, recorded in its
documentation.

| Gate | Fails when |
|---|---|
| **Change control** | The change has no open issue, or its branch, pull request or title breaks [`PROCESS.md`](PROCESS.md); or the repository's protection of its default branch is weaker than [`repository-floor.yml`](repository-floor.yml) |
| **Coding standard** | Code breaks a rule of the coding standard selected for its language, with no suppression that states its reason at the line |
| **Security analysis** | A security analyser of the language reports a finding, with no suppression that states its reason at the line |
| **Complexity** | Cyclomatic complexity is not measured and reported for every function the change touches |
| **Secret scan** | The change or its history holds a credential |
| **Tests** | Any automated test fails, is skipped without a recorded reason, or gives a different result on a second run of the same revision |
| **Coverage** | A line or branch the tests do not reach carries no recorded disposition ([section 6](#6-requirements-mapping-matrix), SWE-189) |
| **Requirements** | A requirement is unreviewed, a trace link does not resolve, an accepted requirement has no verification by test, a test traces to no requirement, or a `bug` issue names no requirement |
| **Dependencies** | A dependency is not pinned in a lock, has a reported vulnerability with no recorded disposition, or carries a license not on the repository's accepted list |
| **Workflow audit** | A CI workflow expands a value an outsider controls into a shell, runs outside code with access to a secret, uses an action not pinned to a commit, or grants a permission it does not use |
| **Repository content** | The repository has no license file, no test plan, no security contacts, or tracks a generated executable or a binary that cannot be reviewed |
| **Release** | A condition of the release definition of done ([section 5](#5-definition-of-done)) does not hold for the commit being released |
| **Organization settings** | The organization does not require multi-factor authentication of its members, or grants a new member more than read access by default |

### What the owner does

- Approves each merge into a default branch (NPR 7150.2D §5.1.5, SWE-082, item b).
- Authorizes each release (NASA-STD-8739.8B Table 1, SWE-194 task 6).
- Decides every change to this plan and every tailoring in it (NPR 7150.2D §2.2.5).
- Decides what the documents do not settle.

Nothing else in this plan is the owner's to perform.

## 5. Definition of done

Each line names the requirements it comes from and the performer that confirms it.

A change is done when:

1. It was proposed in an open issue before it was made, and its branch, pull request and title
   meet [`PROCESS.md`](PROCESS.md) (SWE-080, SWE-082). *Gate: change control.*
2. Every behaviour it adds or alters is stated by a reviewed requirement, written before the code
   (SWE-050, SWE-053). *Gate: requirements. Review.*
3. Every requirement it adds or alters is verified by a passing test that traces to it, and every
   test traces to a requirement (SWE-052, SWE-066, SWE-071). *Gate: requirements, tests.*
4. Every automated test passes, and the results repeat (SWE-062, SWE-186, SWE-068). *Gate:
   tests.*
5. Every line and branch is reached by a test or carries a disposition (SWE-189). *Gate:
   coverage. Review, of each disposition.*
6. No coding standard, security analysis or secret scan finding is open, and complexity is
   reported (SWE-061, SWE-135, SWE-185, SWE-207, OSPS-BR-07.01). *Gate: coding standard, security
   analysis, complexity, secret scan.*
7. Every dependency it adds meets the conditions for a reused component (SWE-027). *Gate:
   dependencies. Review, of conditions a and d.*
8. Every document, plan and requirement that the change makes untrue is corrected in the same
   change (SWE-054). *Review.*
9. An independent review has run and every finding is closed (SWE-087, SWE-088). *Review.*
10. Every gate passed on the revision that merges. *Gate: the default branch's required checks.*
11. The owner approved the merge (SWE-082). *Owner.*

A release is done when:

1. It is cut from a default-branch commit on which every gate passed, including every test that
   runs only on a cadence or only on hardware (SWE-194, SWE-084). *Gate: release.*
2. Every requirement identified for the release is verified, every change approved for it is
   merged, and every defect designated for it is closed; each open defect it ships with is named in
   its version description (SWE-194, SWE-201). *Gate: release.*
3. Its artifacts are built by CI from the tagged commit, and their digests and build provenance
   are recorded with the release, so that what ships is the configuration that was verified
   (SWE-084, SWE-085, SWE-077). *Gate: release.*
4. It carries a version description: its Semantic Versioning number and tag, what changed, the
   known defects, and the results of the security analysis and coding standard gates on the tagged
   commit (SWE-063; NASA-STD-8739.8B Table 1, SWE-063 task 2). *Gate: release.*
5. It carries its test report and its coverage measurement (SWE-065, item d; SWE-189). *Gate:
   release.*
6. It carries its license (OSPS-LE-03.02). *Gate: release.*
7. The owner authorized it (SWE-194). *Owner.*

## 6. Requirements mapping matrix

Every requirement NPR 7150.2D Appendix C marks for Class D, and the two peer review requirements
this plan adds. The four requirements that apply only to safety-critical software (SWE-023,
SWE-134, SWE-219, SWE-220) are left out by [section 3](#3-classification). This table is the
organization's requirements mapping matrix (§3.1.13, SWE-125) and its record of tailoring
(§3.1.12, SWE-121).

- *What must be true* states how a repository meets the requirement.
- *Assured by* names the performer of the NASA-STD-8739.8B Table 1 tasks for that row, by task
  number where the row has more than one.
- **T** marks a row tailored in [section 8](#8-tailoring). **N/A** marks a row that governs
  something the organization does not have; section 8 says what.

### Planning and management

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 3.1.2 | 033 | Assess options for acquisition versus development | Before a component is built, the change that builds it records the existing components considered and why none was taken | Review |
| 3.1.3 | 013 | Develop, maintain and execute software plans, security plans included, covering the whole life cycle | This plan; each repository's test plan (SWE-065) | Audit |
| 3.1.4 | 024 | Track results against the plans; corrective actions taken, recorded and managed to closure; changes to commitments recorded | Every shortfall against this plan is an issue, closed by its fix. A change to this plan is a merged pull request | Audit |
| 3.1.5 | 034 | Define and document acceptance criteria | [Section 5](#5-definition-of-done) | Audit |
| 3.1.6 | 036 | Establish and maintain the processes, documentation plans, product list and task list | This plan and [`PROCESS.md`](PROCESS.md) are the processes. Each repository's documentation index lists its documents and products. The open issues are the task list | Audit |
| 3.1.7 | 037 | Define the milestones at which progress is reviewed and audited | Progress is reviewed at every pull request and audited at every release and every change to this plan | Audit |
| 3.1.8 | 039 | Require the developer to report status to the project | N/A | |
| 3.1.9 | 040 | Require the developer to provide products to NASA | N/A | |
| 3.1.10 | 042 | Electronic access to the source code in a modifiable format | Every repository is public | Gate: organization settings |
| 3.1.11 | 139 | Comply with the requirements marked for the class | This matrix | Audit |
| 3.1.12 | 121 | Document each tailored requirement in the plans | [Section 8](#8-tailoring) | Audit |
| 3.1.13 | 125 | Maintain a requirements mapping matrix | This matrix | Audit |
| 3.1.14 | 027 | For each off-the-shelf, open source or reused component: (a) the requirements it is to meet are identified; (b) it has documentation for its purpose; (c) license and conditions of use are addressed; (d) future support is planned and adequate; (e) it is verified to the level required of a developed component for its intended use; (f) reported defects are assessed periodically | **T** (c). (a), (d): the change that adds a direct dependency records what it is needed for and that it is maintained. (b): it has usage documentation. (c): its license is on the repository's accepted list. (e): the product's tests exercise every use the product makes of it. (f): every dependency is checked against reported vulnerabilities on every change and on a schedule | Gate: dependencies (c, f); tests, coverage (e). Review (a, b, d) |
| 3.2.1 | 015 | One cost estimate model | N/A | |
| 3.2.2 | 151 | Conditions on the cost estimate | N/A | |
| 3.2.3 | 174 | Submit planning parameters to the Center measurement repository | N/A | |
| 3.3.1 | 016 | Document and maintain a schedule that reflects dependencies | **T**. Every issue carries a milestone; milestones are ordered; an issue that depends on another links it. No dates are kept | Gate: change control |
| 3.3.3 | 046 | Require the developer to provide a schedule | N/A | |
| 3.5.1 | 020 | Classify each system containing software | [Section 3](#3-classification) | Audit |
| 3.5.2 | 176 | Keep records of each classification and each matrix for the life of the project | This document's version history | Audit |
| 3.6.1 | 022 | Plan and implement software assurance per NASA-STD-8739.8 | **T**. [Section 4](#4-assurance) and the *Assured by* column | Audit |
| 3.7.1 | 205 | Determine whether each component is safety-critical | [Section 3](#3-classification) | Audit |
| 3.8.2 | 206 | Access to the models and data used as inputs to generated code | Every generator's input is tracked in the repository beside its output, and the output is reproduced from it in CI | Gate: tests |
| 3.10.1 | 147 | Specify reusability requirements | A component another repository consumes states its interface and its version | Review |
| 3.10.2 | 148 | Contribute reuse candidates to the NASA software catalog | N/A | |

### Security

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 3.11.2 | 156 | A cybersecurity assessment of the software, including the risks of reused components | **T**. The assessment is [section 7](#7-security-baseline), and the dependency gate for reused components | Gate, as section 7 assigns |
| 3.11.3 | 154 | Identify cybersecurity risks and their mitigations, and plan the mitigations | **T**. A product that accepts input from outside itself, holds a credential or runs with privilege keeps a threat model: its assets, its trust boundaries, each threat and the mitigation for it | Review. Audit |
| 3.11.4 | 157 | Protect communications per NASA-STD-1006 | N/A | |
| 3.11.5 | 159 | Test each cybersecurity mitigation and record the results | Every mitigation in the threat model is a requirement with a test | Gate: requirements, tests |
| 3.11.6 | 207 | Identify, record and implement secure coding practices | The secure coding rule set for each language is named in the repository and is the security analysis gate's configuration | Gate: security analysis |
| 3.11.7 | 185 | Verify by static analysis that the code meets the secure coding standard | The security analysis gate | Gate: security analysis |

### Requirements

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 3.12.1 | 052 | Bi-directional traceability; for Class D, software requirements to their verification and to their non-conformances | Every requirement links to the tests that verify it, and every test to its requirement. Every `bug` issue names the requirement it breaks | Gate: requirements |
| 4.1.2 | 050 | Establish, record, approve and maintain software requirements, reused components included | Every repository that holds software keeps its requirements as tracked, identified items. Each is written to NASA/SP-2016-6105 Rev 2 Appendix C. The owner's merge approves it | Gate: requirements. Review, of each item against Appendix C. Owner |
| 4.1.5 | 053 | Track and manage changes to the requirements | A requirement changes only by pull request. A change to one puts every item that traces to it back under review in the same change | Gate: requirements |
| 4.1.6 | 054 | Identify inconsistencies among requirements, plans and products, and correct them | An inconsistency found is fixed in the change that finds it, or filed as an issue and tracked to closure | Review. Audit |
| 4.1.7 | 055 | Validate the requirements, so the software performs as intended in the customer's environment | Each stakeholder need has tests that run the built product in its intended environment, or the closest one CI can run, stated in the test plan | Gate: tests |

### Implementation and test

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 4.4.3 | 061 | Select, define and adhere to coding methods, standards and criteria | Each language a repository writes has one published coding standard, named in the repository, and an analyser that enforces it | Gate: coding standard. Audit, that a standard is selected |
| 4.4.4 | 135 | Use static analysis to detect defects, security, coverage and complexity | Every change is analysed for all four. The thresholds: no open defect or security finding; coverage as SWE-189; complexity measured and reported, with no maximum (§4.4.4 note) | Gate: coding standard, security analysis, coverage, complexity |
| 4.4.5 | 062 | Unit test the code | Every unit has tests. A defect a test finds is fixed or filed | Gate: tests, coverage |
| 4.4.6 | 186 | Unit test results are repeatable | The test environment is defined in the repository and pinned. A test that passes only sometimes is a defect | Gate: tests |
| 4.4.7 | 063 | A software version description for each release | [Section 5](#5-definition-of-done), release line 4 | Gate: release |
| 4.5.2 | 065 | Establish and maintain (a) test plans, (b) test procedures, (c) tests, (d) test reports | (a) Each repository keeps a test plan: its test levels, what each proves, the environment each runs in and how that differs from the intended one, and which tests run on every change and which on a cadence. (b), (c) A test's procedure is its automated code. (d) The test report is the recorded result of the run, kept with each release | Gate: repository content (a); tests (b, c); release (d). Review (b, task 2): the tests cover the requirement, state pass and fail criteria, and include off-nominal and boundary conditions |
| 4.5.3 | 066 | Test the software against its requirements | **T**. Every requirement is verified by test, and by no other method | Gate: requirements, tests |
| 4.5.5 | 068 | Evaluate test results and record the evaluation | Each test asserts its own expected result, so the run's verdict is the evaluation. A failure is fixed or filed as a `bug` issue | Gate: tests |
| 4.5.7 | 071 | Keep test plans and procedures consistent with the requirements | A change to a requirement changes its tests in the same change | Gate: requirements |
| 4.5.9 | 189 | Select, implement, track, record and report code coverage measurements | Line and branch coverage of the whole test suite, on every change and with each release. Code no test reaches is resolved as the §4.5.9 note lists: a missing requirement is written, a missing test is added, extraneous or dead code is removed, and deactivated code is marked at the line with the configuration that runs it | Gate: coverage. Review, of each deactivated-code mark |
| 4.5.12 | 192 | Verify by test the requirements that trace to a hazard | N/A | |

### Operation, maintenance and delivery

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 4.6.2 | 075 | Plan and implement operations, maintenance and retirement | A released product's README states how it is installed, operated and updated, and which releases are maintained. A retired repository is archived read-only, and its README says what replaces it | Review. Audit |
| 4.6.3 | 077 | Deliver the product with its records, as-built records included | [Section 5](#5-definition-of-done), release lines 3 to 6 | Gate: release |
| 4.6.4 | 194 | Before delivery, verify that requirements are met or dispositioned, approved changes implemented and designated defects resolved | [Section 5](#5-definition-of-done), release lines 1, 2 and 7 | Gate: release. Owner (task 6) |
| 4.6.5 | 195 | Maintain the software to the standards of its class | A fix is a change like any other and meets [section 5](#5-definition-of-done) | Gate: all. Audit |
| 4.6.6 | 196 | Identify the records and tools to archive, where, and how they are reached | The repository, its releases and their artifacts on GitHub, never deleted | Audit |

### Configuration management

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 5.1.2 | 079 | A configuration management plan | These rows, with [`PROCESS.md`](PROCESS.md) | Audit |
| 5.1.3 | 080 | Track and evaluate changes | Every change is proposed in an issue, made on a branch and evaluated in a pull request, as [`PROCESS.md`](PROCESS.md) states | Gate: change control |
| 5.1.4 | 081 | Identify the configuration items and their versions | Everything needed to build, check and release a product is tracked in its repository: source, tests and their data, requirements, documents, CI configuration, and every toolchain and dependency at an exact version in a lock. A version is a commit | Gate: dependencies. Audit |
| 5.1.5 | 082 | Procedures that (a) designate the levels of control, (b) identify who authorizes changes, (c) identify who makes them at each level | (a) Working branch; default branch; release tag. (b) The owner. (c) An author changes a working branch freely. The default branch changes only by a pull request that passes every gate. A release tag is created once and never moved | Gate: change control. Owner. Audit (task 2) |
| 5.1.6 | 083 | Records of configuration status | Version history, issues, pull requests, check runs and releases. None is rewritten or deleted | Gate: change control |
| 5.1.7 | 084 | Configuration audits: the correct version of each item, conforming to the records that define it | [Section 5](#5-definition-of-done), release lines 1 and 3 | Gate: release |
| 5.1.8 | 085 | Procedures for storage, handling, delivery, release and maintenance of deliverables | Releases are made only by the release workflow, from a tag | Gate: release. Audit (task 2) |
| 5.5.1 | 201 | Track and maintain software non-conformances, defects in tools included | Every defect is a `bug` issue, open until its fix merges. One accepted without a fix is closed with the owner's stated reason | Gate: requirements. Audit |

### Added to the Class D set

Appendix C does not invoke peer review for Class D. Agents write most of the organization's work,
so the owner cannot be the only reader of it.

| NPR | SWE | The NPR requires | What must be true | Assured by |
|---|---|---|---|---|
| 5.3.2 | 087 | Peer review of (a) requirements, (b) plans, (c) design items, (d) code, (e) test procedures | Every pull request is reviewed by a reviewer independent of its author before it merges | Review. Audit |
| 5.3.3 | 088 | Each review (a) uses a checklist, (b) uses readiness and completion criteria, (c) tracks actions to resolution, (d) identifies its participants | [Section 4](#4-assurance). The review's record names its reviewer and the inputs the reviewer was given | Review. Audit (task 3) |

## 7. Security baseline

Every Maturity Level 1 requirement of the OSPS Baseline, version 2026.08.28. The Baseline sets
Level 1 "for any code or non-code project with any number of maintainers or users". Level 2 is "for
any code project that has at least 2 maintainers" and is not adopted. The Baseline's own text for
each identifier is at <https://baseline.openssf.org/>.

| Requirement | The Baseline requires | Assured by |
|---|---|---|
| OSPS-AC-01.01 | Multi-factor authentication to read or modify a sensitive resource in the repository | Gate: organization settings |
| OSPS-AC-02.01 | A new collaborator gets the lowest available privileges by default | Gate: organization settings |
| OSPS-AC-03.01 | A direct commit to the primary branch is prevented | Gate: change control |
| OSPS-AC-03.02 | Deleting the primary branch is prevented or needs explicit confirmation | Gate: change control |
| OSPS-BR-01.01 | A CI pipeline sanitizes and validates untrusted metadata before using it | Gate: workflow audit |
| OSPS-BR-01.03 | A CI pipeline running untrusted code has no access to privileged credentials | Gate: workflow audit |
| OSPS-BR-03.01 | Every official project channel is delivered over an encrypted channel | Audit |
| OSPS-BR-03.02 | Every official distribution channel is cryptographically authenticated | Audit |
| OSPS-BR-07.01 | No unencrypted secret is stored in version control | Gate: secret scan |
| OSPS-DO-01.01 | A released project documents its basic functionality for users | Review |
| OSPS-DO-02.01 | A released project documents how to report a defect | Gate: repository content |
| OSPS-GV-02.01 | A public mechanism for discussing proposed changes and obstacles | Gate: organization settings |
| OSPS-GV-03.01 | The contribution process is explained | Gate: change control (PROC-020) |
| OSPS-LE-02.01 | The source license is an open source license | Gate: repository content |
| OSPS-LE-02.02 | The license of released assets is an open source license | Gate: release |
| OSPS-LE-03.01 | The source license is in a license file in the repository | Gate: repository content |
| OSPS-LE-03.02 | The license ships with the released assets | Gate: release |
| OSPS-QA-01.01 | The source repository is publicly readable at a static URL | Gate: organization settings |
| OSPS-QA-01.02 | A public record of every change, who made it and when | Gate: change control |
| OSPS-QA-02.01 | A dependency list accounting for direct dependencies | Gate: dependencies |
| OSPS-QA-04.01 | A project with several repositories documents the list of its codebases | Gate: repository content |
| OSPS-QA-05.01 | No generated executable in version control | Gate: repository content |
| OSPS-QA-05.02 | No unreviewable binary in version control | Gate: repository content |
| OSPS-VM-02.01 | The documentation contains security contacts | Gate: repository content |

## 8. Tailoring

Each departure from an adopted requirement, with its reason and the risk it accepts. The owner's
merge of the change that records a departure approves it (NPR 7150.2D §2.2.5).

Rows that govern something the organization does not have:

- **No supplier** (SWE-039, SWE-040, SWE-046). These require a developer under contract to report
  to the project. The organization contracts no work out.
- **No budget** (SWE-015, SWE-151). No money is estimated or spent on development.
- **No NASA body** (SWE-174, SWE-148, SWE-157). The Center measurement repository, the NASA
  software catalog and NASA-STD-1006, which governs space systems, do not exist for the
  organization.
- **No hazard** (SWE-192). No requirement traces to a hazard ([section 3](#3-classification)).
- **No counsel** (SWE-027, item c). The item requires coordination with Center Intellectual
  Property Counsel. The rest of the item is applied.

Decisions of the owner:

- **Test is the only verification method** (SWE-066; NASA/SP-2016-6105 Rev 2 §5.3). The handbook
  offers test, analysis, inspection and demonstration. The organization uses test alone: there is
  one person, and verification must run unattended on every change. A requirement no test can
  verify is restated until one can. The same holds for SWE-189, whose note also allows coverage by
  inspection or analysis. Risk accepted: a property only a person can judge is not verified until
  it is stated measurably.
- **One person holds every authority** (NPR 7150.2D §2.2.7). The NPR has engineering, safety and
  information-security authorities each agree to tailoring. The owner is all three. Risk accepted:
  no second person checks a tailoring decision.
- **Assurance without an assurance organization** (SWE-022). NASA-STD-8739.8B assigns its tasks to
  personnel outside the project. Here each task is performed by a gate, or by a reviewer or auditor
  independent by context ([section 4](#4-assurance)). The tasks themselves are not reduced. Risk
  accepted: the independence is technical only; the managerial and financial independence the
  standard also describes cannot exist with one owner.
- **No dated schedule** (SWE-016). The organization commits a delivery date to no one. Issues are
  ordered by milestone and linked by dependency. Risk accepted: nothing warns of late work.
- **The Baseline stands for Agency security policy** (SWE-156, SWE-154). The NPR points at NASA
  policy the organization is not subject to. OSPS Baseline Level 1 and a threat model take its
  place.

## 9. Keeping practice true to the plan

- **Audit.** Practice is audited against this plan when the plan changes, before each release of a
  product, and at least once every two years in every repository (NASA-STD-8739.8B Table 1,
  SWE-039 task 5: "Perform audits on software development processes and practices at least once
  every two years"). The audit reads each row's evidence in each repository. It is performed by an
  auditor who took no part in the practice audited.
- **Nonconformance.** Each shortfall is an issue in the repository it concerns, labelled `bug`
  where it is a defect in a product and `process` where it is a missing gate, document or record.
  It stays open until its fix merges (NPR 7150.2D §5.5.1, SWE-201; §3.1.4, SWE-024, item a).
- **Existing work.** A repository that does not meet a row when this plan merges is nonconforming
  from that day. Its shortfalls are filed by the first audit. A shortfall does not block a change
  that neither touches it nor worsens it.
- **Other documents.** [`PROCESS.md`](PROCESS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md),
  [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md), each repository's documents, and the instructions a
  contributor or an agent works from all conform to this plan. Where one differs, this plan governs
  and the other is corrected.
- **Changing the plan.** The plan changes only by a pull request in WisewareOrg/.github that the
  owner merges. A changed row says what changed and why in the commit message.
- **Currency.** NPR 7150.2D carries an expiration date of 2027-03-08. When an adopted standard is
  replaced or expires, it is read again and the matrix is revised.

## References

Each entry says how far the source was read for this plan.

- NASA, *NASA Software Engineering Requirements*, NPR 7150.2D (effective 2022-03-08, expires
  2027-03-08). Read: the full text of every requirement in
  [section 6](#6-requirements-mapping-matrix) with its sub-items and notes, §2.2, Appendix C's
  Class D column, and Appendix D. Not read: the sub-items of SWE-151 and SWE-148, which are not
  applied.
  <https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=main>
- NASA, *Software Assurance and Software Safety Standard*, NASA-STD-8739.8B (2022). Read: the
  Table 1 tasks for every requirement in [section 6](#6-requirements-mapping-matrix), and the §3
  definitions cited. Not read: §4.5 on tailoring the standard, beyond its first lines.
  <https://standards.nasa.gov/standard/NASA/NASA-STD-87398>
- OpenSSF, *Open Source Project Security Baseline*, version 2026.08.28. Read: the text of every
  Maturity Level 1 requirement and the definitions of the maturity levels.
  <https://baseline.openssf.org/>
- NASA, *NASA Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2 (2016). Read: §5.3.1.2.1,
  the methods of verification. Not read again for this plan: Appendix C and §6.8.
  <https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf>
- *Semantic Versioning 2.0.0*. <https://semver.org/spec/v2.0.0.html>
- *Conventional Commits 1.0.0*. <https://www.conventionalcommits.org/en/v1.0.0/>
