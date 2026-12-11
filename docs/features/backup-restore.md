# Backup & Restore

Mium can periodically ship its control-plane state — the **KMS keystore**, the **IAM** snapshot, and the **Connection Store** — to an S3-compatible target. Backups are leader-only, incremental, opt-in, and run on either a fixed interval, a 5-field UNIX cron expression, or both at once.

**Intentionally not in scope:** Memory, Prompt Library, and Embedding Settings live in NeorunBase. They are restored by restoring NeorunBase itself (see [the NeorunBase backup docs](https://cloudcheflabs.github.io/neorunbase-docs/latest/features/backup-restore/)). Mium's own backup only covers what is local to the Mium master.

## Configuration

The `Backup & Restore` page in the admin UI exposes the full configuration:

- **Enabled** — master switch (default: off).
- **S3 Endpoint, Region, Bucket, Prefix** — destination object store.
- **Access Key / Secret Key** — long-lived static credentials for the destination. Neither is shown again: the access key reads `***` and the secret key field is empty. Saving with `***` (or an empty secret) keeps the stored keys.
- **Path-style addressing** — required for ShannonStore / MinIO destinations.
- **Interval (minutes)** — how often the scheduled backup runs.
- **Cron** — optional 5-field UNIX cron expression (e.g. `0 2 * * *` daily at 02:00). Coexists with the interval rule — both can be set, whichever comes due first fires the backup.
- **Retention (days)** — how long the visible history is kept.

The same page has a **Backup Now** button and a **Restore** button on each row of the available-backups list.

The configuration, including the secret key, is stored KMS-encrypted in ZooKeeper, so every master can read it. After a fail-over the new leader keeps taking backups with the same settings. Older releases kept it in a plaintext `backup/backup-config.json` on the leader's disk. On upgrade, the first master that finds that file moves it into the encrypted store and deletes it, and any other master deletes its stale copy. If you used that file, rotate the destination's secret key.

### Cron vs. Interval

The two automatic rules are independent and share the same tick loop on the leader master:

- **Interval** is a relative "at least N minutes since the last successful backup" timer.
- **Cron** is wall-clock based, evaluated in the leader's local time zone.

The first sighting after the cron is set, or after a leader handoff, **arms from "now"** — Mium does not back-fire missed cron times on startup. An invalid cron is rejected with HTTP 400 at config-save time rather than being silently skipped at tick time.

## What gets backed up

Each backup captures three stores under one shared backup id, so a single restore reassembles a consistent point in time:

| Store | Purpose |
|---|---|
| `kms`         | KMS keystore (all DEKs/KEKs) |
| `iam`         | Users, groups, policies, access keys |
| `connections` | Encrypted external-connection definitions |

Each store is content-hashed (SHA-256) over its plaintext, so the dedup works even though every encrypted copy differs. If a store's bytes are unchanged since the last backup, it is **not re-uploaded** — the new backup's manifest simply points at the backup id that already holds it. A backup taken with no Mium activity uploads only a tiny manifest.

## Restore

The available-backups list shows every backup id present at the configured prefix, newest first. **Restore** is destructive — it overwrites the live KMS, IAM, and Connection stores with whichever snapshot the chosen backup id points to (possibly an older backup id, per the incremental layout). The admin UI confirms before proceeding.

Restore is leader-only and gated by the `SYSTEM:MANAGE_BACKUP` IAM action; followers receive the broadcast state through the existing sync protocols.

A restore always applies `kms` first, then `iam`, then `connections`. The IAM snapshot carries companies, organizations and STS credentials along with users, groups, policies and access keys. Followers receive the same complete state. Backups made by older releases left those three out. Restoring one of them keeps your current companies, organizations and STS credentials instead of clearing them.

!!! tip "Open a maintenance window around a restore"
    A restore overwrites the live stores, but nothing stops traffic while it runs: an agent turn can
    persist a chat memory the restore is about to discard, and the retention sweep can delete, by TTL,
    the memory the restore has just brought back. Neither is distinguishable afterwards from the
    restore having failed.

    Open a [maintenance window](cluster-maintenance.md) first. It refuses writes and pauses the sweep
    while leaving reads and settings available, so you can inspect the result before reopening.

## REST Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET`  | `/api/backup/config`  | Read current config: `accessKey` is `***` when set (`accessKeySet`), the secret is never echoed (`secretKeySet`); `MANAGE_BACKUP` |
| `POST` | `/api/backup/config`  | Update; sticky keys (`***` or an empty secret keeps the stored value); `MANAGE_BACKUP` |
| `POST` | `/api/backup/run`     | Trigger an immediate backup; `MANAGE_BACKUP` |
| `GET`  | `/api/backup/history` | Last 100 history entries; `MANAGE_BACKUP`. Paged when `offset` / `limit` is given |
| `GET`  | `/api/backup/list`    | Backup ids in S3, newest first; `MANAGE_BACKUP`. Paged when `offset` / `limit` is given |
| `POST` | `/api/backup/restore` | Restore from `{backupId}`; `MANAGE_BACKUP` |

All mutating routes are leader-only and forwarded automatically by the admin HTTP server.

Every backup route, including the three reads, requires `SYSTEM:MANAGE_BACKUP`. The paged form of the two lists is described under [Admin UI → Paged lists](admin-ui.md#paged-lists).
