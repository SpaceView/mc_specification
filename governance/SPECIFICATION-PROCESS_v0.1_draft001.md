# MC Protocol Specification Process

**Version:** 0.1_draft001  


This document defines how MC Protocol specifications are proposed, reviewed, accepted, published, revised, and deprecated.

Its purpose is to keep protocol specifications technically reliable, publicly reviewable, versioned, and independent of any single implementation or commercial organization.

## 1. Scope

This process applies to normative specifications published in the official MC-Specifications repository, including specifications for:

- T-Modbus
- RT-Modbus
- MC-MESH
- MC-Rule-Engine
- CT-APP conversion series
- Future protocols and shared technical specifications formally admitted to the MC Protocol family

Each protocol may have its own maintainers and technical review participants. The common principles and publication requirements in this document apply across the family.

## 2. Specification states

A specification must clearly identify its maturity state.

### 2.1 Draft

A Draft is an early proposal. It may be incomplete, contain unresolved design questions, and change substantially.

A Draft is not a stable interoperability commitment.

### 2.2 Public Preview

A Public Preview is published for external implementation, testing, and technical feedback. It should be sufficiently complete to invite meaningful review, but may still change.

Implementers should identify the exact preview version they support.

### 2.3 Stable

A Stable specification has completed the required technical review and has an approved version number, publication record, and change history.

A Stable specification should define protocol behavior clearly enough that independent implementations can be developed and tested against it.

### 2.4 Deprecated or Superseded

A specification may be marked Deprecated when it is no longer recommended, or Superseded when a later specification replaces it.

The repository should preserve the historical text and explain the reason, replacement, and migration implications where known. A deprecated specification should not silently disappear.

## 3. Proposing a change

Anyone may propose a specification change, regardless of employer, membership, or commercial relationship.

A proposal should normally begin with a public Issue or design proposal. For a substantial change, the proposal should include:

1. The problem or use case.
2. The affected specification and version.
3. The proposed normative behavior.
4. Alternatives and trade-offs, where relevant.
5. Compatibility and migration impact.
6. Security and failure-mode considerations.
7. Resource, timing, and performance implications where relevant.
8. Examples, traces, state diagrams, or test cases where useful.
9. Known dependencies on other MC Protocol specifications.

A proposal should distinguish normative requirements from informative examples and implementation suggestions.

## 4. Public discussion

The proposal should be discussed in the relevant public repository.

Reviewers should focus on:

- Technical correctness.
- Internal consistency.
- Interoperability between independent implementations.
- Clarity and testability of normative language.
- Backward compatibility.
- Security and fault handling.
- Feasibility across relevant hardware and software classes.
- Whether the proposal solves a demonstrated problem without unnecessary complexity.

A proposal should not be accepted or rejected because of the submitter's identity, company, funding, or commercial influence.

The maintainer should summarize material objections and explain how they were resolved or why they remain open.

## 5. Normative and editorial changes

Changes should be classified so that readers can understand their impact.

### 5.1 Editorial change

Examples include spelling, formatting, broken links, and wording changes that do not alter protocol meaning.

Editorial changes may use a lightweight review, but must still be recorded.

### 5.2 Clarification

A clarification makes an existing requirement easier to understand without intentionally changing its meaning.

If a clarification could reasonably change an implementation's behavior, it must be treated as a normative change instead.

### 5.3 Normative change

A normative change alters required behavior, frame formats, state transitions, timing constraints, error handling, compatibility requirements, or another implementation-relevant rule.

Normative changes require technical review and an explicit acceptance decision.

### 5.4 Major architectural change

A major architectural change affects the protocol's fundamental model, compatibility assumptions, security model, or relationship with other specifications.

It should receive broader public review and a documented decision rationale. Where appropriate, it should be developed as a new major version rather than silently changing an existing stable specification.

## 6. Review and acceptance

At the founding stage, the specification maintainer is the final acceptance authority. The initial maintainer is the named founder, 谭孟曦（Mengxi Tan）.

The maintainer should consider the public technical discussion and available evidence before making a decision. The decision and its rationale should be recorded in the Issue, Pull Request, or decision record.

