---
name: password-rotation
description: Credential rotation with pre-enrolled queue (proactive) and on-demand generation (reactive). Manages rotation atomically with platform changes. Notifies via configured channel. Agnostic to credential source, vault format, and target platform.
scope: any agent that holds a credential that may be leaked, expired, or scheduled for rotation
trigger: when a credential leak is detected, an expiry threshold is crossed, or a rotation is manually requested
---

# password-rotation

Manages credential rotation via two complementary patterns: **proactive** (pre-enrolled queue, scheduled) and **reactive** (on-demand generation, incident response). Both patterns ensure atomicity — if platform change fails, vault state is NOT advanced, preventing corruption.

## Patterns

### Proactive Rotation (Queue-based, Scheduled)

Pre-enroll a numbered queue of future credentials at setup time with human participation. When a rotation trigger fires (scheduled or manual), the agent advances the queue index, activates the next credential, and notifies the human of the new index. The human maps index to credential via a physical cheat sheet prepared during setup — no secret material travels over the notification channel.

**Use when**: rotation is scheduled in advance (every 90 days) or you have pre-enrolled queue slots available.

**Setup cost**: higher (pre-enroll all slots, manage physical cheat sheet)

**Runtime cost**: lower (password already exists, just change platform and advance pointer)

**Latency**: minimal (no password generation needed)

### Reactive Rotation (On-demand, Incident Response)

**STATUS: designed, not implemented.** `generate-and-rotate.sh`, the
`active-credentials/` vault path, and the `CREDENTIAL_STORAGE`/
`GITHUB_SECRETS_REPO` env vars described below do not exist yet — this
section documents the intended design, not available tooling. An agent
handling a real incident should not expect these to work; implement them
first, or use Proactive Rotation's existing working scripts instead.

