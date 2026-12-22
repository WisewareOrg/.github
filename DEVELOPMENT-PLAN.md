# Development plan

One plan for every WisewareOrg repository: the standards its work is held to, where the rules that
carry them out live, and what each repository states for itself. It sets guardrails so that work
done by agents comes out the same way every time. It claims conformance to no standard. NASA's
software engineering handbook allows one generic plan across several similar small projects
(NASA-HDBK-2203, § 5.08), and this is that plan.

## Standards adopted

From the NASA *Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2:

- **§ 4.2 and Appendix C**: how a requirement is written, with its rationale.
- **§ 5.3, Product Verification, tailored to test only.** Every verification item is verified by
  test. None is verified by analysis, inspection or demonstration, because each of those needs a
  person to perform it.
- **§ 6.8, Decision Analysis**, as the [ADR template](ADR-TEMPLATE.md) applies it.

Nothing else in the handbook is adopted. The working rules apply further published standards, each
cited by name and clause where it is used.

## Where the rules live

- [`PROCESS.md`](PROCESS.md): the requirements every repository meets, each with the gate that
  enforces it.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): how to take part.
- [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md): which decisions earn a record, and what one holds.
- The working rules agents follow: the
  [agent configuration](https://github.com/tjwise99/dotfiles/tree/main/claude). Its `CLAUDE.md`
  holds the rules for every session, each agent definition the standard for its kind of work, and
  `reviews/` the reviewer mandates.

## What a repository states

Each repository's `docs/development-plan.md` states what this plan leaves to it:

- its development environment: the toolchain and how it is pinned;
- the code standards its languages are written to;
- the checks it runs;
- any departure from this plan, with the reason.

[WiseGncDesign's](https://github.com/WisewareOrg/WiseGncDesign/blob/main/docs/development-plan.md)
is the model.

## Not planned

The plan does not yet state:

- lifecycle milestones, configuration baselines, and a release and versioning policy;
- a security policy and how a vulnerability is reported;
- a secure-coding standard for Go, TypeScript and Python;
- the SBOM and supply-chain level the organization holds to;
- a code standard for C++ outside the flight software.
