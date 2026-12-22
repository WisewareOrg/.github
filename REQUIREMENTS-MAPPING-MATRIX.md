# Requirements mapping matrix

How WisewareOrg implements each requirement of the [development plan](DEVELOPMENT-PLAN.md), what
evidence shows it, and where the organization does not meet a requirement (NPR 7150.2D §3.1.13,
SWE-125). The plan states the requirements; this record never changes one. It changes whenever the
implementation or the compliance position changes.

## How the roles are filled

- **Project manager**: the organization's one owner.
- **Software developer**: the owner, or an AI agent working under the owner's direction.
- **Software assurance** and **peer reviewer**: automated checks, and AI agents working in a
  context separate from the one that produced the work.

The organization is one person. Three consequences follow, and each is a nonconformance against
the plan as written, recorded here and not corrected by rewording the plan:

- **NC-1, authority.** The project manager is also every approving authority. No second person
  concurs with a classification, a tailoring or an acceptance (NPR 7150.2D §2.2.5, §2.2.7).
- **NC-2, assurance independence.** No assurance organization exists apart from the project
  manager. A reviewing agent is independent of the author by working context only: it judges the
  work product from the work product and the documents that govern it, without the author's
  account. It is not managerially or financially independent.
- **NC-3, cost and schedule.** No cost estimate and no dated schedule are kept (SWE-015, SWE-151,
  SWE-016, SWE-046).

## Who performs an assurance task

The strongest performer that can decide a task performs it.

| Performer | Used when | Evidence |
|---|---|---|
| **Gate** | A machine can decide the task. A gate is a required status check: a pull request cannot merge, and a release cannot publish, while it fails | The check run on the revision that merged or was released |
| **Review** | The task takes judgement on one change | The findings and how each was resolved, on the pull request |
| **Audit** | The task takes judgement across a repository or over time | An issue stating the audit's scope, with each shortfall filed as its own issue |
| **PM** | The task is an approval by the project manager | The merge, the release, or a comment on the issue or pull request |

- A task a gate could decide and no gate decides is a nonconformance of the repository, even
  where a review covers it meanwhile.
- A gate is trusted only after it has been seen to fail: the change that adds or alters it records
  a run in which the defect it exists to catch was seeded and the gate failed, and a run in which
  a valid input passed.
- A review's checklist is the list of NASA-STD-8739.8B Table 1 tasks this matrix assigns to Review.
  The instructions a reviewing agent works from implement that checklist.

## The gates

What each gate must decide. Which tool does it is the repository's choice, recorded in its
documentation.

| Gate | Fails when |
|---|---|
| **Change control** | The change has no open issue, or its branch, pull request or title breaks [`PROCESS.md`](PROCESS.md); or the default branch's protection is weaker than [`repository-floor.yml`](repository-floor.yml) |
| **Coding standard** | Code breaks a rule of the coding standard selected for its language, with no suppression that states its reason at the line |
| **Security analysis** | A security analyser of the language reports a finding, with no suppression that states its reason at the line |
| **Complexity** | Cyclomatic complexity is not measured and reported for every function the change touches |
| **Secret scan** | The change or its history holds a credential |
| **Tests** | An automated test fails, is skipped without a recorded reason, or gives a different result on a second run of the same revision |
| **Coverage** | A line or branch no test reaches carries no recorded resolution |
| **Requirements** | A requirement is unreviewed, a trace link does not resolve, an approved requirement has no verification by test, a test traces to no requirement, or a `bug` issue names no requirement |
| **Dependencies** | A dependency is not pinned in a lock, has a reported vulnerability with no recorded disposition, or carries a license not on the repository's accepted list |
| **Workflow audit** | A CI workflow expands a value an outsider controls into a shell, runs outside code with access to a secret, uses an action not pinned to a commit, or grants a permission it does not use |
| **Repository content** | The repository has no license file, no test plan, no security contacts, or tracks a generated executable or an unreviewable binary |
| **Release** | A release acceptance criterion of the plan does not hold for the commit being released |
| **Organization settings** | The organization does not require multi-factor authentication of its members, or grants a new member more than read access by default |

## The matrix

*Status* is the organization's position on the requirement:

- **Plan**: met by a document in WisewareOrg/.github.
- **Repo**: met or not in each repository; an audit decides, and each shortfall is an issue there.
- **NC**: not met as the requirement is worded, for the reason given.

