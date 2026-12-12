Gatorcast can encrypt the sensitive bulk of the data — the `.cast` recordings — on the volume. Recordings capture full on-screen content, including typed tokens and passwords, so encrypting them protects against a stolen disk, a leaked backup, or a volume snapshot.

**What is and isn't protected:**

| Scenario | Protected? |
| --- | --- |
| Stolen disk / laptop / leaked backup / volume snapshot | **Yes for sealed recordings** — completed `.cast` content is ciphertext. In-progress recordings are plaintext until they seal (see note below). |
| Another process reading the live `/data` volume | **Yes for sealed recordings** (ciphertext); **no for in-progress recordings** (plaintext until sealed) and **no for metadata** (the DB is plaintext). |
| Compromise of the running app process | **No** — the key is in memory so the app can decrypt for replay. Inherent. |
| Metadata (usernames, system addresses, shell user) and PostgreSQL database rows (SQL text, bind parameters, function arguments, statement and portal names, database and role) | **No** — the SQLite database stays plaintext, and database rows are never encrypted, with or without `ENCRYPTION_ENABLED`. Treat the volume and any SQLite backup as secret-grade. See [PostgreSQL](PostgreSQL#storage-and-secrecy). |

This is the honest meaning of "at rest" for a service that must decrypt to replay. Encrypting the metadata DB would require SQLCipher, which this project deliberately avoids.

**How it works:** `.cast` files are encrypted with AES-256-GCM (per-file random nonce, the connection id bound in as additional authenticated data). The key on disk is HKDF-derived from `GATORCAST_MASTER_KEY` — the raw env value is never used directly. The metadata database is unchanged. The search/detection plaintext sidecars (`<conn_id>.txt.enc`) are encrypted with an independent key derived from the same master key via a distinct HKDF context (see [Search and Detection](Search-and-Detection)).

Details:

- **Key derivation.** `GATORCAST_MASTER_KEY` must be base64 and decode to exactly 32 bytes. HKDF-SHA256 (no salt) derives a 32-byte key per purpose. The `.cast` key uses the context `gatorcast/cast/v1`; the sidecar key uses `gatorcast/sidecar/v1`. The same master key therefore yields two unrelated keys, and a blob from one artifact fails authentication if presented as the other.
- **Blob format.** `GCST\x01\x00` (6-byte magic and version) `||` 12-byte random nonce `||` ciphertext and GCM tag. A wrong key, a flipped byte, a truncated file or a mismatched connection id (the AAD) fails the tag check.
- **File names.** A recording is always `<conn_id>.cast` and its sidecar always `<conn_id>.txt.enc`, whether or not encryption is on. With encryption off, both hold plaintext bytes under those same names.
- **When encryption happens.** Only at seal. While a session is recording, the `.cast` on disk is plaintext (see the limitation below). The sidecar is first written at seal, so with encryption on it is never on disk as plaintext. A reopened session is decrypted back to plaintext on disk until it seals again.
- **Replay.** The cast route streams a provisional recording's plaintext file as is. For a sealed row under encryption it decrypts in memory and serves the bytes to the player. A decrypt failure returns `404` and logs `cast.decrypt_failed` with the `conn_id` only.

**Enabling it:**

1. Generate a master key:

   ```bash
   openssl rand -base64 32
   ```

2. Set `ENCRYPTION_ENABLED` by editing it in `docker-compose.yml`. It is already listed under `environment:`, which takes precedence over `env_file`, so a value in `.env` has no effect:

   ```yaml
   ENCRYPTION_ENABLED: "true"
   ```

   Set `GATORCAST_MASTER_KEY` in `.env` (or inject it from a secrets manager):

   ```bash
   GATORCAST_MASTER_KEY=<the base64 value from step 1>
   ```

3. Start the service. If encryption is enabled but the key is missing or invalid, Gatorcast **refuses to boot** (fail-closed) rather than silently storing recordings in the clear.

**Pulling the key from a cloud vault → env:** The app only ever reads the key from the environment, so any vault that can inject an env var works:

- **AWS Secrets Manager / Parameter Store** — reference the secret in an ECS task definition `secrets:` block so it lands as `GATORCAST_MASTER_KEY`.
- **HashiCorp Vault** — use a Vault agent or an entrypoint wrapper that exports `GATORCAST_MASTER_KEY` before launching the process.
- **Docker Compose secrets** — mount the secret and export it to the env in your entrypoint.

**Important limitations:**

- **In-progress recordings are plaintext at rest.** A `.cast` is written plaintext on every append and only encrypted when the session seals (on "session finished" or the idle backstop). So a session that is still recording — or one held open and idle below the backstop — sits unencrypted on the volume until it seals. This is the accepted tradeoff for durability and live/in-progress playback; lower `SESSION_MAX_IDLE_SECONDS` to shorten the plaintext window for abandoned sessions.
- **Fresh-start only.** Enabling encryption does **not** migrate existing unencrypted recordings. Start with a clean `/data`. Sealed plaintext recordings written before encryption was enabled stay plaintext on disk, and they cannot be replayed afterward, because a sealed row under encryption is always decrypted and a plaintext file fails the format check (the UI returns `404`). The reverse also holds: turning encryption off on a volume that holds encrypted recordings leaves them unreadable.
- **Losing the key means losing the recordings.** There is no recovery path and no key rotation in this version. Changing `GATORCAST_MASTER_KEY` makes every existing sealed recording and sidecar fail authentication.
- **The metadata database is not encrypted.**
