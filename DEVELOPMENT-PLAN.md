# Software development plan

How software is developed in every WisewareOrg repository. The plan states what must be true of the
work and the products at each stage of the life cycle, whoever or whatever does the work. It is the
standard the organization's process is checked against, and each rule cites the published standard
and clause it rests on, so the work can be checked against that clause. A rule with no published
standard behind it is marked *organization policy*. The plan claims conformance to no standard.

## 1. Scope and precedence

- The plan covers every repository in WisewareOrg. One generic plan may cover several small projects
  managed the same way (NASA-HDBK-2203, topic 5.08).
- [`PROCESS.md`](PROCESS.md) holds the requirements on issues, branches, pull requests and
  repository settings, each with the gate that enforces it. [`CONTRIBUTING.md`](CONTRIBUTING.md)
  holds how to take part. The [ADR template](ADR-TEMPLATE.md) holds how a decision is analysed and
  recorded. This plan holds the rest and refers to those documents without restating them.
- A repository's `docs/development-plan.md` tailors this plan to that repository (section 15). Where
  it and this plan disagree, this plan governs unless the tailoring records the departure.

## 2. Organization and responsibilities

- The owner holds every decision: scope, priorities, anything irreversible, design approval, merge
  and release. A contributor, person or agent, escalates any decision the documents do not settle
  (organization policy).
- Every work product has an author and, before it is accepted, a reviewer independent of that author
  (section 10).

## 3. Product classification

- No product is safety-critical, and every repository is public. Rigor is set by the reach of a
  change, not by a product's criticality (organization policy, scaled per NASA-HDBK-2203 topic 5.08).
- Three classes of change:
  - **Minor**: no change to behaviour a requirement states (wording, formatting, a dependency update
    the checks accept).
  - **Standard**: a change to behaviour within the existing architecture.
  - **Architectural**: a change to how components fit together, to an interface between them, or to
    a decision an ADR records.
- Every class passes the checks and an independent review. A standard change also meets sections 5
  and 8. An architectural change is also designed, and its design approved by the owner, before it
  is built (section 6).

## 4. Life cycle

- Each change runs a V: need, requirements, design, implementation, then verification at each level
  against what was defined on the way down, then integration into the default branch
  (NASA/SP-2016-6105 Rev 2 § 2.1, the systems engineering engine).
- A stage starts only when the one before it has produced what it must: a requirement before its
  verification is written, a test before the code it tests is trusted, an approved design before an
  architectural change is built (transition criteria, RTCA DO-178C § 4.6).
- A change reaches the default branch only as [`PROCESS.md`](PROCESS.md) requires.

## 5. Requirements

Where a repository keeps a requirements tree:

- Requirements are tiered: stakeholder needs, then the system and software requirements that meet
  them, then the verification items that prove them (ISO/IEC/IEEE 15288:2023 § 6.4.2, § 6.4.3).
- Each requirement is necessary, appropriate, unambiguous, complete, singular, feasible, verifiable,
  correct and conforming, and states what is needed, not how (ISO/IEC/IEEE 29148:2018 § 5.2.5). The
  set is complete, consistent, feasible, comprehensible and able to be validated (§ 5.2.6).
- Each requirement carries a rationale that says why it exists (NASA/SP-2016-6105 Rev 2 § 4.2 and
  Appendix C; INCOSE *Guide to Writing Requirements* v4).
- Each item traces to its parent, and each requirement to the verification that discharges it, in
  both directions (RTCA DO-178C § 5.5, § 6.5).
- A change to a requirement is reviewed against its parent, and the items that trace to it are
  re-examined in the same change (organization policy).

## 6. Architecture and design

- An architectural change is preceded by an architecture description: the components, their
  interfaces, and the views that show them (ISO/IEC/IEEE 42010:2022; ISO/IEC/IEEE 15288:2023
  § 6.4.4, architecture definition).
- Each interface between components is specified in a machine-readable contract where a standard
  form exists for its kind (organization policy).
- A design decision that earns a record is analysed and recorded per the
  [ADR template](ADR-TEMPLATE.md) (NASA/SP-2016-6105 Rev 2 § 6.8; ISO/IEC/IEEE 15288:2023 § 6.3.3).
- The design is the simplest one that meets the requirements; a component with no requirement
  behind it is not built (organization policy).

## 7. Implementation

- Code is written to the code standards the repository's plan selects for each language (RTCA
  DO-178C § 11.8). The selection follows section 7.1 unless the repository's plan records why not.
- Code follows secure coding practices for its language (NIST SP 800-218 SSDF, practice PW.5).
- A maintained tool or library is preferred to new code that does the same job (NIST SP 800-218,
  PW.4, reuse of well-secured software).
- Static analysis runs on every change, and each finding is resolved or recorded with a reason
  (NIST SP 800-218, PW.7).

### 7.1 Code standards by language

