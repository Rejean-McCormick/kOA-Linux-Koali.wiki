<!-- Navigational projection. Normative authority remains in the repository docs/ corpus. -->

# Operations

> **Authority notice:** This wiki is a readable navigation layer. Source contracts, accepted ADRs, normative documents, and executable validators in the repository remain authoritative.

## Operating model

Operations preserve declared authority, evidence, recoverability, resource bounds, and profile-specific guarantees. A node remains locally authoritative for final admission and sensitive host mutations.

## Operational domains

| Domain | Main concerns |
| --- | --- |
| Observability | Health, readiness, events, receipts, metrics, and bounded diagnostics |
| Resources | CPU, memory, I/O, concurrency, queues, scheduling, and capacity |
| Continuity | Offline operation, safe degradation, backup, restore, and disaster recovery |
| Incidents | Detection, containment, evidence, repair, communication, and recourse |
| Maintenance | Verified updates, storage care, key rotation, cleanup, and lifecycle tasks |
| Profile operations | User-lightweight, sovereign-node, hub, control-plane, and build-farm procedures |

## Backup and restore

Backups preserve authoritative data, contracts, keys or key references, manifests, provenance, and verification evidence according to the active profile. Restore is tested and does not silently merge incompatible authority states.

## Sources

- [`docs/08-operations/00-operating-model.md`](../blob/main/docs/08-operations/00-operating-model.md)
- [`docs/08-operations/01-observability.md`](../blob/main/docs/08-operations/01-observability.md)
- [`docs/08-operations/02-health-and-readiness.md`](../blob/main/docs/08-operations/02-health-and-readiness.md)
- [`docs/08-operations/04-resource-envelopes.md`](../blob/main/docs/08-operations/04-resource-envelopes.md)
- [`docs/08-operations/05-capacity-management.md`](../blob/main/docs/08-operations/05-capacity-management.md)
- [`docs/08-operations/06-job-scheduling.md`](../blob/main/docs/08-operations/06-job-scheduling.md)
- [`docs/08-operations/07-capability-degradation.md`](../blob/main/docs/08-operations/07-capability-degradation.md)
- [`docs/08-operations/08-backup.md`](../blob/main/docs/08-operations/08-backup.md)
- [`docs/08-operations/09-restore.md`](../blob/main/docs/08-operations/09-restore.md)
- [`docs/08-operations/10-portability-and-exit.md`](../blob/main/docs/08-operations/10-portability-and-exit.md)
- [`docs/08-operations/11-offline-operations.md`](../blob/main/docs/08-operations/11-offline-operations.md)
- [`docs/08-operations/12-incident-response.md`](../blob/main/docs/08-operations/12-incident-response.md)
- [`docs/08-operations/13-disaster-recovery.md`](../blob/main/docs/08-operations/13-disaster-recovery.md)
- [`docs/08-operations/14-maintenance.md`](../blob/main/docs/08-operations/14-maintenance.md)
- [`docs/08-operations/15-support-and-diagnostics.md`](../blob/main/docs/08-operations/15-support-and-diagnostics.md)
