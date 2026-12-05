# Spike: Local Storage and Provenance

**Type:** Persistence and data-integrity feasibility experiment  
**Status:** Not started.

## Question

Which local persistence design supports transactional knowledge updates, provenance, version history, contradiction records, crash recovery, schema migration, backup/restore and ephemeral-memory separation for a single-user local system?

## Candidates

Start with SQLite and compare one alternative only if the workload or platform evidence justifies it. Do not choose a graph database by default.

## Required data fixture

- Entities, typed claims, relations and source records.
- Multiple versions of one claim.
- Supporting and contradicting evidence.
- Derived claim with premise references.
- Retraction event and dependent invalidation.
- Task-scoped memory records with expiry.
- Separately stored action/security audit record.

## Experiments

- Atomic multi-record updates.
- Concurrent reader/writer behavior.
- Crash/restart at transaction boundaries.
- Schema migration and interrupted migration.
- Backup/restore integrity and provenance links.
- Expiry/deletion of ephemeral records and derived indexes.
- Query and write performance at multiple fixture sizes.
- WAL/journal mode and synchronous durability trade-offs on target filesystem.
- Storage corruption and disk-full handling.

## Deliverables

Schema proposal, reproducible harness, benchmark/fault-injection report, backup/restore test evidence and ADR.

## Exit criteria

A local storage approach is recommended with explicit durability and migration settings. Ephemeral cognitive data, durable user-approved knowledge and audit records have separate lifecycle controls. No production DB commitment is made without ADR approval.
