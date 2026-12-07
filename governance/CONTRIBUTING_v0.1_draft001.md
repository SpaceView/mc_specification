# Contributing to MC Protocol

**Version:** 0.1_draft001  

*Applies to:** MC Protocol specifications and official project repositories

Thank you for considering a contribution to MC Protocol. Contributions are welcome from individuals, companies, universities, research institutions, and other organizations.

MC Protocol is built on five principles:

1. Free and open access.
2. Recognition follows verifiable contribution.
3. Official contributions must be publicly inspectable.
4. Technical review is independent of contributor identity or commercial status.
5. Decisions and changes are recorded transparently.

This document explains how to propose, submit, review, and receive recognition for contributions.

## 1. What can be contributed

Contributions may include, but are not limited to:

- Protocol architecture, mechanisms, and technical designs.
- Specification text, corrections, clarifications, and extensions.
- Reference implementations, libraries, drivers, and adapters.
- Test tools, test cases, interoperability tests, and reproducible test reports.
- Security analysis, protocol review, bug reports, and technical investigations.
- Examples, implementation guides, and developer documentation.
- Translations, where the original authoritative text remains identifiable.

A contribution does not have to be code. A well-supported defect report or a technically significant review can be a meaningful contribution.

## 2. Public evidence is required

An item may be listed as an **official MC Protocol contribution** only when its relevant technical substance is publicly available and verifiable.

Acceptable public evidence may include:

- A merged Pull Request.
- A public specification change.
- A public design proposal accepted into the project.
- A public test suite or test report with sufficient method and results to evaluate it.
- A public issue or review discussion that led to an accepted technical change.

The following are not sufficient on their own:

- Private presentations or internal company documents.
- Unpublished source code.
- A statement that a company has completed work, without public evidence.
- Funding, sponsorship, investment, equipment, facilities, or marketing support.
- Job titles, company reputation, personal relationships, or honorary appointments.

Private work may have value to its owner. It is simply not recorded as an official public technical contribution until the relevant material is lawfully published and made available for review.

Do not publish confidential, proprietary, personal, export-controlled, or otherwise restricted information without the necessary authorization.

## 3. Ways to contribute

### 3.1 Report an issue

Use the repository's issue tracker to report a defect, ambiguity, compatibility concern, security concern, or proposed improvement.

A useful issue should include:

- The affected project and specification version.
- The relevant section, field, behavior, or source file.
- A clear description of the problem.
- Expected and observed behavior, where applicable.
- A minimal reproduction, test case, trace, or other evidence where possible.
- Any compatibility impact you can identify.

For security-sensitive reports, do not publish exploit details before coordinating a responsible disclosure process with the maintainers. Ask the repository maintainer for a private reporting channel.

### 3.2 Propose a specification change

For a substantial protocol change, open an issue or submit a design proposal before implementing it.

A proposal should describe:

1. The problem being addressed.
2. The proposed behavior or mechanism.
3. Alternatives considered, where relevant.
4. Effects on existing implementations.
5. Backward-compatibility implications.
6. Security, performance, and resource implications.
7. Test scenarios or examples.
8. The proposed versioning impact.

Do not assume that a merged implementation automatically changes the specification. Normative specification changes follow `SPECIFICATION-PROCESS.md`.

### 3.3 Submit code or documentation

Submit a Pull Request against the appropriate repository and branch.

A Pull Request should:

- Have a concise, descriptive title.
- Explain what changes and why.
- Reference related issues or design discussions.
- Keep unrelated changes separate where practical.
- Include tests or reproducible evidence for behavior changes.
- Update documentation where required.
- Identify compatibility or migration effects.
- Preserve existing attribution and notices.
- State whether the contribution is made on behalf of an employer or another organization, where applicable.

Do not include generated files, secrets, credentials, private keys, customer data, or third-party material unless their inclusion is necessary, authorized, and clearly documented.

## 4. Review and acceptance

Maintainers review contributions based on technical merit and project requirements, not on the contributor's employer, funding, status, or commercial relationship.

Review may consider:

