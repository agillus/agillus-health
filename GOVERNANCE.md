# Project Governance

## Overview

This document describes how Agillus Health is governed and how decisions are made. Our governance model is designed to be pragmatic, transparent, and scalable as the project grows.

## Current Stage

**Agillus Health is in MVP (Minimum Viable Product) stage.** Our governance reflects the needs of early-stage projects: **fast decision-making, clear accountability, and flexibility to evolve.**

As the project matures and community grows, we will refine this governance model collaboratively.

---

## Roles and Responsibilities

### Owner / Maintainer

**Weslley Fernando de Abreu Capelari** (`@weslleycapelari`)

**Responsibilities:**

- Final decision authority on project direction and priorities
- Code review and merge approval
- Release management and versioning
- Maintenance of project infrastructure (CI/CD, hosting, etc.)
- Enforcement of Code of Conduct and community standards
- Long-term vision and strategic decisions

**Time commitment:** As available (MVP stage, part-time)

### Contributors

Anyone who submits code, documentation, or other contributions.

**Responsibilities:**

- Follow the Code of Conduct and contribution guidelines
- Propose changes via Pull Requests
- Respond to code review feedback
- Write clear commit messages and PR descriptions
- Test changes before submitting

**How to become a contributor:**

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a Pull Request
5. Respond to feedback and iterate
6. Once approved, your changes are merged!

### Committers (Future)

As the project grows, we may add Committers who can approve and merge code without the Owner's review on certain areas.

**Future criteria for Committer status:**

- 10+ accepted Pull Requests demonstrating code quality
- 6+ months of consistent, respectful participation
- Deep knowledge of at least one major component (backend, frontend, database, etc.)
- Demonstrated ability to review code and mentor others
- Owner's explicit invitation and community consensus

**Committer privileges:**

- Merge Pull Requests in areas of responsibility
- Review and approve code changes
- Participate in architectural decisions
- Mentor new contributors

---

## Decision-Making Process

### Current Model (MVP Stage)

We use a **practical BDFL model** (Benevolent Dictator For Life):

- **Small, tactical decisions** → made directly by contributors and reviewed by Owner
- **Medium decisions** (feature prioritization, API design) → discussed in issues/PRs; Owner has final say
- **Large decisions** (major refactoring, breaking changes, new directions) → thorough discussion; Owner decides

**Rationale:** This keeps the MVP moving fast while remaining open to feedback.

### How Decisions Are Made

1. **Proposal** — issue, discussion, or PR describing the change
2. **Discussion** — community feedback and alternative approaches
3. **Decision** — Owner decides and documents the rationale
4. **Implementation** — code changes proceed
5. **Learning** — we reflect and adjust if needed

### Transparency

- All decisions are documented in Issues, Pull Requests, or Discussions
- Reasons for decisions are explained when requested
- No secret steering committee or off-channel decisions

---

## Contributing & Collaboration

### Contribution Workflow

1. **Find or create an issue** — identify what you want to work on
2. **Discuss first** (optional) — comment on the issue to discuss approach
3. **Fork and branch** — create a feature branch
4. **Make changes** — follow [CONTRIBUTING.md](.github/CONTRIBUTING.md)
5. **Submit PR** — reference the issue and describe your changes
6. **Respond to review** — incorporate feedback from the Owner
7. **Merged!** — your contribution is now part of the project

### Code Review Standards

- **All code** is reviewed before merge
- Reviews focus on:
  - Correctness and security
  - Alignment with project direction
  - Code quality and maintainability
  - Test coverage
  - Documentation
- Reviews are constructive and respectful (see [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md))

---

## Escalation & Conflict Resolution

### Disagreements on Technical Decisions

1. **Discuss openly** — share your perspective in the issue/PR
2. **Present alternatives** — propose solutions with trade-offs
3. **Owner decides** — after hearing all perspectives, Owner makes the call
4. **Move forward** — community respects the decision and moves on

### Code of Conduct Violations

See [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md) for how violations are handled.

### Disputes About Direction

If there's significant disagreement about project direction:

1. **Voice concerns** — share them publicly and substantively
2. **Allow time** — give the Owner time to consider
3. **Respect the decision** — Owner decides based on project vision
4. **Fork if needed** — open source allows forking; you can always create a derivative project

---

## Evolution of Governance

### As the Project Grows

If and when Agillus Health grows, we may evolve:

- **Add Committers** — invite trusted contributors to share decision authority
- **Governance Council** — a small group for major architectural decisions
- **Community voting** — for certain decisions (if community is large enough)
- **Formal governance charter** — more detailed processes as needed

**Guiding principles for evolution:**

- **Transparency** — keep decision-making open and explainable
- **Meritocracy** — leadership based on contribution and competence
- **Pragmatism** — balance speed with inclusivity
- **Respect** — honor the Code of Conduct and diverse perspectives

### How Governance Changes

Changes to this governance document require:

1. **Proposal** — Owner proposes and documents the change
2. **Discussion** — community provides feedback (Issues or Discussions)
3. **Decision** — Owner decides on the change
4. **Documentation** — this file is updated

---

## Communication & Meetings

### Communication Channels

- **Issues & PRs** — technical discussions, decisions, feedback
- **Discussions** — questions, ideas, general conversation
- **README & docs** — onboarding, architecture, getting started

All substantive discussions happen in these public channels for transparency.

### Synchronous Meetings

Currently, no regular sync meetings are planned. The MVP stage prioritizes asynchronous, written communication.

**Future:** As the team grows, we may add optional sync meetings (office hours, design reviews, etc.).

---

## Release Management

### Who Can Release?

Currently, the Owner releases new versions.

**Future:** As we add Committers, we may delegate release authority.

### Release Process

1. **Feature freeze** — code to release branch
2. **Testing** — manual and automated tests
3. **Version bump** — follow semantic versioning
4. **Changelog update** — document changes (see [CHANGELOG.md](CHANGELOG.md))
5. **Tag release** — git tag and GitHub release
6. **Deploy** — to production (if applicable)

### Versioning

We follow **Semantic Versioning** (semver):

- **MAJOR** — breaking changes
- **MINOR** — new features, backward compatible
- **PATCH** — bug fixes, backward compatible

Example: `v1.2.3`

---

## Intellectual Property & Licensing

### License

Agillus Health is licensed under the **MIT License** (see [LICENSE](../LICENSE)).

### Contributions

By submitting a Pull Request or issue, you agree that:

- Your contribution will be licensed under the MIT License
- You have the right to contribute the work
- You grant us the right to use and distribute your contribution

---

## Code of Conduct

All community members must adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).

Violations will be handled according to the enforcement procedures outlined there.

---

## Related Documents

- [README.md](README.md) — project overview and setup
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution guidelines
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community standards
- [SECURITY.md](SECURITY.md) — security policy
- [SUPPORT.md](SUPPORT.md) — how to get help
- [CHANGELOG.md](CHANGELOG.md) — version history

---

## Questions?

If you have questions about governance or how decisions are made:

📧 **Email:** `weslley.capelari@gmail.com`

Or open an issue for public discussion.

---

**Last Updated:** 2026-04-29

We believe in **transparent, pragmatic governance** that values speed, respect, and community. Thank you for being part of Agillus Health! 🚀
