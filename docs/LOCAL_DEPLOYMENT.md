# Local Deployment and Operations Plan

**Target:** Personal, local-first use.  
**Current state:** No Helios runtime or deployable package exists. This document defines the future deployment path; it is not installation guidance for a working product.

## 1. Deployment principles

- The first supported deployment runs on an existing host operating system.
- Local execution is the default; cloud services are not required for the cognitive core.
- Perception is optional and isolated. The core must operate when the NPB is absent.
- The user controls data, permissions, retention and updates.
- No component receives elevated privileges merely because it belongs to Helios.
- Install, update, backup, restore and uninstall paths are designed before broad hardware integration.
- Do not create a custom kernel or distribution until evidence demonstrates a need.

## 2. Deployment stages

### Stage D0 — Developer execution
- Run the core as an unprivileged user process.
- Use explicit configuration and temporary data directories.
- Provide a CLI and structured request interface.
- Use mock adapters only.
- Emit structured, redacted diagnostics.
- Keep test and personal data stores separate.

### Stage D1 — Local user application/service
- Provide a signed or checksum-verifiable package for the selected host OS.
- Install user-scoped services first; privileged broker installation is a separate explicit step.
- Create data/config/cache/log directories with least-privilege permissions.
- Expose health/readiness and shutdown operations.
- Bind local IPC to authenticated local principals; do not expose an unauthenticated network listener.
- Provide a visible permission and retention control surface.

### Stage D2 — Optional perception package
- Ship NPB as a separate optional package.
- Include a manifest pinning model, processor, runtime, backend, configuration and sandbox artifacts.
- Verify digests before load.
- Deny network, credentials, general filesystem and cognitive service access.
- Allow explicit disable/uninstall without affecting the symbolic core.
- No automatic model downloads or fallback.

### Stage D3 — Device broker
- Install a separate, narrowly privileged service only when needed.
- Use typed capabilities, allowlisted adapters, operation bounds and action-specific authorization.
- Default to read-only discovery and simulated devices.
- Require explicit confirmation for consequential operations.
- Provide emergency stop and safe shutdown behavior.
- Never expose arbitrary shell or raw device access to the cognitive process.

### Stage D4 — Mature local environment
- Add startup integration, desktop interface, plugin lifecycle and update manager only after core stability.
- Keep user interface and plugins outside the trusted core.
- Support offline operation, local backups and user-controlled diagnostics.
- Evaluate a dedicated distribution only after platform support and maintenance costs are measured.

## 3. Configuration and filesystem layout

Use a documented platform-specific layout with separate roots for:
- Immutable application binaries and manifests.
- User configuration and policy.
- Temporary task state and caches.
- Explicitly authorized durable knowledge.
- Separate security/action audit records.
- Logs and diagnostic bundles.
- Backups and migration staging.

Do not mix ephemeral memory with durable knowledge or audit records. Do not put secrets in configuration files or logs. Permissions must be verified at installation and startup.

## 4. Local data and privacy

- Default to task-scoped ephemeral cognitive memory.
- Require a scoped persistence grant before durable cognitive records are written.
- Provide inspect/export/delete controls for durable records.
- Include derived indexes and caches in retention and deletion operations.
- Separate action/security audit retention from cognitive recall.
- Encrypt sensitive durable data where supported and document key ownership/recovery.
- Make backup scope visible; backups can contain deleted or sensitive records and need their own retention policy.

## 5. Updates and rollback

A local update package must include:
- Version and build identity.
- Platform and architecture.
- Dependency/license manifest and SBOM.
- Schema/database migration plan.
- Configuration compatibility.
- Checksums/signature verification.
- Installation and post-install validation.
- Rollback or restore procedure.
- Release notes and known limitations.

Update sequence:
1. Verify package signature/checksum and compatibility.
2. Verify available disk space and backup health.
3. Stop or quiesce services safely.
4. Snapshot or back up durable stores.
5. Apply versioned, transactional migrations.
6. Install binaries and manifests atomically where possible.
7. Run startup self-tests and conformance checks.
8. Resume service only if checks pass.
9. On failure, restore previous binaries/configuration/data snapshot and report the failure.
10. Preserve diagnostic evidence without leaking secrets.

Never downgrade a database schema without a tested reverse migration or restore path.

## 6. Backup and restore

- Define exactly which records are durable and included.
- Exclude ephemeral task memory by default.
- Include schema versions, checksums and metadata.
- Encrypt backups where sensitive information is present.
- Test restore into an isolated directory.
- Verify record counts, provenance links, integrity and migration compatibility.
- Document recovery from lost credentials/keys without promising recovery that is impossible.

## 7. Operational observability

Provide:
- Service health and version.
- Resource use and queue depth.
- Storage health and migration status.
- NPB state and model manifest identity, if installed.
- Permission/capability decisions.
- Action lifecycle and postcondition status.
- Test/self-check results.
- Redacted error diagnostics.

Do not log raw personal documents, credentials, secrets, full model inputs or sensitive device data by default.

## 8. Uninstall

Uninstall must:
- Stop services and revoke capabilities.
- Remove binaries and service registrations.
- Explain the status of durable user data, audit records and backups.
- Offer explicit data export/deletion choices.
- Remove temporary caches and ephemeral state.
- Avoid silently deleting user-owned backups or retaining hidden background services.

## 9. Deployment acceptance

Before calling a local release deployable, demonstrate clean installation, least-privilege execution, offline core operation, no unapproved model dependency, data isolation, backup/restore, update, failed-update rollback, uninstall, permissions revocation and recovery after process interruption on every declared supported host profile.