### Planning and management

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 033 | The pull request that adds a developed component records the existing components considered and why none was taken | Review | Repo |
| 013 | The development plan; each repository's test plan | Audit | Plan; Repo for the test plan |
| 024 | A shortfall against the plan is an issue, closed by its fix. A change to the plan is a merged pull request | Audit | Repo |
| 034 | The plan's acceptance criteria | Audit | Plan |
| 036 | The plan and [`PROCESS.md`](PROCESS.md) are the processes. A repository's documentation index lists its documents and products. Its open issues are the task list | Audit | Repo |
| 037 | Review at every pull request; audit at every release and every change to the plan | Audit | Plan |
| 039 | Every work product, verification result and review is on the pull request, open to the project manager and to assurance | Audit | Repo |
| 040 | The same records, kept by the hosting platform | Audit | Repo |
| 042 | Every repository is public | Gate: organization settings | Repo |
| 139 | This matrix | Audit | Plan |
| 121 | The plan's section on reading the NPR outside NASA | Audit | NC-1: the project manager alone approves it |
| 125 | This matrix | Audit | Plan |
| 027 | (a), (d) The pull request that adds a direct dependency records what it is needed for and that it is maintained. (b) It has usage documentation. (c) Its license is on the repository's accepted list. (e) The product's tests exercise every use the product makes of it. (f) Every dependency is checked against reported vulnerabilities on every change and on a schedule | Gate: dependencies (c, f); tests and coverage (e). Review (a, b, d) | Repo. NC for (c): no intellectual property counsel is consulted |
| 015 | None | | NC-3 |
| 151 | None | | NC-3 |
| 016 | Every issue carries a milestone, milestones are ordered, and an issue that depends on another links it. No dates | Gate: change control | NC-3 |
| 046 | None | | NC-3 |
| 020 | The plan's classification | Audit | Plan. NC-1: no second party concurs |
| 176 | The version history of the plan and of this matrix | Audit | Plan |
| 022 | The *Assurance by* column of this matrix | Audit | NC-2 |
| 205 | The plan's classification | Audit | Plan. NC-1 |
| 206 | A generator's input is tracked beside its output, and CI reproduces the output from it | Gate: tests | Repo |
| 147 | A component another repository consumes states its interface and its version | Review | Repo |

### Security

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 156 | The OSPS Baseline rows below; the dependencies gate for reused components | Gate, as the Baseline rows assign | Repo |
| 154 | The threat model is kept in the repository's `SECURITY.md` or architecture document: assets, trust boundaries, each threat and its mitigation | Review. Audit | Repo |
| 159 | Each mitigation in the threat model is a requirement with a test | Gate: requirements, tests | Repo |
| 207 | The secure coding rule set is the security analysis gate's configuration | Gate: security analysis | Repo |
| 185 | The security analysis gate | Gate: security analysis | Repo |

| OSPS | Implementation | Assurance by | Status |
|---|---|---|---|
| AC-01.01 | The organization requires two-factor authentication of its members | Gate: organization settings | Repo |
| AC-02.01 | The organization's base permission is read | Gate: organization settings | Repo |
| AC-03.01 | PROC-012 | Gate: change control | Repo |
| AC-03.02 | PROC-013 | Gate: change control | Repo |
| BR-01.01 | No value an outsider controls is expanded into a shell | Gate: workflow audit | Repo |
| BR-01.03 | No job runs an outside contribution's code with access to a secret | Gate: workflow audit | Repo |
| BR-03.01 | Every project channel is on the hosting platform, served over HTTPS | Audit | Repo |
| BR-03.02 | Releases and images are served by the hosting platform over HTTPS | Audit | Repo |
| BR-07.01 | The secret scan | Gate: secret scan | Repo |
| DO-01.01 | The README of a released product says how to install and use it | Review | Repo |
| DO-02.01 | Issues are enabled, and the README points to them | Gate: repository content | Repo |
| GV-02.01 | Issues are enabled | Gate: organization settings | Repo |
| GV-03.01 | [`CONTRIBUTING.md`](CONTRIBUTING.md), served to every repository (PROC-020) | Gate: change control | Repo |
| LE-02.01 | The repository's license is OSI-approved | Gate: repository content | Repo |
| LE-02.02 | The same license covers released assets | Gate: release | Repo |
| LE-03.01 | `LICENSE` at the repository root | Gate: repository content | Repo |
| LE-03.02 | The release carries the license | Gate: release | Repo |
| QA-01.01 | Every repository is public | Gate: organization settings | Repo |
| QA-01.02 | Version history, never rewritten on the default branch (PROC-014) | Gate: change control | Repo |
| QA-02.01 | The package manager's manifest and lock | Gate: dependencies | Repo |
| QA-04.01 | The organization's profile lists its repositories | Gate: repository content | Repo |
| QA-05.01 | No generated executable is tracked | Gate: repository content | Repo |
| QA-05.02 | No unreviewable binary is tracked | Gate: repository content | Repo |
| VM-02.01 | The organization's `SECURITY.md` names the security contact | Gate: repository content | Repo |

