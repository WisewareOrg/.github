# Software development plan

The process requirements for software developed in WisewareOrg. The plan adopts published
requirements by their own identifiers and states the selections those requirements leave to a
project. It does not say who or what carries a requirement out, or how far practice meets it; the
[requirements mapping matrix](REQUIREMENTS-MAPPING-MATRIX.md) records that.

## 1. Purpose and scope

- This plan is the software development plan, the software configuration management plan and the
  software assurance plan for every WisewareOrg repository (NPR 7150.2D §3.1.3, SWE-013; §5.1.2,
  SWE-079; NASA-STD-8739.8B Table 1, SWE-013 task 2).
- It applies to every work product of a repository: code, tests, requirements, designs, decision
  records, documentation, and the configuration that builds, checks and releases them.
- It claims conformance to no standard. Where the organization does not meet a requirement of this
  plan, the requirement stands as written and the shortfall is recorded as a nonconformance
  ([section 8](#9-compliance-and-nonconformance)).

## 2. Applicable documents

| Document | What is adopted |
|---|---|
| NASA NPR 7150.2D, *NASA Software Engineering Requirements* | Every requirement Appendix C marks for Class D software, and §5.3.2 and §5.3.3 |
| NASA-STD-8739.8B, *Software Assurance and Software Safety Standard* | The Table 1 assurance tasks for each adopted NPR requirement, and the §3 definitions |
| OpenSSF *Open Source Project Security Baseline* (OSPS Baseline), version 2026.08.28 | Every Maturity Level 1 requirement |
| NASA/SP-2016-6105 Rev 2, *NASA Systems Engineering Handbook* | Appendix C, how to write a requirement; §5.3.1.2 and Table 5.3-1, on test; §6.8, decision analysis |
| Semantic Versioning 2.0.0 | Release identification |

- A requirement is cited by its identifier (`SWE-135`, `OSPS-BR-07.01`). The source's own text
  governs; the brief statement in this plan is an index to it.
- The organization's procedures implement this plan: [`PROCESS.md`](PROCESS.md) for change
  control, [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) for decision analysis and its record,
  [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to take part. Where a procedure and this plan
  differ, this plan governs.

### Reading the NPR outside NASA

The NPR is written for NASA. It is read here with these substitutions and no others.

- *NASA*, *the Government* and *the Center* mean the organization.
- *Agency security policies* (SWE-156) means the OSPS Baseline as adopted above.
- Three requirements name a NASA facility that has no counterpart and are not adopted: the Center
  measurement repository (SWE-174), the NASA software sharing and reuse system (SWE-148), and
  NASA-STD-1006 for space systems (SWE-157).
- The four requirements that apply only to safety-critical software (SWE-023, SWE-134, SWE-219,
  SWE-220) and the requirement on hazards (SWE-192) apply only if the classification in
  [section 3](#3-software-classification) changes.

## 3. Software classification

- Software is safety-critical if it meets a criterion of NASA-STD-8739.8B §3, *safety-critical
  software*: it causes or contributes to a hazardous condition, controls a function identified in a
  hazard, mitigates a hazard or its damage, or detects and corrects a hazardous state (NPR 7150.2D
  §3.7.1, SWE-205). No WisewareOrg software meets a criterion.
- All WisewareOrg software is Class D, "Basic Science/Engineering Design and Research and
  Technology Software" (NPR 7150.2D Appendix D; §3.5.1, SWE-020). Class E is excluded because it
  "does not support ground tests, flight tests, or operations". Where more than one class appears
  to apply, "assign the higher of the classes" (Appendix D, D.2).
- One classification covers the organization (§2.2.2: requirements "can be tailored more broadly
  across ... an organization"). This section is its record (§3.5.2, SWE-176).
- Software is reclassified, and this plan revised, before it is put to a use that would make it
  safety-critical or Class C or higher (§2.2.8, SWE-021).

## 4. Roles

The roles are those the adopted standards name. A role is a set of duties, not a person.

- **Project manager**: holds every duty the NPR assigns with "the project manager shall", and is
  the authority that approves changes, releases and this plan (NPR 7150.2D §5.1.5, SWE-082,
  item b). The duties "may be further delegated within the organization" (§2.2.3).
- **Software developer**: produces a work product.
- **Software assurance**: performs the NASA-STD-8739.8B Table 1 tasks. Software assurance is
  separate from development: its tasks are done "when software assurance personnel make certain
  that others have performed the specified software assurance, management, and engineering
  activities" (NASA-STD-8739.8B §3, *assure*).
- **Peer reviewer**: reviews a work product it did not produce (NPR 7150.2D §5.3.2, SWE-087).

## 5. Process requirements

Each table lists the adopted requirements for one area. *Selection* states what the organization
has chosen where the requirement leaves a choice to the project; a blank means the requirement
applies as its source words it.

### Planning and management

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 3.1.2 | 033 | Assess options for acquisition versus development | Recorded in the change that adds a developed component |
| 3.1.3 | 013 | Develop, maintain and execute software plans, security plans included | This plan, and each repository's test plan |
| 3.1.4 | 024 | Track results against the plans; corrective actions managed to closure; changes to commitments recorded | |
| 3.1.5 | 034 | Define and document acceptance criteria | [Section 7](#8-acceptance-criteria) |
| 3.1.6 | 036 | Establish and maintain the processes, documentation plans, product list and task list | |
| 3.1.7 | 037 | Define the milestones at which progress is reviewed and audited | Every change; every release; every change to this plan |
| 3.1.8 | 039 | The developer reports status and gives insight into development and test | |
| 3.1.9 | 040 | The developer provides products, traceability, change records and non-conformances in electronic form | |
| 3.1.10 | 042 | Electronic access to the source code in modifiable form | |
| 3.1.11 | 139 | Comply with the requirements marked for the class | |
| 3.1.12 | 121 | Document each tailored requirement in the plans | [Section 2](#reading-the-npr-outside-nasa) |
| 3.1.13 | 125 | Maintain a requirements mapping matrix | [The matrix](REQUIREMENTS-MAPPING-MATRIX.md) |
| 3.1.14 | 027 | Conditions (a) to (f) on each off-the-shelf, open source or reused component | |
| 3.2.1 | 015 | A software cost estimate model | |
| 3.2.2 | 151 | Conditions on the cost estimate | |
| 3.3.1 | 016 | A software schedule that reflects dependencies | |
| 3.3.3 | 046 | The developer provides a schedule | |
| 3.5.1 | 020 | Classify the software | [Section 3](#3-software-classification) |
| 3.5.2 | 176 | Keep records of classification and of the mapping matrix | |
| 3.6.1 | 022 | Plan and implement software assurance per NASA-STD-8739.8 | [Section 6](#7-software-assurance) |
| 3.7.1 | 205 | Determine whether each component is safety-critical | [Section 3](#3-software-classification) |
| 3.8.2 | 206 | Access to the models and data used as inputs to generated code | |
| 3.10.1 | 147 | Specify reusability requirements | |

### Security

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 3.11.2 | 156 | A cybersecurity assessment of the software, reused components included | Against the OSPS Baseline requirements listed below |
| 3.11.3 | 154 | Identify cybersecurity risks and their mitigations, and plan the mitigations | A threat model for each product that accepts external input, holds a credential or runs with privilege |
| 3.11.5 | 159 | Test each cybersecurity mitigation and record the results | |
| 3.11.6 | 207 | Identify, record and implement secure coding practices | [Section 6.3](#63-coding-standard) |
| 3.11.7 | 185 | Verify by static analysis that the code meets the secure coding standard | |

The OSPS Baseline Maturity Level 1 requirements:

| Requirement | In brief |
|---|---|
| OSPS-AC-01.01 | Multi-factor authentication to read or modify a sensitive resource |
| OSPS-AC-02.01 | A new collaborator gets the lowest available privileges by default |
| OSPS-AC-03.01 | A direct commit to the primary branch is prevented |
| OSPS-AC-03.02 | Deleting the primary branch is prevented or needs explicit confirmation |
| OSPS-BR-01.01 | A CI pipeline sanitizes and validates untrusted metadata before using it |
| OSPS-BR-01.03 | A CI pipeline running untrusted code has no access to privileged credentials |
| OSPS-BR-03.01 | Every official project channel is delivered over an encrypted channel |
| OSPS-BR-03.02 | Every official distribution channel is cryptographically authenticated |
| OSPS-BR-07.01 | No unencrypted secret is stored in version control |
| OSPS-DO-01.01 | A released project documents its basic functionality for users |
| OSPS-DO-02.01 | A released project documents how to report a defect |
| OSPS-GV-02.01 | A public mechanism for discussing proposed changes and obstacles |
| OSPS-GV-03.01 | The contribution process is explained |
| OSPS-LE-02.01 | The source license is an open source license |
| OSPS-LE-02.02 | The license of released assets is an open source license |
| OSPS-LE-03.01 | The source license is in a license file in the repository |
| OSPS-LE-03.02 | The license ships with the released assets |
| OSPS-QA-01.01 | The source repository is publicly readable at a static URL |
| OSPS-QA-01.02 | A public record of every change, who made it and when |
| OSPS-QA-02.01 | A dependency list accounting for direct dependencies |
| OSPS-QA-04.01 | A project with several repositories documents the list of its codebases |
| OSPS-QA-05.01 | No generated executable in version control |
| OSPS-QA-05.02 | No unreviewable binary in version control |
| OSPS-VM-02.01 | The documentation contains security contacts |

### Requirements

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 3.12.1 | 052 | Bi-directional traceability | The Class D traces of §3.12.1 Table 1: software requirements to their verification, and to their non-conformances |
| 4.1.2 | 050 | Establish, record, approve and maintain software requirements | [Section 6.1](#61-requirements-standard) |
| 4.1.5 | 053 | Track and manage changes to the requirements | |
| 4.1.6 | 054 | Identify and correct inconsistencies among requirements, plans and products | |
| 4.1.7 | 055 | Validate the requirements, so the software performs as intended in the customer's environment | [Section 6.2](#62-verification-standard) |

### Implementation and test

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 4.4.3 | 061 | Select, define and adhere to coding methods, standards and criteria | [Section 6.3](#63-coding-standard) |
| 4.4.4 | 135 | Static analysis to detect defects, security, coverage and complexity | [Section 6.3](#63-coding-standard) |
| 4.4.5 | 062 | Unit test the code | |
| 4.4.6 | 186 | Unit test results are repeatable | |
| 4.4.7 | 063 | A software version description for each release | Its Semantic Versioning identifier, what changed, the known defects, and the static analysis results for the released configuration (NASA-STD-8739.8B Table 1, SWE-063 task 2) |
| 4.5.2 | 065 | Establish and maintain test plans, test procedures, tests and test reports | [Section 6.2](#62-verification-standard) |
| 4.5.3 | 066 | Test the software against its requirements | [Section 6.2](#62-verification-standard) |
| 4.5.5 | 068 | Evaluate test results and record the evaluation | |
| 4.5.7 | 071 | Keep test plans and procedures consistent with the requirements | |
| 4.5.9 | 189 | Select, implement, track, record and report code coverage measurements | [Section 6.2](#62-verification-standard) |

### Operation, maintenance and delivery

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 4.6.2 | 075 | Plan and implement operations, maintenance and retirement | |
| 4.6.3 | 077 | Deliver the product with its records, as-built records included | |
| 4.6.4 | 194 | Before delivery, verify that requirements are met or dispositioned, approved changes implemented and designated defects resolved | |
| 4.6.5 | 195 | Maintain the software to the standards of its class | |
| 4.6.6 | 196 | Identify the records and tools to archive, where, and how they are reached | |

### Configuration management

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 5.1.2 | 079 | A software configuration management plan | This section, with [`PROCESS.md`](PROCESS.md) |
| 5.1.3 | 080 | Track and evaluate changes | [`PROCESS.md`](PROCESS.md) |
| 5.1.4 | 081 | Identify the configuration items and their versions | Everything needed to build, check and release a product, with each tool and dependency at an exact version |
| 5.1.5 | 082 | Designate the levels of control, who authorizes changes and who makes them at each level | Levels: working branch, default branch, release. The project manager authorizes a change to the default branch and a release |
| 5.1.6 | 083 | Records of configuration status | |
| 5.1.7 | 084 | Configuration audits | Before each release |
| 5.1.8 | 085 | Procedures for storage, handling, delivery, release and maintenance of deliverables | |
| 5.5.1 | 201 | Track and maintain software non-conformances | |

### Peer review

Appendix C does not invoke these for Class D. The organization adopts them.

| NPR | SWE | Requirement | Selection |
|---|---|---|---|
| 5.3.2 | 087 | Peer review of requirements, plans, design items, code and test procedures | Every change to a default branch |
| 5.3.3 | 088 | Each review uses a checklist, readiness and completion criteria, tracks its actions to resolution and identifies its participants | Ready when the change's verification passes; complete when every finding is resolved |

## 6. Development standards

The standards every repository's requirements, tests and code are written to. They are the
selections the requirements of [section 5](#5-process-requirements) leave to the project.

### 6.1 Requirements standard

How a requirement is written (NPR 7150.2D §4.1.2, SWE-050). The source is NASA/SP-2016-6105 Rev 2
Appendix C, cited below by its section.

- **Form.** A requirement reads "product ABC shall XYZ": the product, *shall*, an active verb, and
  what is to be done (C.2).
- **Terms.** *Shall* states a requirement, *will* a fact or declaration of purpose, *should* a
  goal (C.1).
- **One thought.** A requirement statement has one subject and one predicate. It is "a stand-alone
  statement as opposed to multiple requirements in a single statement, or a paragraph that
  contains both requirements and rationale" (C.4, Clarity).
- **What, not how.** A requirement is free of implementation: it states "WHAT is needed, NOT HOW
  to provide it" (C.2). It is also free of descriptions of operations and of personnel or task
  assignments (C.4, Compliance).
- **Measurable.** A qualitative or performance value is "complete with tolerances" (C.2).
- **Positive.** A requirement is stated positively, "as opposed to negatively, i.e., 'shall not'"
  (C.3).
- **Unambiguous.** A requirement is free of indefinite pronouns, of ambiguous terms ("as
  appropriate", "etc.", "and/or", "but not limited to") and of the unverifiable terms C.4 lists
  under Verifiability (*flexible*, *easy*, *sufficient*, *adequate*, *user-friendly*, *fast*,
  *robust*, *quickly* and the rest) (C.4, Clarity and Verifiability/Testability).
- **Consistent terms.** A requirement uses the same term for the product and its parts
  throughout, and the terms of the project's glossary (C.2; C.4, Consistency).
- **Rationale.** A requirement is "accompanied by an intelligible rationale, including any
  assumptions", kept apart from the statement (C.3; C.4, Clarity).
- **Unsettled values.** A value not yet settled is marked To Be Resolved with a best estimate, its
  rationale and what will resolve it (C.3).
- **Identified.** Each requirement is uniquely numbered so that it can be referenced (C.4,
  Traceability).
- **Necessary and traced.** Each requirement is necessary to meet its parent, and traces to a
  higher-level requirement or to a stated need: "If it is not necessary, it is not a requirement"
  (C.4, Traceability).
- **Verifiable.** A means exists to measure the requirement and verify compliance, and its
  criteria for verification can be stated (C.4, Verifiability/Testability). The means is a test
  ([section 6.2](#62-verification-standard)).
- **The set.** Read together, the requirements do not contradict one another, none is missing, and
  error detection, handling and recovery are specified (C.4, Consistency, Completeness and
  Reliability).
- Appendix C in full is the checklist a requirement is reviewed against (NPR 7150.2D §5.3.3,
  SWE-088, item a).

### 6.2 Verification standard

How software is tested (NPR 7150.2D §4.5.2, SWE-065; §4.5.3, SWE-066).

- **Method.** Every requirement is verified by test. Analysis, inspection and demonstration are
  not used to verify a requirement. A requirement no test can verify does not meet
  [section 6.1](#61-requirements-standard) and is rewritten.
- **Requirements-based.** Every test is derived from a requirement and traces to it, and every
  requirement has tests (SWE-066; NASA-STD-8739.8B Table 1, SWE-066 task 1; SWE-052).
- **Conditions.** The tests of a requirement include its operational conditions and its
  off-nominal conditions, boundary conditions among them (NASA-STD-8739.8B Table 1, SWE-065b
  task 2, item c).
- **Pass and fail.** Every test states its acceptance or pass and fail criteria (SWE-065b task 2,
  item b). A numeric expected result has "values with tolerances for acceptance or rejection"
  (NASA/SP-2016-6105 Rev 2 Table 5.3-1).
- **Levels.** Verification is performed "at several layers in the product hierarchy"
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2): the unit (NPR 7150.2D §4.4.5, SWE-062), the integrated
  components across their interfaces, and the built product.
- **Validation.** Tests of the built product in its intended environment show that it performs as
  intended there (NPR 7150.2D §4.1.7, SWE-055): "Test as you fly, and fly as you test"
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.1).
- **Test plan.** Each repository has a test plan. It states the test levels, what each proves, the
  environment each runs in, and the "identification of test configuration and any differences from
  flight operational configuration" (SWE-065, item a; NASA/SP-2016-6105 Rev 2 Table 5.3-1).
- **Procedures.** A test procedure is automated, and is a configuration item like the code it
  tests (SWE-065, items b and c; NASA-STD-8739.8B Table 1, SWE-065c task 1).
- **Repeatable.** The same configuration gives the same result on every run. The procedures,
  scripts, results and data needed to repeat a test are kept (NPR 7150.2D §4.4.6, SWE-186;
  NASA-STD-8739.8B Table 1, SWE-186 task 1).
- **Coverage.** Line and branch coverage of the tests is measured. Code no test reaches is one of
  four things, and each is acted on: a missing requirement is written; a missing test is added;
  extraneous or dead code is removed; deactivated code is identified with the configuration that
  executes it (NPR 7150.2D §4.5.9, SWE-189, note).
- **Results.** Every test result is evaluated against its criteria and recorded. A failure is a
  non-conformance, recorded and tracked to closure (NPR 7150.2D §4.5.5, SWE-068; §5.5.1, SWE-201).
- **Report.** A test report holds the as-run test data and the results (SWE-065, item d;
  NASA-STD-8739.8B Table 1, SWE-065d task 2).
- **Consistency.** A change to a requirement changes its tests with it (NPR 7150.2D §4.5.7,
  SWE-071).
- **Security.** Each cybersecurity mitigation is tested and its result recorded (NPR 7150.2D
  §3.11.5, SWE-159).

### 6.3 Coding standard

How code is written and checked (NPR 7150.2D §4.4.3, SWE-061; §4.4.4, SWE-135).

- Each language a repository writes has one published coding standard and one published secure
  coding rule set, each named in the repository (SWE-061; §3.11.6, SWE-207).
- Static analysis checks the code against both on every change (SWE-135; §3.11.7, SWE-185).
- The thresholds: no open defect finding and no open security finding (NASA-STD-8739.8B Table 1,
  SWE-135 task 7). A finding is fixed, or dispositioned where it occurs with its reason.
- Cyclomatic complexity is measured for every function. No maximum is set (NPR 7150.2D §4.4.4,
  note).

## 7. Software assurance

- Software assurance performs, for each requirement in [section 5](#5-process-requirements), the
  tasks NASA-STD-8739.8B Table 1 states for it (NPR 7150.2D §3.6.1, SWE-022).
- A task is performed to the meaning of its verb in NASA-STD-8739.8B §3. To *confirm* is to "check
  to see that activities specified in the software engineering requirements are adequately done and
  evidence of the activities exists as proof". To *assess* is to "judge results against plans or
  work product requirements".
- Evidence is objective and recorded. It identifies the exact configuration it was obtained on,
  and it is kept with the change or the release it supports.
- Where a task can be decided by an automated check, an automated check decides it.
- Processes and practices are audited against this plan when the plan changes, before each
  release, and "at least once every two years" (NASA-STD-8739.8B Table 1, SWE-039 task 5).

## 8. Acceptance criteria

A change is accepted when:

1. It was proposed and evaluated under the change control procedure (SWE-080, SWE-082).
2. Every behaviour it adds or alters is stated by an approved requirement (SWE-050, SWE-053).
3. Every requirement it adds or alters is verified by a passing test that traces to it (SWE-052,
   SWE-066, SWE-071).
4. Every test passes, and the results repeat (SWE-062, SWE-186, SWE-068).
5. Code coverage is measured, and all code no test reaches is resolved (SWE-189).
6. Static analysis reports no open defect or security finding, and no secret is stored (SWE-061,
   SWE-135, SWE-185, OSPS-BR-07.01).
7. Every component it adds meets the conditions for a reused component (SWE-027).
8. No inconsistency it introduces among requirements, plans and products remains (SWE-054).
9. It has been peer reviewed and every finding is resolved (SWE-087, SWE-088).
10. The evidence for lines 3 to 6 was obtained on the configuration that is accepted.
11. The project manager authorized it (SWE-082).

A release is accepted when:

1. Every requirement identified for it is met or dispositioned, every approved change is
   implemented, and every defect designated for it is resolved (SWE-194).
2. A configuration audit shows that the released items are the correct versions and conform to
   the records that define them (SWE-084, SWE-077).
3. It carries its version description (SWE-063), its test report (SWE-065) and its coverage
   measurement (SWE-189).
4. It carries its license (OSPS-LE-03.02).
5. The project manager authorized it (SWE-194; NASA-STD-8739.8B Table 1, SWE-194 task 6).

## 9. Compliance and nonconformance

- The [requirements mapping matrix](REQUIREMENTS-MAPPING-MATRIX.md) records, for every requirement
  in [section 5](#5-process-requirements), how the organization implements it, the evidence, and
  whether it is met (NPR 7150.2D §3.1.13, SWE-125).
- A requirement the organization does not meet is recorded there as a nonconformance, with its
  reason. The requirement is not reworded to fit.
- A nonconformance in a repository is tracked to closure (NPR 7150.2D §5.5.1, SWE-201; §3.1.4,
  SWE-024, item a).
- This plan changes only under the change control procedure, with the project manager's approval.
- NPR 7150.2D carries an expiration date of 2027-03-08. When an adopted document is replaced or
  expires, it is read again and this plan revised.

## References

Each entry says how far the source was read for this plan.

- NASA, *NASA Software Engineering Requirements*, NPR 7150.2D (effective 2022-03-08, expires
  2027-03-08). Read: the full text of every requirement in
  [section 5](#5-process-requirements) with its sub-items and notes, §2.2, Appendix C's Class D
  column, and Appendix D.
  <https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=main>
- NASA, *Software Assurance and Software Safety Standard*, NASA-STD-8739.8B (2022). Read: the
  Table 1 tasks for every requirement in [section 5](#5-process-requirements), and the §3
  definitions cited. <https://standards.nasa.gov/standard/NASA/NASA-STD-87398>
- OpenSSF, *Open Source Project Security Baseline*, version 2026.08.28. Read: the text of every
  Maturity Level 1 requirement. <https://baseline.openssf.org/>
- NASA, *NASA Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2 (2016). Read: Appendix C in
  full, and the passages of §5.3.1.2 and Table 5.3-1 quoted. Not read again for this plan: §6.8.
  <https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf>
- *Semantic Versioning 2.0.0*. <https://semver.org/spec/v2.0.0.html>
