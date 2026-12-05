# Spike: Neural Perception Boundary Sandbox Feasibility

**Type:** Optional security/isolation spike  
**Status:** Not started. This spike is not a prerequisite for Phase A.

## Question

Can a separate local process be technically prevented from accessing symbolic memory, rules, executive state, credentials, network, arbitrary filesystem paths, tools, process spawning and privileged action interfaces while receiving only bounded task input and output?

## Important constraint

Use a dummy perception process first. Do not download, load or commit real model weights in this spike. Frozen model inference remains optional and requires a separate model/artifact admission decision. No training, fine-tuning or parameter updates are permitted.

## Threat model

Treat the perception process and its outputs as untrusted, including schema-valid candidate text. The goal is containment, not trusting the process because it is local.

## Experiments

- Select host OS isolation primitives and document their guarantees/limitations.
- Deny network and outbound DNS.
- Deny credentials, secrets and environment leakage.
- Restrict filesystem to a read-only input and bounded output channel.
- Deny shell, process spawning, generic IPC, memory/rule DB and action broker.
- Bound CPU, memory, file size, wall time and output size.
- Attempt negative access from inside the dummy process and record evidence.
- Verify core continues when process is absent, killed, malformed or timed out.
- Test schema plus semantic validation after process exit.

## Deliverables

Threat-model update, sandbox profile, reproducible negative-access harness, resource-bound report and go/no-go recommendation.

## Exit criteria

Every prohibited access path has a tested denial or a documented unresolved gap. If the host cannot enforce the boundary, NPB is rejected/deferred. Do not treat a process boundary or container label alone as proof of isolation.
