# Software development plan

How software is developed in every WisewareOrg repository. The plan states what must be true of the
work and its products at each stage of the life cycle, whoever or whatever does the work. Each rule
cites the published standard and clause it rests on, so that work can be checked against that
clause, or is marked *organization policy* where no published source supports it. [Section
1.4](#14-how-a-citation-is-read) says how a citation is read; the [References](#references) give
every source with its edition and URL. The plan is the source of the organization's process: every
other process document implements it ([section 1.3](#13-the-documents-and-their-precedence)).

## 1. Purpose, scope and precedence

### 1.1 Purpose

- This plan states how software is developed in WisewareOrg and is the standard the organization's
  practice is checked against (NPR 7150.2D §3.1.3, SWE-013; NASA-HDBK-2203 topic 5.08 §2: the plan
  "provides a basis for monitoring the project's adherence to these processes").
- One plan covers every repository, because they are small projects managed the same way
  (NASA-HDBK-2203 topic 5.08 §4: "use one generic SDP/SMP to cover several small projects";
  NPR 7150.2D §2.2.2: requirements "can be tailored more broadly across a group of similar projects
  ... an organization"). Its detail is commensurate with the size, complexity and risk of the work
  (NASA-HDBK-2203 topic 5.08 §4).
- The plan holds the same whether people or AI agents do the work. It assigns duties to roles
  ([section 2](#2-organization-and-responsibilities)), never to a named person, tool or kind of
  agent, so it stays valid as the tools change (organization policy).
- The plan claims conformance to no standard. Each rule cites the clause it rests on so that work
  can be checked against that clause; a citation is a basis, not a claim of conformance
  (organization policy).

### 1.2 Scope

- The plan covers every repository in WisewareOrg, WisewareOrg/.github included, and every work
  product in them: code, tests, requirements, designs, decision records, documentation, and the
  configuration that builds, checks and releases them (NPR 7150.2D §5.1.4, SWE-081 and its note).
- It covers nothing outside WisewareOrg (organization policy).
- It covers only software that is not safety-critical ([section 3.1](#31-classification)).
- Its rules bind every change merged from the merge that adds this plan. Work merged before that
  which falls short of a rule is a nonconformance under [section
  15.5](#155-nonconformance-and-corrective-action): it is filed as an issue and does not block a
  change that does not touch it (organization policy).

### 1.3 The documents and their precedence

The organization's process is stated in these documents, highest first (organization policy):

1. **This plan**: every rule of how software is developed, each with its citation.
2. **The implementing documents** in WisewareOrg/.github, each implementing rules of this plan:
   - [`PROCESS.md`](PROCESS.md), with [`repository-floor.yml`](repository-floor.yml): the
     enforceable requirements derived from sections
     [11.3](#113-levels-of-control-and-change-authority), [11.4](#114-change-control) and
     [14.1](#141-the-document-set), each with the gate that holds it;
   - [`CONTRIBUTING.md`](CONTRIBUTING.md): how a contributor carries out this plan;
   - [`ADR-TEMPLATE.md`](ADR-TEMPLATE.md): the form of a decision record, implementing [section
     6.5](#65-decision-records);
   - `SECURITY.md`, which this plan requires: the organization's one security policy,
     implementing [section 13.4](#134-vulnerability-reporting-and-handling).
3. **A repository's `docs/development-plan.md`**: its tailoring of this plan ([section
   16](#16-tailoring-by-a-repository)).
4. **A repository's other documents**: its requirements, designs, decision records and guides.
5. **A contributor's working instructions**: whatever a person or an agent works from, such as
   notes, checklists or configuration.

- An implementing document adds no rule this plan does not state; where it differs from this plan,
  this plan governs and the implementing document is corrected. `PROCESS.md` restates each rule it
  gates as a requirement and names the section of this plan it derives from. The other
  implementing documents do not restate a rule: they link to the section of this plan that states
  it, and carry only the how-to or the form (organization policy).
- A lower document may add detail to a higher one and never contradicts it. The one permitted
  departure from this plan is a repository's tailoring under [section
  16](#16-tailoring-by-a-repository) (organization policy).
- A contributor's working instructions conform to the documents above them and are never the
  authority for a rule. Where they disagree, the higher document governs and the instructions are
  corrected (organization policy).
- Two documents that contradict each other are a defect. Where one stands higher in the list above,
  it governs and the lower one is corrected in the same change. Where both stand at the same level,
  or the contradiction is inside this plan, the contributor who finds it stops at that point and
  puts it to the owner, and it is fixed in the document that is wrong, in one change (organization
  policy).

### 1.4 How a citation is read

- A citation in parentheses names the clause a rule rests on. The rule as this plan words it is what
  binds; the clause is the benchmark for reading the rule and for checking work against it. Where
  the plan goes beyond or falls short of the clause, the rule says so (organization policy).
- *Organization policy* marks a rule, or the part of a rule, that no published source states. It
  binds like any other rule (organization policy).
- A source is adopted only as far as the rule citing it says; [section
  17](#17-standards-adopted-cited-and-not-adopted) states what is adopted, what is cited as a
  benchmark only, and what is not adopted.
- Where a public source and a paywalled one support the same rule, the public one is cited, so that
  anyone checking the work can read the clause. A paywalled clause whose text was not read is cited
  by its title and marked *title only* (organization policy).
- RTCA DO-178C is paywalled. Each DO-178C clause is cited for what the FAA's public material in the
  References states of it, and marked *title only* where that material gives only its title
  (organization policy).
- Each entry in the References states how far the source was read, at one of four levels: **text**,
  the clauses cited were read in the source itself; **titles only**, only clause titles were read,
  the text being paywalled; **secondary**, the source was read only as another source reports it;
  **not read**, the source is named only where [section 17.3](#173-not-adopted) records that it is
  not used (organization policy).

### 1.5 Changing this plan

- The plan is a configuration item of WisewareOrg/.github. It changes only by a change at
  organization reach ([section 3.2](#32-reach-of-a-change)), approved by the owner (NASA-STD-8739.8B
  §3, definition of *Approve*: "the project manager would approve the Software Development Plan").
- It is revised when what it describes changes, and is not left to describe a past practice
  (NASA-HDBK-2203 topic 5.08 §3.25).
- A change to it starts the process audit of [section 15.4](#154-process-audits).

## 2. Organization and responsibilities

### 2.1 Roles

- **Owner.** The one person who owns WisewareOrg. The owner holds every decision authority in
  [section 2.2](#22-the-owners-decision-authority) (NASA-HDBK-2203 topic 5.08 §3.1: "the authority
  and responsibility of each unit"; OpenSSF Best Practices `governance`, `roles_responsibilities`).
- **Contributor.** Any person or AI agent that produces or checks a work product. For a given work
  product a contributor is its **author** or its **reviewer**, never both (NIST SP 800-218 v1.1
  PO.2.1: define roles and responsibilities to "encompass all parts of the SDLC"; that one
  contributor never holds both roles is organization policy).
- Configuration management and quality assurance have no separate organization. Their functions are
  carried out by these roles within the change process, as sections
  [11](#11-configuration-management) and [15](#15-software-quality-assurance) state (NASA-HDBK-2203
  topic 5.08 §4: small projects may incorporate the configuration management and software assurance
  plans into the SDP; NASA-STD-8739.8B §1.3; NPR 7150.2D §2.2.3: the project manager's
  responsibilities "may be further delegated within the organization to the scope and scale of the
  system").

### 2.2 The owner's decision authority

The owner decides (NPR 7150.2D §5.1.5, SWE-082b: identify those "with authority to authorize
changes"; NASA/SP-2016-6105 Rev 2 §6.8: decision analysis supports "the decision authority's"
choice):

- what work is done and in what order: the issues, the milestones and their priority (organization
  policy);
- every change that reaches a default branch, by approving its merge (NPR 7150.2D §5.1.5,
  SWE-082b);
- the design of a change at interface or organization reach, before it is built ([section
  4.2](#42-stages-and-transition-criteria));
- every release, and every deployment to a device or service in operational use ([section
  12](#12-release-and-versioning));
- every tailoring departure ([section 16](#16-tailoring-by-a-repository)), and every change to this
  plan and the implementing documents ([section 1.5](#15-changing-this-plan));
- every act that cannot be undone by a later change: deleting a repository, a release, a branch's
  history or data; publishing; changing who holds access (organization policy; SLSA v1.2 Source,
  definition of *Administrator*: privileged actions include "modifying the change history and
  modifying project- or organization-wide security policies");
- the acceptance of a risk or a known cost: a decision record's accepted costs, a tailoring
  departure's accepted risk (NPR 7150.2D §2.2.5 note: a request for relief "includes the rationale,
  a risk evaluation");
- a change to what an accepted requirement obliges, and a trade between competing requirements
  ([section 5](#5-requirements));
- every contradiction between documents that the precedence of [section
  1.3](#13-the-documents-and-their-precedence) does not settle, and every question the documents do
  not settle.

- A decision reaches the owner as the output of a decision analysis scaled to it: the options, what
  was found for each, and a recommendation (NASA/SP-2016-6105 Rev 2 §6.8.1: "Not all decisions
  require the same amount of analysis effort"). One decision is put at a time (organization
  policy).
- The owner may approve a class of change in advance, by a standing delegation recorded in the
  repository's tailoring or an implementing document; the delegation names the class of change, and
  is revoked by removing it (SLSA v1.2 Source, *Trusted Robot Contributions*: an organization "MAY
  choose to grant a Trusted Robot a perpetual exception to a policy").

### 2.3 What a contributor decides

- A contributor applies what the documents in [section 1.3](#13-the-documents-and-their-precedence)
  settle: a rule, a requirement, an approved design, a decision record (organization policy).
- A contributor does not decide what they do not settle. A choice settled only because the code
  does it that way, or because the contributor prefers it, is not settled (organization policy).
- A precedent in the code or documents that breaches this plan is a finding to report, never a
  pattern to follow (organization policy).
- A choice inside an approved design that changes no requirement, interface, decision record or
  rule of this plan (a name, where a helper lives, which test instrument) may be settled by a
  contributor of the relevant discipline other than the author, and is recorded with the change
  (organization policy).
- Anything else goes to the owner ([section 2.2](#22-the-owners-decision-authority)).

### 2.4 Independence

- A contributor is independent of a work product when they took no part in producing it, and judge
  it from the work product and the documents that govern it (its requirements, its design, this
  plan), not from the author's notes, reasoning or working session (organization policy, from the
  technical independence in NASA-STD-8739.8B §3, definition of *Independent Verification and
  Validation*: "technically, managerially, and financially independent").
- Independence comes from a separate working context, not from an instruction to be independent:
  an agent that shares its author's working context is not independent of the author's work, and
  neither is a person who helped write it (organization policy).
- The rule holds when the owner is the author. The owner's approval of a merge is approval, not
  review; it does not stand in for the independent review (NASA-STD-8739.8B §3, definitions of
  *Approve* and *Assess*).
- Where independence is required: the review of every work product, except as [section
  10.1](#101-what-is-reviewed) provides for a change inside a standing delegation, the
  test cases for a change ([section 8.9](#89-independence-of-tests)), and the process audit
  ([section 15.4](#154-process-audits)).

## 3. Product classification and the reach of a change

### 3.1 Classification

- Each product is determined to be safety-critical or not by the criteria of NASA-STD-8739.8B §4.2
  (it causes or contributes to a hazard, controls a hazardous function, mitigates a hazard or its
  damage, or detects and corrects a hazardous state), applied to its actual use. The determination
  and its reason are recorded in the repository's tailoring (NPR 7150.2D §3.7.1, SWE-205; §3.5.2,
  SWE-176; NASA-HDBK-2203 topic 5.08 §3.2).
- This plan covers only software that is not safety-critical. Before a product is put to a use that
  would make it safety-critical (operating a vehicle, or controlling equipment whose failure could
  injure a person or damage property), it is reclassified and this plan is revised to cover it
  (NPR 7150.2D Appendix D, Class E: once a design concept is taken into operational use "the
  software should be upgraded to its appropriate classification"; Class E exclusion 8).
- Each product is also classed by analogy with NPR 7150.2D Appendix D, taking the highest class that
  applies (Appendix D, D.2: "assign the higher of the classes"). The products in scope fall in the
  analogues of Class D (tools that support engineering development; software that operates a test
  bench or laboratory) and Class E (design concepts and prototypes; general-purpose software). A
  product whose analogue is Class C or higher is out of scope like a safety-critical one.
- The class records the product's scope and its reason, and, with the criteria of [section
  5.1](#51-when-a-repository-keeps-a-requirements-tree), decides whether a repository keeps a
  requirements tree; it does not
  otherwise change which rules apply. Within scope, rigor scales with the reach of a change
  ([section 3.2](#32-reach-of-a-change)), not with the class (organization policy; NPR 7150.2D
  Appendix C is not adopted, [section 17.3](#173-not-adopted)).
- Every repository is public; [section 13.3](#133-secrets-and-identifiers) states what that requires
  of its content.

### 3.2 Reach of a change

Every change is classed by its reach: how far its effect extends. Rigor scales with reach
(NASA/SP-2016-6105 Rev 2 §1.2: "the amount of formality, depth of documentation, and timescales are
varied as appropriate for the type, size, and complexity"; NPR 7150.2D §5.1.3, SWE-080: "track and
evaluate changes"). The classes follow the model of 14 CFR 21.93(a), which classes a change by
whether it has an appreciable effect on the product's characteristics.

- **Local**: changes no behaviour that a requirement or a document states and no interface:
  wording, formatting, a comment, a restructuring the existing tests cover, a dependency or
  toolchain update every check accepts.
- **Behaviour**: adds, removes or changes behaviour of one product, inside its existing
  interfaces.
- **Interface**: changes an interface between components or products, a product's public API
  ([section 12.2](#122-version-numbers)), the architecture, or what a decision record decided; or
  cannot be undone by a later change (a data migration, a deletion, a publication).
- **Organization**: changes this plan, an implementing document, or anything several repositories
  consume (a shared check, a shared configuration).

- The author states the reach in the pull request's description. The reviewer judges the reach again
  from the change itself, not from the author's statement ([section 2.4](#24-independence)). Where
  the reach is in doubt, or the two disagree, the higher reach applies (organization policy, by
  analogy with NPR 7150.2D Appendix D, D.2).
- The reach is recorded nowhere but the pull request (organization policy).

### 3.3 Rigor by reach

Each reach requires everything the reach listed before it requires, and adds its own
(NASA/SP-2016-6105 Rev 2 §1.2: formality and depth "varied as appropriate for the type, size, and
complexity"; what each reach requires is organization policy).

- **Local**: an issue, a branch and a pull request as [section 11.4](#114-change-control) requires;
  every check passing on the final revision; an independent review ([section 10](#10-reviews)), or
  for a change inside a standing delegation its checks alone ([section
  10.1](#101-what-is-reviewed)), with its findings resolved ([section
  10.4](#104-findings-and-their-resolution)); the owner's approval to merge, or a standing
  delegation ([section 2.2](#22-the-owners-decision-authority)).
- **Behaviour**: the requirements and verification items it changes are written before the code
  (sections [5](#5-requirements) and [8.6](#86-test-first)); every document that states the
  behaviour is updated in the same change ([section 14.2](#142-rules)).
- **Interface**: a design approved by the owner before it is built (sections
  [4.2](#42-stages-and-transition-criteria) and [6](#6-architecture-and-design)); a decision record
  where the decision earns one ([section 6.5](#65-decision-records)); every consumer in the
  organization verified against the change before it is released to them (NPR 7150.2D §4.5.11,
  SWE-191: regression testing of "previously integrated or tested software"); a new major version
  where it breaks a public API ([section 12.2](#122-version-numbers)); the owner's separate approval
  of each step that cannot be undone ([section 2.2](#22-the-owners-decision-authority)).
- **Organization**: every repository's tailoring and checks read again against the change, and
  each shortfall recorded as an issue in that repository ([section 15.4](#154-process-audits)).

- "Every check passing on the final revision" means the revision that merges, not an earlier one: a
  change made during review is reviewed and checked again (SLSA v1.2 Source, *Two-party review*:
  "if additional changes are made during the review process, those changes MUST be reviewed as
  well").
- The revision that merges is the pull request's head when that head contains the current head of
  the branch it merges into, or the revision a merge queue tests. A run on any other revision is not
  evidence for the merge (DO-178C §3.3, *Transition Criteria Between Processes*, title only;
  organization policy).

## 4. Life cycle

### 4.1 Model

- The organization's life cycle is incremental and change-driven: a product evolves by a sequence of
  changes, each starting from an issue. Each change runs the systems engineering engine's design
  processes and then its realization processes, to the depth its reach requires ([section
  3.3](#33-rigor-by-reach)) (NASA/SP-2016-6105 Rev 2 §2.1, §2.3: the left side of the engine
  defines, the right side realizes; ISO/IEC/IEEE 12207:2017 §1.4: "The users of this document are
  responsible for selecting a life cycle model").
- The processes are applied iteratively: a discrepancy found at any stage returns the work to the
  stage that produced it, and that stage's output is corrected rather than worked around
  (NASA/SP-2016-6105 Rev 2 §2.1: "iterative" is "application of a process to the same product ...
  to correct a discovered discrepancy"). They are applied recursively down the levels of a product
  (system, software, component) and back up (§2.1, "recursive").
- The model is chosen for the risk it carries: small changes, each verified in full before the
  next builds on it (ECSS-E-ST-40C Rev.1 §5.3.2.1a, b: the supplier defines and follows a life
  cycle, "chosen, assessing the specifics of the project technical approaches and the relevant
  project risks").
- A change is sized to what a reviewer can read in one sitting, and its diff holds only the files
  the change intends (Google Engineering Practices, *Small CLs*: "the right size for a CL is one
  self-contained change"; "The CL makes a minimal change that addresses just one thing"; the
  one-sitting measure is organization policy).

### 4.2 Stages and transition criteria

A stage's output is not used by the next stage until it meets its transition criterion
(ECSS-E-ST-40C Rev.1 §5.3.2.1d: "The output of each phase and their status of completion ... shall
be specified in the software life cycle definition"; DO-178C §3.3, *Transition Criteria Between
Processes*, title only; NASA-HDBK-2203 topic 5.08 §3.16). Which stages a change runs follows its
reach (NASA/SP-2016-6105 Rev 2 §1.2; the allocation is organization policy).

1. **Need** (every reach). Output: an issue stating the need. Leaves the stage when it meets
   [section 11.4](#114-change-control) and its reach is judged.
2. **Requirements** (behaviour reach and above). Output: requirements and verification items
   ([section 5](#5-requirements)). Leaves the stage when they are reviewed independently and
   accepted in the change that carries them ([section 5.10](#510-how-requirements-are-reviewed)).
3. **Design** (interface reach and above). Output: an architecture description, a decision record
   where one is earned ([section 6](#6-architecture-and-design)), and the list of test cases
   ([section 8.6](#86-test-first)). Leaves the stage when the owner approves it.
4. **Implementation and verification** (every reach). Output: code and tests (sections
   [7](#7-implementation) and [8](#8-verification)). Leaves the stage when every check passes on the
   final revision, verification is complete ([section
   8.11](#811-verification-record-and-completion)), and every review finding is resolved ([section
   10.4](#104-findings-and-their-resolution)).
5. **Integration** (every reach). Output: a commit on the default branch. Leaves the stage when the
   owner approves the merge, or a standing delegation covers it ([section
   2.2](#22-the-owners-decision-authority)).
6. **Release** (products that release). Output: a tagged baseline with its artifacts and notes
   ([section 12](#12-release-and-versioning)). Leaves the stage when the configuration audit passes
   ([section 11.6](#116-configuration-audits)) and the owner authorizes the release.

- Work done to learn (a spike, a prototype, an experiment) may run ahead of any stage. It is
  evidence for a decision; it reaches a default branch as product code only by passing every stage
  (organization policy).
- A change too large to review in one sitting is split into sub-issues of one parent issue. Each is
  integrated into the parent's branch ([section 11.4](#114-change-control)), and the parent's branch
  reaches the default branch in one pull request once it has passed every stage as a whole
  (organization policy).

### 4.3 Milestones and tracking

- A milestone names one planned outcome (a release, or a defined capability) and groups the issues
  that deliver it ([section 11.4](#114-change-control); NPR 7150.2D §3.1.7, SWE-037;
  organization policy for what a milestone names).
- Progress is tracked by the state of issues and milestones, and a corrective action is an issue
  managed to closure (NPR 7150.2D §3.1.4, SWE-024a: "Corrective actions are taken, recorded, and
  managed to closure"). No schedule, cost or effort is tracked ([section 17.3](#173-not-adopted)).

### 4.4 Maintenance and retirement

- A released product is maintained under this plan and the same life cycle (NPR 7150.2D §4.6.5,
  SWE-195: maintain "using standards and processes per the applicable software classification
  throughout the maintenance phase"). A defect found after release is an issue, fixed in a new
  release ([section 12.5](#125-after-release)).
- A repository that is retired is archived read-only, not deleted; its README says it is retired and
  what replaces it, and its releases stay available. Retirement is the owner's decision (NPR 7150.2D
  §4.6.2, SWE-075; §4.6.6, SWE-196: identify the records and tools to archive, the archive's
  location and access).

## 5. Requirements

How requirements are written, organized, traced, reviewed and changed. Terms follow ISO/IEC/IEEE
29148:2018 §3.1. A *requirement* is a "statement which translates or expresses a need and its
associated constraints and conditions" (§3.1.19). *Requirements traceability* is "identification
and documentation of the derivation path (upward) and allocation/flow-down path (downward) of
requirements" (§3.1.23).

### 5.1 When a repository keeps a requirements tree

- A repository whose product is software keeps a requirements tree: the needs the software serves,
  the requirements that meet them, and the verification items that prove them (NPR 7150.2D §4.1.2,
  SWE-050; §3.12.1, SWE-052).
- A repository keeps no tree when its product is only documents or configuration. It also keeps none
  when its product is software whose failure affects only its own user's productivity and which
  supports no test or operation of another product. Its tailoring records which case applies
  ([section 16](#16-tailoring-by-a-repository); NPR 7150.2D Appendix D, Class E; §3.12.1, SWE-052,
  Table 1, which requires traceability for no Class E software).
- In a repository with no tree, the behaviour stated in its issues and its README stands where
  [section 8](#8-verification) says requirement: tests are derived from that stated behaviour, trace
  to the issue or README section that states it, and verification of a change is complete when that
  behaviour has passing tests (organization policy).
- Where a repository keeps a tree, everything its software does that someone can observe is stated
  by a requirement before it is built. That includes an interface name, a payload shape, a
  configuration key, a failure behaviour and a bound. Code that traces to no requirement is
  extraneous: it is removed, or the owner confirms the requirement it needs (DO-178C §6.4.4.3(c),
  extraneous code; NASA/SP-2016-6105 Rev 2 §6.2.1.2.3, "gold plating").

### 5.2 Tiers

- A tree has three tiers (ISO/IEC/IEEE 29148:2018 §6.3, §6.4, §6.5.2, titles only; ISO/IEC/IEEE
  15288:2023 §6.4.2, §6.4.3, titles only). Each item traces to the tier above (NASA/SP-2016-6105
  Rev 2 §6.2.1.2.2, bidirectional traceability):
  - **Stakeholder needs**: what the owner and the product's users need from the product, in their
    terms. The owner confirms each one (NASA/SP-2016-6105 Rev 2 §4.2.1.1, baselined stakeholder
    expectations).
  - **Requirements**: the system and software requirements that meet the needs. Where the system
    decomposes into elements that have requirements of their own, this tier holds one level per
    layer of elements, and each level traces to the one above it (NASA/SP-2016-6105 Rev 2
    §4.2.1.2.2 and Figure 4.2-3, flowdown).
  - **Verification items**: each states one way its requirement can fail, which the test cases
    that discharge it, written to [section 8](#8-verification), show absent (NASA/SP-2016-6105 Rev 2
    Appendix D; DO-178C §6.5).
- An item that repeats its parent at a lower tier belongs at one tier only (NASA/SP-2016-6105 Rev 2
  §6.2.1.2.3: "Duplication between levels should be resolved").
- A verification item claims nothing its parent does not oblige. It carries no copy of its
  parent's text; its trace link names the parent (organization policy; NASA/SP-2016-6105 Rev 2
  §6.2.1.2.3, "gold plating").

### 5.3 What is and is not a requirement

- A requirement states what is needed, never how it is provided (NASA/SP-2016-6105 Rev 2
  Appendix C.2, "free of implementation"; Appendix C.4, Compliance).
- A clause is a mechanism, not a requirement, when another design could meet the need above it, make
  the clause false, and leave nobody's need unmet. Examples are a field or name, a figure produced
  only by one design's arithmetic, a shape, an algorithm, and which component does what. A mechanism
  goes to the design ([section 6](#6-architecture-and-design)), never into a requirement or a
  verification item (organization policy, applying the test of NASA/SP-2016-6105 Rev 2 Appendix C.2:
  "Ask, 'Why do you need the requirement?'").
- A constraint imposed from outside the design is a requirement: an interface the product must
  meet, a host it must run on, a rule it must follow. Its rationale names who imposes it
  (ISO/IEC/IEEE 29148:2018 §3.1.7, "externally imposed limitation"; NASA/SP-2016-6105 Rev 2
  §4.2.1.2.3, Rationale box).
- A performance or resource bound is a need. The bound comes from the limit of the host a unit runs
  on: what the unit may cost it in time, memory, bytes or pixels. It is a requirement, with its
  tolerance, on the unit that must meet it (NASA/SP-2016-6105 Rev 2 §4.2.1.2.2, performance
  requirements; Appendix C.2, "complete with tolerances"; Appendix C.4, Performance). A check picks
  its own figures to establish the bound, such as a duration, a sampling interval, a viewport or a
  build mode. Those figures belong to the verification, not the requirement (organization policy).
- Requirement text may be supplied by a stakeholder, a ruling, a design, code or a test. Each such
  statement is an input, not an authority. It is reduced to the need it serves before anything is
  written. Where it names a mechanism, the need it serves goes back to its source for confirmation.
  Requirement text is never written to fit a design, code or a test (NASA/SP-2016-6105 Rev 2 §4.2,
  note on stakeholder communication; Appendix C.2).
- Content that is not a requirement moves to its home and is never deleted without one
  (organization policy, after NASA/SP-2016-6105 Rev 2 Appendix C.4, which sends operations to the
  concept of operations and task assignments to the statement of work):
  - A repository convention that a machine decides (a branch name, a lint rule, whether a link
    resolves) goes to the document that governs its subject and is held by a check that the
    repository's tailoring lists ([section 16](#16-tailoring-by-a-repository)). A repository
    convention is recognized by one test: nothing the software does can violate it.
  - An obligation on an author that leaves no artifact goes to the review criteria for its kind of
    work product ([section 10.3](#103-what-a-review-judges-against)).
  - A settled decision goes to a decision record where it earns one ([section
    6.5](#65-decision-records)); otherwise to the document that governs its subject.
  - A product premise goes to the README.
  - How the product is operated goes to the operating documentation.
  - A reason goes to the rationale of the item it justifies.
  - A mechanism goes to the design.
  - Work not done goes to an issue.

### 5.4 Characteristics of an item

- Each requirement is necessary, appropriate, unambiguous, complete, singular, feasible, verifiable,
  correct and conforming (organization policy, after ISO/IEC/IEEE 29148:2018 §5.2.5,
  *Characteristics of individual requirements*, title only; NASA/SP-2016-6105 Rev 2 Appendix C).
  It answers the six validation questions of NASA/SP-2016-6105 Rev 2 §4.2.1.2.4 and passes the
  checklist of its Appendix C.
- It is one *shall* statement and one obligation, in a complete sentence with one subject and one
  predicate. It is not a list of obligations joined by "and", and its header does not list them
  (NASA/SP-2016-6105 Rev 2 §4.2.1.2.3: "a single 'shall' per statement"; Appendix C.4, Clarity).
- Its text stands alone and names no other item. An identifier in the text forces a lookup, and a
  renumber leaves it pointing elsewhere (NASA/SP-2016-6105 Rev 2 Appendix C.4: "a stand-alone
  statement"; organization policy).
- *Shall* binds, *will* states a fact, and *should* states a goal (NASA/SP-2016-6105 Rev 2
  Appendix C.1). A binding obligation is never worded *should*, *may* or *where possible*, nor as a
  capability the need does not grant (organization policy).
- It states the obligation, not the failure it prevents (NASA/SP-2016-6105 Rev 2 Appendix C.3:
  "stated positively").
- It is free of unverifiable terms such as *flexible*, *easy*, *sufficient*, *robust*, *quickly*,
  *user-friendly*, *as appropriate*, *etc.* and *and/or* (NASA/SP-2016-6105 Rev 2 Appendix C.4,
  Clarity and Verifiability/Testability).
- It names no resource it bounds or uses: no file, route, package, module or tool
  (NASA/SP-2016-6105 Rev 2 Appendix C.2, "free of implementation").
- It uses the tree's terms consistently (NASA/SP-2016-6105 Rev 2 Appendix C.2; Appendix C.4,
  Consistency).
- It does not list what its children assert. Such a list adds nothing the children do not say
  (organization policy; NASA/SP-2016-6105 Rev 2 §6.2.1.2.3).
- It holds no unsettled value. An item whose value is not settled stays proposed, and it records
  why and what will settle it (NASA/SP-2016-6105 Rev 2 Appendix C.3, TBD and TBR).

### 5.5 Characteristics of the set

- The items of each tier, read together, are complete, consistent, feasible, comprehensible and
  able to be validated (organization policy, after ISO/IEC/IEEE 29148:2018 §5.2.6,
  *Characteristics of a set of requirements*, title only; NASA/SP-2016-6105 Rev 2 Appendix C.4).
- The decomposition has no holes. Every clause of a parent is discharged by a child, including the
  parent's failure paths, its boundaries and every figure it states. Every child discharges a
  clause that can be pointed to in its parent's text, not merely its topic (NASA/SP-2016-6105 Rev 2
  §6.2.1.2.3, a trace that "fully addresses its parent requirements"; Appendix C.4, Reliability;
  the clause level is organization policy).
- Each need is stated once. Two items that state one need in different words are merged
  (NASA/SP-2016-6105 Rev 2 §4.2.1.2.4, step 6, "Redundant or Over-specified").
- Where two requirements compete, the trade is named and the owner decides. Neither is softened to
  fit (NASA/SP-2016-6105 Rev 2 Appendix C.4, Consistency; organization policy).
- The number of items is whatever covers the needs. There is no target count (organization
  policy).

### 5.6 Rationale

- Every need and every requirement carries a rationale (NASA/SP-2016-6105 Rev 2 §4.2.1.2.3 and
  Table 4.2-2; Appendix C.3).
- The rationale says why the item exists and names any assumption it rests on (NASA/SP-2016-6105
  Rev 2 §4.2.1.2.3, Rationale box).
- It is one or two sentences, kept apart from the text. Analysis and rejected alternatives live in
  the decision record or the document that governs the subject, and the rationale points there
  (NASA/SP-2016-6105 Rev 2 §4.2.1.2.3, Rationale box: "If there is a clear parent requirement or
  trade study that explains the reason, then it should be referenced"; Appendix C.4, Clarity,
  which treats a paragraph that mixes requirement and rationale as a defect; the two-sentence limit
  is organization policy).
- When a change alters why an item exists, the same change updates its rationale
  (NASA/SP-2016-6105 Rev 2 §4.2.1.2.3, Rationale box: "The rationale should be kept up to date").

### 5.7 Attributes

- Every item carries:
  - **an identifier**, unique and never reassigned to other content (NASA/SP-2016-6105 Rev 2
    Table 4.2-2, Requirement ID; Appendix C.4, Traceability; permanence is organization policy);
  - **a name**, short and unique in the tree (organization policy);
  - **text**: the *shall* statement, or for a verification item the one way its requirement can
    fail that its tests show absent; the test cases themselves are test code ([section
    8.4](#84-test-cases)) (NASA/SP-2016-6105 Rev 2 §4.2.1.2.3);
  - **a status**, *proposed* or *accepted*. A proposed item records why it is proposed and what will
    accept it (NASA/SP-2016-6105 Rev 2 §4.2.1.2.6, baseline; Appendix C.3, TBR). A need is accepted
    by the owner ([section 5.10](#510-how-requirements-are-reviewed)). A requirement or verification
    item is accepted when its independent reviewer has read it against its parent and left no
    finding unresolved; the author then sets its status to accepted in the change that carries it,
    and the owner's merge of that change baselines it (NPR 7150.2D §5.1.5, SWE-082b: those "with
    authority to authorize changes"; the sequence is organization policy);
  - **a review state**: whether its content and parent links as they stand have been reviewed
    (NASA/SP-2016-6105 Rev 2 §6.2.1.2.4, review and approval cycle).
- Every need and requirement also carries **a rationale** ([section 5.6](#56-rationale);
  NASA/SP-2016-6105 Rev 2 Table 4.2-2).
- Every requirement and verification item also carries **parent links**: the items it traces to
  (NASA/SP-2016-6105 Rev 2 Table 4.2-2, "Traced from"; DO-178C §11.21, trace data).
- Every verification item also carries:
  - **a justification** of one or two sentences. It says what the cited tests settle and what they
    leave unproven, and claims nothing they do not perform (organization policy);
  - **test references**: the tests that discharge it (DO-178C §6.5, §11.21).
- Design, code and tests are built only against accepted items (NASA/SP-2016-6105 Rev 2 §4.2.1.2.4,
  validation as the deciding factor in whether to proceed; §4.2.1.2.6).
- An item carries no verification method. [Section 8.1](#81-method-test-only) fixes every method at
  test, so the attribute could hold only one value and would record nothing (organization policy).
- An item carries no owner. The owner holds every item ([section 2.1](#21-roles); organization
  policy).
- Whether an item is verified is derived from its tests' results and never stored by hand, so it
  cannot go stale (NASA/SP-2016-6105 Rev 2 §6.2.1.1, verification results mapped to the
  requirements; organization policy).

### 5.8 Traceability

- Every requirement traces up to the need or requirement it serves. Every verification item traces
  to the requirement it verifies. Every test that discharges a verification item is recorded with
  that item (NASA/SP-2016-6105 Rev 2 §6.2.1.2.2, §6.2.1.2.3; NPR 7150.2D §3.12.1, SWE-052;
  DO-178C §5.5, §6.5).
- The trace runs both ways. From any need, the requirements and verification items beneath it can
  be found, and from any test, the need above it (ISO/IEC/IEEE 29148:2018 §3.1.23;
  NASA/SP-2016-6105 Rev 2 §6.2.1.2.2, "Maintain bidirectional traceability").
- A change merges only with the trace complete. Every accepted need has a requirement, every
  accepted requirement has a verification item, every accepted verification item has a test, and
  every item below the top tier has a parent (NASA/SP-2016-6105 Rev 2 §6.2.1.2.3: "ensure that all
  top-level parent document requirements have been allocated"; DO-178C §6.4.4.1).
- A requirement with no parent shows one of two things. Either its parent is missing a clause,
  which goes to the owner as a need to confirm, or the requirement is gold plating, which is
  deleted. A parent is never drafted to house an orphan (NASA/SP-2016-6105 Rev 2 §6.2.1.2.3: an
  item with no parent is "self-derived" only with "concurrence on it sought from the next higher
  level"; organization policy).
- A trace link joins two items, and no link check reads their text. Review checks that the child
  discharges a named clause of its parent (organization policy).
- Items are moved to a new parent one at a time. Each is read again against its new parent
  (organization policy).
- Prose cites an item by its identifier and name together, so that a reader notices when a change
  has re-pointed the citation (organization policy).

### 5.9 How a change propagates

- A change to an item's text, rationale or parent links puts every item that traces to it under
  review again. In the same change, each is read against the changed item and confirmed, rewritten,
  moved to another parent or deleted (NASA/SP-2016-6105 Rev 2 §6.2.1.2.4, impacts on "higher and
  lower level requirements" and a "review and approval cycle to maintain traceability";
  NPR 7150.2D §4.1.5, SWE-053; ISO/IEC/IEEE 29148:2018 §6.6.2, title only).
- The change reaches the tests in the same change. A test that does not match its verification
  item is fixed to match the item. An item is never rewritten to match a test, a design or code
  (NPR 7150.2D §4.1.6, SWE-054; which side gives way is organization policy).
- A review state is set only by a reviewer who has read the item against its parent. No automated
  step that validates the tree sets it (organization policy).
- A change to what an accepted item obliges is the owner's decision. A reviewer who finds such a fix
  reports it to the owner and does not apply it (NASA/SP-2016-6105 Rev 2 §6.2.1.2.4: changes
  "approved by a Configuration Control Board (CCB) or equivalent authority"; [section
  2.2](#22-the-owners-decision-authority)).
- An item that is not needed is deleted. It is never retired or left proposed. In the same change,
  its children are deleted or moved to another parent, and every reference to it is fixed (a link,
  a citation in an item or document, a test reference). The record of that change states why the
  item went (NASA/SP-2016-6105 Rev 2 §6.2.1.2.6, "rationale for and disposition" of changes;
  deleting rather than retiring is organization policy).
- Any item a change touches is held to this section, whatever the change set out to do. An item that
  fails it is rewritten to meet it, not edited around its defect (organization policy).

### 5.10 How requirements are reviewed

- Every new or changed item is reviewed before it is accepted, by a reviewer independent of its
  author (sections [2.4](#24-independence) and [10](#10-reviews); NASA/SP-2016-6105 Rev 2
  §4.2.1.2.4, step 2; §6.2.1.2.3, "evaluated, independently if possible"; ISO/IEC/IEEE 29148:2018
  §3.1.26, requirements verification).
- The review asks the six questions of NASA/SP-2016-6105 Rev 2 §4.2.1.2.4: whether the
  requirements are written correctly, technically correct and traced to the stakeholder needs,
  satisfying to the stakeholders, feasible, verifiable, and neither redundant nor over-specified.
  It walks the checklist of Appendix C.
- The review reads each changed tier as a set before ruling on any one item. Conflicts, redundancy
  and items that restate their children show only across items (NASA/SP-2016-6105 Rev 2 §4.2.1.2.4,
  step 6).
- For each parent the change touches, the review lists every clause and the child that discharges
  it (NASA/SP-2016-6105 Rev 2 §6.2.1.2.3).
- The review reads each changed item at its previous and its new revision. An obligation that
  leaves an item lands in an item that remains, or is recorded as removed (organization policy).
- The owner validates the needs tier: the needs define the product the owner intends
  (ISO/IEC/IEEE 29148:2018 §3.1.25, requirements validation; NASA/SP-2016-6105 Rev 2 §4.2.1.2.4,
  step 3; NPR 7150.2D §4.1.7, SWE-055).

## 6. Architecture and design

### 6.1 When an architecture description is needed

- A repository whose product has two or more components that exchange data across an interface
  ([section 6.3](#63-interfaces-and-their-contracts)) keeps an architecture description. A
  repository whose product is one component needs none; its README states what the component is and
  the interfaces it offers and consumes (ISO/IEC/IEEE 15288:2023 §6.4.4, *System architecture
  definition process*, title only; NPR 7150.2D §4.2.3, SWE-057, a recorded software architecture;
  the threshold is organization policy).
- A change that adds, removes, splits or merges a component, adds or changes an interface between
  components or with anything outside the system, or moves a trust boundary ([section
  13.1](#131-secure-development-practice)) updates the architecture description in the same change
  (organization policy). When the design is agreed before such a change is built is [section
  4.2](#42-stages-and-transition-criteria)'s.

### 6.2 What an architecture description contains

The content follows ISO/IEC/IEEE 42010:2022 clause 6 (clause titles only), scaled to the system:

- **Identification and overview**: the system, its purpose, and its boundary (42010 §6.1).
- **Stakeholders and concerns**: who has a stake in the system and what each needs the
  architecture to answer, each concern pointing at the requirement that states it where the
  repository keeps a requirements tree (42010 §6.2, §6.4).
- **Views**, each governed by a named viewpoint (42010 §6.6, §6.7). At least:
  - a **context view**: the system, the people who use it, and the external systems it depends
    on, with every interface that crosses the boundary;
  - a **structure view**: the deployable units (containers, in the C4 model's sense) and the
    interfaces between them.

  A further view (components inside a container, deployment, a dynamic view of a protocol, data)
  is added only when a stated concern needs it. The C4 model's system context, container and
  component diagrams are the default viewpoints (S. Brown, *The C4 model*).
- **Interfaces**: every interface a view shows names its contract ([section
  6.3](#63-interfaces-and-their-contracts)).
- **Trust boundaries**: every place where data passes from a less trusted to a more trusted side is
  marked on the views (NIST SP 800-218 v1.1 PW.1.1).
- **Correspondences**: where views share an element, they are views of one model, so an element
  renamed or removed in one changes in all; each component traces to the requirements it meets
  where a requirements tree exists (42010 §6.9, *Recording of architecture correspondences*; the
  rules for a correspondence are organization policy).
- **Decisions and rationale**: the decisions that shaped the architecture, recorded as [section
  6.5](#65-decision-records) requires (42010 §6.10; NASA/SP-2016-6105 Rev 2 §6.8;
  ISO/IEC/IEEE 15288:2023 §6.3.3, *Decision management process*, title only).
- The description is plain text in the repository, kept beside the code; a picture is rendered
  from the text and is never the only source (organization policy).

### 6.3 Interfaces and their contracts

- **What an interface is.** Any point where one component's output is another's input and the two
  can change separately: a network API, a message or event, a file or data format (configuration
  included), a command line another program calls, a library's public API used from another
  repository, a reusable build or CI component's inputs and outputs, and a hardware or firmware
  boundary (organization policy).
- **One contract per interface.** Each interface has exactly one authoritative definition of its
  operations or messages, its data types with their valid ranges, units and reference frames, its
  error behaviour, and its version (K. Beck's rules of simple design, "No duplication", as
  M. Fowler records them; Semantic Versioning 2.0.0 item 1, a declared public API).
- **In the standard form for its kind.** The contract is written in the published form for its
  kind, which is machine-readable for the first four kinds below and a written convention for the
  rest:

  | Kind of interface | Standard form |
  |---|---|
  | HTTP API | OpenAPI Specification 3.1 or later |
  | Asynchronous messages and events | AsyncAPI 3.0 or later |
  | JSON data, configuration files | JSON Schema 2020-12 |
  | Binary messages and RPC | Protocol Buffers |
  | HTTP error responses | RFC 9457 problem details |
  | Dates and times in text | RFC 3339 |
  | Command line another program calls | POSIX.1-2024 (IEEE Std 1003.1-2024) XBD §12.2 |
  | C and C++ library API | the header, documenting each parameter's unit and range |

  A command line's contract also documents every exit status, and a header documents each
  parameter's ownership. A kind with no standard form has a prose contract in the document that
  governs it (organization policy, each form citing its own specification).
- **Both sides derive from the contract.** Each side's types, validators or bindings are generated
  from the contract or are tested against it; no value the contract defines is copied by hand into
  either side (Beck, "No duplication"; organization policy). How that test is built is [section
  8.3](#83-shared-elements-and-interfaces)'s.
- **Validation at the boundary.** A receiver checks every input that crosses into it against the
  contract and rejects what the contract does not allow, answering in the contract's error form; it
  does not repair or guess. How a receiver treats a field it does not know is stated in the
  contract, not left to the implementation (RFC 9413, *Maintaining Robust Protocols*; CWE-20).
- **Compatibility.** A contract consumed outside its own repository carries a version. A change
  that breaks an existing consumer is a new major version, and each known consumer's update is
  planned in the same change (Semantic Versioning 2.0.0 item 8; planning each consumer's update is
  organization policy). An interface whose two sides
  change together in one commit of one repository carries no version (organization policy).
- **Failure is part of the contract.** A component that cannot do what was asked says so through
  the contract's error form; it never returns a value that looks like success (CWE-390, CWE-755).

### 6.4 Design principles

- **Information hiding.** Each component hides one design decision that is likely to change behind
  its interface, and its consumers depend on the interface alone (D. L. Parnas, "On the Criteria To
  Be Used in Decomposing Systems into Modules", 1972).
- **Every layer owns something.** A component or layer exists because it owns state, a schedule, a
  cache, a policy or a hidden decision; a layer that only passes calls through is not added
  (M. Fowler, *Refactoring* catalog, *Remove Middle Man*; organization policy, after Parnas
  1972).
- **Simplest design that meets the requirements.** Nothing is built for a need that does not
  exist; an abstraction is introduced when it has a second consumer, not before; a component that
  meets no requirement is not built (K. Beck's rules of simple design, "Fewest elements", and "You
  Aren't Gonna Need It" from Extreme Programming, both as M. Fowler records them; the
  second-consumer test is organization policy).
- **One definition of every shared value.** A value two components must agree on is defined once:
  shared code, one generated schema, or a test that fails when the copies differ (Beck, "No
  duplication").
- **Reuse before writing.** The standard library comes first, then a maintained tool or dependency
  admitted under [section 13.2](#132-dependencies-and-supply-chain), then code of our own. A piece
  built instead of a maintained tool says, in the change that adds it, why no tool fits (NIST SP
  800-218 v1.1 PW.4.1; organization policy).
- **Security by design.** Each component runs with the least privilege it needs; a default is the
  safe choice and a failure leaves the system in a safe state; every access to a protected
  resource is checked; mechanisms are kept as small and simple as the need allows (J. H. Saltzer
  and M. D. Schroeder, "The Protection of Information in Computer Systems", 1975, §I.A.3: least
  privilege, fail-safe defaults, complete mediation, economy of mechanism; NIST SP 800-160 Vol. 1
  Rev. 1, Appendix E: E.16 Least Privilege, E.19 Mediated Access, E.22 Protective Defaults, E.23
  Protective Failure, E.25 Reduced Complexity).
- **Designed for verification.** Every behaviour a requirement states can be reached by a test at
  the lowest level that can show it. Anything a component depends on that a test cannot control
  directly (time, randomness, the network, the file system, hardware) is reached through an
  interface a test can control (NASA-HDBK-2203 topic 5.08 §1 item 22, early identification of the
  testing requirements that drive design decisions).
- **Observable.** A deployed component reports its own health, and logs each failure with the
  context needed to diagnose it without a debugger, and never a secret (OWASP ASVS 5.0.0 V16;
  organization policy).
- **The repository's idiom.** A change follows the structure and idiom its repository uses. A
  second way of doing what the repository does is introduced only with the change that retires
  the first (organization policy).
- **Design below the architecture lives with the code.** The design of a unit (its responsibility,
  its invariants, why it is shaped as it is) is written in the language's own documentation
  facility beside the code, not in a separate design document (NPR 7150.2D §4.3.2, SWE-058;
  ISO/IEC/IEEE 15289:2019 §5.1, an information item may be combined with another).

### 6.5 Decision records

A decision record (an ADR) is the report of one decision analysis about the system a repository
builds (NASA/SP-2016-6105 Rev 2 §6.8; M. Nygard, *Documenting Architecture Decisions*, 2011).
[`ADR-TEMPLATE.md`](ADR-TEMPLATE.md) is the form that implements this section: the file name,
title, skeleton and index.

When one is earned:

- A decision about the system earns a record when it took a trade study, a spike, industry
  research, or design work of that order, beyond the scope of an ordinary requirement
  (NASA/SP-2016-6105 Rev 2 §6.8.1: "Not all decisions require the same amount of analysis
  effort"; Nygard 2011: records for "architecturally significant" decisions, "those that affect
  the structure, non-functional characteristics, dependencies, interfaces, or construction
  techniques"). Nothing else earns one.
- Which standards, processes and development tools a repository uses is not such a decision: this
  plan and the repository's tailoring state it, and it gets no record (ISO/IEC/IEEE 15288:2023
  §6.2.1 and Annex A, titles only; organization policy).
- A choice with one viable option is a constraint, stated in the document that governs its subject.
  A choice that an ordinary requirement would surface as a user need is a requirement ([section
  5](#5-requirements)). A choice made without the work above is a convention, written in the
  document that governs its subject. A code change, a renamed file or flag, or a bumped version is
  none of these, and changes no record unless it changes what a record decided (organization
  policy).
- A record is written before the code that carries it out (organization policy).

What it holds:

- One decision. If one part of it could change while the rest stands, it is two decisions and two
  records (Nygard 2011: "One ADR describes one significant decision for a specific project").
- Six parts, in order (NASA/SP-2016-6105 Rev 2 §6.8.1.2.1 to §6.8.1.2.6 and Table 6.8-1):
  - **Question**: the decision, the need behind it, the constraints, and the criteria every option
    is judged against (§6.8.1.2.1: "Decision criteria are requirements for individually assessing
    the options and alternatives being considered"), fixed before any option is evaluated
    (organization policy);
  - **Options**: the viable choices, two or more (§6.8.1.2.2, *Identify Alternative Solutions to
    Address Decision Issues*; two or more is organization policy, a single option being a
    constraint);
  - **Method**: how each option was evaluated against the criteria, named from §6.8.1.2.3's
    evaluation methods ("simulations; weighted tradeoff matrices; engineering, manufacturing, cost,
    and technical opportunity trade studies; surveys; human-in-the-loop testing; extrapolations
    based on field experience and prototypes; user review and comment; and testing"), or
    qualitative evaluation and engineering judgement scaled to the decision;
  - **Evidence**: what the method found for each option against each criterion, as found when the
    study was done; a version, count or measurement carries its date or commit, and a pointer into
    code is a commit permalink (organization policy);
  - **Decision**: the option chosen, why the evidence supports it over the others, and the known
    costs it accepts (§6.8.1.2.6, *Report Analysis Results*);
  - **Reopen if**: the finding that would overturn the decision (organization policy).
- It holds nothing that would change if the code changed and the decision did not: how the choice
  is built or operated (names of files, modules, flags, inventories, counts), a later decision it
  prompted, the state of work, or behaviour another document specifies. Evidence written as found
  stays, and so does the record's revision history (organization policy).
- It records this repository's decision only. Another repository appears only as the interface
  this one relies on, in plain prose, and a record never cites another repository's record
  (organization policy).
- It names no one who decided and quotes no one; the record is the analysis and the decision
  (organization policy).

How it is revised and cited (organization policy, except where cited):

- A record is versioned, not frozen. A change to what was chosen, or to the basis it rests on (its
  question, options, method or evidence), is a new revision, recorded in one line per revision,
  newest first, with the issue that made it. A typo or a broken link is amended in place. A record
  written to an earlier form is moved into the form in one revision, whose line says the decision
  is unchanged; it is the one revision that is not a re-decision.
- A revision is spent once it reaches the default branch; while it exists only off it, a change
  amends it in place, so a change takes a record at most one revision past its revision on the
  default branch. A revision that changes what was chosen moves the record's decided date; one
  that changes only the basis does not.
- A citation of a record pins its revision. When the record is revised, every document citing it
  is read again and updated or re-decided. Updating a citing record's pin is not a revision of it
  unless the reading changes what it decides or its basis. A revision line pins the revision it
  names and keeps that pin when the record it cites is revised; it is the one citation never
  re-pinned. An illustrative example uses `NNNN`, never a live number, because nothing tells an
  example from a citation.
- Code, a test or a document cites a record where it relies on why something was chosen, and the
  requirement or governing document for what the code does.
- A record replaced by another takes a revision that names its replacement, wholly or in the part
  replaced (Nygard 2011: "If a decision is reversed, we will keep the old one around, but mark it
  as superseded"). A decision simply gone is marked deprecated. A record whose subject another
  document states is deleted.
- A record's title states its decision as an imperative and cites no other record.
- Records are numbered contiguously from 0001. Where records merge or one is deleted, every
  citation of the removed record is removed or re-pointed, the records after it are renumbered
  down, and every citation of a moved record is rewritten, all in the same change.

## 7. Implementation

### 7.1 Code standards

- Each language a repository writes has a selected code standard: the one [section
  7.2](#72-code-standard-by-language) names, or another that the repository's tailoring records with
  its reason (DO-178C §11.8, *Software Code Standards*, title only; NPR 7150.2D §4.4.3, SWE-061:
  select, define and adhere to coding methods, standards and criteria).
- Each selection includes secure coding rules for that language (NPR 7150.2D §3.11.6, SWE-207;
  NIST SP 800-218 v1.1 PW.5.1).
- The rules of a selected standard that an analyser can check are checked on every change ([section
  7.3](#73-static-analysis)); the tailoring says which rules review holds instead (NPR 7150.2D
  §3.11.7, SWE-185 and its note).
- Source is laid out by the language's standard formatter, never by hand (Google Go Style Guide,
  *Formatting*: "All Go source files must conform to the format outputted by the gofmt tool";
  applying the same rule to every language is organization policy).
- The compiler or interpreter runs with the warnings the selected standard asks for, as errors
  (OpenSSF Best Practices `warnings`, `warnings_fixed`, `warnings_strict`; NIST SP 800-218 v1.1
  PW.6.2; G. J. Holzmann, *The Power of Ten*, rule 10).
- Generated code is never edited by hand; its generator's input is the source, and the standard
  applies to that input (Go command documentation, *Generate Go files by processing source*:
  generated source carries the line "Code generated ... DO NOT EDIT."; the rule for every language
  is organization policy).

### 7.2 Code standard by language

The selection criteria: (a) free to read, so an author or reviewer can check a clause; (b)
maintained for the language version in use; (c) its rules can largely be checked by a maintained
analyser; (d) fit to the code's character, with security rules for code that handles untrusted
input and determinism and resource rules for flight-style code (organization policy).

- **Go**: the Google Go Style Guide (Guide, Decisions, Best Practices), which expands on *Effective
  Go*. Secure coding: Go Security Best Practices.
- **TypeScript, and the script of Svelte components**: the Google TypeScript Style Guide, with the
  compiler's `strict` checking. Secure coding: OWASP ASVS 5.0.0 V3, web frontend security.
- **Python**: PEP 8 and PEP 257, with PEP 484 type annotations checked; the Google Python Style
  Guide where PEP 8 is silent (docstring sections, §3.8). Secure coding: OpenSSF *Secure Coding
  One Stop Shop for Python*.
- **C++**: the C++ Core Guidelines. Secure coding: SEI CERT C++ Coding Standard (2016).
- **C++ written in flight style** (bounded, deterministic, no allocation after start-up): the
  flight framework's own rules where it has them, then NASA's Power of Ten and the JPL
  Institutional Coding Standard for C, with selected JSF AV C++ rules for numeric safety; the
  tailoring lists the rules taken. Secure coding: the SEI CERT C and C++ numeric rules.
- **C**: the SEI CERT C Coding Standard (2016), with the Power of Ten for flight-style code; it is
  also the secure coding standard.
- **Shell**: the Google Shell Style Guide. Secure coding: that guide's own rules on SUID and SGID,
  `eval`, quoting and wildcard expansion; no fuller secure coding standard for shell is selected
  (organization policy).
- **BitBake recipes and layers**: the Yocto Project Recipe Style Guide and the Yocto Project
  Compatible layer requirements. No secure coding standard is published.
- **CI workflow definitions**: GitHub Docs, *Secure use reference* for Actions.
- **Container build files**: Docker Docs, *Building best practices*.

A language not listed has its standard named in the repository's tailoring (organization policy), or
the tailoring states that none is published.

### 7.3 Static analysis

Static analysis checks the code against its standard and against known weakness classes. It is a
check on the code, not a way to verify a requirement ([section 8.1](#81-method-test-only)).

- Every change is analysed before it merges (NPR 7150.2D §4.4.4, SWE-135; NIST SP 800-218 v1.1
  PW.7.2; OpenSSF Best Practices `static_analysis`, `static_analysis_often`) by:
  - the compiler or type checker, at the strictness [section 7.1](#71-code-standards) sets;
  - an analyser of the selected standard's checkable rules;
  - a security analyser whose rules look for common vulnerabilities in each language it supports
    (OpenSSF Best Practices `static_analysis_common_vulnerabilities`), covering the CWE Top 25
    edition in force (organization policy);
  - for CI workflow definitions, an analyser of workflow security ([section
    13.1](#131-secure-development-practice));
  - the secret scan ([section 13.3](#133-secrets-and-identifiers)) and the dependency scan ([section
    13.2](#132-dependencies-and-supply-chain)).
- A finding fails the change. It is fixed, or suppressed at the line with the reason in the
  suppression, and the review accepts the reason (NIST SP 800-218 v1.1 PW.7.2, record and triage
  every issue; OpenSSF Best Practices `static_analysis_fixed`).
- No analyser runs in advisory mode: an analyser whose findings nobody must act on is removed.
  A false finding is answered by rewriting the code so the analyser does not misread it, or by a
  suppression with its reason (Holzmann, *The Power of Ten*, rule 10, zero warnings "even in cases
  where the compiler or the static analyzer gives an erroneous warning"; organization policy).
- An analyser brought to existing code has its existing findings fixed in the same change, or
  listed in the repository with the rule that the list only shrinks (organization policy).

## 8. Verification

Verification proves that a product conforms to its requirements: "Was the end product realized
right?" (NASA/SP-2016-6105 Rev 2 §5.3).

Terms used in sections [8](#8-verification) to [10](#10-reviews):

- A **test case** is a set of preconditions, inputs and expected results, developed to determine
  whether the covered part of the item under test has been implemented correctly (ISO/IEC/IEEE
  29119-4:2021, Introduction).
- A **mock** is any component a test puts in place of one the code under test depends on. It is
  Meszaros's *test double* (G. Meszaros, *xUnit Test Patterns*, 2007, "Test Double"); this plan
  calls every kind a mock.
- **Test code** is code that serves only a test: helpers, mocks, fixtures and harnesses. An
  **automated check** is any check whose verdict stops a change, a release or a run.
- A **work product** is anything a change produces that is kept: a requirement, a design, code, a
  test, a plan or a document.

### 8.1 Method: test only

- Every requirement is verified by test: the product, or the part of it under test, is run to
  obtain detailed data, and the data are judged against expected results (NASA/SP-2016-6105 Rev 2
  §5.3.1.2.1, "Methods of Verification", *Test*).
- NASA/SP-2016-6105 Rev 2 §5.3 is tailored to exclude analysis, inspection and demonstration as
  ways to verify a requirement. Each needs a person to perform it, and the organization's
  verification runs unattended on every change (tailoring of §5.3.1.2.1; organization policy).
- Static analysis, review and the other automated checks on the code are not ways to verify a
  requirement. They judge the code and the other work products (sections [7.3](#73-static-analysis)
  and [10](#10-reviews)), and never discharge a requirement's verification (organization policy).
- A requirement that no test can verify is not verifiable as written. It goes back to the
  requirements process to be restated with a criterion a test can measure. It is never verified
  some other way (NASA/SP-2016-6105 Rev 2 Appendix C.4, Verifiability/Testability; DO-178C §6.4.2,
  Note: test cases may reveal inadequate requirements).

What the excluded methods would have given, and how these rules obtain it:

- **Analysis** predicts whether a design will be suitable, using mathematical models,
  calculation, simulation, or similarity to a product proven before (NASA/SP-2016-6105 Rev 2
  §5.3.1.2.1). Here the calculation becomes the test's oracle and runs against the product's own
  code. A bound that an analysis would have predicted, such as an accuracy, a time or a resource
  limit, is asserted across the input domain. The inputs come from boundary values, random inputs
  with a recorded seed, and metamorphic relations (ISO/IEC/IEEE 29119-4:2021 §5.2.3, §5.2.10,
  §5.2.11, titles only).
  - A simulation counts as a test only when it runs the product's code (organization policy). A
    model of the product that is not the product verifies nothing.
  - Similarity is not accepted. A reused or third-party component is tested for its intended use
    to the same level as the organization's own code (NPR 7150.2D §4.5.14, SWE-211).
- **Inspection** is visual examination of the product, its drawings, documents or records
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.1). Here a property of an artifact is verified by a test that
  reads the artifact as built and asserts the property. Examples are a file that must be present, a
  value a document must state, metadata a build output must carry, and a configuration value. A
  quality that only judgement can see, such as clarity or the fitness of a design, is judged by
  review ([section 10](#10-reviews)), which never discharges a requirement.
- **Demonstration** operates the product to show a capability, without gathering detailed data
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.1). Here an end-to-end test operates the built product through
  its external interfaces in an operational scenario, records detailed data and asserts on it
  (§5.3.1.2.2). A test is the stronger of the two: what separates them is the detailed data the
  test gathers (§5.3.1.2.1).

What the tailoring gives up:

- An expectation that only a person's judgement can confirm, such as how readable a screen is or
  how responsive a product feels, is verified only once it is stated as a measurable criterion.
  An expectation that cannot be stated that way stays unverified, and its requirement says so
  (organization policy).

### 8.2 Test levels

- Verification runs at several levels of the product. Each level proves what the level below it
  cannot see (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2, verification "at several layers in the product
  hierarchy").
- Each fact is proven at the lowest level that can observe it, and in one designated place. A
  higher level proves only what a lower one cannot see. Two levels that would fail for the same
  defect inside one component duplicate each other, and one of them is removed (organization
  policy).
- The levels, and what each guarantees:
  - **Unit**: one unit of code, with its collaborators real where they are cheap and
    deterministic and mocked where they are not. A unit test proves the unit's own logic across
    its normal and robustness cases (NPR 7150.2D §4.4.5, SWE-062). Its results repeat on every
    run (NPR 7150.2D §4.4.6, SWE-186).
  - **Integration**: two or more real components across an interface, such as modules, packages,
    processes, or a client and a server. An integration test proves that the two sides agree on
    the interface, and that a consumer is wired to the shared element it uses (NASA/SP-2016-6105
    Rev 2 §5.3.1.2.2, verifications at "assemblies, sub-systems"; organization policy).
  - **System**: the built deliverable (executable, package, image, service or firmware), run
    through its external interfaces in a representative environment. A system test proves
    requirement-level behaviour end to end, including start-up, configuration, packaging and
    deployment, which no lower level sees. Interfaces inside a component are out of its scope
    (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2, end-to-end testing).
  - **Validation**: system-level tests that trace to stakeholder needs and run operational
    scenarios ([section 9](#9-validation)).
- A repository's tailoring names its levels, what runs at each, and which run on every change and
  which on a cadence (NASA-HDBK-2203 topic 5.08 §1 items 9.1 and 9.3).

### 8.3 Shared elements and interfaces

- A behaviour that a shared element implements is tested beside that element, at its own level. A
  shared element is a library, a framework or a common component. Each consumer tests only that it
  is wired to the element: its data reaches the element, and its settings pass through. A consumer
  never tests the element's internals again. The consumers' wiring tests are what fail when a
  shared default changes (organization policy).
- A requirement lives with the consumer that needs it, and a test lives with the code that
  implements the behaviour it tests. The consumer's verification item cites two tests in its test
  references: the shared element's test of the property, and the consumer's own wiring test. It
  cites no other consumer (organization policy; DO-178C §6.5, verification traceability).
- Each interface's contract ([section 6.3](#63-interfaces-and-their-contracts)) is proven against
  both sides by a contract test. The test reads the contract itself and fails the moment either side
  diverges from it: the producer's output validates against the contract, and the consumer accepts
  every form the contract allows and rejects every form it forbids. A value two sides must agree on
  is never compared with a copy of itself (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2, end-to-end testing
  "to demonstrate interface compatibility"; organization policy).
- Every interface has a named level that owns its proof. An interface that no level owns is a
  defect in the repository's verification (organization policy).

### 8.4 Test cases

In a repository with no requirements tree, *requirement* in sections [8.4](#84-test-cases) to
[8.11](#811-verification-record-and-completion) means the behaviour its issues and README state, and
*trace* means a reference to the issue or README section that states it ([section
5.1](#51-when-a-repository-keeps-a-requirements-tree)).

Each test case:

- has one objective, which its name states (Meszaros, "Principles of Test Automation", *Verify One
  Condition per Test*; naming it is organization policy).
- traces to the requirement it verifies through the repository's trace data ([section
  5.8](#58-traceability)), never through prose in the test. In a repository with no tree, the
  test's documentation comment links the issue or README section that states the behaviour, and
  that link is its trace (organization policy). A test of a shared element traces
  through the consumers' verification items that cite it. A test that traces to nothing gets its
  requirement found, or it is deleted (DO-178C §6.5; §6.4.4.1, items c and d; NASA/SP-2016-6105 Rev
  2 §5.3.1.3, bidirectional traceability).
- states its preconditions, its inputs and its expected results. A numeric expected result
  carries its tolerance (ISO/IEC/IEEE 29119-4:2021, Introduction; NASA/SP-2016-6105 Rev 2 Table
  5.3-1, "values with tolerances for acceptance or rejection").
- states the environment it needs, and how that environment differs from the operational one
  (NASA/SP-2016-6105 Rev 2 Table 5.3-1, "Identification of test configuration and any differences
  from flight operational configuration").
- has four phases in sequence: set up, exercise, verify and tear down. A reader can see what it
  does, what it measures, and what makes it pass or fail (Meszaros, "Four-Phase Test").
- reports a failure as a sentence that names the measured value and the expected bound
  (Meszaros, "Assertion Message": "We include a descriptive string argument in each call to an
  Assertion Method"; naming the value and bound is organization policy).
- builds its own fixture, and depends on no other test and on no order of running (Meszaros,
  "Fresh Fixture"; NPR 7150.2D §4.4.6, SWE-186).

Across a file of test cases:

- Cases that differ only in data are one data-driven test (Meszaros, "Parameterized Test"). Setup
  that three or more cases repeat is built in one shared place, after a search of the repository
  for an existing one (organization policy).
- A test case's content, as this section defines it, is carried by the test code itself. No
  separate test-case document is written (organization policy).
- A repository's test documentation holds its own conventions for test code, within these rules
  (organization policy).

### 8.5 Test design: techniques, normal and robustness cases

- Test cases are derived from the requirement, never from the code (DO-178C §6.4.2,
  requirements-based test selection; ISO/IEC/IEEE 29119-4:2021 §5.2.12, title only).
- Each requirement has normal-range cases and robustness cases (DO-178C §6.4.2.1 *Normal Range
  Test Cases* and §6.4.2.2 *Robustness Test Cases*, titles only; what each covers, below, is
  organization policy):
  - Normal-range cases cover the valid classes of each input and their boundaries, time-related
    behaviour, and the valid state transitions.
  - Robustness cases cover invalid classes and out-of-range values, abnormal conditions, failure
    of the product's inputs and of the components it depends on, and the invalid state
    transitions.
- A robustness case tests the response that the requirement specifies. Where a requirement does
  not say how the product responds to an abnormal input or condition, the gap goes back to the
  requirement, not into the test (DO-178C §6.4.2, Note: robustness cases are requirements-based).
- Every failure path has a level that owns it: empty input, malformed configuration, an upstream
  error, a timeout, a missing optional field and an exhausted resource (organization policy).
- An input check is proven by rejection: a test shows that a realistic bad input is rejected, as
  well as that a good one passes (organization policy).
- Techniques are chosen by the shape of the requirement, from ISO/IEC/IEEE 29119-4:2021 clause 5
  (clause titles only):
  - classes and ranges of input: equivalence partitioning (§5.2.1) and boundary value analysis
    (§5.2.3);
  - combinations of conditions: decision table testing (§5.2.6), and combinatorial test design
    (§5.2.5) for configuration spaces;
  - behaviour that depends on state: state transition testing (§5.2.8), invalid transitions
    included;
  - flows a user or another system follows: scenario testing (§5.2.9);
  - input that crosses a trust boundary (parsers, decoders, protocol handlers): syntax testing
    (§5.2.4), and fuzz testing (NIST SP 800-218 v1.1 PW.8.2, Example 5). [Section
    13.1](#131-secure-development-practice) says which code is fuzzed; a fuzz test runs at a level
    of [section 8.2](#82-test-levels), with every crashing input it finds kept as a regression case
    (organization policy);
  - computation with no simple oracle (numerical code, simulation): metamorphic testing
    (§5.2.11), and properties checked over random inputs with a recorded seed (§5.2.10);
  - error guessing (§5.4.1) adds cases from known classes of defect. It never replaces the
    techniques above.
- Structure-based techniques (29119-4 §5.3) are not used to design test cases. Structural coverage
  measures the requirements-based cases instead ([section 8.7](#87-coverage)).
- Each security requirement has functional tests of the security feature that meets it (NIST SP
  800-218 v1.1 PW.8.2, Example 1).

### 8.6 Test-first

- For a change that adds or alters behaviour a requirement states, the test cases are written
  from the requirement before the code. Each is run and seen to fail for the reason it exists
  before the code that makes it pass is written (K. Beck, *Test-Driven Development: By Example*,
  2003, Preface: "Write new code only if an automated test has failed").
- What must be tested is identified while the design is made, so that testability shapes the design
  (NASA-HDBK-2203 topic 5.08 §1 item 22). A change that needs a design has its list of test cases
  reviewed with the design ([section 4.2](#42-stages-and-transition-criteria); organization policy).
- A requirement found untestable while its test is written goes back to the requirements process
  before any code is written (DO-178C §6.4.2, Note: test cases may reveal inadequate requirements;
  the timing is organization policy).
- A change that alters no stated behaviour, such as restructuring code, rewording text or updating
  a dependency, adds no test unless [section 8.7](#87-coverage) finds a region its tests leave
  unexercised. The existing tests passing is its verification (organization policy).
- A test is never edited so that it passes. When a test and the code disagree, the requirement
  decides which one changes (organization policy; [section 5.9](#59-how-a-change-propagates)).

### 8.7 Coverage

Requirements-based coverage:

- Every requirement has test cases that trace to it, its robustness cases among them. Every test
  traces to a requirement (DO-178C §6.4.4.1; §6.5). The trace data that show this are [section
  5.8](#58-traceability)'s.

Structural coverage:

- Structural coverage is measured by running the requirements-based tests, and only those. A test
  written to raise coverage is not a requirements-based test, and its coverage does not count
  (DO-178C §6.4.4.1, items c and d; §6.4.4.2, title only; NPR 7150.2D §4.5.10, SWE-190).
- What is measured:
  - statement coverage, wherever the language's toolchain can measure it;
  - decision coverage, wherever the toolchain can measure it;
  - modified condition/decision coverage, for flight-style code where the repository's tailoring
    selects it (DO-178C coverage by software level, as the FAA's *Explicate '78* report gives
    it: statement coverage required at level C, decision coverage added at level B, MC/DC at level
    A; ISO/IEC/IEEE 29119-4:2021 §5.3.1, §5.3.3, §5.3.6, titles only).
  - The repository's tailoring records what it measures, and where its toolchain cannot measure
    (NPR 7150.2D §4.5.9, SWE-189).
- No coverage percentage is a target or a gate. Coverage shows where tests are missing; it does
  not show that anything is verified (organization policy).
- A change resolves every region it adds or alters that the requirements-based tests leave
  unexercised, as one of the following (DO-178C §6.4.4.3, as the FAA's Differences Tool reads it,
  for extraneous code, dead code included, and deactivated code; the other resolutions and
  defensive code are organization policy):
  - a missing test case, which is added;
  - a requirement that is missing or incomplete, which goes through the requirements process and
    is then tested;
  - extraneous code, dead code included, which is removed;
  - deactivated or defensive code that no test can reach, which is kept with a reason the review
    accepts.

### 8.8 Regression, confirmation and defects

- Every change runs the automated test suite before it is accepted, against the change as it will
  merge, and is accepted only with every test passing (NPR 7150.2D §4.5.11, SWE-191;
  NASA/SP-2016-6105 Rev 2 §5.4.1.2.3, regression testing; ISO/IEC/IEEE 29119-1:2022 §4.4.6,
  title only).
- Tests that cannot run on every change, such as tests on hardware, long soaks or tests only the
  target can run, run on a cadence that the repository's tailoring states, and before every
  release (organization policy; NPR 7150.2D §4.5.11, SWE-191).
- A defect fix begins with a test that reproduces the defect. The test is seen to fail on the
  unfixed code, and the fix is verified by that same test passing. The test stays in the suite
  (ISO/IEC/IEEE 29119-1:2022 §4.4.6, *Retesting and regression testing*, title only; NIST SP
  800-218 v1.1 PW.8.2, Example 3, for a fixed vulnerability).
- A defect found, by a test, a review or a report, is treated as one instance of a class. Its cause
  is found, the rest of the code is searched for the same class, and every instance is fixed.
  Where a structure, a test or a check can prevent the class, one is added (NIST SP 800-218 v1.1
  RV.3.1, RV.3.3, RV.3.4).
- When a test fails, verification stops at the failure. The failure is analysed in its failing
  state, to decide whether the product or the test is at fault, before anything changes
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2).
- A test that sometimes passes and sometimes fails is a defect in the test or in the product, and
  is investigated to its cause. It is never retried until it passes, skipped or deleted to make
  the suite pass (Meszaros, "Erratic Test"; NPR 7150.2D §4.4.6, SWE-186).
- Tests are deterministic by design. A test controls the clock, randomness (with a recorded seed),
  concurrency and external state, rather than depending on them (Meszaros, "Erratic Test", for
  nondeterministic inputs; NPR 7150.2D §4.4.6, SWE-186; the clock, seed and concurrency are
  organization policy).

### 8.9 Independence of tests

- The test cases for a change are written by a contributor independent ([section
  2.4](#24-independence)) of the one who wrote the code they verify, working from the requirement
  and the design. This holds for every change that adds or alters a test, at every level (DO-178C
  §6.2, as the FAA's Differences Tool reads it: "The LLR test cases cannot be developed by the same
  person who coded those LLRs"; ISO/IEC/IEEE 29119-1:2022 §4.1.11, *Test independence*, title only;
  applying it at every level is organization policy).
- Test-first ([section 8.6](#86-test-first)) and a separate author together make each test a
  statement of the requirement, rather than of the code that implements it (organization policy).
- The review of a change ([section 10](#10-reviews)) adds a further independent reading of the tests
  against the requirement (organization policy; DO-178C §6.4.5, *Reviews and Analyses of Test Cases,
  Procedures, and Results*, title only, for the review of tests).

### 8.10 Mocks, test code and test environments

Mocks:

- A test uses a mock only where the real component is unavailable, slow, nondeterministic, or has
  side effects the test cannot allow (Meszaros, "Test Double").
- A mock is a claim about the real component's contract, and the claim is backed in one of two ways
  (M. Fowler, *ContractTest*: "Contract tests check the contract of external service calls"). Either
  the mock is built from the same contract definition as the real component ([section
  6.3](#63-interfaces-and-their-contracts)), or a test at the integration or system level proves the
  real component against the behaviour the mock assumes. A mock backed by neither is a defect in the
  test (organization policy; Meszaros, "Test Double": a test double "doesn't have to behave exactly
  like the real" component).
- A mock of a component lives beside the test of the unit that needs it. Test code that many
  tests use lives in one shared place (organization policy).

Test code and automated checks:

- An automated check, test code included, is trusted only after it has been seen to fail: the
  defect it exists to catch is seeded, the seed is confirmed to have landed, the check is seen to
  fail on it, and a valid input written differently is confirmed to pass. A check stands in for a
  person's review, and a tool trusted in place of a verification needs the assurance that
  verification would have given (DO-178C §12.2 *Tool Qualification* and §12.2.1, titles only;
  organization policy).
- Test code and automated checks are not the subject of permanent tests. Each is shown to work
  once, when it is built or changed, by that seeded run, and the record of the run (the seeded
  defect, the valid variant and the result) is kept with the change (NASA/SP-2016-6105 Rev 2
  Table 5.3-1, "Credentials showing that required computer test programs ... have been verified
  prior to use"; organization policy).
- The exception: where the product being built is itself an automated check, its failing cases
  are tests of the product and stay (organization policy).

Test environments:

- A test environment is defined in version control and can be reproduced: the same commit gives
  the same environment (NPR 7150.2D §4.5.4, SWE-187; ISO/IEC/IEEE 29119-2:2021 §8.3, *Test
  environment and data management process*, title only; reproducing it from version control is
  organization policy).
- Tests run on the target platform where they can. Where they run on another platform, or on a
  simulation of the target, the differences are stated in the repository's tailoring. Each
  requirement whose verification depends on the target's behaviour (timing, hardware interfaces,
  the operating system image) has a test on the target or on a high-fidelity simulation of it
  (DO-178C §6.4.1, which favours the target computer; NPR 7150.2D §4.5.8, SWE-073;
  NASA/SP-2016-6105 Rev 2 §5.3.1.2.1, "Test as you fly, and fly as you test").

### 8.11 Verification record and completion

- The record of verification is the result of the automated test run against an identified commit,
  kept with the change. A passing check on that commit, with the test code and the check's
  configuration at that commit, shows which tests ran and that each passed; a result that only a CI
  log holds (a skipped test, a run on a cadence, the seeded run of [section
  8.10](#810-mocks-test-code-and-test-environments)) is copied into the pull request or the issue,
  because a CI log is not kept (organization policy). It shows which tests ran, against which
  version of the product and of its requirements, and whether each passed or failed
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.3, contents of the verification report; NASA-HDBK-2203 topic
  5.08 §1 item 9.4). Where it is kept is [section 11.5](#115-status-accounting)'s. No other record
  of verification is written (organization policy).
- Verification of a change is complete when three things hold: every requirement it adds or alters
  has passing test cases that trace to it, every structural coverage gap it introduces is resolved
  ([section 8.7](#87-coverage)), and no discrepancy remains open (NASA/SP-2016-6105 Rev 2 §5.3.1.3,
  criteria for completing verification; NPR 7150.2D §4.6.4, SWE-194).
- A discrepancy is a result that the change's intent does not explain. It is resolved before the
  change is accepted, or the owner accepts it with a stated reason, which is kept with the change
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.3).

## 9. Validation

Validation proves that the product meets the stakeholder needs it was built for: "Was the right
end product realized?" (NASA/SP-2016-6105 Rev 2 §5.3; §5.4).

### 9.1 Validation by test

- Product validation follows NASA/SP-2016-6105 Rev 2 §5.4, tailored to test only as [section
  8.1](#81-method-test-only) tailors §5.3, and for the same reason. Each stakeholder need is
  validated by system-level tests that trace to it and run its operational scenarios
  (NASA/SP-2016-6105 Rev 2 §5.4.1.2; ISO/IEC/IEEE 15288:2023 §6.4.11, *Validation process*, title
  only).
- Operational scenarios cover the product's modes: installation, start-up, normal operation,
  operation while a dependency has failed, shutdown and maintenance, such as an update or a restart
  (NASA/SP-2016-6105 Rev 2 §5.3.1.2.2, operational scenarios).
- Validation runs in the intended environment, or the closest one the organization can run without
  a person present. A product deployed to hardware is validated on the target platform or on a
  high-fidelity simulation of it (NPR 7150.2D §4.5.8, SWE-073). The repository's tailoring states
  how the validation environment differs from the intended one (NASA/SP-2016-6105 Rev 2
  §5.4.1.2.1; Table 5.3-1).
- Where one test both verifies a requirement and validates a need, it is written once and traced
  to both (NASA/SP-2016-6105 Rev 2 §5.3, combining tests to "perform verification and validation
  simultaneously").
- Validation tests run early and often. A need's validation tests are written when the need is
  accepted, and run on every change where their environment allows (NASA/SP-2016-6105 Rev 2
  §5.4.1.2.3: "Validation should be performed as early and as iteratively as possible").
- A release is validated before it is published: every validation test passes on the release
  candidate (NASA/SP-2016-6105 Rev 2 §5.4.1.3, validation is not complete "until all issues and
  actions are resolved"; [section 11.6](#116-configuration-audits)).
- When a validation test fails, the cause is found first, to decide whether the test configuration
  or the product is at fault. A product fault goes back to the requirements or the design. A fix
  that would conflict with a stated need is agreed with the owner before it is made
  (NASA/SP-2016-6105 Rev 2 §5.4.1.2.3 and its note).
- Whether the requirements express the needs (requirements validation) is [section
  5.10](#510-how-requirements-are-reviewed)'s.

### 9.2 What test-only validation gives up

- NASA validates "by anticipated operators and/or users whenever possible" (NASA/SP-2016-6105
  Rev 2 §5.4.1.2). Under test-only validation, a user's judgement enters only through needs stated
  in measurable terms. Use of the product in operation is not a validation record. Whatever such
  use reveals enters as a defect report or a new need (organization policy).

## 10. Reviews

### 10.1 What is reviewed

- Every work product (requirements, plans, designs, code, tests and documents, a change to this plan
  or an implementing document included) is reviewed by a reviewer independent of its author
  ([section 2.4](#24-independence)) before it is accepted into a default branch (NPR 7150.2D §5.3.2,
  SWE-087, items a to e; ISO/IEC 20246:2017 clause 6, *Work product review process*, title only, for
  the review itself; OpenSSF Best Practices `two_person_review`: modifications "reviewed before
  release by a person other than the author"; SLSA v1.2 Source, Level 4 *Two-party review*).
- A change produced by an automated dependency-update tool, inside a standing delegation ([section
  2.2](#22-the-owners-decision-authority)), is reviewed by its checks alone (SLSA v1.2 Source,
  *Trusted Robot Contributions*).
- A review never verifies a requirement ([section 8.1](#81-method-test-only)).
- The depth of a review follows the reach of the change ([section 3.3](#33-rigor-by-reach)). A
  change that claims to alter no stated behaviour is reviewed for that claim, and for conformance to
  its standards (organization policy; NASA/SP-2016-6105 Rev 2 §1.2).

### 10.2 Who reviews

- The reviewer reviews the work product from the work product itself, its parents and the standards
  that apply. The author's account of the work is not an input ([section 2.4](#24-independence);
  organization policy).
- An author never clears their own work: a change's review is cleared by its reviewer, when no
  finding is left unresolved. The owner's approval of the merge is a separate act ([section
  2.4](#24-independence)), and a change is accepted only with both, as [section
  11.3](#113-levels-of-control-and-change-authority) requires (organization policy).
- More than one reviewer may read a change. Each reads against the same criteria. Reviewers settle
  disagreements between themselves from those criteria, and take to the owner only what the
  criteria cannot settle (organization policy; ISO/IEC 20246:2017 §6.4.4, *Issue communication and
  analysis*, title only, for the step in which findings are discussed).

### 10.3 What a review judges against

- Each work product is judged against its parent, and against the standards that apply to it
  (DO-178C §6.3, *Software Reviews and Analyses*, title only; organization policy):
  - **A requirement** complies with its parent, is accurate and consistent, is verifiable, conforms
    to the requirements standard, and traces to its parent (DO-178C §6.3.1, items a, b, d, e and f).
    [Section 5.10](#510-how-requirements-are-reviewed) holds the rest of a requirement's review.
  - **A design** complies with the requirements it serves, and conforms to [section
    6](#6-architecture-and-design) (DO-178C §6.3.3, *Reviews and Analyses of Software Architecture*,
    title only, for the review of a design; the criteria are organization policy).
  - **Code** complies with its requirements (DO-178C §6.3.4, item a, as *Explicate '78* gives it:
    source code complies with low-level requirements), and with its design, and conforms to its code
    standard, including the rules no analyser checks ([section 7.1](#71-code-standards)). Its
    algorithms are accurate. The design, standard and algorithm criteria for code are organization
    policy, extending to code what DO-178C §6.3.1, item g, and §6.3.2, item g, ask of requirements
    and design.
  - **Tests** are derived correctly from their requirements, and have their normal-range and
    robustness cases. Their expected results are right, and the change has resolved its coverage
    gaps (sections [8.4](#84-test-cases),
    [8.5](#85-test-design-techniques-normal-and-robustness-cases) and [8.7](#87-coverage); DO-178C
    §6.4.5, *Reviews and Analyses of Test Cases, Procedures, and Results*, title only, for the
    review of tests).
  - **Plans and documents** are consistent with this plan and with each other (DO-178C §8.1, as
    the FAA's Differences Tool reads it: plans and standards "reviewed for compliance ... and for
    consistency").
- Every review also asks whether the change built the right thing. Does it meet the need its
  issue states? Does it add anything the need did not ask for, and what can be deleted
  (NASA/SP-2016-6105 Rev 2 §5.3, the difference between verification and validation;
  organization policy)?
- A criterion that an automated check decides belongs to the check, once the check has been seen to
  fail ([section 8.10](#810-mocks-test-code-and-test-environments)). The reviewer does not judge it
  again, and judges what no check can see (NIST SP 800-218 v1.1 PW.7.1: the organization chooses
  between code review and code analysis).
- A review uses a checklist, or a reading technique such as perspective-based reading, made for
  its kind of work product. The checklists are drawn from the clauses above (NPR 7150.2D §5.3.3,
  SWE-088, item a; ISO/IEC 20246:2017 §7.2.3, §7.2.5, titles only).
- A review starts when the work product is complete and its automated checks pass. It ends when
  every finding is resolved (NPR 7150.2D §5.3.3, SWE-088, item b).

### 10.4 Findings and their resolution

- Each finding names where in the work product it lies, the criterion breached with the standard
  and clause behind it, and the evidence (organization policy; NIST SP 800-218 v1.1 PW.7.2).
- Every finding is resolved before the change is accepted, in one of three ways (NPR 7150.2D
  §5.3.3, SWE-088, item c: "Track actions identified in the reviews until they are resolved";
  ISO/IEC 20246:2017 §6.4.5, *Fixing and reporting*, title only):
  - **fixed** in the same change, with the fix verified by running the finding's own reproduction
    again ([section 8.8](#88-regression-confirmation-and-defects));
  - **answered** with evidence that it is not a defect, which the reviewer accepts;
  - **escalated** to the owner, when author and reviewer cannot settle it from the documents, or
    when it needs a decision about scope or about anything irreversible ([section
    2.2](#22-the-owners-decision-authority)). The owner's ruling is kept with the change.
- A finding is never closed by weakening a test or removing a check (organization policy).
- A fixed finding is a defect, handled as one instance of a class ([section
  8.8](#88-regression-confirmation-and-defects)).
- A kind of finding that recurs across changes becomes a rule in the standard it breaches, or an
  automated check, and the reason is recorded (NIST SP 800-218 v1.1 RV.3.4).
- The parts of a work product changed to resolve findings are reviewed again (SLSA v1.2 Source,
  *Two-party review*: "if additional changes are made during the review process, those changes
  MUST be reviewed as well").
- Findings and how each was resolved are kept with the change, as [section
  11.5](#115-status-accounting) holds (NPR 7150.2D §5.3.3, SWE-088, item c; NASA-HDBK-2203 topic
  5.08 §1 item 21). No review measurements beyond these are recorded (organization policy; [section
  17.3](#173-not-adopted)).

## 11. Configuration management

This section is the organization's software configuration management plan (NPR 7150.2D §5.1.2,
SWE-079; NASA-HDBK-2203 topic 5.08 §3.17 and §4). It covers the five elements of configuration
management: planning, identification, change management, status accounting and verification
(NASA/SP-2016-6105 Rev 2 §6.5.1.2).

### 11.1 Configuration items

- Everything needed to build, check, release and understand a product is a configuration item, held
  in its repository's version control: source; tests and their data; requirements and verification
  items; designs and decision records; documentation; the configuration that builds, checks and
  releases the product; and the definition of every toolchain and dependency at its exact version,
  with the lock data its installer records (NPR 7150.2D §5.1.4, SWE-081 and its note: the items
  controlled include "compiler/assembler versions, makefiles, batch files, and specific environment
  settings"). How a version is pinned so that its integrity is verified is [section
  13.2](#132-dependencies-and-supply-chain)'s.
- A secret is never a configuration item ([section 13.3](#133-secrets-and-identifiers)).
- An output generated from configuration items is reproduced from them, not held as a second copy,
  unless the repository's tailoring says why it must be held (organization policy).
- Each repository's version control records what changed, who changed it and when (OpenSSF Best
  Practices `repo_public`, `repo_track`).

### 11.2 Identification and baselines

- A configuration item's version is identified by the commit that contains it (SLSA v1.2 Source,
  definition of *Source Revision*: "uniquely identified by a revision identifier, such as a
  cryptographic hash like a Git commit SHA").
- Each commit on a default branch is a development baseline, agreed by the owner's approval of its
  merge. Each release is a product baseline, identified by its tag ([section
  12](#12-release-and-versioning)) (NASA/SP-2016-6105 Rev 2 §6.5.1.2.2: a baseline "identifies an
  agreed-to description of attributes of a CI at a point in time").
- A dependency of one WisewareOrg repository on another (a build or CI input, a submodule, a
  package reference) names a release tag or a commit, never a branch. A documentation link may
  name a branch (SLSA v1.2 Source, definition of *Tag*: "intended to be immutable"; organization
  policy).

### 11.3 Levels of control and change authority

Each configuration item passes through these levels of control (NPR 7150.2D §5.1.5, SWE-082a to c:
the levels of control, who authorizes changes, who makes them at each level).

1. **Working branch**: a change in progress. Its author changes it freely; nothing on it is a
   baseline.
2. **Default branch**: the development baseline. Contributors propose changes and the owner approves
   them, by pull request only, with the rigor of their reach ([section 3.3](#33-rigor-by-reach)).
   The branch is never deleted and never force-pushed, and history on it is never rewritten.
3. **Release tag**: a product baseline. Created once from a default-branch commit by the owner or
   under a standing delegation, and never moved or deleted ([section 12.2](#122-version-numbers)).
4. **WisewareOrg/.github and shared checks**: the organization's process. Controlled as a default
   branch, at organization reach, with the owner's approval.

- Every repository's default branch is protected by the same settings: changes only by pull request;
  no deletion; no force-push; and the checks that hold the rules of [section
  11.4](#114-change-control) required to pass before a merge. A repository may add to these settings
  and never weakens them (NPR 7150.2D §5.1.5, SWE-082a; SLSA v1.2 Source, definition of
  *Administrator*: privileged actions include "modifying the change history"; the settings are
  organization policy). [`PROCESS.md`](PROCESS.md) and
  [`repository-floor.yml`](repository-floor.yml) state them as gated requirements.

### 11.4 Change control

- A change is proposed and justified in an issue, implemented and evaluated in a pull request (its
  checks and its review), with its checks passing on the revision that merges before the merge
  ([section 3.3](#33-rigor-by-reach)), and approved by the owner's merge (NASA/SP-2016-6105 Rev 2
  §6.5.1.2.3: "systematic proposal, justification, and
  evaluation of proposed changes followed by incorporation of approved changes and verification of
  implementation"; NPR 7150.2D §5.1.3, SWE-080).
- **Issue.** Every change starts from an open issue in the repository it changes, opened before the
  branch. The issue carries exactly one type, `task`, `bug`, `design` or `process`, and an open
  milestone ([section 4.3](#43-milestones-and-tracking)) (organization policy).
- **Branch.** A change's branch is named `<type>_<number>-<name>`: `<type>` its issue's type,
  `<number>` its issue's number, a positive integer with no leading zero, and `<name>` one or more
  words of lowercase letters and digits joined by single underscores. The number names an issue,
  not a pull request (organization policy).
- **Pull request.** A pull request records its branch's issue among its linked issues, so the trace
  from change to need is kept (NASA/SP-2016-6105 Rev 2 §6.5.1.2.4, status accounting; organization
  policy). Its title is a Conventional Commits subject, `type: subject` or `type(scope): subject`,
  and never a fixup, squash or merge subject (Conventional Commits 1.0.0, *Summary*; excluding
  fixup, squash and merge subjects is organization policy).
- **Target.** A pull request into the default branch comes from a branch whose issue has no parent
  issue. A pull request into any other branch targets a branch named by the branch rule, and its
  issue is a sub-issue, in the same repository, of the target branch's issue ([section
  4.2](#42-stages-and-transition-criteria)) (organization policy).
- **Exemptions.** A pull request opened by an automated dependency-update tool, or whose head is
  the default branch, is exempt from the issue, branch, link and target rules; an automated tool's
  title follows the title rule where the tool lets its title be set (SLSA v1.2 Source, *Trusted
  Robot Contributions*; organization policy).
- **Merge.** A pull request lands on the default branch as one squash commit, whose subject is the
  pull request's title and whose body is the branch's commit messages. The reasoning for a change
  is written in its commit messages (organization policy; NASA/SP-2016-6105 Rev 2 §6.5.1.2.4).
- The rules of this section that a check can decide are held by checks required on every default
  branch ([section 11.3](#113-levels-of-control-and-change-authority)); [`PROCESS.md`](PROCESS.md)
  states each as a requirement with the gate that holds it.
- The owner is the change authority; there is no change control board (NASA/SP-2016-6105 Rev 2
  §6.5.1.2.3, a board "chaired by someone with program/project change authority", scaled to one
  person).
- A toolchain or dependency version changes only by a change like any other. An update proposed by
  an automated tool is a pull request that passes the same checks; one inside a standing delegation
  ([section 2.2](#22-the-owners-decision-authority)) merges without the owner's approval. When a new
  third-party release may be adopted is [section 13.2](#132-dependencies-and-supply-chain)'s (SLSA
  v1.2 Source, *Trusted Robot Contributions*).

### 11.5 Status accounting

- The version-control history, the issues, and the pull requests with their check results, approvals
  ([section 15.2](#152-evidence-for-each-change)), verification records ([section
  8.11](#811-verification-record-and-completion)) and reviews with their findings ([section
  10.4](#104-findings-and-their-resolution)) are the configuration status records. No other status
  record is kept (NPR 7150.2D §5.1.6, SWE-083; NASA/SP-2016-6105 Rev 2 §6.5.1.2.4: status accounting
  is "the recording and reporting of configuration data"; keeping nothing else is organization
  policy).
- These records are not rewritten: the default branch's history is not force-pushed ([section
  11.3](#113-levels-of-control-and-change-authority)), and issues and pull requests are closed,
  never deleted (organization policy).

### 11.6 Configuration audits

Before each release (NPR 7150.2D §5.1.7, SWE-084: audits "determine the correct version of the
software configuration items and verify that they conform to the records that define them";
NASA/SP-2016-6105 Rev 2 §6.5.1.2: functional and physical configuration audits):

- **Functional.** The commit to be tagged has passed every check; every requirement in scope has
  passing verification at that commit ([section 8](#8-verification)); the tests that run on a
  cadence have passed at that commit ([section 8.8](#88-regression-confirmation-and-defects)); and
  every validation test passes on it ([section 9](#9-validation)).
- **Physical.** The released artifacts are built from the tagged commit by the hosted build, the
  artifacts' digests and provenance are recorded with the release ([section
  12.3](#123-making-a-release)), and the release's documentation describes the tagged commit
  ([section 14](#14-documentation)).
- The audit is performed by the release automation where a check can decide it, and otherwise by the
  reviewer of the release (organization policy).

## 12. Release and versioning

### 12.1 What is released

- A product that anything outside its repository consumes (another repository, a device, a user) is
  released. A product nothing outside consumes need not be, and the repository's tailoring says so
  (OpenSSF Best Practices `version_unique`: "a unique version identifier for each release intended
  to be used by users").
- A release is a product baseline made available to its users: a tagged commit, the artifacts built
  from it, their integrity data, and its release notes (NPR 7150.2D §5.1.8, SWE-085: procedures for
  "storage, handling, delivery, release, and maintenance").

### 12.2 Version numbers

- A release is numbered by Semantic Versioning 2.0.0 and tagged `v` followed by the version
  (Semantic Versioning 2.0.0 FAQ, *Is "v1.2.3" a semantic version?*; OpenSSF Best Practices
  `version_semver`, `version_tags`).
- Each released product declares its public API in its documentation: what a consumer may rely on,
  such as its interfaces ([section 6.3](#63-interfaces-and-their-contracts)), file and message
  formats, configuration, command-line options, and the behaviour its requirements state to its
  users (Semantic Versioning 2.0.0 item 1: "Software using Semantic Versioning MUST declare a public
  API"; what it lists is organization policy).
- The version increment is set by reviewing every change since the previous release against the
  public API: a backward-incompatible change is a major increment, new backward-compatible function
  or a deprecation a minor one, and only backward-compatible fixes a patch (Semantic Versioning
  2.0.0 items 6 to 8). Before 1.0.0 the public API is not stable (item 4).
- The Conventional Commits type of each merged change ([section 11.4](#114-change-control)) is
  evidence for the increment, not the decision: only `fix`, `feat` and a breaking-change marker
  carry a Semantic Versioning meaning (Conventional Commits 1.0.0, *Summary*).
- A released version is never modified and its tag is never moved or deleted; a mistake is corrected
  by a new release (Semantic Versioning 2.0.0 item 3: "Any modifications MUST be released as a new
  version"; SLSA v1.2 Source, definition of *Tag*).

### 12.3 Making a release

- The owner authorizes each release, or grants a standing authorization in the repository's
  tailoring ([section 2.2](#22-the-owners-decision-authority)).
- A release is cut only from a default-branch commit that passed the configuration audit ([section
  11.6](#116-configuration-audits)).
- Its artifacts are built by the hosted build platform from the tagged commit, never on a
  workstation, and the platform generates and signs their provenance (SLSA v1.2 Build L2, *Hosted
  build platform*; NIST SP 800-218 v1.1 PS.3.2).
- A published artifact carries a software bill of materials in SPDX or CycloneDX form, made for that
  build (NTIA, *The Minimum Elements for a Software Bill of Materials*, 2021: Executive Summary,
  data formats "include SPDX, CycloneDX, and SWID tags"; §IV, *Frequency*: "If the software
  component is updated with a new build or release, a new SBOM must be created"; NIST SP 800-218
  v1.1 PS.3.2).
- A release meant for others to install is signed, and its notes say how to verify the signature
  (OpenSSF Best Practices `signed_releases`; NIST SP 800-218 v1.1 PS.2.1, Example 2).
- Each release's artifacts, integrity data, provenance and bill of materials are archived for as
  long as anyone may run the release, and are never deleted (NIST SP 800-218 v1.1 PS.3.1: "Securely
  archive the necessary files and supporting data ... for each software release").

### 12.4 Release notes

- Each release has notes that summarise, for a user, what changed and the impact of upgrading; they
  are not the raw output of the version-control log (OpenSSF Best Practices `release_notes`). They
  are the release's software version description (NPR 7150.2D §4.4.7, SWE-063).
- The notes name every publicly known vulnerability the release fixes, by its identifier (OpenSSF
  Best Practices `release_notes_vulns`).
- A major release's notes give the upgrade steps for each incompatible change (OpenSSF Best
  Practices `maintenance_or_update`).

### 12.5 After release

- Only a product's latest release is maintained; a fix ships as a new release. The repository's
  tailoring may name another release line it maintains (OpenSSF Best Practices
  `maintenance_or_update`: maintain older versions "or provide an upgrade path"; maintaining the
  latest only is organization policy).
- Only a released version is deployed to a device or service in operational use (organization
  policy).

## 13. Security

The organization's secure development practice is drawn from NIST SP 800-218 v1.1, the Secure
Software Development Framework (SSDF), cited as a benchmark ([section
17.2](#172-cited-as-benchmarks)).

### 13.1 Secure development practice

- **Security requirements.** The security properties a product must have are written as
  requirements, like any other (NIST SP 800-218 v1.1 PO.1.2; [section 5](#5-requirements)).
- **Threat model.** A product that accepts input from outside its own process, holds a credential,
  or runs with privilege has a threat model: its assets, its trust boundaries, the threats to each,
  the control that covers each threat, and what is not covered. It is kept in the architecture
  description beside the trust boundaries it marks ([section
  6.2](#62-what-an-architecture-description-contains)), or in the README of a repository with one
  component, and is updated by any change that moves a trust boundary (NIST SP 800-218 v1.1 PW.1.1,
  PW.1.2; NPR 7150.2D §3.11.3, SWE-154; OpenSSF Best Practices `assurance_case`).
- **Secure defaults.** The configuration a product ships with is its secure one. It has no default
  credential, and a less secure option takes an explicit choice by the operator (NIST SP 800-218
  v1.1 PW.9.1; CISA Secure by Design pledge, *Default passwords*).
- **Untrusted input.** Input is validated at the boundary ([section
  6.3](#63-interfaces-and-their-contracts)); output is encoded for the context it is written into; a
  query or command is built with parameters, never by joining an untrusted string into it (OWASP
  ASVS 5.0.0 V1, V2.2; CWE-78, CWE-89).
- **Personal data.** A product that collects or keeps data about a person has requirements that
  state what it collects, why, where it is kept and when it is deleted (OWASP ASVS 5.0.0 V14.1.1 and
  V14.1.2: sensitive data identified, classified, and given documented protection requirements,
  retention among them; V14.2.7: unnecessary data deleted on a defined schedule). It collects
  nothing those requirements do not need (organization policy).
- **Cryptography.** Only published, reviewed algorithms and protocols are used, through the
  platform's or a maintained library's implementation; none is written here (OpenSSF Best
  Practices `crypto_published`, `crypto_call`; OWASP ASVS 5.0.0 V11).
- **Memory safety.** New code that handles untrusted input is written in a memory-safe language. New
  C and C++ is kept to code whose inputs are trusted, such as simulation and flight-style models; C
  and C++ a repository holds is not rewritten for this rule (CISA and NSA, *Memory Safe Languages:
  Reducing Vulnerabilities in Modern Software Development*, 2025).
- **Hardened builds.** C and C++ that ships to a device or handles untrusted input is built with
  the hardening options of the OpenSSF *Compiler Options Hardening Guide for C and C++*; code
  exempted says why in the tailoring (NIST SP 800-218 v1.1 PW.6.2).
- **Network-facing products.** A product reachable over a network is checked against OWASP ASVS
  5.0.0 Level 1; the chapters that do not apply are named in the tailoring with the reason (OWASP
  ASVS 5.0.0).
- **The build platform is attack surface.** Each CI job's token holds only the permissions that
  job uses; every third-party action is pinned to a full commit SHA; no value an outsider controls
  (a branch name, a title, a file name) is expanded into a shell; no job runs code from an
  outside contribution with access to a secret (GitHub Docs, *Secure use reference* for Actions;
  OpenSSF Scorecard checks Token-Permissions, Pinned-Dependencies, Dangerous-Workflow).
- **Accounts.** Every account with write access to an organization repository uses multi-factor
  authentication (OpenSSF *Concise Guide for Developing More Secure Software*, item 1: "Ensure all
  privileged developers use multi-factor authentication (MFA) tokens"; NIST SP 800-218 v1.1 PO.5.2,
  Example 5). The repository protections are [section
  11.3](#113-levels-of-control-and-change-authority)'s.
- **Fuzzing.** Code that parses input from outside its trust boundary is fuzz tested (NIST SP
  800-218 v1.1 PW.8; OpenSSF Best Practices `dynamic_analysis`; OpenSSF Scorecard Fuzzing); how is
  [section 8.5](#85-test-design-techniques-normal-and-robustness-cases)'s.

### 13.2 Dependencies and supply chain

- **Admitting a dependency.** A new direct dependency is admitted only after it has been checked
  for: active maintenance, significant use by others, the exact name (not a look-alike), a license
  compatible with the repository's, known unfixed vulnerabilities, and its project's security
  practices. The pull request that adds it records the check (OpenSSF *Concise Guide for
  Evaluating Open Source Software*; NIST SP 800-218 v1.1 PW.4.1, PW.4.4).
- **Immutable references.** Every external input to a build (a dependency, a toolchain, an action, a
  base image) is pinned by an immutable reference, a content hash, full commit SHA or digest, that
  the installer verifies; a moving tag or a version range is not a pin. Which versions are held and
  how they change is [section 11](#11-configuration-management)'s (NIST SP 800-218 v1.1 PW.4.4;
  OpenSSF Scorecard Pinned-Dependencies).
- **Nothing outside the lock.** A build installs only what its lock pins; a step that fetches
  something the lock does not name is not added (organization policy).
- **Release age.** A new release of a third-party dependency is adopted only after it has been
  public for three days, except a release that fixes a known vulnerability in the version in use,
  which is adopted at once. The value is the same in every repository (OpenSSF *Concise Guide for
  Developing More Secure Software*, item 8: "Apply a cooldown delay (typically ~3 days)").
- **Vulnerability monitoring.** Every dependency, vendored copy included, is checked against
  published vulnerabilities on every change and, on the default branch, on a schedule, because an
  advisory can appear with no change to the code (NIST SP 800-218 v1.1 RV.1.1; OpenSSF Best
  Practices `dependency_monitoring`). A shipped image is checked through its software bill of
  materials ([section 12.3](#123-making-a-release)).
- **A vulnerable dependency.** It is updated to a fixed release. Where the product is not affected,
  the repository records an exploitability statement: the vulnerability, the status
  `not_affected`, and its justification or impact statement (CISA, *Minimum Requirements for
  Vulnerability Exploitability eXchange (VEX)*, 2023). A vulnerability of medium or higher
  severity that affects the product is fixed within 60 days of becoming public, and a critical one
  as fast as possible (OpenSSF Best Practices `vulnerabilities_fixed_60_days`,
  `vulnerabilities_critical_fixed`).
- **Vendored code.** Code copied into a repository records its origin and version, so it is
  monitored like a dependency (NIST SP 800-218 v1.1 PS.3.2; NASA-HDBK-2203 topic 5.08 §1 item 25,
  approach for open source components).
- **Build integrity.** How a published artifact is built, and its provenance, bill of materials and
  signature, are [section 12.3](#123-making-a-release)'s.

### 13.3 Secrets and identifiers

- A secret (a password, token, API key, private key or other credential) is never written into a
  tracked file, a commit, a test fixture, an issue, a log or a built artifact (CWE-798; OWASP
  ASVS 5.0.0 V13.3.1, for source code and build artifacts; OWASP *Secrets Management Cheat Sheet*
  §8.3, for logs; the rest is organization policy).
- Every repository is public. No tracked file, whether a document, a test fixture or a comment,
  holds an identifier of a real device, network or site: an address, hostname, SSID, MAC, serial
  number, machine-id, or key material or its hash. Real values stay in files version control
  ignores, and a test that needs an address uses one reserved for documentation (RFC 5737: blocks
  "reserved for use in examples in specifications and other documents"; organization policy).
- A secret reaches a product at run time from its environment (the deployment's secret store, the
  CI platform's encrypted secrets); it is never built into an image or a configuration file (OWASP
  *Secrets Management Cheat Sheet*; OWASP ASVS 5.0.0 V13.3).
- Every change is scanned for secrets before it merges, and before it is pushed where the author's
  environment allows (OpenSSF Best Practices `no_leaked_credentials`; OWASP *Secrets Management
  Cheat Sheet* §8.1).
- A secret that reached a commit, a push, a log or an artifact is compromised. It is revoked and
  replaced first (OWASP *Secrets Management Cheat Sheet* §9.2); removing it from history does not
  remedy it, because a public copy may exist (GitHub Docs, *Removing sensitive data from a
  repository*: "first revoke or rotate the secret").
- Each credential grants the least scope its user needs, for the shortest life the system supports.
  CI reaches an outside service by short-lived federated credentials where the service offers them,
  not a stored long-lived secret (GitHub Docs, *Secure use reference* for Actions, OpenID Connect).
- A test uses a value that is plainly not a real secret (organization policy).

### 13.4 Vulnerability reporting and handling

- **One disclosure policy.** The organization publishes one security policy that applies to every
  repository: how to report a vulnerability privately, what a report should contain, how soon it is
  acknowledged, and when it is disclosed. Every repository has private reporting turned on. A
  repository publishes no reporting process of its own; its threat model is where [section
  13.1](#131-secure-development-practice) puts it (ISO/IEC 29147:2018 §6 and §9, titles only;
  OpenSSF Best Practices `vulnerability_report_process`, `vulnerability_report_private`).
- **Response.** A report is acknowledged within two days (OpenSSF *Guide to implementing a
  coordinated vulnerability disclosure process for open source projects*: "within 1-2 days"), well
  inside the 14-day ceiling of OpenSSF Best Practices `vulnerability_report_response`.
- **Handling.** A report runs through the handling phases: it is received; verified by reproducing
  it and rating its severity by CVSS v4.0; a fix is developed in private; the fix is released; and
  after release the cause is analysed (ISO/IEC 30111:2019 §7.1.3 to §7.1.7, titles only; FIRST CVSS
  v4.0; NIST SP 800-218 v1.1 RV.2.1, RV.2.2). The fix is handled as a defect under [section
  8.8](#88-regression-confirmation-and-defects): a reproducing test first, then the class searched
  for.
- **Disclosure.** The advisory is published when the fix is released, or 90 days after the report,
  whichever is first, unless the reporter agrees otherwise. It names the affected and fixed
  versions, the severity, the weakness (CWE) and a CVE identifier, and credits the reporter if they
  wish (ISO/IEC 29147:2018 §7.3 and §7.4, titles only; CISA Secure by Design pledge, *CVEs*;
  OpenSSF *Guide to implementing a coordinated vulnerability disclosure process*: "90 days is the
  longest embargo period entertained by various groups as a default").

## 14. Documentation

### 14.1 The document set

Each repository holds the documents its products need, at the depth their reach needs
(NASA/SP-2016-6105 Rev 2 §1.2: "depth of documentation" varied with "type, size, and complexity";
NASA-HDBK-2203 topic 5.08 §3.18, §3.22). Every document is written by a contributor, reviewed
([section 10](#10-reviews)), and reaches the default branch with the owner's approval ([section
2.2](#22-the-owners-decision-authority)).

- **README**, in every repository: what the repository is, and how to set up, build, test and run
  it (OpenSSF Best Practices `documentation_basics`).
- **Public API**, for every released product: what consumers may rely on ([section
  12.2](#122-version-numbers); OpenSSF Best Practices `documentation_interface`).
- **Architecture description**: as [section 6.1](#61-when-an-architecture-description-is-needed)
  requires.
- **Requirements and verification items**: as [section
  5.1](#51-when-a-repository-keeps-a-requirements-tree) requires.
- **Decision records**: where a decision earns one ([section 6.5](#65-decision-records)).
- **`docs/development-plan.md`**, in every repository: its tailoring of this plan ([section
  16](#16-tailoring-by-a-repository)).
- **License**, in every repository, in a standard location at its root (OpenSSF Best Practices
  `license_location`; NASA-HDBK-2203 topic 5.08 §3.13).
- **Release notes**, for every release ([section 12.4](#124-release-notes)).
- A repository carries no security policy and no contributing guide of its own: no file named
  `CONTRIBUTING`, with any extension and in any letter case, at its root or in `docs/` or
  `.github/`. The organization's one security policy ([section
  13.4](#134-vulnerability-reporting-and-handling)) and its one contributing guide,
  [`CONTRIBUTING.md`](CONTRIBUTING.md), apply to every repository (GitHub Docs, *Creating a default
  community health file*: the default file is used "for any repository owned by the account ... that
  does not have its own file of that type"; organization policy).

### 14.2 Rules

- A repository links to the organization's documents and does not restate them ([section
  1.3](#13-the-documents-and-their-precedence); organization policy).
- Within a repository each fact is stated in one document; any other document that needs it links
  there (organization policy; ISO/IEC/IEEE 15289:2019 §5.1, a reference counts as inclusion).
- A change that alters a fact a document states updates that document in the same change. A
  document found to be stale is a defect, filed and fixed like any other (OpenSSF Best Practices
  `documentation_current`: "treat that as a defect, then track and fix as usual").
- A document's source is plain GitHub Flavored Markdown or YAML that reads correctly as source:
  no front matter, and no syntax that only a site generator understands (GitHub Flavored Markdown
  Spec 0.29-gfm; organization policy).
- An issue, a pull request or a requirement is cited by its number and its name together, never by a
  bare number; a decision record by its number and pinned revision ([section
  6.5](#65-decision-records)); a section by its heading, never by line number, with a link that
  resolves (organization policy).

## 15. Software quality assurance

### 15.1 What conformance means

- Work conforms when it meets the rules of this plan, of the implementing documents and of its
  repository's tailoring that apply at its reach. Conformance is shown by objective evidence that
  anyone can check again, not by a declaration (NASA-STD-8739.8B §3, definition of *Assess*: "Judge
  results against plans or work product requirements").
- No check enforces this plan as a whole. Each check holds the rules it names, and review holds the
  rest ([section 15.2](#152-evidence-for-each-change)).
- No separate quality-assurance record, form or sign-off is kept for a change; the evidence is the
  change's own record (organization policy; DO-178C §8.1, as the FAA's Differences Tool reads it:
  the SQA record "may just be a record stating the review has been accomplished").

### 15.2 Evidence for each change

- **Checks.** The results of every check on the change's final revision, held on its pull request.
  A rule that a check can decide is held by a check (NPR 7150.2D §3.11.7, SWE-185, and §4.4.4,
  SWE-135: tool results as verification evidence).
- **The map from checks to rules.** Each repository's tailoring lists each check it runs and what it
  holds, at the level of a plan section, an implementing document's requirement, or a named rule set
  or analyser configuration, never rule by rule, so a change's conformance can be read from its
  check results; a rule no check holds is held by review ([section
  16](#16-tailoring-by-a-repository); DO-178C §8.1, as the FAA's Differences Tool reads it: the SQA
  record "may consist of a matrix mapping the plans and standards" to the activities).
- **Review.** The independent review ([section 10](#10-reviews)) judges the change against the rules
  that apply at its reach, citing the clause behind each finding, and each finding's resolution is
  recorded on the pull request ([section 10.4](#104-findings-and-their-resolution)).
- **Approvals.** Each owner approval this plan requires before a step (a design, a need, a release,
  an act that cannot be undone, an accepted discrepancy or an escalated finding) is recorded by the
  owner on the issue or pull request it approves, before the step it allows; an approval given
  anywhere else is not evidence. The merge of a pull request records the owner's approval of the
  change it merges, and of no step taken before it (NASA-STD-8739.8B §3, definition of *Approve*;
  organization policy).
- **Independence.** A review's record names the inputs its reviewer was given, and a change's
  record names the contributor that wrote its code and the one that wrote its tests, so that the
  independence [section 2.4](#24-independence) requires can be read from the record (organization
  policy).
- **Rigor.** The reviewer checks that the change's reach was judged right and that the rigor of
  [section 3.3](#33-rigor-by-reach) was applied (organization policy).

### 15.3 Evidence that the checks can be trusted

- A check is trusted only after it has been seen to fail, and the record of that run is kept, as
  [section 8.10](#810-mocks-test-code-and-test-environments) states.
- A check that stops holding a rule it is mapped to is a defect in the check, filed and fixed like
  any other (NPR 7150.2D §3.1.4, SWE-024a).

### 15.4 Process audits

- The organization's practice is audited against this plan: the implementing documents, each
  repository's tailoring, checks and settings, and the working instructions contributors use
  (NASA-STD-8739.8B §3, definition of *Audit*: a "formal review to assess compliance with ...
  procedures, instructions"). An audit reads the practice as it is against the plan as written.
- An audit runs when this plan or an implementing document changes, when a repository is created,
  when a repository's tailoring changes, and at least once every two years (NASA-STD-8739.8B Table
  1, SWE-039, task 5: "Perform audits on software development processes and practices at least once
  every two years").
- It is performed by a contributor independent of the work audited ([section
  2.4](#24-independence)).
- Each audit is itself an issue in WisewareOrg/.github that names its trigger and scope, and is
  closed with the issues it filed linked from it. Each shortfall found is an issue in the
  repository it concerns; these issues are the audit's whole record (organization policy).
- The plan itself is checked, in each change to it, for consistency with the clauses it cites, and
  each implementing document changed with it is checked to trace to the rule it implements (DO-178C
  §8.1, as the FAA's Differences Tool reads it: "Software plans and standards are developed and
  reviewed for compliance with this document and for consistency").

### 15.5 Nonconformance and corrective action

- A nonconformance found in merged work is a defect: an issue in that repository, closed by its fix
  (NPR 7150.2D §3.1.4, SWE-024a).
- A rule that cannot be met is either met by changing the work, or departed from through the
  repository's tailoring ([section 16](#16-tailoring-by-a-repository)); it is never left unmet
  without a record (organization policy).
- A contributor who meets a nonconformance outside the work in hand files it as an issue rather than
  leaving it or fixing it inside unrelated work (organization policy).

## 16. Tailoring by a repository

- Each repository holds its tailoring of this plan in `docs/development-plan.md`, kept as short as
  its departures and additions allow (ISO/IEC/IEEE 15289:2019 §5.2b: a project's plans "document
  the tailoring"; ISO/IEC/IEEE 15288:2023 Annex A, *Tailoring process*, title only).
- The tailoring states, where the repository has them:
  - its products' safety-critical determination and class, each with its reason ([section
    3.1](#31-classification));
  - whether it keeps a requirements tree, and if not, which case of [section
    5.1](#51-when-a-repository-keeps-a-requirements-tree) applies;
  - for each product it releases, where its public API is declared; which products it does not
    release; any standing release authorization; and any release line other than the latest that it
    maintains (sections [12.1](#121-what-is-released), [12.2](#122-version-numbers),
    [12.3](#123-making-a-release), [12.5](#125-after-release));
  - any output generated from configuration items that it holds as a copy, and why ([section
    11.1](#111-configuration-items));
  - its languages and development environment; the code standard of any language that departs from
    [section 7.2](#72-code-standard-by-language), and why; the rules taken for flight-style code;
    the standard of a language [section 7.2](#72-code-standard-by-language) does not list, or that
    none is published; and the rules of each standard that review holds rather than an analyser
    (sections [7.1](#71-code-standards), [7.2](#72-code-standard-by-language));
  - each check it runs and what it holds, at the level [section 15.2](#152-evidence-for-each-change)
    sets;
  - its test levels, what runs at each, which run on every change and the cadence of the rest
    (sections [8.2](#82-test-levels), [8.8](#88-regression-confirmation-and-defects));
  - the structural coverage it measures, whether it selects modified condition/decision coverage
    for flight-style code, and where its toolchain cannot measure ([section 8.7](#87-coverage));
  - how its test and validation environments differ from the target and the intended environment
    (sections [8.10](#810-mocks-test-code-and-test-environments), [9.1](#91-validation-by-test));
  - the C and C++ code exempted from build hardening, and why ([section
    13.1](#131-secure-development-practice));
  - for a network-facing product, the OWASP ASVS chapters that do not apply, and why ([section
    13.1](#131-secure-development-practice));
  - any standing delegation of the owner's approval ([section
    2.2](#22-the-owners-decision-authority));
  - its own rules added to this plan;
  - each departure from a rule of this plan: the rule, the reason, and the risk accepted
    (NPR 7150.2D §2.2.5 note: "the rationale, a risk evaluation, and reference to all material that
    justifies supporting acceptance").
- A rule the tailoring does not mention applies as written. The tailoring records the facts this
  plan leaves to the repository, its additions and its departures, never a clause-by-clause
  compliance matrix (organization policy; [section 17.3](#173-not-adopted)).
- A repository departs from no rule that an implementing document gates in every repository
  (sections [11.3](#113-levels-of-control-and-change-authority), [11.4](#114-change-control) and
  [14.1](#141-the-document-set)); such a rule changes only by a change to this plan (organization
  policy).
- A departure is approved by the owner's merge of the change that records it (NASA-STD-8739.8B §3,
  definition of *Approve*), and is reflected in the repository's own documents that govern the
  affected work (NPR 7150.2D §3.1.12, SWE-121).
- When this plan changes, each repository's tailoring is read again against it ([section
  15.4](#154-process-audits); organization policy).

## 17. Standards adopted, cited and not adopted

### 17.1 Adopted

The plan adopts these clauses, each as far as the rules citing it say and no further:

- **NASA/SP-2016-6105 Rev 2**, *NASA Systems Engineering Handbook*:
  - §1.2, rigor scaled to the type, size and complexity of the work (sections
    [3.2](#32-reach-of-a-change), [10.1](#101-what-is-reviewed), [14.1](#141-the-document-set));
  - §2.1 and §2.3, the systems engineering engine and its iterative and recursive application
    ([section 4.1](#41-model));
  - §4.2 and Appendix C, technical requirements definition and the requirements checklist, with
    Appendix D for what a verification item states ([section 5](#5-requirements));
  - §5.3, product verification, tailored to test as the only method ([section
    8.1](#81-method-test-only));
  - §5.4, product validation, tailored to test as the only method ([section 9](#9-validation));
  - §6.2, requirements management ([section 5](#5-requirements));
  - §6.5, configuration management ([section 11](#11-configuration-management));
  - §6.8, decision analysis, as [section 6.5](#65-decision-records) applies it to decision records
    and [section 2.2](#22-the-owners-decision-authority) to the decisions put to the owner.
- **NASA-HDBK-2203 topic 5.08**, *SDP/SMP*, as the content model of this plan, scaled as its §4
  allows for small projects.

### 17.2 Cited as benchmarks

- Every other source in the References is cited as the benchmark for the rule that cites it: the
  rule as this plan words it binds, and the source is what work is checked against. No such source
  is adopted beyond the citing rule ([section 1.4](#14-how-a-citation-is-read)).
- **NPR 7150.2D** is cited as a benchmark, not adopted. Where a rule cites an SWE, the SWE's text
  is the public statement the work is checked against; none of the directive's apparatus applies
  ([section 17.3](#173-not-adopted)).
- **RTCA DO-178C** is cited for concepts only: requirements-based test selection, normal-range and
  robustness cases, requirements and structural coverage and the resolution of coverage gaps,
  verification independence, review criteria, and the quality-assurance record. Its coverage
  objectives by software level are a reference when a repository selects its coverage criteria
  ([section 8.7](#87-coverage)).

### 17.3 Not adopted

From NASA-HDBK-2203 topic 5.08's content:

- §3.3, the requirements mapping and compliance matrix: replaced by the departures in each
  repository's tailoring ([section 16](#16-tailoring-by-a-repository)).
- §3.5, work breakdown, budgets, staffing, software size and schedules, and §3.14, scheduling,
  earned value and cost reporting: one owner and no budget; work is tracked as issues and milestones
  ([section 4.3](#43-milestones-and-tracking)).
- §3.6, management of quality characteristics as a separate process: each quality a product needs is
  a requirement with its measurable criterion ([section 5.3](#53-what-is-and-is-not-a-requirement)),
  verified by test ([section 8](#8-verification)); no quality is tracked outside the requirements.
- §3.8, subcontractor management, and §3.9, project involvement in work done elsewhere: no work is
  contracted out. Third-party components are sections [7](#7-implementation) and
  [13.2](#132-dependencies-and-supply-chain).
- §3.10, user involvement: the owner is the user; needs arrive as issues ([section
  5](#5-requirements)).
- §3.11, risk management as a separate process with a risk register: risk is decided where it
  arises, in a decision record's accepted costs and reopening condition, in a tailoring departure's
  accepted risk, in the reach of a change, and in vulnerability handling ([section
  13.4](#134-vulnerability-reporting-and-handling)).
- §3.15, training and training records: a contributor is given the governing documents, and
  competence is shown by work that passes its checks and review.
- §3.21, a measurement programme: checks report what they measure ([section 8](#8-verification)); no
  metrics are collected for their own sake.

From NASA/SP-2016-6105 Rev 2: the project life-cycle phases, key decision points and their milestone
reviews (§3, §6.7); technical planning beyond this plan (§6.1); interface management (§6.3), whose
subject [section 6.3](#63-interfaces-and-their-contracts) holds by contracts rather than interface
control documents; technical risk management (§6.4); technical data management beyond sections
[11](#11-configuration-management) and [14](#14-documentation) (§6.6); product transition beyond
[section 12](#12-release-and-versioning) (§5.5); and, from §5.3 and §5.4, verification and
validation by analysis, inspection or demonstration ([section 8.1](#81-method-test-only)). Nothing
else in the handbook is adopted.

From the other cited sources:

- NPR 7150.2D as a directive: software classes as a selector of requirements and the Appendix C
  applicability matrix, technical-authority approval of tailoring and classification, the
  requirements mapping matrix (§3.1.13, SWE-125), independent verification and validation
  (§3.6.2, SWE-141), the software safety requirements (§3.7.2, SWE-023), which no product in scope
  needs, and review measurements (§5.3.4, SWE-089).
- NASA-STD-8739.8B: an independent software assurance organization and a separate software
  assurance plan. Only its definitions, its safety-critical criteria (§4.2) and its audit interval
  ([section 15.4](#154-process-audits)) are used.
- RTCA DO-178C: software levels, the objectives tables as requirements, the plan for software
  aspects of certification, certification liaison and tool qualification. RTCA DO-330's tool
  qualification process is not adopted; [section 8.10](#810-mocks-test-code-and-test-environments)
  keeps only the principle that a tool trusted in place of a verification needs the assurance that
  verification would have given.
- ISO/IEC/IEEE 29119-3: its documents are not produced; a test case is carried in test code
  ([section 8.4](#84-test-cases)).
- IEEE 730-2014, *Software Quality Assurance Processes*: [section
  15](#15-software-quality-assurance) rests on NASA-STD-8739.8B and on DO-178C §8.1 as the FAA reads
  it, which are public and read; IEEE 730 is paywalled and was not read, and [section
  1.4](#14-how-a-citation-is-read) prefers the public source.
- IEEE 828-2012, *Configuration Management in Systems and Software Engineering*: [section
  11](#11-configuration-management) rests on NPR 7150.2D SWE-079 to SWE-085 and NASA/SP-2016-6105
  Rev 2 §6.5, which are public and read; IEEE 828 is paywalled and was not read.
- IEEE 1012-2016, *System, Software, and Hardware Verification and Validation*: paywalled and not
  read. Verification and validation ([sections 8](#8-verification) and [9](#9-validation)) rest on
  NASA/SP-2016-6105 Rev 2 §5.3 and §5.4, and independence ([section 2.4](#24-independence)) on
  NASA-STD-8739.8B's public definition, of which only technical independence is taken; the
  managerial and financial independence that definition also names cannot exist in an organization
  with one owner.
- INCOSE *Guide to Writing Requirements* v4: sold, and its publisher's site refused automated reads,
  so no rule of it could be read. The requirement-writing rules of [section
  5.4](#54-characteristics-of-an-item) rest on NASA/SP-2016-6105 Rev 2 Appendix C, which is public
  and read.
- EARS, the Easy Approach to Requirements Syntax (A. Mavin): its patterns are not required. A
  requirement that meets [section 5.4](#54-characteristics-of-an-item) may be written in an EARS
  pattern or in plain prose.
- OpenSSF Best Practices and SLSA: no badge or level is claimed. The criteria that need more than
  one person (`bus_factor`, two unassociated significant contributors) and continuity of access if
  the owner is unavailable (`access_continuity`) are not adopted: the organization has one owner.

## References

Each entry gives the source, the edition cited, its URL, and how far it was read, at the levels
[section 1.4](#14-how-a-citation-is-read) defines: **text**, **titles only**, **secondary** or **not
read**. A URL too long for one line stands alone on its line.

### NASA

- NASA, *NASA Systems Engineering Handbook*, NASA/SP-2016-6105 Rev 2 (2016). Text.
  <https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf>
- NASA, *NASA Software Engineering Handbook*, NASA-HDBK-2203, topic 5.08 *SDP-SMP - Software
  Development - Management Plan* (web edition SWEHBVD). Text of §1 (items 9.1 to 9.4, 10.1 to
  10.4, 21, 22 and 25), §2, §3 and §4.
  <https://swehb.nasa.gov/display/SWEHBVD/5.08+-+SDP-SMP+-+Software+Development+-+Management+Plan>
- NASA, *NASA Software Engineering Requirements*, NPR 7150.2D (effective 2022-03-08, expires
  2027-03-08). Text of each SWE cited and of §2.2, Appendix C and Appendix D.
  <https://nodis3.gsfc.nasa.gov/displayDir.cfm?Internal_ID=N_PR_7150_002D_&page_name=main>
- NASA, *Software Assurance and Software Safety Standard*, NASA-STD-8739.8B (approved
  2022-09-08; the copy served carries a draft banner). Text of §1.3, §3 definitions, §4.2 and
  Table 1, SWE-039.
  <https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/NASA-STD-87398-Revision-B_0.pdf>

### Aviation

- RTCA, *Software Considerations in Airborne Systems and Equipment Certification*, DO-178C (2011).
  Secondary: cited through the two FAA documents below, for what they state of each clause.
- FAA, *DO-178B/DO-178C Differences Tool*, Rev 010 (2014-03-15). Text: the FAA's reading of §5.5,
  §6.2, §6.4.1, §6.4.2 Note, §6.4.4.1 items c and d, §6.4.4.3, §6.5, §8.1 and §11.21; titles
  only: §3.3, §6.3, §6.3.3, §6.4.2.1, §6.4.2.2, §6.4.4.2, §6.4.5, §11.8, §12.2 and §12.2.1.
  <https://www.faa.gov/sites/faa.gov/files/aircraft/air_cert/design_approvals/air_software/differences_tool.pdf>
- FAA, *Explicate '78: Assurance Case Applicability to Digital Systems*, DOT/FAA/TC-17/67 (2018).
  Text: DO-178C objective wording of §6.3.1 items a, b, d, e, f and g, §6.3.2 item g, §6.3.4
  item a, and the structural coverage each software level requires.
  <https://www.faa.gov/sites/faa.gov/files/aircraft/air_cert/design_approvals/air_software/TC-17-67.pdf>
- RTCA, *Software Tool Qualification Considerations*, DO-330 (2011-12-13). Titles only: title
  and date, from FAA Advisory Circular 20-115D.
  <https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_20-115D.pdf>
- 14 CFR 21.93, *Classification of changes in type design*. Text of paragraph (a).
  <https://www.ecfr.gov/current/title-14/chapter-I/subchapter-C/part-21/subpart-D/section-21.93>

### ECSS and ISO

- ECSS, *Space engineering: Software*, ECSS-E-ST-40C Rev.1 (30 April 2025). Text of §5.3.2.1.
  <https://ecss.nl/wp-content/uploads/2025/05/ECSS-E-ST-40C-Rev.1(30April2025).docx>
- ISO/IEC/IEEE 12207:2017, *Software life cycle processes*. Text of §1.4 (publisher preview).
  <https://cdn.standards.iteh.ai/samples/63712/0bc6d9107eeb46d88dbc7b628b12cf4b/ISO-IEC-IEEE-12207-2017.pdf>
- ISO/IEC/IEEE 15288:2023, *System life cycle processes*. Titles only.
  <https://cdn.standards.iteh.ai/samples/81702/5bd543dddf94457488c8cd8871897567/ISO-IEC-IEEE-15288-2023.pdf>
- ISO/IEC/IEEE 15289:2019, *Content of life-cycle information items*. Text of §5.1 and §5.2b
  (publisher preview).
  <https://cdn.standards.iteh.ai/samples/74909/24359dd8f7184f7dbec19eed52a9e9ad/ISO-IEC-IEEE-15289-2019.pdf>
- ISO/IEC/IEEE 29148:2018, *Requirements engineering*. Text of §3.1.7, §3.1.19, §3.1.23, §3.1.25
  and §3.1.26 (publisher preview); titles only for §5.2.5, §5.2.6, §6.3, §6.4, §6.5.2 and §6.6.2.
  <https://cdn.standards.iteh.ai/samples/72089/62bb2ea1ef8b4f33a80d984f826267c1/ISO-IEC-IEEE-29148-2018.pdf>
- ISO/IEC/IEEE 42010:2022, *Architecture description*. Titles only.
  <https://cdn.standards.iteh.ai/samples/74393/fc7b7f103d8446a4b87a3261e31370d3/ISO-IEC-IEEE-42010-2022.pdf>
- ISO/IEC/IEEE 29119-1:2022, *Software testing, Part 1: General concepts*. Titles only.
  <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29119-1%7Bed2.0%7Den.pdf>
- ISO/IEC/IEEE 29119-2:2021, *Software testing, Part 2: Test processes*. Titles only.
  <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29119-2%7Bed2.0%7Den.pdf>
- ISO/IEC/IEEE 29119-3:2021, *Software testing, Part 3: Test documentation*. Titles only.
  <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29119-3%7Bed2.0%7Den.pdf>
- ISO/IEC/IEEE 29119-4:2021, *Software testing, Part 4: Test techniques*. Text of the
  Introduction's definition of a test case; titles only for clause 5.
  <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiecieee29119-4%7Bed2.0%7Den.pdf>
- ISO/IEC 20246:2017, *Work product reviews*. Titles only.
  <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec20246%7Bed1.0%7Den.pdf>
- ISO/IEC 29147:2018, *Vulnerability disclosure*. Titles only.
  <https://www.din.de/de/mitwirken/normenausschuesse/nia/veroeffentlichungen/wdc-beuth:din21:298015850/toc-3016381/download>
- ISO/IEC 30111:2019, *Vulnerability handling processes*. Titles only.
  <https://www.din.de/de/mitwirken/normenausschuesse/nia/veroeffentlichungen/wdc-beuth:din21:314834003/toc-3116645/download>

### NIST, CISA and NTIA

- NIST SP 800-218, *Secure Software Development Framework (SSDF)*, Version 1.1 (February 2022).
  Text. <https://doi.org/10.6028/NIST.SP.800-218>
- NIST SP 800-160 Vol. 1 Rev. 1, *Engineering Trustworthy Secure Systems* (November 2022). Text
  of Appendix E. <https://csrc.nist.gov/pubs/sp/800/160/v1/r1/final>
- NTIA, *The Minimum Elements for a Software Bill of Materials (SBOM)* (12 July 2021). Text of
  the Executive Summary and §IV.
  <https://www.ntia.doc.gov/files/ntia/publications/sbom_minimum_elements_report.pdf>
- CISA, *Minimum Requirements for Vulnerability Exploitability eXchange (VEX)* (April 2023). Text.
  <https://www.cisa.gov/sites/default/files/2023-04/minimum-requirements-for-vex-508c.pdf>
- CISA, *Secure by Design Pledge*. Text of the goals cited.
  <https://www.cisa.gov/securebydesign/pledge>
- CISA and NSA, *Memory Safe Languages: Reducing Vulnerabilities in Modern Software Development*
  (24 June 2025). Secondary: the publisher's landing page; cited for its recommendation, not a
  clause.
  <https://www.cisa.gov/resources-tools/resources/memory-safe-languages-reducing-vulnerabilities-modern-software-development>

### OpenSSF and SLSA

- OpenSSF, *Best Practices Badge criteria* (passing, silver and gold). Text of each criterion
  cited. <https://www.bestpractices.dev/en/criteria>
- OpenSSF, *Scorecard checks*. Text. <https://github.com/ossf/scorecard/blob/main/docs/checks.md>
- OpenSSF, *Concise Guide for Evaluating Open Source Software* (2025-03-28). Text.
  <https://best.openssf.org/Concise-Guide-for-Evaluating-Open-Source-Software>
- OpenSSF, *Concise Guide for Developing More Secure Software* (2023-06-14). Text of items 1
  and 8.
  <https://best.openssf.org/Concise-Guide-for-Developing-More-Secure-Software>
- OpenSSF, *Compiler Options Hardening Guide for C and C++* (2026-08-20). Text.
  <https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html>
- OpenSSF, *Secure Coding One Stop Shop for Python*. Text.
  <https://github.com/ossf/python-secure-coding-guide>
- OpenSSF, *Guide to implementing a coordinated vulnerability disclosure process for open source
  projects*. Text. <https://github.com/ossf/oss-vulnerability-guide>
- SLSA, *Specification* v1.2 (Approved): Source track requirements and Build track. Text.
  <https://slsa.dev/spec/v1.2/source-requirements>,
  <https://slsa.dev/spec/v1.2/build-track-basics>

### Vulnerabilities and application security

- OWASP, *Application Security Verification Standard* 5.0.0 (2025-05-30). Text.
  <https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/en>
- OWASP, *Secrets Management Cheat Sheet*. Text.
  <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
- MITRE, *Common Weakness Enumeration*: CWE-20, CWE-78, CWE-89, CWE-390, CWE-755, CWE-798, and the
  CWE Top 25 (2026 edition). Text. <https://cwe.mitre.org/data/definitions/20.html> (same path for
  each number); <https://cwe.mitre.org/top25/index.html>
- FIRST, *Common Vulnerability Scoring System v4.0 Specification* (2023-11-01; document revision
  1.2, 2024-06-18). Text. <https://www.first.org/cvss/v4.0/specification-document>

### Specifications

- *Semantic Versioning 2.0.0*. Text. <https://semver.org/spec/v2.0.0.html>
- *Conventional Commits 1.0.0*. Text. <https://www.conventionalcommits.org/en/v1.0.0/>
- *OpenAPI Specification* (3.2.1 read). Text. <https://spec.openapis.org/oas/latest.html>
- *AsyncAPI Specification* (3.1.0 read). Text.
  <https://www.asyncapi.com/docs/reference/specification/latest>
- *JSON Schema*, draft 2020-12. Text. <https://json-schema.org/draft/2020-12>
- *Protocol Buffers Version 3 Language Specification*. Text.
  <https://protobuf.dev/reference/protobuf/proto3-spec/>
- RFC 5737, *IPv4 Address Blocks Reserved for Documentation* (2010). Text.
  <https://www.rfc-editor.org/rfc/rfc5737>
- RFC 9457, *Problem Details for HTTP APIs* (2023). Text. <https://www.rfc-editor.org/rfc/rfc9457>
- RFC 3339, *Date and Time on the Internet: Timestamps* (2002). Text.
  <https://www.rfc-editor.org/rfc/rfc3339>
- RFC 9413, *Maintaining Robust Protocols* (June 2023, Informational). Text.
  <https://www.rfc-editor.org/rfc/rfc9413>
- IEEE Std 1003.1-2024 (POSIX.1-2024), XBD §12.2 *Utility Syntax Guidelines*. Text.
  <https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html>
- *GitHub Flavored Markdown Spec*, Version 0.29-gfm (2019-04-06). Text.
  <https://github.github.com/gfm/>

### Code standards and platform guidance

- Google, *Go Style Guide* (Guide, Decisions, Best Practices), including *Formatting*. Text.
  <https://google.github.io/styleguide/go/>
- The Go Authors, *Effective Go*. Text. <https://go.dev/doc/effective_go>
- The Go Authors, *Command go*, "Generate Go files by processing source". Text.
  <https://pkg.go.dev/cmd/go>
- The Go Authors, *Security Best Practices for Go Developers*. Text.
  <https://go.dev/doc/security/best-practices>
- Google, *TypeScript Style Guide*. Text. <https://google.github.io/styleguide/tsguide.html>
- Microsoft, *TypeScript compiler option `strict`*. Text.
  <https://www.typescriptlang.org/tsconfig/#strict>
- PEP 8, *Style Guide for Python Code*. Text. <https://peps.python.org/pep-0008/>
- PEP 257, *Docstring Conventions*. Text. <https://peps.python.org/pep-0257/>
- PEP 484, *Type Hints*. Text. <https://peps.python.org/pep-0484/>
- Google, *Python Style Guide*, §3.8. Text.
  <https://google.github.io/styleguide/pyguide.html>
- B. Stroustrup and H. Sutter (eds.), *C++ Core Guidelines*. Text.
  <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines>
- SEI, *SEI CERT C Coding Standard* and *SEI CERT C++ Coding Standard* (2016 editions). Text.
  <https://cmu-sei.github.io/secure-coding-standards/>
- G. J. Holzmann, "The Power of 10: Rules for Developing Safety-Critical Code", *IEEE Computer*
  39(6), June 2006. Text of rule 10; journal details secondary.
  <https://spinroot.com/gerard/pdf/P10.pdf>
- JPL, *JPL Institutional Coding Standard for the C Programming Language*, JPL D-60411, Version
  1.0 (March 2009). Secondary.
  <https://everyspec.com/NASA/NASA-JPL/JPL-D-60411_VER-1_32832/>
- Lockheed Martin, *Joint Strike Fighter Air Vehicle C++ Coding Standards*, Doc. 2RDU00001 Rev C
  (December 2005). Text. <https://www.stroustrup.com/JSF-AV-rules.pdf>
- Google, *Shell Style Guide*. Text. <https://google.github.io/styleguide/shellguide.html>
- Yocto Project, *Recipe Style Guide*. Text.
  <https://docs.yoctoproject.org/contributor-guide/recipe-style-guide.html>
- Yocto Project, *Making Sure Your Layer is Compatible With Yocto Project*. Text.
  <https://docs.yoctoproject.org/dev-manual/layers.html#making-sure-your-layer-is-compatible-with-yocto-project>
- GitHub Docs, *Creating a default community health file*. Text.
  <https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file>
- GitHub Docs, *Removing sensitive data from a repository*. Text.
  <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository>
- GitHub Docs, *Secure use reference* (GitHub Actions). Text.
  <https://docs.github.com/en/actions/reference/security/secure-use>
- Docker Docs, *Building best practices*. Text.
  <https://docs.docker.com/build/building/best-practices/>

### Design and testing practice

- M. Nygard, *Documenting Architecture Decisions* (15 November 2011). Text.
  <https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
- S. Brown, *The C4 model for visualising software architecture*. Text. <https://c4model.com/>
- D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", *Communications
  of the ACM* 15(12), December 1972. Text.
  <https://wstomv.win.tue.nl/edu/2ip30/references/criteria_for_modularization.pdf>
- J. H. Saltzer and M. D. Schroeder, "The Protection of Information in Computer Systems",
  *Proceedings of the IEEE* 63(9), 1975, §I.A.3. Text.
  <https://web.mit.edu/Saltzer/www/publications/protection/Basic.html>
- K. Beck, rules of simple design, as M. Fowler records them in *BeckDesignRules*. Text.
  <https://martinfowler.com/bliki/BeckDesignRules.html>
- "You Aren't Gonna Need It", as M. Fowler records it in *Yagni*. Text.
  <https://martinfowler.com/bliki/Yagni.html>
- M. Fowler, *ContractTest* (12 January 2011). Text.
  <https://martinfowler.com/bliki/ContractTest.html>
- M. Fowler, *Refactoring* (2nd edition) catalog, *Remove Middle Man*. Titles only.
  <https://refactoring.com/catalog/removeMiddleMan.html>
- Google, *Engineering Practices*, "Small CLs". Text.
  <https://google.github.io/eng-practices/review/developer/small-cls.html>
- K. Beck, *Test-Driven Development: By Example* (Addison-Wesley, 2003), Preface. Text (publisher
  sample pages).
  <https://ptgmedia.pearsoncmg.com/images/9780321146533/samplepages/0321146530.pdf>
- G. Meszaros, *xUnit Test Patterns: Refactoring Test Code* (Addison-Wesley, 2007): "Test Double"
  (p. 522), "Four-Phase Test" (p. 358), "Erratic Test" (p. 228), "Fresh Fixture" (p. 311),
  "Assertion Message" (p. 370), "Parameterized Test" (p. 607), and "Principles of Test
  Automation", *Verify One Condition per Test*. Text, from the author's pattern site.
  <http://xunitpatterns.com/Test%20Double.html>

### Standards considered and not adopted

- IEEE 730-2014, *IEEE Standard for Software Quality Assurance Processes*. Not read.
  <https://doi.org/10.1109/IEEESTD.2014.6835311>
- IEEE 828-2012, *IEEE Standard for Configuration Management in Systems and Software
  Engineering*. Not read. <https://doi.org/10.1109/IEEESTD.2012.6170935>
- IEEE 1012-2016, *IEEE Standard for System, Software, and Hardware Verification and Validation*.
  Not read. <https://doi.org/10.1109/IEEESTD.2017.8055462>
- INCOSE, *Guide to Writing Requirements*, v4 (INCOSE-TP-2010-006-04). Not read.
  <https://www.incose.org/docs/default-source/working-groups/requirements-wg/guidetowritingrequirements/incose_rwg_gtwr_v4_summary_sheet.pdf>
- A. Mavin, *EARS: Easy Approach to Requirements Syntax*, official guide (first published 2009).
  Text. <https://alistairmavin.com/ears/>