### Requirements

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 052 | Every requirement links to the tests that verify it, and every test to its requirement. Every `bug` issue names the requirement it breaks | Gate: requirements | Repo |
| 050 | Requirements are tracked, identified items in the repository. The project manager's merge approves them | Gate: requirements. Review, of each item against Appendix C. PM | Repo |
| 053 | A requirement changes only by pull request. A change to one puts every item that traces to it back under review in the same pull request | Gate: requirements | Repo |
| 054 | An inconsistency is fixed in the pull request that finds it, or filed as an issue | Review. Audit | Repo |
| 055 | Each stakeholder need has tests that run the built product in its intended environment, or the closest one CI can run, as the test plan states | Gate: tests | Repo |

### Implementation and test

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 061 | The coding standard for each language is named in the repository and enforced by an analyser | Gate: coding standard. Audit, that one is selected | Repo |
| 135 | The coding standard, security analysis, coverage and complexity gates on every pull request | Gate: coding standard, security analysis, coverage, complexity | Repo |
| 062 | Every unit has tests | Gate: tests, coverage | Repo |
| 186 | The test environment is defined in the repository and pinned. A test that passes only sometimes is a defect | Gate: tests | Repo |
| 063 | Generated by the release workflow from the tag | Gate: release | Repo |
| 065 | (a) A test plan in the repository. (b), (c) A test's procedure is its automated code. (d) The test report is the recorded result of the run, kept with each release | Gate: repository content (a); tests (b, c); release (d). Review (b, task 2): the tests cover the requirement, state pass and fail criteria, and include off-nominal and boundary conditions | Repo |
| 066 | Every requirement has a test | Gate: requirements, tests | Repo |
| 068 | Each test asserts its expected result, so the run's verdict is the evaluation. A failure is fixed or filed as a `bug` issue | Gate: tests | Repo |
| 071 | A change to a requirement changes its tests in the same pull request | Gate: requirements | Repo |
| 189 | Line and branch coverage of the whole suite on every pull request and with each release. Deactivated code is marked at the line with the configuration that runs it | Gate: coverage. Review, of each deactivated-code mark | Repo |

### Operation, maintenance and delivery

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 075 | A released product's README says how it is installed, operated and updated, and which releases are maintained. A retired repository is archived read-only, and its README says what replaces it | Review. Audit | Repo |
| 077 | The release: tag, artifacts built by CI from the tag, their digests and build provenance, version description, test report | Gate: release | Repo |
| 194 | The release gate checks the milestone's issues and the gates' results on the tagged commit. The project manager authorizes the release | Gate: release. PM | Repo |
| 195 | A fix is a change like any other | Gate: all. Audit | Repo |
| 196 | The repository and its releases on the hosting platform, never deleted | Audit | Repo |

### Configuration management

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 079 | The plan's configuration management requirements, with [`PROCESS.md`](PROCESS.md) | Audit | Plan |
| 080 | Issue, branch and pull request, as [`PROCESS.md`](PROCESS.md) states | Gate: change control | Repo |
| 081 | Source, tests and their data, requirements, documents and CI configuration are tracked; every tool and dependency is pinned in a lock. A version is a commit | Gate: dependencies. Audit | Repo |
| 082 | An author changes a working branch freely. The default branch changes only by a pull request that passes every gate and that the project manager merges. A release tag is created once and never moved | Gate: change control. PM. Audit | Repo. NC-1 |
| 083 | Version history, issues, pull requests, check runs and releases; none rewritten or deleted | Gate: change control | Repo |
| 084 | The release gate: the artifacts are built from the tagged commit, and their digests and provenance match | Gate: release | Repo |
| 085 | Releases are made only by the release workflow, from a tag | Gate: release. Audit | Repo |
| 201 | Every defect is a `bug` issue, open until its fix merges. One accepted without a fix is closed with the project manager's stated reason | Gate: requirements. Audit | Repo |

### Peer review

| SWE | Implementation | Assurance by | Status |
|---|---|---|---|
| 087 | Every pull request is reviewed by an agent in a context separate from its author's | Review. Audit | Repo. NC-2 |
| 088 | The checklist and criteria above. The review's record names the reviewer and the inputs it was given | Review. Audit | Repo. NC-2 |

## Audits

- An audit is performed by an agent that took no part in the practice audited, when the plan
  changes, before each release, and at least once every two years in every repository.
- It reads each row's evidence in the repository. Each shortfall is an issue there, labelled
  `process` for a missing gate, document or record, and `bug` for a defect in a product.
- A shortfall does not block a change that neither touches it nor worsens it.
