# Requirements mapping matrix

How WisewareOrg implements each requirement of the [development plan](DEVELOPMENT-PLAN.md), who
performs each assurance task, and where the organization does not meet a requirement (NPR 7150.2D
§3.1.13, SWE-125). It is also the mapping of the NASA-STD-8739.8B Table 1 tasks (Table 1, SWE-125
task 2 and SWE-121 task 2). The plan states the requirements and every process rule. This record
states none, and changes whenever the implementation or the compliance position changes.

## How the roles are filled

- **Project manager**: the organization's one owner.
- **Software developer**: the owner, or an AI agent working under the owner's direction.
- **Software assurance** and **peer reviewer**: automated checks, and AI agents working in a
  context separate from the one that produced the work.

## Performers

The *Assurance* column assigns each Table 1 task of a requirement, by its task number, to one of
four performers. A row with one performer assigns it every task.

| Performer | Performs | Evidence |
|---|---|---|
| **Gate** | A task a machine can decide. A gate is a required status check: a pull request cannot merge, and a release cannot publish, while it fails | The check run on the revision that merged or was released |
| **Review** | A task that takes judgement on one change: the peer review of the pull request | The findings and how each was resolved, on the pull request |
| **Audit** | A task that takes judgement across a repository or over time | An issue stating the audit's scope, with each shortfall filed as its own issue |
| **PM** | An approval by the project manager | The merge, the release, or a comment on the issue or pull request |

Tasks on hazards and safety-critical software (SWE-052 task 2; SWE-065a task 2; SWE-065b task 2, item d; SWE-066 tasks 2 and 3; SWE-068
task 3; SWE-081 task 2; SWE-087 task 4; SWE-135 tasks 5 and 6) have no performer while no software
is safety-critical.

## Gates

What each gate decides. Which tool does it is the repository's choice. *Organization check* names
the shared check in WisewareOrg/wise-ci that does part of it today; "none" means each repository
has its own or has none.

| Gate | Fails when | Organization check |
|---|---|---|
| **Change control** | The change, its issue, its branch, its pull request or the repository breaks a requirement of [`PROCESS.md`](PROCESS.md) | `check-branch`, `pr-title`, `repo-floor` |
| **Coding standard** | Code breaks a rule of the coding standard selected for its language, or a function's cyclomatic complexity is above 15, with no disposition at the line | `check-python`, for Python |
| **Security analysis** | A security analyser of the language reports a finding with no disposition at the line | none |
| **Secret scan** | The change or its history holds a credential. Push protection refuses the push that carries one | none |
| **Tests** | An automated test fails, is skipped in the environment its test plan assigns it, or gives a different result on a second run of the same revision | none |
| **Coverage** | A line or branch no test reaches is not identified as deactivated code with the configuration that executes it | none |
| **Requirements** | A requirement is unreviewed, a trace link does not resolve, an approved requirement has no test, a test traces to no requirement, or a `bug` issue names no requirement | `check-reqs`, for review status and links |
| **Dependencies** | A dependency is not pinned in a lock, has a reported vulnerability with no disposition, or carries a license not on the repository's accepted list | none |
| **Workflow audit** | A CI workflow expands a value an outsider controls into a shell, runs outside code with access to a secret or uses an action not pinned to a commit | none |
| **Repository content** | The repository has no license file, a license that is not an open source license, no test plan, no security contacts, a README of a released product that does not say how to report a defect, or a tracked generated executable or unreviewable binary | none |
| **Release** | A release acceptance criterion of the plan does not hold for the commit being released | none |
| **Organization settings** | The organization does not require multi-factor authentication, grants a new member more than the lowest permission, or has a repository that is private or has issues disabled | none |

## Non-conformances

Requirements the organization does not meet, as of 2026-12-22. NC-1 to NC-3 follow from the
organization being one person. They are accepted, and close only if that changes. No other
non-conformance has an issue yet.

