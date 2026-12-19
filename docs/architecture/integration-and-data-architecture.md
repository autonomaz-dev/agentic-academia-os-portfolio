# Integration & Data Architecture
Integrate SIS, LMS, ERP/finance, HR/faculty, CRIS/grants, repositories, library/scholarly databases, ELN/LIMS, HPC/research compute, identity, facilities, IP/transfer, funders and publication services.
Patterns: API queries, lifecycle events, governed batch exchange, secure file transfer, federated search and controlled data clean rooms.
Every integration contract specifies owner, authoritative domain, classification, purpose, schema, identity propagation, authorization, rate limits, retries/idempotency, lineage, retention, versioning, support and deprecation.
Preserve source identifiers and lineage; propagate authorization and purpose; separate retrieval from action permission; minimize sensitive copies; do not create shadow systems of record.