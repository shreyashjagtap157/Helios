# Spike: Ephemeral Memory Lifecycle

**Type:** Lifecycle, privacy and crash-recovery experiment  
**Status:** Not started. Ephemeral-by-default is an approved architectural constraint.

## Question

Can task-scoped cognitive state be reliably isolated and expired at task/session boundaries, including process crash/restart, without accidental cross-session recall?

## State model to test

- Allocate task context with unique task/session identity.
- Attach owner, scope, creation time, expiry rule and sensitivity.
- Permit retrieval only within authorized task scope.
- Explicitly promote selected records only through a scoped persistence grant.
- Revoke grants and delete promoted records according to policy.
- Expire temporary records and all derived caches/indexes.
- Keep security/action audit in a separate store and never implicitly load it into cognitive memory.

## Test scenarios

- Normal task completion.
- Explicit cancellation.
- Process crash during active task.
- Crash during cleanup.
- Restart without persistence grant.
- Partial or expired persistence grant.
- Revocation and deletion.
- Derived-index/cache cleanup.
- Clock uncertainty and expiry-boundary behavior.
- Concurrent tasks attempting cross-scope access.

## Deliverables

State-machine model, lifecycle prototype, negative-access tests, crash/restart report and refined acceptance criteria.

## Exit criteria

No task memory is restored across sessions without a valid grant; cleanup is idempotent/recoverable; derived state follows the same retention boundary; audit remains separate. Any limitation is documented and blocks a claim of privacy-complete deletion.
