# Development plan

How software is developed in every WisewareOrg repository: the stages a change goes through, what
each must produce, and the standards the work is held to. It says what must be true of the work, not
who or what tool does it, so it holds as the tooling changes. It sets guardrails for consistent
outcomes and claims conformance to no standard. NASA's software engineering handbook allows one
generic plan across several similar small projects (NASA-HDBK-2203, § 5.08); this is that plan.

## Standards adopted

From the NASA *Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2: § 4.2 and Appendix C for
requirements, § 5.3 for verification (tailored below), and § 6.8 for decision analysis. Nothing else
in the handbook is adopted.

## Life cycle

- Every change starts from an issue and reaches the default branch by pull request
  ([`PROCESS.md`](PROCESS.md)).
- Rigor scales with the change. A small change needs its issue, its tests and a review. A change
  that alters how parts fit together is designed first, and the design is approved before it is
  built.
- Scope, anything irreversible, and any decision the repository's documents do not settle belong to
  the owner.

## Requirements

Where a repository keeps a requirements tree, each item states one verifiable want with its
rationale (SP-2016-6105 § 4.2 and Appendix C), names no mechanism, and traces to the item above it;
each verification item is a test case that traces to the requirement it verifies.

## Design and decisions

A decision that earns a record is written to the [ADR template](ADR-TEMPLATE.md) before the code that
carries it out.

## Implementation and verification

- Code is written to the repository's code standards, with a maintained tool preferred to code of
  its own.
- Every verification is by test (SP-2016-6105 § 5.3, tailored). None is by analysis, inspection or
  demonstration, because each of those needs a person to perform it.
- A test is seen failing before it is trusted, and a check is shown able to fail before it is relied
  on. A fix is verified by re-running the reproduction of what it fixes.
- Each behaviour is tested at the smallest level that guarantees it.

## Review and merge

Every change is reviewed by a reviewer that had no part in writing it, and its checks pass before it
merges. Merging is the owner's decision.

## Configuration

Toolchains and dependencies are pinned and updated by automated pull requests. Every repository is
public, and holds no identifier of a real device, network or site
([`CONTRIBUTING.md`](CONTRIBUTING.md) § Public repositories).

## What a repository states

Each repository's `docs/development-plan.md` states what this plan leaves to it: its toolchain, the
code standards its languages are written to, the checks it runs, and any departure from this plan
with the reason.
[WiseGncDesign's](https://github.com/WisewareOrg/WiseGncDesign/blob/main/docs/development-plan.md)
is the model.

## Not planned

Lifecycle milestones and baselines; a release and versioning policy; a security policy and how a
vulnerability is reported; a secure-coding standard for Go, TypeScript and Python; the SBOM and
supply-chain level held to; a code standard for C++ outside the flight software.
