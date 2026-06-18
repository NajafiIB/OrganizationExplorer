# Local Runtime Snapshot

This folder contains a sanitized SQLite snapshot from the local AI Department workspace.

Excluded/emptied before committing:

- `meta`
- `activity_bindings`
- `activity_runs`
- `approval_tickets`
- `orchestration_events`
- `orchestration_runs`
- `worker_runs`
- `communication_events`
- `outbound_attempts`
- `sender_identities`
- `department_versions`
- `backup_runs`

The raw local `.env.local`, live SQLite WAL/SHM files, logs, and service secrets are not included.