| | Requirement | What is not met |
|---|---|---|
| NC-1 | NPR 7150.2D §2.2.5, §2.2.7; SWE-020, SWE-121, SWE-082 | The project manager is every approving authority. No second party concurs with a classification, a tailoring or an acceptance |
| NC-2 | SWE-022; the plan's roles; ACC-R5 | No assurance organization exists apart from the project manager. A reviewing agent is separate from the author by working context only: it judges the work product from the work product and the documents that govern it. The assurance sign-off of a release is an audit by such an agent |
| NC-3 | SWE-015, SWE-151, SWE-016, SWE-046 | No cost estimate and no dated schedule are kept. No assurance schedule is kept (SWE-016 task 2) |
| NC-4 | SWE-205 | No hazard analysis has been performed. The safety-critical determinations in the plan rest on each system's stated use |
| NC-5 | OSPS-AC-01.01 | The organization does not require two-factor authentication of its members |
| NC-6 | OSPS-AC-02.01 | The organization's base permission is read. The lowest available is none |
| NC-7 | OSPS-AC-03.01, OSPS-AC-03.02, SWE-082 | WisewareOrg/.github has no rulesets: its default branch accepts a direct commit and can be deleted. The plan and this matrix are held there. mergify-trial's rulesets are not those of the repository floor |
| NC-8 | OSPS-BR-07.01 | Push protection is off in WisewareOrg/.github, WiseBenchManager and mergify-trial |
| NC-9 | OSPS-LE-03.01, OSPS-LE-02.01 | WisewareOrg/.github, wise-renovate, meta-wisekiosk and mergify-trial have no license |
| NC-10 | OSPS-VM-02.01 | The organization has no `SECURITY.md` |
| NC-11 | OSPS-QA-04.01 | No document lists the organization's codebases |
| NC-12 | The plan's ASR-3; SWE-176, SWE-083 | Gate evidence is a check run, which the hosting platform keeps for a limited period and not for the life of the project |
| NC-13 | The plan's ACC-C10 | [`repository-floor.yml`](repository-floor.yml) does not require a pull request's checks to have run against the current default branch. Where a check runs on the commit a merge creates, it runs after the merge |
| NC-14 | SWE-081 | The instructions reviewing agents work from are kept outside the organization's repositories, at no pinned version, and do not refer to the plan's checklists |
| NC-15 | The plan's ASR-4; SWE-088 | A gate could decide that every review finding is resolved, and none does |
| NC-16 | SWE-040 | No development or management metrics are collected beyond coverage and complexity |
| NC-17 | SWE-027 | (c) No intellectual property counsel is consulted. (f) A dependency's reported vulnerabilities are checked; its other reported defects are not |
| NC-18 | The plan's ASR-4 | Most gates have no organization check, and no repository runs all of them |
| NC-19 | SWE-139 | Follows from the other rows |
| NC-20 | SWE-082, SWE-087; the plan's ACC-C9, ACC-C11 | The dependency update tool merges minor, patch, digest and lock updates itself, with no peer review and no authorization by the project manager. The updates include the shared checks |
| NC-21 | SWE-013 | The assurance plan's content has not been compared with NASA-HDBK-2203, which Table 1 task 2 names |
| NC-22 | SWE-080 | A change is approved at its merge, after it is implemented. Table 1 task 2, item b, has it approved before |

## The matrix

*Status* is the organization's position:

- **Met**: met for the organization, by a document in WisewareOrg/.github or by a setting read
  on the date above. Followed by an NC, it is met except as that NC states.
- **Repo**: met or not in each repository. An audit decides, and each shortfall is an issue there.
  No repository has been audited against this matrix.
- **NC**: not met, as the non-conformance named states.

### Planning and management

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 033 | The pull request that adds a developed component records the existing components considered and why none was taken | Review | Repo |
| 013 | The development plan; each repository's test plan | Audit | Met; Repo for the test plan. NC-21 |
| 024 | A shortfall against the plan is an issue, closed by its fix. A change to the plan is a merged pull request | Audit | Repo |
| 034 | The plan's acceptance criteria | Audit | Met |
| 036 | The plan and [`PROCESS.md`](PROCESS.md) are the processes. A repository's documentation index lists its documents and products. Its open issues are the task list | Audit | Repo |
| 037 | Review at every pull request; audit at every release and every change to the plan | Audit | Met |
| 039 | Every work product, verification result and review is on the pull request | 1, 5 to 8 Audit. 2 to 4 Review | Repo |
| 040 | The same records, kept by the hosting platform | Audit | Repo. NC-16 |
| 042 | Every repository is public | Gate: organization settings | Met |
| 139 | This matrix | Audit | NC-19 |
| 121 | The plan's section on reading the NPR outside NASA, and [Not adopted](#not-adopted) below | Audit | NC-1 |
| 125 | This matrix | Audit | Met |
| 027 | (a), (d) The pull request that adds a direct dependency records what it is needed for and that it is maintained. (b) It has usage documentation. (c) Its license is on the repository's accepted list. (e) The product's tests exercise every use the product makes of it. (f) Every dependency is checked against reported vulnerabilities on every change and on a schedule | Gate: dependencies (c, f); tests and coverage (e). Review (a, b, d) | Repo. NC-17 |
| 015 | None | None | NC-3 |
| 151 | None | None | NC-3 |
| 016 | The issue of every branch carries an open milestone (PROC-005, milestone). No dates | Gate: change control, for the milestone | NC-3 |
| 046 | None | None | NC-3 |
| 020 | The plan's classification | Audit | Met. NC-1 |
| 176 | The version history of the plan and of this matrix | Audit | Met. NC-12 |
| 022 | The *Assurance* column of this matrix | Audit | NC-2 |
| 205 | The plan's classification | None | NC-4 |
| 206 | A generator's input is tracked beside its output, and CI reproduces the output from it | Gate: tests | Repo |
| 147 | A component another repository consumes states its interface and its version | Review | Repo |