- Correctness and clarity.
- Consistency with the project's purpose and existing specification.
- Interoperability and backward compatibility.
- Security and failure behavior.
- Implementability across realistic hardware and software environments.
- Test quality and reproducibility.
- Licensing and provenance.
- Documentation quality.

A contribution may be accepted, declined, or returned for revision. Reviewers should explain material objections in the public discussion whenever practical.

Acceptance into a source repository does not automatically mean acceptance as a normative protocol requirement. Specification changes must also pass the process in `SPECIFICATION-PROCESS.md`.

## 5. Attribution and contributor records

MC Protocol follows the principle: **who contributes, receives attribution for that contribution.**

Attribution must describe actual work. It is not a purchased status, honorary title, sponsorship benefit, or general endorsement.

The project may record:

- Contributor's preferred public name.
- Organization, if the contributor asks to be identified with one and the relationship is accurate.
- Contribution category.
- A concise description of the accepted work.
- Public links to the relevant evidence.
- The affected project and release.

Where practical, individual contributors should be named alongside an organization that supported or submitted the work. An organization may be credited for work it actually performed, but the project should not imply that every employee or the organization as a whole authored work performed by particular individuals.

A contributor may request a correction to their attribution. Maintainers should review the request against the public record.

Contributions that remain unpublished, cannot be verified, or are not accepted into an official project are not included in the official contributor list. The project may retain a public record of declined proposals where useful, but must not present them as accepted contributions.

## 6. Contribution licensing and provenance

Before submitting, ensure that:

- You created the contribution, or have authority to submit it.
- You have permission to submit it on behalf of your employer or organization, if applicable.
- You have identified relevant third-party material.
- You are not knowingly submitting confidential or restricted material.
- You understand the license applicable to the target repository.

Unless a repository states otherwise, accepted contributions are made available under that repository's declared license:

- Specification and documentation repository: CC BY 4.0, for material identified as covered by that license.
- Software implementation repositories: Apache License 2.0, for material identified as covered by that license.

The repository's license notice and any separate written agreement govern where applicable. Submitting a contribution does not transfer ownership of your pre-existing work to the project. It grants the permissions required by the applicable license for the submitted material.

If you cannot make the contribution under the repository's stated license, explain this before submitting. Do not add custom terms to a Pull Request without prior agreement.

### 6.1 Developer Certificate of Origin (DCO)

Where a repository enables DCO sign-off, sign each commit with:

```text
git commit -s
```

The sign-off records that you certify the Developer Certificate of Origin for the contribution. It is a provenance statement, not a transfer of copyright ownership.

If a repository has not enabled automated DCO checks, maintainers may request a clear written confirmation of the same points before accepting a contribution.

## 7. Organization-sponsored contributions

An organization may submit work through an authorized representative.

The submission should identify:

- The organization, if it wishes to be publicly credited.
- The actual individual contributors, where known and appropriate.
- The scope of the organization's contribution.
- Confirmation that the submitter is authorized to publish the material under the repository license.
- Any relevant patent or third-party rights information.

An organization must not submit employee work without appropriate authorization. If rights are uncertain, the contribution should not be merged until the issue is resolved.

## 8. No contribution by publicity alone

The project does not recognize a company, institution, or individual as a technical contributor merely because it:

- Announces a partnership.
- Sponsors or funds the project.
- Uses an MC Protocol name or logo.
- Claims compatibility without published evidence.
- Mentions participation in marketing materials.
- Holds a private implementation that has not been released for public inspection.

Public technical evidence is the basis for official recognition.

## 9. Maintainer conduct

Maintainers and reviewers are expected to:

- Apply the same technical criteria to all contributors.
- Disclose relevant conflicts of interest.
- Avoid preferential treatment based on commercial relationships.
- Explain decisions respectfully.
- Preserve discussion and decision records.
- Correct inaccurate attribution.
- Protect confidential security reports until coordinated disclosure is appropriate.

## 10. Questions

For questions about a contribution, open an issue in the relevant repository. For a matter that cannot safely or appropriately be discussed publicly, contact the repository maintainer through the contact method published in that repository.

Thank you for helping build an open, verifiable, and independently usable protocol ecosystem.
