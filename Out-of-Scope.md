The following are explicitly out of scope for this release and will not be added without a design discussion:

- Auto-following (live-tailing) replay of an in-progress session — in-progress recordings **are** playable, but the player shows a snapshot; reload to see output appended since. True streaming/auto-append is out of scope.
- Per-request search rows for kubectl or web activity — search returns commands and web connections, and requests appear only inside them
- Detection rules for web traffic, and an HTTP-status filter for web search
- Detection rules for PostgreSQL sessions, encrypted storage of database rows, and database-specific search filters (status, database name)
- A stored command rollup, result totals, and a "previous page" link in search
- Alert dispatch (email/webhook/Slack) for findings — detection runs live (on every append) and findings are surfaced immediately, but push/alert delivery is a later consumer
- SSO or multi-user RBAC (the current auth is single-operator HTTP Basic)
- Encryption key rotation, and encryption of the metadata database
- Object-storage offload for cold recordings
- SSH/VM gateway journald tailing (Gatorcast is push-only)
