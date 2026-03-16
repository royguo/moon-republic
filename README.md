# Moon Republic

Moon Republic is an open-source initiative to design and operate a digital country.

This repository is the very first iteration of the platform. At this stage, we are building a wiki-like collaboration system where anyone can discuss and propose updates for:

- Constitution
- Laws and rules
- Public governance processes
- Platform sustainability and revenue strategy
- Infrastructure and hosting decisions

## Vision

Build a self-evolving civic platform where ideas can be proposed, debated, ratified, versioned, and audited in public.

## First MR Scope

This first merge request establishes:

- Project structure and contribution standards
- Governance and decision-making process
- Documentation layout for constitution/laws/strategy
- Technical architecture draft for a cloud-hosted global platform
- Collaboration templates (issues, PRs, RFCs)

## Repository Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   └── workflows/
├── docs/
│   ├── constitution/
│   ├── laws/
│   ├── strategy/
│   ├── platform/
│   ├── decisions/
│   ├── rfc/
│   └── templates/
├── platform/
│   ├── api/
│   ├── web/
│   └── infra/
├── ARCHITECTURE.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── GOVERNANCE.md
├── ROADMAP.md
├── SECURITY.md
├── SELF_EVOLUTION.md
└── LICENSE
```

## Principles

- Open by default: discussions and proposals are public.
- Constitution first: governance changes are explicit and documented.
- Traceable decisions: every important change has a decision record.
- Iterative evolution: the system evolves through proposals and measurable outcomes.

## How To Contribute

1. Read `CONTRIBUTING.md` and `GOVERNANCE.md`.
2. Open an issue (feature, bug, or governance proposal).
3. For non-trivial changes, write an RFC using `docs/templates/rfc-template.md`.
4. Submit a pull request using the PR template.

## Platform Direction (Early Draft)

- Public web application for reading/discussing governance artifacts
- API service for proposals, comments, votes, and ratification workflows
- Cloud-hosted deployment with global DNS/domain (TBD)
- Identity, moderation, and auditability from the first production milestone

See `ARCHITECTURE.md` and `docs/platform/hosting.md`.

## License

This project is licensed under the MIT License. See `LICENSE`.