| Language | Standard | Notes |
|---|---|---|
| C and C++ | SEI CERT C and SEI CERT C++ coding standards | Flight-style code adds the JPL Institutional Coding Standard for C and NASA's Power of Ten; the repository's plan says which apply |
| Go | *Effective Go* and Go Code Review Comments | |
| Python | PEP 8, with type annotations checked | |
| TypeScript | the compiler's strict checking | |
| Shell | bash with errors stopping the script | |

## 8. Verification

- Every verification is by test. NASA/SP-2016-6105 Rev 2 § 5.3 is tailored to exclude analysis,
  inspection and demonstration as methods of verification, because each needs a person to perform
  it.
- Each requirement is verified by test cases derived from it, with normal-range and robustness cases
  (RTCA DO-178C § 6.4.2.1, § 6.4.2.2), designed with named techniques such as equivalence
  partitioning and boundary value analysis (ISO/IEC/IEEE 29119-4:2021 § 5.2.1, § 5.2.3).
- A test case states its inputs, conditions and expected result (RTCA DO-178C Annex B, "test case").
- Each behaviour is tested at the lowest level that can show it; higher levels test integration
  (ISO/IEC/IEEE 29119-1:2022, test levels).
- A test is seen failing before it is trusted (K. Beck, *Test-Driven Development: By Example*, 2002,
  Preface).
- Every requirement has a test that traces to it (RTCA DO-178C § 6.4.4.1). Structural coverage is
  measured where the toolchain supports it, and each uncovered region is explained (§ 6.4.4.2).
- The whole suite runs on every change (regression testing, ISO/IEC/IEEE 29119-1:2022). A fix is
  verified by re-running the test that reproduces what it fixes (confirmation testing, same
  standard).

## 9. Validation

- A release is validated against the stakeholder needs it was built to meet, by system-level tests
  that trace to those needs (NASA/SP-2016-6105 Rev 2 § 5.4, product validation, tailored to test as
  in section 8).

## 10. Reviews

- Every change is reviewed before it merges by a reviewer that had no part in writing it (RTCA
  DO-178C Annex B, "independence").
- The review judges the change against the requirements it serves and against this plan, cites the
  clause behind each finding, and every finding is resolved before merge (NIST SP 800-218, PW.7;
  organization policy).

## 11. Configuration management

- Every configuration item is in version control: source, tests, requirements, designs, decisions
  and the toolchain definition (ISO/IEC/IEEE 15288:2023 § 6.3.5).
- Every change is identified by its issue and recorded by its pull request (§ 6.3.5), as
  [`PROCESS.md`](PROCESS.md) requires.
- A baseline is a tagged commit on the default branch (organization policy).
- Toolchains and dependencies are pinned to exact versions, with checksums where the tool supports
  them, and updated by automated pull requests that pass the same checks (NIST SP 800-218, PS.2;
  organization policy).

## 12. Release

- A released version is numbered by Semantic Versioning 2.0.0, from a tagged baseline.
- A release's notes are generated from the Conventional Commits subjects since the previous release
  (Conventional Commits 1.0.0).
- A published artifact carries a software bill of materials in SPDX or CycloneDX form (NTIA, *The
  Minimum Elements for a Software Bill of Materials*, 2021) and build provenance (SLSA v1.0, Build
  Level 2).
- A released artifact is kept, and is reproducible from its baseline (NIST SP 800-218, PS.3).

## 13. Security

- Security requirements are stated as requirements, like any other (NIST SP 800-218, PO.1).
- Secrets never enter version control, and every commit is scanned for them before it leaves the
  machine (NIST SP 800-218, PS.1).
- Each repository states how a vulnerability is reported privately. A reported vulnerability is
  acknowledged, assessed, and fixed or disclosed (ISO/IEC 29147:2018, vulnerability disclosure;
  ISO/IEC 30111:2019, vulnerability handling; NIST SP 800-218, RV.1, RV.2).
- Dependencies are scanned for known vulnerabilities on every change (NIST SP 800-218, RV.1).

## 14. Documentation

- Each repository documents what it is and how to build, test and run it; its requirements and
  decisions where it keeps them; and its tailoring of this plan (ISO/IEC/IEEE 15289:2019).
- A document that states a fact a change alters is updated in the same change (organization
  policy).
- A fact is stated in one document and referred to elsewhere (organization policy).

## 15. Tailoring

- Each repository keeps a `docs/development-plan.md` stating its toolchain, the code standards it
  selects from section 7.1, the checks it runs, and each departure from this plan with its reason
  (ISO/IEC/IEEE 15288:2023 Annex A, tailoring).
- [WiseGncDesign's](https://github.com/WisewareOrg/WiseGncDesign/blob/main/docs/development-plan.md)
  is the model.

## 16. Not adopted

From NASA/SP-2016-6105 Rev 2, only § 2.1, § 4.2 and Appendix C, § 5.3, § 5.4 and § 6.8 are adopted.
Technical reviews, risk management and interface management as the handbook defines them, software
safety, independent verification and validation, and certification are not adopted.
