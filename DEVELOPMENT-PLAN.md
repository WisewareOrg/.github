# Development plan

How software is developed in every WisewareOrg repository: the rules the work is held to, and the
published standard each rule rests on. It says what must be true of the work, not who or what tool
does it. It is a set of guardrails, so it claims conformance to no standard; it applies the clauses
it cites. One generic plan may cover several similar small projects (NASA Software Engineering
Handbook, NASA-HDBK-2203, topic 5.08); this is that plan.

Cite a rule by its standard and clause, as given here. A rule with no published standard behind it
is marked *organization policy*. The owner is the organization's owner, who holds every decision.

## Standards adopted

From the NASA *Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2: § 4.2 and Appendix C
(requirements), § 5.3 (verification, tailored below) and § 6.8 (decision analysis). Nothing else in
the handbook is adopted. Each rule below cites the further standard it applies.

## Life cycle

- Every change starts from an issue and reaches the default branch by pull request
  ([`PROCESS.md`](PROCESS.md); organization policy).
- Rigor scales with the change (NASA-HDBK-2203 topic 5.08, tailoring for small projects). A change
  that alters how parts fit together is designed, and the owner approves the design, before it is
  built (organization policy; the architecture it defines is ISO/IEC/IEEE 15288:2023 § 6.4.4).
- Scope, anything irreversible, and any decision the documents do not settle belong to the owner
  (organization policy).

## Requirements

Where a repository keeps a requirements tree:

- Each requirement states one need and is necessary, appropriate, unambiguous, complete, singular,
  feasible, verifiable, correct and conforming (ISO/IEC/IEEE 29148:2018 § 5.2.5); the set is
  complete and consistent (§ 5.2.6).
- It states what is needed, not how (implementation free, ISO/IEC/IEEE 29148:2018 § 5.2.5), with a
  rationale that says why (SP-2016-6105 § 4.2 and Appendix C; INCOSE *Guide to Writing
  Requirements* v4, INCOSE-TP-2010-006-04).
- Each item traces to the item above it (RTCA DO-178C § 5.5, development traceability), and each
  requirement to the verification that discharges it (§ 6.5, verification traceability; § 6.4.4.1,
  requirements-based test coverage).

## Design and decisions

A decision that earns a record is analysed and recorded to the [ADR template](ADR-TEMPLATE.md)
(SP-2016-6105 § 6.8; ISO/IEC/IEEE 15288:2023 § 6.3.3), before the code that carries it out
(organization policy).

## Verification

- Every verification is by test. SP-2016-6105 § 5.3 is tailored to exclude analysis, inspection and
  demonstration, because each needs a person to perform it.
- Tests are derived from requirements, with normal-range and robustness cases (RTCA DO-178C
  § 6.4.2.1, § 6.4.2.2), using named test-design techniques such as equivalence partitioning and
  boundary value analysis (ISO/IEC/IEEE 29119-4:2021 § 5.2.1, § 5.2.3).
- A verification item is a test case: inputs, conditions and expected result (RTCA DO-178C
  Annex B, glossary entry "test case").
- A test is seen failing before it is trusted (the red step of test-driven development: K. Beck,
  *Test-Driven Development: By Example*, 2002, Preface). A check that replaces a human review is
  shown able to fail before it is relied on (the reason tool qualification exists: RTCA DO-178C
  § 12.2.1; RTCA DO-330).
- A fix is verified by re-running the reproduction of what it fixes (organization policy).

## Review and merge

- Every change is reviewed by a reviewer that had no part in writing it (RTCA DO-178C Annex B,
  glossary entry "independence": verification performed by other than the developer of the item).
- Its checks pass before it merges, and merging is the owner's decision (organization policy).

## Configuration

- Every change is identified, recorded and traceable to its issue (ISO/IEC/IEEE 15288:2023
  § 6.3.5, configuration management). Commit and pull-request subjects follow Conventional Commits
  1.0.0 ([PROC-009](PROCESS.md#proc-009--pull-request-title)).
- Toolchains and dependencies are pinned and updated by automated pull requests (organization
  policy).
- Every repository is public and holds no identifier of a real device, network or site
  ([`CONTRIBUTING.md`](CONTRIBUTING.md) § Public repositories; organization policy).

## What a repository states

Each repository keeps a `docs/development-plan.md` stating what this plan leaves to it: its
toolchain, the code standards its languages are written to (RTCA DO-178C § 11.8, code standards),
the checks it runs, and any departure from this plan with the reason (ISO/IEC/IEEE 15288:2023
Annex A, tailoring).
[WiseGncDesign's](https://github.com/WisewareOrg/WiseGncDesign/blob/main/docs/development-plan.md)
is the model.

## Not planned

Lifecycle milestones and baselines; a release and versioning policy; a security policy and how a
vulnerability is reported; a secure-coding standard for Go, TypeScript and Python; the SBOM and
supply-chain level held to; a code standard for C++ outside the flight software.