Generate a NEW credential at rotation time (e.g., leak detected at 2am, can't wait for pre-enrolled slot). Change the credential on the platform, store it securely in vault/secrets, and notify the human. No pre-enrollment needed; credentials are generated and stored atomically.

**Use when**: incident response (credential leaked, immediate rotation needed) or bootstrapping before queue is enrolled.

**Setup cost**: lower (no pre-enrollment; start rotating immediately)

**Runtime cost**: higher (generate credential, change platform, store securely)

**Latency**: higher (password generation adds seconds)

**Graduate to proactive**: once reactive rotation is working, pre-enroll queue slots to reduce incident-response latency.

## Shared Infrastructure

Both patterns use the same underlying infrastructure:

**Queue entry** (proactive only) — one future credential slot, stored encrypted in the vault:
```json
{"index": 2, "level": "pattern-only", "card_id": "P2E.299", "pattern_vault": "rotation-queue/2.age", "enrolled_at": "2026-07-17T00:00:00Z"}
```

**Level** — what changes relative to the previous entry:
- `pattern-only` — same physical card, new pattern; cheaper to enroll, sufficient for most leaks
- `card-and-pattern` — new physical card and new pattern; required when card content is compromised

**Rotation index** — pointer to the currently active credential entry, stored in `rotation-state.age`.
The human's physical cheat sheet maps each index to a hint they can use to manually log in
if the agent queue is exhausted or unavailable.

**Notification channel** — how the agent tells the human which credential is now active.
Configured per instance; built-in options: `github-issue`, `file-drop`, or both.
The notification contains only: index/id, level, reason, timestamp — no credential material.

## Scripts

```bash
# PROACTIVE: Setup (run with human present, once per rotation slot)
bash scripts/enroll-rotation.sh                        # enroll one future queue entry interactively
bash scripts/enroll-card-swap.sh --card P2E.1          # enroll current pattern on a different card (autonomous)

# Status (proactive queue)
bash scripts/rotation-status.sh                        # show current index, level, remaining slots

# PROACTIVE: Vault-only rotation (does NOT change platform password — use for keys/tokens, not passwords)
bash scripts/rotate.sh                                 # advance vault pointer to next slot, notify human
bash scripts/rotate.sh --dry-run                       # preview without executing

# PROACTIVE & REACTIVE: Two-phase rotation — vault + platform change (use for account passwords)
bash scripts/assemble-slot.sh [--index N]              # decrypt slot N and assemble its credential (stdout)
bash scripts/rotate-with-platform-change.sh \
  --account ACCOUNT_DIR [--dry-run]                    # Phase 1: change platform password, Phase 2: advance vault

# REACTIVE: Generate and store new credential on-demand
bash scripts/generate-and-rotate.sh \
  --account ACCOUNT_DIR [--reason "leak detected"] [--dry-run]  # Phase 1: generate new credential, change platform; Phase 2: store in vault/secrets

# Notification
bash scripts/notify-rotation.sh                        # re-send notification for current index
```

### Two-phase rotation (atomic, prevents corruption)

Both proactive and reactive patterns use two-phase rotation for account passwords:

1. **Phase 1**: Change credential on platform
   - Proactive: use credential from queue slot
   - Reactive: use freshly generated credential
2. **Phase 2**: Commit to vault (only if Phase 1 succeeds)
   - Proactive: advance queue pointer
   - Reactive: store new credential in vault/secrets

If Phase 1 fails, Phase 2 does NOT execute — old credentials stay valid, no state corruption.

The platform change tool is passed as `--headless-login SCRIPT` (default: aurora-thesean GitHub instance). For other platforms, substitute an equivalent script that reads credential lines from stdin and returns `ok` on success.

## Vault layout

```
$VAULT_DIR/
  rotation-state.age          # {"current_index": N, "account": "...", "updated_at": "..."}
  rotation-queue/             # (proactive only)
    0.age                     # initial credential (enrolled at setup)
    1.age                     # first rotation slot
    2.age                     # second rotation slot
    ...
  active-credentials/         # (reactive: most recently generated)
    ACCOUNT_ID.age            # current reactive credential (encrypted)
```

Each entry vault decrypts to JSON with `card_id`, `pattern_vault` (filename), `level`, `enrolled_at`.
The credential itself is stored encrypted — same convention as `SKILL-OF/card-key-derivation`.

## Environment

| Variable | Default | Purpose |
|---|---|---|
| `AGE_KEY` | `~/.aurora-agent/keys/totp-key.txt` | Age private key |
| `VAULT_DIR` | `~/.aurora-agent/secrets` | Vault root |
| `ROTATION_NOTIFY` | `file-drop` | Notification channel (`github-issue`, `file-drop`, `both`) |
| `ROTATION_NOTIFY_REPO` | — | GitHub repo for issue notifications (e.g. `aurora-thesean/rotation-log`) |
| `ROTATION_NOTIFY_FILE` | `~/.aurora-agent/.rotation-notification` | File drop path |
| `CREDENTIAL_STORAGE` | `vault` | Where to store reactive credentials (`vault`, `github-secrets`, `both`) |
| `GITHUB_SECRETS_REPO` | — | GitHub repo for secret storage (e.g. `PlayFieldMultiplier/pfm-webops`) |

## Human setup protocol

### Proactive: Pre-enrollment

At enrollment time, for each rotation slot:

1. Agent runs `enroll-rotation.sh` — prompts for card ID, pattern, and level
2. Human physically marks their cheat sheet: `[N] level — hint`
3. Repeat for all N slots
4. Human stores cheat sheet with their physical cards

The cheat sheet hint is human-chosen and never enters the vault or any digital system.
Only the index number is communicated at rotation time — the human looks up index N on their sheet.

### Reactive: Incident Response

No pre-setup needed. When incident detected:

1. Agent generates new credential
2. Agent changes credential on platform
3. Agent stores new credential in vault/secrets
4. Agent notifies human: `ROTATION ACTIVATED — new credential stored at [location]`

Human can immediately use the new credential for manual access if needed.

## Notification format

```
ROTATION ACTIVATED
Index:   3
Level:   pattern-only
Reason:  LLM context leak detected
Account: aurora-thesean
Time:    2026-07-17T01:23:45Z
Remaining slots: 2

Look up index 3 on your physical cheat sheet to recover manual login access.
```

(For reactive: replace "Index" with credential storage location)

## Coupling

- Reads vault entries in `SKILL-OF/card-key-derivation` format (age-encrypted JSON)
- Writes new credential vault using `card-key-derivation` enrollment conventions
- Does not call `github-headless-login` directly — rotation activates the vault;
  the caller is responsible for triggering re-auth afterward
- Can integrate with GitHub Actions secrets for reactive credential storage