As the project grows, the authority should transition to the governance model defined in `GOVERNANCE.md`. The transition must be publicly announced and documented.

Acceptance criteria include:

- The proposed text is technically coherent.
- Normative terms are used consistently.
- Requirements are testable where practical.
- Interoperability and compatibility implications are understood.
- Examples do not contradict normative requirements.
- Open issues are either resolved or explicitly documented.
- The contribution can lawfully be published under the repository's license.
- Contributor attribution is accurate.

A proposal may be accepted, rejected, deferred, or returned for revision.

## 7. Decision records

Material decisions should be recorded in a durable public form.

A decision record should contain:

- Decision identifier or linked Issue/Pull Request.
- Date.
- Affected specification and version.
- Summary of the proposal.
- Options considered.
- Important technical arguments.
- Decision and rationale.
- Reviewers or decision authority.
- Known consequences and follow-up work.

A decision record is not a substitute for updating the specification itself.

## 8. Versioning

Each specification must state its version.

The project should use a consistent versioning scheme. Unless a protocol defines a more suitable scheme, use:

- **Major version:** incompatible normative change or a fundamental protocol revision.
- **Minor version:** backward-compatible addition or extension.
- **Patch version:** editorial correction or clarification that does not change normative behavior.

A patch release must not be used to disguise a change that can alter an implementation's behavior.

For early drafts, labels such as `0.1a`, `0.2-draft`, or `0.9-preview` may be used, provided the status is unambiguous.

Each release should include:

- The specification file.
- Version and date.
- Change log.
- Status.
- Applicable license.
- Author and contributor records.
- Relevant decision records.
- Compatibility or migration notes, where applicable.

## 9. Publication

A Stable release should not be published until:

1. The normative text has been reviewed.
2. Known critical ambiguities have been resolved or explicitly recorded.
3. The version and status are correct.
4. The change log is complete.
5. Attribution and license notices are present.
6. The publication commit or release tag is recorded.
7. Any required examples or conformance tests are identified.

The published release should be immutable as a historical record. Corrections should be issued through a new version, not by silently replacing the historical release.

## 10. Compatibility and conformance

Where practical, a protocol should define conformance requirements and testable behaviors.

A claim of compatibility should identify:

- Protocol name and version.
- Implemented features and optional capabilities.
- Known limitations.
- Test method or test suite, if available.
- Tested hardware/software environment, where relevant.

A product or implementation must not be described as officially certified by MC Protocol unless a formal certification program has been separately established and publicly documented.

The project may publish interoperability reports, but a test report must not be presented as broader certification than the evidence supports.

## 11. Relationship between specification and implementation

An implementation may reveal defects or missing details in a specification. Such findings should be submitted through the public specification process.

Implementation behavior does not automatically redefine the specification.

If an implementation intentionally diverges from the specification, the divergence should be documented. If the divergence is desirable for the protocol as a whole, a normative change proposal must be submitted.

The specification should remain implementation-independent and should not require a particular vendor, product, source tree, or hardware platform unless such a dependency is itself an explicit protocol requirement.

## 12. Emergency corrections

A serious security, interoperability, or correctness issue may require expedited review.

The maintainer may coordinate an accelerated correction, but should:

- Record why expedited handling was necessary.
- Involve appropriate reviewers where possible.
- Publish the correction and its rationale.
- Notify affected implementers where practical.
- Preserve the prior version and its history.

Emergency handling must not become a routine way to bypass public review.

## 13. Withdrawal and replacement

A proposal may be withdrawn by its submitter before acceptance.

A published specification may later be deprecated or superseded, but its historical record should remain accessible.

The project should explain:

- Why the specification is being deprecated or replaced.
- Whether implementations should migrate.
- Which version or alternative is recommended.
- Whether compatibility is maintained.

## 14. Review of this process

This process may itself be amended through a public proposal.

At the founding stage, amendments are approved by the initial specification maintainer and recorded publicly. After a protocol committee is established, amendments follow the governance and voting rules in `GOVERNANCE.md`.

The process must not be amended retroactively to erase valid historical contributions or to misrepresent earlier decisions.
