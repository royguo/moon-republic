# Platform Architecture (Draft v0)

This is an initial architecture proposal for a global, cloud-hosted
Moon Republic collaboration platform.

## Product Shape

- Wiki-like public knowledge base
- Structured proposal and discussion workflows
- Versioned constitutional and legal documents
- Public audit trail for decisions

## Logical Components

### Web App (`platform/web`)

- Public portal for reading docs and governance status
- Authenticated contributor interfaces for proposals and moderation

### API Service (`platform/api`)

- Proposal lifecycle APIs
- Discussion/comment APIs
- Voting/ratification workflow APIs
- Audit and notification APIs

### Data Layer

- Relational database for canonical entities
- Object storage for immutable artifacts and snapshots
- Search index for discoverability (future)

### Infrastructure (`platform/infra`)

- Containerized workloads
- Cloud deployment target (provider TBD)
- Global DNS/domain strategy (domain TBD)
- Observability and backups

## Security Baseline

- Role-based access control
- Immutable audit logging for governance events
- Secure default headers, rate limiting, and dependency scanning
- Incident response process tracked in repository

## Evolution Approach

- Start docs-first and workflow-first
- Implement thin vertical slices (proposal -> review -> decision -> publish)
- Record architecture decisions in `docs/decisions/`
