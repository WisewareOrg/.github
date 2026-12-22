# Software development plan

How software is developed and assured in every WisewareOrg repository. The plan adopts two published
sets of requirements by their own identifiers, states how each one is met here, and names what holds
it: a check, a review, or the owner's approval. A change or a release is done when every line of
[section 5](#5-definition-of-done) holds.

## 1. Scope and claim

- The plan covers every repository in WisewareOrg and every work product in it: code, tests,
  requirements, designs, decision records, documentation, and the configuration that builds, checks
  and releases them.
- It is the organization's software plan, configuration management plan and software assurance
  plan in one document (NPR 7150.2D §3.1.3, SWE-013; §5.1.2, SWE-079; §3.6.1, SWE-022).
- It claims conformance to no standard. It adopts the requirements listed in sections
  [6](#6-requirements-mapping-matrix) and [7](#7-security-baseline), as tailored there. NPR 7150.2D
  binds NASA projects and names NASA authorities; an organization outside NASA can adopt its
  requirements and cannot claim compliance with the directive.
- The work is done by people and by AI agents. The plan assigns duties to three roles and to
  checks, never to a named person or tool:
  - the **owner**, the one person who owns WisewareOrg, who stands where the NPR says *project
    manager* and where it names an approving authority (NPR 7150.2D §2.2.3);
  - the **author** of a work product;
  - the **reviewer** of a work product, who took no part in producing it.

## 2. Adopted standards

| Standard | What is adopted | Where |
|---|---|---|
| NASA NPR 7150.2D, *NASA Software Engineering Requirements* | Every requirement Appendix C marks for Class D software, as tailored in the matrix, and the two peer review requirements §5.3.2 and §5.3.3 | [Section 6](#6-requirements-mapping-matrix) |
| OpenSSF *Open Source Project Security Baseline* (OSPS Baseline), version 2026.08.28 | Every Maturity Level 1 requirement | [Section 7](#7-security-baseline) |
| NASA-STD-8739.8B, *Software Assurance and Software Safety Standard* | The safety-critical criteria in its definition of *safety-critical software* | [Section 3](#3-classification) |
| NASA/SP-2016-6105 Rev 2, *NASA Systems Engineering Handbook* | Appendix C, how to write a requirement; §5.3, product verification, tailored to test as the only method; §6.8, decision analysis | [Section 8](#8-tailoring) and [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) |
| Conventional Commits 1.0.0 | The pull request title | [`PROCESS.md`](PROCESS.md) PROC-009 |

- A requirement is cited by its identifier (`SWE-135`, `OSPS-BR-07.01`). The standard's own text is
  what a check or a review is judged against; the *Met by* column says how the organization meets
  it and never replaces it.
- NPR 7150.2D scales itself: Appendix C invokes fewer requirements for a lower software class
  (Appendix D, D.1). This plan uses that scaling and adds no scaling of its own.
- Nothing else is adopted. A rule that appears in neither matrix and in no document
  [section 4](#4-how-a-requirement-is-held) names does not bind.

## 3. Classification

- No WisewareOrg software is safety-critical. None causes or contributes to a hazard, controls a
  hazardous function, mitigates a hazard or its damage, or detects and corrects a hazardous state
  (NASA-STD-8739.8B §3, definition of *safety-critical software*; NPR 7150.2D §3.7.1, SWE-205).
- Every repository that holds software is held to Class D. Class D covers ground software tools
  that support engineering development, software used for informal testing, and software that
  operates a research, development or test laboratory (NPR 7150.2D Appendix D). Where a product
  fits no class by name, the higher class that could apply is taken (Appendix D, D.2); Class E is a
  subset of Class D in Appendix C, so one class serves the organization (§2.2.2: requirements "can
  be tailored more broadly across ... an organization").
- This section is the record of the classification (NPR 7150.2D §3.5.1, SWE-020; §3.5.2,
  SWE-176).
- Before any product is put to a use that would make it safety-critical, or would place it in
  Class C or higher (it flies, operates a vehicle, or controls equipment whose failure could injure
  a person or damage property), this plan is revised to cover it first (NPR 7150.2D §2.2.8,
  SWE-021).

## 4. How a requirement is held

Software assurance here is one rule: every adopted requirement names what holds it, and the
evidence that it held is on the pull request or the release.

A requirement is held by the strongest of these that can decide it:

| Holder | What it is | Evidence |
|---|---|---|
| **Platform** | GitHub records or enforces it with no action by anyone: history, issues, pull requests, rulesets | The record itself |
| **Gate** | A required status check on the default branch. A pull request cannot merge while it fails | The check run on the revision that merges |
| **Review** | An independent review against a written mandate | The review's findings and their resolution, on the pull request |
| **Owner** | An approval only the owner gives | The merge, or the owner's comment on the issue or pull request |
| **Plan** | This document states it | This document |

The gates. Each repository that holds software runs these as required checks on every pull request
into its default branch:

- **Process gates**: `check-branch`, `pr-title` and `repo-floor`, as [`PROCESS.md`](PROCESS.md)
  and [`repository-floor.yml`](repository-floor.yml) state.
- **Static analysis**: for each language the repository writes, an analyser of that language's
  coding standard and a security analyser. The standard is the one the analyser enforces, named in
  the document that configures it.
- **Secret scan**: over the change and its history.
- **Tests**: the repository's whole automated test suite.
- **Coverage**: the suite's code coverage, measured and reported on the pull request.
- **Requirements**: where the repository keeps a requirements tree, that every item is reviewed,
  every link resolves, and every accepted requirement traces to a verification item and a test.
- **Workflow audit**: where the repository has CI workflows, an analyser of workflow permissions,
  action pinning and injection.

[wise-ci](https://github.com/WisewareOrg/wise-ci) provides the gates the organization shares. A
repository's own documentation lists the gates it runs.

Rules for the holders:

- **Evidence is on what merged.** A gate's result counts only on the revision that merges. A
  change made during review is checked and reviewed again.
- **A gate is trusted only after it has been seen to fail.** The change that adds or alters a gate
  records a run in which the defect it exists to catch was seeded and the gate failed, and a valid
  input passed. A gate stands in for a review, so it needs the proof a review would have given.
- **Independence comes from context.** A reviewer judges the work product from the work product
  and the documents that govern it, never from the author's account. An agent that shares its
  author's working context is not independent of it. The owner's approval of a merge is approval,
  not review.
- **A review uses a written mandate** and ends when every finding is fixed, answered with evidence
  the reviewer accepts, or decided by the owner (NPR 7150.2D §5.3.3, SWE-088). The mandates are the
  [reviewer mandates](https://github.com/tjwise99/dotfiles/tree/main/claude/reviews): content, test
  quality, requirements form, and documentation discipline.
- **A review does not judge again what a gate decides.** It judges what no gate can see.
- **A requirement nothing holds is a defect** in this plan or in the repository, filed as an issue
  (NPR 7150.2D §5.5.1, SWE-201).

What the owner does, and nothing more:

- approves each merge into a default branch, or delegates a class of change in advance, recorded
  in [section 8](#8-tailoring);
- authorizes each release;
- decides every change to this plan and every departure from it;
- decides what the documents do not settle.

## 5. Definition of done

A change is done when all of these hold. Each names the requirement it comes from and its holder.

1. It starts from an open issue and its branch, pull request and title meet
   [`PROCESS.md`](PROCESS.md) (SWE-080, SWE-082). *Gate: process gates.*
2. Where it adds or changes behaviour in a repository with a requirements tree, the requirement
   and its verification item are written and reviewed in the same change (SWE-050, SWE-053,
   SWE-052). *Gate: requirements. Review: requirements form.*
3. Every requirement it adds or changes has a passing test that traces to it (SWE-066, SWE-071).
   *Gate: requirements, tests. Review: test quality.*
4. The whole test suite passes, and its results repeat (SWE-062, SWE-186). *Gate: tests.*
5. Coverage is measured, and code the change adds that no test reaches is removed or justified in
   the review (SWE-189). *Gate: coverage. Review: test quality.*
6. Static analysis and the secret scan pass with no finding. A finding is fixed, or suppressed at
   the line with its reason (SWE-061, SWE-135, SWE-185, SWE-207, OSPS-BR-07.01). *Gate: static
   analysis, secret scan.*
7. Every document that states something the change alters is updated in the same change
   (SWE-054). *Review: documentation discipline.*
8. An independent review has run against the mandates and every finding is resolved (SWE-087,
   SWE-088). *Review.*
9. Every gate passed on the revision that merges. *Platform: required status checks.*
10. The owner approves the merge (SWE-082). *Owner.*

A release is done when all of these also hold.

1. It is cut from a default-branch commit on which every gate passed, and every test that runs
   only on a cadence or on hardware has passed on that commit (SWE-084, SWE-194). *Gate: the
   release workflow.*
2. No issue marked for the release's milestone is open, and every open `bug` issue is recorded in
   the release notes as known (SWE-194, SWE-201). *Gate: the release workflow, or Review.*
3. Its artifacts are built from the tagged commit by CI, never on a workstation, and carry their
   license (SWE-085, OSPS-LE-03.02). *Gate: the release workflow.*
4. It has a version description: a Semantic Versioning number, a tag, and notes saying what
   changed (SWE-063). *Gate: the release workflow.*
5. The owner authorizes it (SWE-082). *Owner.*

## 6. Requirements mapping matrix

The requirements NPR 7150.2D Appendix C marks for Class D, with the four that apply only to
safety-critical software left out ([section 3](#3-classification)), and the two peer review
requirements this plan adds. This table is the organization's requirements mapping matrix
(§3.1.13, SWE-125) and its record of tailoring (§3.1.12, SWE-121).

*Applied* means the requirement is met as the NPR words it. *Tailored* means it is met in the way
the row states, which differs from the NPR's wording; [section 8](#8-tailoring) gives the reason.
*Not applied* means the organization has nothing the requirement governs.

### Planning and management

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 3.1.2 | 033 | Assess acquisition against development | Applied | A maintained tool is preferred to code of our own; a piece built instead says why no tool fits ([`CONTRIBUTING.md`](CONTRIBUTING.md)) | Review: content |
| 3.1.3 | 013 | Develop, maintain and execute software plans | Applied | This plan | Plan |
| 3.1.4 | 024 | Track results against the plans; corrective actions managed to closure | Applied | A shortfall against this plan is an issue, open until fixed | Platform: issues |
| 3.1.5 | 034 | Define and document acceptance criteria | Applied | [Section 5](#5-definition-of-done) | Plan |
| 3.1.6 | 036 | Establish the processes, documentation and task lists | Tailored | This plan, [`PROCESS.md`](PROCESS.md) and [`CONTRIBUTING.md`](CONTRIBUTING.md); the task list is the issues | Plan |
| 3.1.7 | 037 | Define the milestones at which progress is reviewed | Tailored | Each issue carries a milestone (PROC-005); progress is reviewed at each pull request and each release | Gate: process gates |
| 3.1.8 | 039 | Require developers to report status to the project | Not applied | No supplier | Plan |
| 3.1.9 | 040 | Require developers to provide products to NASA | Not applied | No supplier | Plan |
| 3.1.10 | 042 | Electronic access to source code | Applied | Every repository is public | Platform |
| 3.1.11 | 139 | Comply with the requirements marked for the class | Applied | This matrix | Plan |
| 3.1.12 | 121 | Document tailored requirements in the plans | Applied | This matrix and [section 8](#8-tailoring) | Plan |
| 3.1.13 | 125 | Maintain a requirements mapping matrix | Applied | This matrix | Plan |
| 3.1.14 | 027 | Conditions on off-the-shelf, open source and reused components | Tailored | Each dependency is pinned in a lock file, updated by pull request through the same gates, and monitored for reported vulnerabilities; its license is checked when it is added | Gate: tests, static analysis. Review: content |
| 3.2.1 | 015 | Cost estimate | Not applied | No budget | Plan |
| 3.2.2 | 151 | Cost estimate conditions | Not applied | No budget | Plan |
| 3.2.3 | 174 | Submit planning parameters to the Center repository | Not applied | No such repository | Plan |
| 3.3.1 | 016 | Document and maintain a schedule | Tailored | Milestones group and order the issues; no dates are kept | Platform: milestones |
| 3.3.3 | 046 | Require developers to provide a schedule | Not applied | No supplier | Plan |
| 3.5.1 | 020 | Classify the software | Applied | [Section 3](#3-classification) | Plan |
| 3.5.2 | 176 | Keep records of classification and of the matrix | Applied | This document's history | Platform |
| 3.6.1 | 022 | Plan and implement software assurance | Tailored | [Section 4](#4-how-a-requirement-is-held); no separate assurance organization | Plan |
| 3.7.1 | 205 | Determine whether software is safety-critical | Applied | [Section 3](#3-classification) | Plan |
| 3.8.2 | 206 | Access to the inputs of generated code | Applied | A generator's input is tracked beside its output | Review: content |
| 3.10.1 | 147 | Specify reusability requirements | Not applied | No software is developed for reuse by another party | Plan |
| 3.10.2 | 148 | Contribute to the NASA software catalog | Not applied | No such catalog | Plan |

### Security

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 3.11.2 | 156 | Cybersecurity assessment, including reused components | Tailored | [Section 7](#7-security-baseline) is the assessment's criteria; dependencies are scanned for reported vulnerabilities | Gate: static analysis. Section 7 |
| 3.11.3 | 154 | Identify cybersecurity risks and their mitigations | Tailored | A repository whose product accepts input from outside itself, holds a credential or runs with privilege states its threats and mitigations in its `SECURITY.md` or architecture document | Review: content |
| 3.11.4 | 157 | Protect communications per NASA-STD-1006 | Not applied | NASA-STD-1006 governs space systems | Plan |
| 3.11.5 | 159 | Test the security mitigations and record the results | Applied | Each mitigation stated under SWE-154 has a test | Gate: tests. Review: test quality |
| 3.11.6 | 207 | Identify, record and implement secure coding practices | Applied | The security analyser's rule set is the recorded practice | Gate: static analysis |
| 3.11.7 | 185 | Verify secure coding by static analysis | Applied | The security analyser | Gate: static analysis |

### Requirements

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 3.12.1 | 052 | Bi-directional traceability; for Class D, requirements to verification and to non-conformances | Applied | Each requirement links to its verification item and tests; a `bug` issue names the requirement it breaks | Gate: requirements. Review: requirements form |
| 4.1.2 | 050 | Establish, record, approve and maintain software requirements | Tailored | A requirements tree, written to NASA/SP-2016-6105 Rev 2 Appendix C. A repository whose software is only development tooling records each tool's required behaviour in the document that describes the tool | Gate: requirements. Review: requirements form |
| 4.1.5 | 053 | Track and manage changes to requirements | Applied | Requirements are tracked files; a change to one puts every item that traces to it back under review | Platform. Gate: requirements |
| 4.1.6 | 054 | Correct inconsistencies among requirements, plans and products | Applied | Fixed in the change that finds it, or filed as an issue | Review: documentation discipline. Platform: issues |
| 4.1.7 | 055 | Validate the requirements | Applied | The owner's approval of the merge that adds or changes a stakeholder need | Owner |

### Implementation and test

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 4.4.3 | 061 | Select, define and adhere to coding standards | Applied | One standard per language, enforced by its analyser | Gate: static analysis |
| 4.4.4 | 135 | Static analysis for defects, security, coverage and complexity | Applied | The analysers and the coverage measurement, on every pull request | Gate: static analysis, coverage |
| 4.4.5 | 062 | Unit test the code | Applied | The test suite | Gate: tests |
| 4.4.6 | 186 | Unit test results are repeatable | Applied | Tests run in CI from a locked environment; a test that passes only sometimes is a defect | Gate: tests |
| 4.4.7 | 063 | A version description for each release | Applied | Tag, version number and release notes | Gate: the release workflow |
| 4.5.2 | 065 | Test plans, procedures, tests and reports | Tailored | The plan is the repository's testing document; a test's procedure is its code; the report is the check run | Gate: tests |
| 4.5.3 | 066 | Test the software against its requirements | Applied | Every requirement is verified by test | Gate: requirements, tests |
| 4.5.5 | 068 | Evaluate test results and record the evaluation | Applied | The check run's verdict on the pull request | Gate: tests |
| 4.5.7 | 071 | Keep tests consistent with requirements | Applied | A changed requirement changes its tests in the same change | Gate: requirements. Review: test quality |
| 4.5.9 | 189 | Select, measure, record and report code coverage | Applied | Line coverage of the test suite, reported on every pull request; a repository may also make a threshold a gate | Gate: coverage |
| 4.5.12 | 192 | Test requirements that trace to a hazard | Not applied | No hazard ([section 3](#3-classification)) | Plan |

### Operation, maintenance and delivery

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 4.6.2 | 075 | Plan operations, maintenance and retirement | Tailored | A released product is maintained under this plan; a retired repository is archived read-only with its README saying what replaces it | Owner |
| 4.6.3 | 077 | Deliver the product with its records | Applied | The release: tag, artifacts and notes | Gate: the release workflow |
| 4.6.4 | 194 | Before delivery, verify requirements are met and defects resolved | Applied | [Section 5](#5-definition-of-done), release lines 1 and 2 | Gate: the release workflow |
| 4.6.5 | 195 | Maintain the software to the same standards | Applied | A fix is a change like any other | Gate: all |
| 4.6.6 | 196 | Identify what is archived and where | Applied | The repository and its releases on GitHub | Platform |

### Configuration management

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 5.1.2 | 079 | A configuration management plan | Applied | This section of the matrix and [`PROCESS.md`](PROCESS.md) | Plan |
| 5.1.3 | 080 | Track and evaluate changes | Applied | Issue, branch and pull request ([`PROCESS.md`](PROCESS.md)) | Gate: process gates |
| 5.1.4 | 081 | Identify configuration items and their versions | Applied | Everything needed to build, check and release a product is tracked in its repository, with toolchains and dependencies pinned in lock files; a version is a commit | Review: content |
| 5.1.5 | 082 | Levels of control and authority to change | Applied | Working branch, changed freely by its author; default branch, changed only by a pull request the owner merges; release tag, never moved | Gate: process gates. Owner |
| 5.1.6 | 083 | Configuration status records | Applied | History, issues, pull requests and check runs | Platform |
| 5.1.7 | 084 | Configuration audits | Applied | [Section 5](#5-definition-of-done), release lines 1 and 3 | Gate: the release workflow |
| 5.1.8 | 085 | Procedures for storage, delivery and release | Applied | The release workflow | Gate: the release workflow |
| 5.5.1 | 201 | Track and maintain non-conformances | Applied | `bug` issues, open until fixed | Platform: issues |

### Added to the Class D set

Appendix C does not invoke peer review for Class D. The organization's work is written largely by
agents, so every change is reviewed.

| NPR | SWE | Requirement, in brief | Status | Met by | Held by |
|---|---|---|---|---|---|
| 5.3.2 | 087 | Peer review requirements, plans, design, code and test procedures | Applied | Every pull request is reviewed by a reviewer independent of its author. A pull request opened by the dependency update tool inside a delegation is reviewed by its gates alone | Review |
| 5.3.3 | 088 | Reviews use a checklist and completion criteria, and track actions to closure | Applied | The reviewer mandates; findings resolved before merge | Review |

## 7. Security baseline

Every Maturity Level 1 requirement of the OSPS Baseline, version 2026.08.28. The Baseline sets
Level 1 "for any code or non-code project with any number of maintainers or users"; Level 2 is for
a project with at least two maintainers, so it is not adopted. The Baseline's own text for each
identifier is at <https://baseline.openssf.org/>.

| Requirement | In brief | Met by | Held by |
|---|---|---|---|
| OSPS-AC-01.01 | Multi-factor authentication for sensitive repository actions | The organization requires two-factor authentication of its members | Platform: organization setting |
| OSPS-AC-02.01 | A new collaborator gets the lowest permission by default | The organization's base permission is read | Platform: organization setting |
| OSPS-AC-03.01 | No direct commit to the primary branch | PROC-012 | Gate: `repo-floor` |
| OSPS-AC-03.02 | The primary branch cannot be deleted | PROC-013 | Gate: `repo-floor` |
| OSPS-BR-01.01 | CI sanitizes untrusted metadata before using it | No value an outsider controls is expanded into a shell | Gate: workflow audit |
| OSPS-BR-01.03 | CI on untrusted code has no access to privileged credentials | No job runs an outside contribution's code with a secret | Gate: workflow audit |
| OSPS-BR-03.01 | Official project channels are encrypted | GitHub serves every channel over HTTPS | Platform |
| OSPS-BR-03.02 | Distribution channels are authenticated | Releases and images are served by GitHub over HTTPS | Platform |
| OSPS-BR-07.01 | No secret is stored in version control | The secret scan | Gate: secret scan |
| OSPS-DO-01.01 | A released product has a user guide | The README says how to install and use it | Review: documentation discipline |
| OSPS-DO-02.01 | A released product says how to report a defect | The repository's issues are open | Platform |
| OSPS-GV-02.01 | A public place to discuss changes | The repository's issues | Platform |
| OSPS-GV-03.01 | The contribution process is explained | [`CONTRIBUTING.md`](CONTRIBUTING.md), served to every repository | Gate: `repo-floor` (PROC-020) |
| OSPS-LE-02.01 | The source license is an open source license | The repository's license | Review: content |
| OSPS-LE-02.02 | The license of released assets is an open source license | The same license | Review: content |
| OSPS-LE-03.01 | The license is in a `LICENSE` file in the repository | `LICENSE` at the root | Review: content |
| OSPS-LE-03.02 | The license ships with released assets | [Section 5](#5-definition-of-done), release line 3 | Gate: the release workflow |
| OSPS-QA-01.01 | The source repository is public at a static URL | Every repository is public | Platform |
| OSPS-QA-01.02 | A public record of every change, its author and its time | Git history | Platform |
| OSPS-QA-02.01 | A dependency list for direct dependencies | The package manager's manifest and lock file | Review: content |
| OSPS-QA-04.01 | A project with several repositories lists them | The organization's GitHub page lists every repository | Platform |
| OSPS-QA-05.01 | No generated executable in version control | None is tracked | Review: content |
| OSPS-QA-05.02 | No unreviewable binary in version control | None is tracked | Review: content |
| OSPS-VM-02.01 | The documentation names security contacts | The organization's `SECURITY.md` | Review: documentation discipline |

Every repository is public. No tracked file holds a secret or an identifier of a real device,
network or site, as [`CONTRIBUTING.md`](CONTRIBUTING.md) states.

## 8. Tailoring

Each departure from an adopted requirement's wording, with its reason. The owner's merge of the
change that records a departure approves it and accepts its risk (NPR 7150.2D §2.2.5).

- **The owner is every authority.** The NPR names a project manager and separate engineering,
  safety and information-security authorities who approve tailoring (§2.2.7). The organization has
  one person. Independence is kept where a second context can give it, in review
  ([section 4](#4-how-a-requirement-is-held)), and is not claimed for approval.
- **No supplier, budget, cost estimate or dated schedule** (SWE-039, SWE-040, SWE-046, SWE-015,
  SWE-151, SWE-174, SWE-016, SWE-037). No work is contracted and no money is budgeted. Work is
  ordered by issues and milestones.
- **No NASA body** (SWE-148, SWE-157, SWE-174). The catalog, the measurement repository and
  NASA-STD-1006 do not exist for the organization.
- **Assurance has no separate organization** (SWE-022). NASA-STD-8739.8B assigns assurance to
  people outside the project. Here every requirement names its holder, and review is independent
  by context.
- **Test is the only verification method** (SWE-066; NASA/SP-2016-6105 Rev 2 §5.3). The handbook
  offers test, analysis, inspection and demonstration. The organization uses test alone, because
  verification must run unattended on every change and the other three need a person. A
  requirement no test can verify is restated until one can.
- **Security assessment is the Baseline** (SWE-156, SWE-154). The NPR points at NASA security
  policy. The OSPS Baseline stands in for it.
- **Test documents are the tests** (SWE-065). No test plan, procedure or report is written apart
  from the repository's testing document, the test code and the check run.
- **Requirements for tooling** (SWE-050). A repository whose software is only development tooling,
  which constrains the organization's own workflows and never a running product, keeps no
  requirements tree.
- **Third-party components** (SWE-027). Counsel review of licenses is replaced by a license check
  when a dependency is added. A dependency is verified by the tests of the product that uses it,
  not to the level of the organization's own code.
- **Dependency updates** (SWE-082, SWE-087). The owner may delegate the merge of an automated
  dependency update that passes every gate. Its gates are its review.

## 9. Keeping the plan true

- The plan changes only by a pull request in WisewareOrg/.github that the owner merges. A change
  to a matrix row states what changed and why in its commit message.
- When the plan changes, and before a release, practice is audited against it: each row's holder
  is read in each repository it applies to, by a reviewer who took no part in the practice
  audited. Each shortfall is an issue in the repository it concerns (NPR 7150.2D §3.1.4, SWE-024;
  §5.1.7, SWE-084).
- Work merged before this plan that falls short of it is a non-conformance, filed as an issue. It
  does not block a change that does not touch it.
- An adopted standard that is superseded or expires is read again and the matrix is revised. NPR
  7150.2D carries an expiration date of 2027-03-08.

## References

Each entry says how far the source was read for this plan.

- NASA, *NASA Software Engineering Requirements*, NPR 7150.2D (effective 2022-03-08). Read: the
  text of every requirement in [section 6](#6-requirements-mapping-matrix), §2.2, Appendix C's
  Class D column and Appendix D. Not read: the lettered sub-items of the requirements, except
  those of SWE-024, SWE-027, SWE-065, SWE-082, SWE-087 and SWE-088.
  <https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=main>
- OpenSSF, *Open Source Project Security Baseline*, version 2026.08.28. Read: the text of every
  Maturity Level 1 requirement. <https://baseline.openssf.org/>
- NASA, *Software Assurance and Software Safety Standard*, NASA-STD-8739.8B (2022). Read: the
  definition of *safety-critical software*. Not read: Table 1.
  <https://standards.nasa.gov/standard/NASA/NASA-STD-87398>
- NASA, *NASA Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2 (2016). Read: §5.3.1.2.1,
  the methods of verification. Appendix C and §6.8 were not read again for this plan; the
  documents that apply them cite them.
  <https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf>
- *Conventional Commits 1.0.0*. <https://www.conventionalcommits.org/en/v1.0.0/>