### Security

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 156 | The OSPS Baseline rows below; the dependencies gate for reused components | As the Baseline rows assign | Repo |
| 154 | The threat model is kept in the repository's `SECURITY.md` or architecture document: assets, trust boundaries, each threat and its mitigation | Review, of a change to it. Audit | Repo |
| 157 | The threat model of a product with communications capabilities states how unauthorized access is prevented; each protection is a requirement with a test | Review. Audit | Repo |
| 159 | Each mitigation in the threat model is a requirement with a test | 1 Gate: requirements, tests. 2 Review | Repo |
| 207 | The secure coding rule set is the security analysis gate's configuration | Audit | Repo |
| 185 | The security analysis gate | Gate: security analysis | Repo |

| OSPS | Implementation | Assurance | Status |
|---|---|---|---|
| AC-01.01 | The organization's two-factor authentication requirement | Gate: organization settings | NC-5 |
| AC-02.01 | The organization's base permission | Gate: organization settings | NC-6 |
| AC-03.01 | PROC-012, default-branch pull requests | Gate: change control | Repo. NC-7 |
| AC-03.02 | PROC-013, default-branch deletion | Gate: change control | Repo. NC-7 |
| BR-01.01 | No value an outsider controls is expanded into a shell | Gate: workflow audit | Repo |
| BR-01.03 | No job runs an outside contribution's code with access to a secret | Gate: workflow audit | Repo |
| BR-03.01 | Every project channel is on the hosting platform, served over HTTPS | Audit | Repo |
| BR-03.02 | Releases and images are served by the hosting platform over HTTPS | Audit | Repo |
| BR-07.01 | Push protection refuses a push that carries a credential; the secret scan checks the change and its history | Gate: secret scan | Repo. NC-8 |
| DO-01.01 | The README of a released product says how to install and use it | Review | Repo |
| DO-02.01 | The README of a released product says how to report a defect | Gate: repository content | Repo |
| GV-02.01 | Issues are enabled in every repository | Gate: organization settings | Met |
| GV-03.01 | [`CONTRIBUTING.md`](CONTRIBUTING.md), served to every repository (PROC-020, organization contributing guide) | Gate: change control | Met |
| LE-02.01 | The repository's license is OSI-approved | Gate: repository content | Repo. NC-9 |
| LE-02.02 | The same license covers released assets | Gate: release | Repo |
| LE-03.01 | `LICENSE` at the repository root | Gate: repository content | Repo. NC-9 |
| LE-03.02 | The release carries the license | Gate: release | Repo |
| QA-01.01 | Every repository is public | Gate: organization settings | Met |
| QA-01.02 | Version history, never rewritten on the default branch (PROC-014, default-branch force-push) | Gate: change control | Repo. NC-7 |
| QA-02.01 | The package manager's manifest and lock | Gate: dependencies | Repo |
| QA-04.01 | None | Audit | NC-11 |
| QA-05.01 | No generated executable is tracked | Gate: repository content | Repo |
| QA-05.02 | No unreviewable binary is tracked | Gate: repository content | Repo |
| VM-02.01 | None for the organization; a repository's own `SECURITY.md` | Gate: repository content | Repo. NC-10 |

### Requirements

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 052 | Every requirement links to the tests that verify it, and every test to its requirement. Every `bug` issue names the requirement it breaks | Gate: requirements | Repo |
| 050 | Requirements are tracked, identified items in the repository. The project manager's merge approves them | Gate: requirements. Review, of each item against the requirements standard. PM | Repo |
| 053 | A requirement changes only by pull request. A change to one puts every item that traces to it back under review in the same pull request | Gate: requirements | Repo |
| 054 | An inconsistency is fixed in the pull request that finds it, or filed as an issue | Review. Audit | Repo |
| 055 | Each stakeholder need has tests that run the built product in its intended environment, as the test plan states | Gate: tests. Review, that the environment is the intended one | Repo |

