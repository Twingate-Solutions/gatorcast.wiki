Two independent policies run every 24 hours (the `retention_purge` job):

1. **Age-based:** Sessions with a `started_at` older than `RETENTION_DAYS` days (default `90`) are deleted whatever their status (row, `.cast` file, search sidecar and findings). Sessions with no `started_at` are not age-purged (their age is unknown).
2. **Size-based:** If `RETENTION_MAX_GB > 0`, the oldest `complete` sessions (by `started_at`, else `created_at`) are deleted until the total is under the cap. The total is the sum of the recorded `size_bytes` of all session rows, in-progress ones included, but only `complete` sessions are eligible for deletion. Sidecar sizes are not counted.

Both policies are no-ops when disabled (`0`). Deleting a row and its `.cast` file is one logical operation; a missing file is tolerated and does not cause an error. A purged session's plaintext search sidecar and findings are removed alongside it.

The age-based purge also deletes kubectl activity on the same `RETENTION_DAYS` cutoff, with no separate setting: `api_requests` (with their `api_findings`) and `connections`. An API request is purged when either its Gateway `requested_at` or the time Gatorcast stored it is past the cutoff; connections are purged on Gatorcast's own timestamps, by last activity: a connection is removed only when its last start line or newly stored request is past the cutoff and no stored request still refers to it, so a long-lived keep-alive connection survives while it is active. Web requests are purged like kubectl requests, and the `gwops` and TLS columns go with their rows. The size cap counts `.cast` bytes only and never deletes API rows or connections.

To keep recordings indefinitely, set `RETENTION_DAYS=0` and `RETENTION_MAX_GB=0` (the default for size is already `0`). Both are listed under `environment:` in `docker-compose.yml`, so edit them there; a value in `.env` has no effect.
