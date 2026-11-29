# t27os-keys64-profile-11560-review

Review repository for `Trinity-S-AI-DNA/t27#11560` (T27 OS 64-slot provider key pool, 32-pane PTY layout, GitHub/TRI CLAW circular profile avatar, and `RULES.md`), split according to maintainer guidance in `Trinity-S-AI-DNA/t27#14166` (`#issuecomment-7220965413`).

## Upstream Attribution

- Upstream repository: `Trinity-S-AI-DNA/t27`
- License: `Apache-2.0` (see `LICENSE`)
- Unmodified upstream base commit on `main`: `f1d68fb4a`

## Review Branch Layout (`pull/1`: `feat/t27os-max-keys-64`)

Branch `feat/t27os-max-keys-64` (`pull/1`) supplies:

- The 12 updated pure `.t27` specifications under `specs/t27os/` (`github_avatar.t27`, `glass_window.t27`, `keys.t27`, `keys_fleet.t27`, `keys_host.t27`, `keysync_host.t27`, `ladder_serve.t27`, `profile_host.t27`, `pty_client.t27`, `pty_logic.t27`, `pty_server.t27`, `rotation_status.t27`).
- Strict 7-bit ASCII `RULES.md`.
- Split patches under `patches/`:
  - `patches/01-protected-keys-owner-delta.patch`: owner-only protected `GL_OTHER` delta for `specs/t27os/keys.t27` and `specs/t27os/keys_host.t27`.
  - `patches/02-host-and-ui-10specs-plus-rules.patch`: host/UI delta for the remaining 10 `specs/t27os/*.t27` specs plus `RULES.md`.
- `evidence/VERIFICATION.json`: sanitized verification summary for the spec suite, `own_language`, and `gitleaks`.
- `SHA256SUMS.txt`: SHA-256 digests covering `RULES.md`, `specs/t27os/*.t27`, `patches/*.patch`, and `evidence/VERIFICATION.json`.