### Implementation and test

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 061 | The coding standard for each language is named in the repository and checked by an analyser | 1 Audit. 2 Gate: coding standard; Review, for a rule no analyser checks | Repo |
| 135 | The coding standard, security analysis and coverage gates on every pull request | 1, 2, 4 Gate: coding standard, security analysis, coverage. 3 Review, of each disposition the change adds. 7 Audit | Repo |
| 062 | Every unit has tests | Gate: tests, coverage | Repo |
| 186 | The test environment is defined in the repository and pinned. A test that passes only sometimes is a defect | Gate: tests | Repo |
| 063 | Generated by the release workflow from the tag | Gate: release | Repo |
| 065 | (a) A test plan in the repository. (b), (c) A test's procedure is its automated code. (d) The test report is the recorded result of the run and the release's authorization, kept with each release | a: Gate: repository content; Review, of its content. b: 1 Gate: requirements; 2 Review. c: Gate: tests; Audit. d: Gate: release | Repo |
| 066 | Every requirement has a test at the level it is stated | 1 Gate: requirements, tests; Review, of the level | Repo |
| 068 | Each test asserts its expected result, so the run's verdict is the evaluation. A failure is fixed or filed as a `bug` issue | 1 Gate: tests. 2 Audit | Repo |
| 071 | A change to a requirement changes its tests in the same pull request | Gate: requirements, that the tests changed. Review, that they cover the requirement | Repo |
| 189 | Line and branch coverage of the whole suite on every pull request and with each release | Gate: coverage, release. Review, of each disposition | Repo |

### Operation, maintenance and delivery

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 075 | A released product's README says how it is installed, operated and updated, and which releases are maintained. A retired repository is archived read-only, and its README says what replaces it | 1 Review. 2 Audit | Repo |
| 077 | The release: tag, artifacts built by CI from the tag, their digests and build provenance, version description, test report | 1 Gate: release. 2 Audit | Repo |
| 194 | The release gate checks the milestone's issues and the gates' results on the tagged commit. An audit signs the release off. The project manager authorizes it | 1 to 5 Gate: release. 6 Audit. PM | Repo. NC-2 |
| 195 | A fix is a change like any other | Audit | Repo |
| 196 | The repository and its releases on the hosting platform, never deleted | Audit | Repo. NC-12 |

### Configuration management

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 079 | The plan's configuration management requirements, with [`PROCESS.md`](PROCESS.md) | Audit | Met |
| 080 | Issue, branch and pull request, as [`PROCESS.md`](PROCESS.md) states | 1 Review. 2, 3 Gate: change control, tests | Repo. NC-22 |
| 081 | Source, tests and their data, requirements, documents and CI configuration are tracked; every tool and dependency is pinned in a lock. A version is a commit | Gate: dependencies. Audit | Repo. NC-14 |
| 082 | An author changes a working branch freely. The default branch changes only by a pull request that passes every gate and that the project manager merges. A release tag is created once and never moved | 1 Review, of every change. 2 Audit. PM | Repo. NC-1, NC-7, NC-20 |
| 083 | Version history, issues, pull requests, check runs and releases | Audit | Repo. NC-12 |
| 084 | The release gate: the artifacts are built from the tagged commit, and their digests and provenance match | Gate: release | Repo |
| 085 | Releases are made only by the release workflow, from a tag | Audit | Repo |
| 201 | Every defect is a `bug` issue, open until its fix merges. One accepted without a fix is closed with the project manager's stated reason | 1 Audit. 2 Review, of each disposition; Audit | Repo |

### Peer review

| SWE | Implementation | Assurance | Status |
|---|---|---|---|
| 087 | Every pull request is reviewed by an agent in a context separate from its author's | 1, 2 Audit. 3 Review, of a change to the plan | Repo. NC-2, NC-20 |
| 088 | The plan's checklists and criteria. The review's record names the reviewer and the inputs it was given | 1, 3 Audit. 2 Review | Repo. NC-2, NC-14, NC-15 |

## Not adopted

Requirements NPR 7150.2D Appendix C marks for Class D that the plan does not apply, with the
justification (Appendix C, C.3).

| SWE | Requirement | Justification | Risk accepted |
|---|---|---|---|
| 174 | Submit planning parameters to a Center measurement repository | No such repository exists outside NASA | None: the requirement serves NASA's own estimation |
| 148 | Contribute reuse candidates to the NASA software catalog | The catalog is NASA's. Every repository is public instead | None |
| 023 | Safety-critical software requirements of NASA-STD-8739.8 | No software is safety-critical | NC-4: the determination has no hazard analysis behind it |
| 134 | Safety-critical design conditions (a) to (l) | As SWE-023 | As SWE-023 |
| 219 | Full code coverage of safety-critical components | As SWE-023 | As SWE-023 |
| 220 | Cyclomatic complexity of 15 or lower for safety-critical components | As SWE-023. The plan's COD-4 uses the value as a threshold for attention | As SWE-023 |
| 192 | Test the requirements that trace to a hazard | No hazard is identified | As SWE-023 |
