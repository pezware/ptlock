# ptlock — Portable Terminal Lock for CLI Credentials

**Design Proposal v0.2**
**Author:** Andy
**Date:** April 2026
**Status:** Draft — gap analysis integrated

---

## 1. Problem Statement

Modern developer workflows depend on dozens of CLI tools, each storing credentials differently — plaintext JSON files, dotfiles, SQLite databases, environment variables. These credentials persist on disk indefinitely, surviving reboots, accessible to any process running as the current user, and invisible to most security audits.

The typical developer workstation contains:

- `~/.config/gcloud/application_default_credentials.json` — GCP OAuth refresh tokens
- `~/.kube/config` — Kubernetes cluster certificates and tokens
- `~/.aws/credentials` — AWS access keys in plaintext
- `~/.config/gh/hosts.yml` — GitHub personal access tokens
- `~/.wrangler/config/default.toml` — Cloudflare API tokens
- `~/.claude/credentials.json` — Anthropic API keys
- Various `~/.config/<tool>/` directories with OAuth tokens, API keys, session cookies

A single compromised npm package, malicious VS Code extension, or unauthorized process can silently exfiltrate all of these. The credentials have no expiry enforcement, no access gating, and no audit trail.

**ptlock** solves this by ensuring plaintext secrets never persist on disk. All credentials are encrypted at rest in the OS-native credential store, gated behind biometric or hardware key authentication, and materialized only for the lifetime of the subprocess that needs them.

---

## 2. Design Goals

1. **No persistent plaintext on disk.** Credentials are encrypted at rest in macOS Keychain or Linux Secret Service. They are materialized to the subprocess via environment variables or short-lived temp files that are shredded on exit. ManagedPath mode is a last-resort compatibility shim that temporarily re-exposes credentials at well-known paths — it requires explicit opt-in (`--allow-managed-path`) and emits a warning on every use (see §6.3).

2. **Biometric / hardware key gating.** The default and recommended configuration requires Touch ID (macOS) or YubiKey FIDO2/PIV (macOS + Linux) for every credential access. The `backend = "system"` fallback (OS password prompt) and `pass` store (GPG-encrypted, may use cached passphrases) are available for environments without biometric/hardware support but are explicitly marked as **degraded security mode** — ptlock logs a warning on startup and marks `ptlock status` output accordingly. These backends do not provide the same guarantees as hardware-bound authentication.

3. **Minimal intrusion.** ptlock wraps existing CLI tools transparently. Users configure once, then use their tools normally. The tool does not impose directory conventions, shell modifications beyond a single source line, or workflow changes.

4. **Pluggable architecture.** Each CLI tool is supported via a provisioner plugin that knows how to import, inject, and clean up credentials for that tool. New tools can be added via configuration or code.

5. **Cross-platform.** Primary target is macOS (Kitty terminal). Secondary targets are Linux (bare metal, VMs, Distrobox containers) with YubiKey as the auth backend.

6. **Zero external dependencies.** No SaaS accounts, no cloud sync, no vendor lock-in. ptlock is a single static binary that talks to the OS keychain and local hardware.

---

## 3. Non-Goals (Deferred)

- **Directory-scoped credential switching.** Automatic credential selection based on working directory (à la direnv / 1Password Shell Plugins). Useful but adds workflow complexity. Can be layered on later.
- **PTY stdout masking.** Intercepting subprocess output to redact accidentally printed secrets. Defense-in-depth feature that can be added without architectural changes.
- **Secret rotation.** Automated credential rotation or refresh. ptlock manages storage and access, not lifecycle.
- **Team/shared credential management.** ptlock is a single-user, single-machine tool.

---

## 4. Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                       ptlock CLI                          │
│                                                           │
│  import ─ init ─ exec ─ shell ─ status ─ export ─ list   │
└───┬────────────────┬──────────────────┬──────────────────┘
    │                │                  │
    │         ┌──────▼───────┐          │
    │         │ ptlock-agent │          │
    │         │  (daemon)    │          │
    │         │              │          │
    │         │ • Auth TTL   │          │
    │         │ • PID track  │          │
    │         │ • Orphan GC  │          │
    │         └──────┬───────┘          │
    │                │ Unix socket      │
    │                │                  │
┌───▼─────┐   ┌─────▼──────┐   ┌──────▼──────┐
│  Auth   │   │ Credential │   │   Exec      │
│  Gate   │   │   Store    │   │   Engine    │
└───┬─────┘   └─────┬──────┘   └──────┬──────┘
    │               │                  │
┌───▼─────┐   ┌─────▼──────┐   ┌──────▼──────┐
│Touch ID │   │  macOS     │   │ Provisioner │
│YubiKey  │   │  Keychain  │   │  Registry   │
│         │   │  Linux     │   │             │
│         │   │  Secret    │   │  gcloud     │
│         │   │  Service   │   │  aws        │
│         │   │  pass      │   │  gh         │
└─────────┘   └────────────┘   │  kubectl    │
                               │  wrangler   │
                               │  claude     │
                               │  firebase   │
                               │  helm       │
                               │  generic    │
                               └─────────────┘
```

### 4.1 Component Responsibilities

**Auth Gate** — Mediates all credential access through biometric or hardware key verification. On macOS, uses the LocalAuthentication framework via Touch ID. On Linux, uses YubiKey FIDO2 hmac-secret or PIV challenge-response. Auth is session-scoped: a single successful authentication unlocks credentials for the `auth_ttl` window (default: 15 minutes, configured in `[auth]`), avoiding repeated prompts during active work.

**Credential Store** — Abstraction over OS-native secure storage. On macOS, uses Keychain Services (hardware-backed by Secure Enclave on Apple Silicon). On Linux, uses GNOME Keyring / KDE Wallet via D-Bus Secret Service API, or `pass` (GPG-encrypted) as a fallback. Each credential is stored as a key-value pair with metadata: tool name, credential type, TTL, import timestamp, last accessed timestamp.

**Exec Engine** — Manages the subprocess lifecycle: authenticate → resolve credentials → provision (env vars / temp files) → fork/exec → wait → cleanup. Handles signal forwarding (SIGINT, SIGTERM, SIGHUP) to the child process, waiting for clean exit before running cleanup.

> **⚠ Gap: SIGKILL cleanup requires a separate process.** A watchdog goroutine cannot survive SIGKILL — the kernel terminates the entire process, goroutines included. Reliable orphan cleanup requires either (a) a separate `ptlock-agent` daemon (see Open Question #2) that tracks active sessions and cleans up after crashes, or (b) the startup cleanup sweep (Section 10.3) as a best-effort fallback. The agent approach solves both SIGKILL cleanup and auth session TTL management.

**ptlock-agent** — A long-running daemon (similar to `ssh-agent`) that provides: (a) auth session TTL management over a Unix socket, so repeated `ptlock exec` calls don't require re-authentication within the TTL window; (b) active session tracking with PID monitoring, enabling cleanup of orphaned temp files when a `ptlock exec` process dies unexpectedly (including SIGKILL). This is a **Phase 1 blocker** — without it, every invocation requires biometric auth, making the tool unusable for rapid CLI workflows.

#### Agent Socket Protocol

The agent listens on a Unix domain socket at `$XDG_RUNTIME_DIR/ptlock/agent.sock` (Linux) or `$TMPDIR/ptlock-<uid>/agent.sock` (macOS), with `0600` permissions in a `0700` directory.

**Handshake flow:**

A critical constraint drives this design: macOS `LAContext.evaluatePolicy()` returns a boolean success/failure via callback — it does not produce a portable "proof" blob. Similarly, FIDO2 `libfido2` produces assertions for remote relying parties, not for local IPC. **There is no biometric proof that a client can gather and send to the agent.** Therefore, the agent must own the biometric hardware session entirely: it calls the platform biometric API, receives the success/failure result, and the CLI client simply waits.

```
┌──────────┐                           ┌──────────────┐
│ ptlock   │                           │ ptlock-agent │
│ exec     │                           │   (daemon)   │
└────┬─────┘                           └──────┬───────┘
     │  1. CONNECT (Unix socket)              │
     │───────────────────────────────────────▶│
     │                                        │
     │  2. Agent verifies peer via            │
     │     SO_PEERCRED (Linux) /              │
     │     getpeereid() (macOS)               │
     │     → reject if UID != agent UID       │
     │                                        │
     │  3. AUTH_REQUEST { tool, reason }      │
     │───────────────────────────────────────▶│
     │                                        │
     │  4a. If valid session exists:           │
     │      AUTH_OK { nonce, expires_at }     │
     │◀───────────────────────────────────────│
     │                                        │
     │  4b. If no session / expired:           │
     │      BIOMETRIC_PENDING { prompt }      │
     │◀───────────────────────────────────────│
     │      (client displays "waiting for      │
     │       Touch ID..." and blocks)          │
     │                                        │
     │  5. Agent calls platform biometric API │
     │     directly (it owns the LAContext /   │
     │     libfido2 handle):                  │
     │     • macOS: LAContext.evaluatePolicy   │
     │       with localizedReason:            │
     │       "ptlock: unlock creds for <tool>"│
     │     • Linux: libfido2 assert with      │
     │       user presence required           │
     │     System shows Touch ID dialog /     │
     │     YubiKey blinks — user taps         │
     │                                        │
     │  6a. Biometric success:                 │
     │      Agent creates session {nonce,     │
     │      uid, created_at, expires_at}      │
     │      AUTH_OK { nonce, expires_at }     │
     │◀───────────────────────────────────────│
     │                                        │
     │  6b. Biometric failure / timeout:       │
     │      AUTH_DENIED { reason }            │
     │◀───────────────────────────────────────│
     │                                        │
     │  7. DECRYPT_REQUEST { tool, nonce }    │
     │───────────────────────────────────────▶│
     │                                        │
     │  8. Agent verifies nonce, decrypts     │
     │     from keychain, returns creds       │
     │     DECRYPT_OK { credential_set }      │
     │◀───────────────────────────────────────│
     │                                        │
     │  9. REGISTER_PID { pid, tmpfiles }     │
     │───────────────────────────────────────▶│
     │     (agent tracks for orphan cleanup)   │
     │                                        │
     │ 10. DEREGISTER_PID { pid }             │
     │───────────────────────────────────────▶│
     │     (on clean subprocess exit)          │
```

**Why the agent owns the biometric prompt (not the CLI client):**

| Approach | Problem |
|----------|---------|
| Client gathers "proof", sends to agent | No such proof exists. `LAContext.evaluatePolicy` returns a boolean, not a transferable token. FIDO2 assertions are bound to a relying party, not usable for local IPC. |
| Client calls biometric, sends success flag | Any same-UID process can lie — sends `AUTH_BIOMETRIC { success: true }` without ever prompting. Replay is trivial. |
| **Agent calls biometric directly** | **Correct.** The agent holds the `LAContext` / `libfido2` handle. The system-level biometric prompt appears (attributed to `ptlock-agent`). The client never touches the hardware. No proof to replay. |

**UX implication:** The macOS Touch ID dialog will show "ptlock-agent" as the requesting process (with the `localizedReason` string, e.g., "Unlock credentials for gcloud"). This is acceptable and arguably desirable — the user sees that ptlock is the entity requesting access, regardless of which terminal the command came from.

**Session nonce lifecycle:**

| Event | Action |
|-------|--------|
| Agent biometric success | Agent generates 256-bit random nonce, stores `{nonce, uid, created_at, expires_at}` in memory |
| `DECRYPT_REQUEST` with valid nonce | Credential returned. `expires_at` not extended (hard TTL from `auth_ttl`). |
| `DECRYPT_REQUEST` with invalid/expired nonce | `AUTH_REQUIRED` — client must re-authenticate via agent |
| macOS screen lock (`com.apple.screenIsLocked`) | All sessions invalidated immediately |
| Linux `logind` `Lock` signal | All sessions invalidated immediately |
| Agent receives SIGTERM | Invalidate all sessions, clean up tracked PIDs, exit |
| Tracked PID disappears (`kqueue` / `pidfd_open`) | Agent shreds associated temp files |

**Message types (JSON over Unix socket, length-prefixed):**

| Message | Direction | Fields | Notes |
|---------|-----------|--------|-------|
| `AUTH_REQUEST` | client → agent | `tool`, `reason` | `reason` is shown in the biometric prompt if auth is needed |
| `AUTH_OK` | agent → client | `nonce`, `expires_at` | Returned immediately if session valid, or after biometric success |
| `BIOMETRIC_PENDING` | agent → client | `prompt` | Client should display "Waiting for Touch ID..." |
| `AUTH_DENIED` | agent → client | `reason` | Biometric failed, timed out, or user cancelled |
| `DECRYPT_REQUEST` | client → agent | `tool`, `nonce` | Nonce from prior `AUTH_OK` |
| `DECRYPT_OK` | agent → client | `credential_set` | Decrypted credentials |
| `DECRYPT_DENIED` | agent → client | `reason` | Invalid nonce, expired session, or tool not configured |
| `REGISTER_PID` | client → agent | `pid`, `tmpfiles[]` | Agent monitors PID for crash cleanup |
| `DEREGISTER_PID` | client → agent | `pid` | Clean exit — agent stops tracking |

**Key design decisions:**
- Nonces are **not persisted to disk** — agent restart requires re-authentication (safe default)
- The nonce is per-session, not per-request — a single biometric unlocks for `auth_ttl` duration
- **The agent owns all biometric hardware interaction.** The CLI client never calls `LAContext`, `libfido2`, or any platform auth API. This eliminates proof replay attacks because there is no proof to replay — the agent evaluates the biometric result internally and either creates a session or doesn't.
- Decrypted credentials pass over the Unix socket — acceptable because `SO_PEERCRED` verified the peer, and same-UID processes could already read `/proc/<pid>/environ`

**Provisioner Registry** — Collection of tool-specific provisioners. Each provisioner implements the Provisioner interface and handles the full credential lifecycle for one CLI tool.

---

## 5. Core Abstractions

### 5.1 Provisioner Interface

```go
type ProvisionMode int

const (
    ModeEnvVar     ProvisionMode = iota  // inject via environment variables
    ModeTempFile                          // create temp file, shred on exit
    ModeManagedPath                       // write to tool's expected path, shred on exit
)

type Provisioner interface {
    // Identity
    Name() string                  // e.g. "gcloud", "aws", "gh"
    Executable() string            // e.g. "gcloud", "aws", "gh"

    // Import: scan filesystem for existing credentials
    Import(ctx context.Context) (*ImportResult, error)

    // Provision: set up credentials before exec
    Setup(ctx context.Context, creds CredentialSet) (*ExecEnv, error)

    // Recapture: after subprocess exits, detect and re-import any
    // credentials the tool updated (e.g. refreshed OAuth tokens)
    Recapture(ctx context.Context, env *ExecEnv) (*ImportResult, error)

    // Cleanup: remove all traces after exec
    Cleanup() error

    // Metadata
    Mode() ProvisionMode
    KnownPaths() []string               // where tool normally stores creds
    EnvOverrides() map[string]string     // env vars the tool respects
    TTL() time.Duration                  // credential validity window
}

// CredentialSet holds one or more named credentials for a tool.
// Many tools require multiple credentials (e.g. AWS needs key ID +
// secret + session token; gcloud needs ADC JSON + credentials.db).
// The set is treated as a transactional bundle: all entries share a
// version and are stored/restored atomically to prevent mismatched
// credentials (e.g. a refreshed ADC token paired with a stale
// credentials.db).
type CredentialSet struct {
    Entries map[string][]byte   // keyed by credential name/role
    Version string              // opaque version (e.g. content hash)
}

// Recapture must capture the full bundle atomically. For SQLite-based
// stores (gcloud credentials.db), use tool-aware export (e.g. sqlite3
// .backup) rather than raw file copies to avoid WAL/SHM inconsistency.
```

### 5.2 ExecEnv

```go
type ExecEnv struct {
    Env       map[string]string   // environment variables to inject
    TempFiles []ManagedFile       // files to create and shred on cleanup
}

type ManagedFile struct {
    Path     string  // where to write (temp dir or tool's expected path)
    Content  []byte  // decrypted credential content
    Mode     os.FileMode
    ReadOnce bool    // if true, file self-destructs after first read (inotify/kqueue)
}
```

### 5.3 ImportResult

```go
type ImportResult struct {
    Tool        string
    Credentials []DiscoveredCredential
}

type DiscoveredCredential struct {
    Source      string   // filesystem path or env var where found
    Content     []byte   // raw credential content
    Type        string   // "oauth_refresh_token", "api_key", "certificate", etc.
    Description string   // human-readable summary for confirmation prompt
}
```

---

## 6. Credential Provisioning Strategies

Each CLI tool stores and reads credentials differently. ptlock supports three provisioning strategies, selected per-tool by the provisioner.

### 6.1 Environment Variable Injection (ModeEnvVar)

The simplest and most secure strategy. ptlock decrypts the credential from the keychain and injects it as an environment variable into the subprocess. The credential exists only in the process's memory.

**Applicable to:** Tools that accept credentials via env vars — `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `CLOUDFLARE_API_TOKEN`, `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`, `GOOGLE_APPLICATION_CREDENTIALS` (path, but can point to a temp file).

**Tradeoff:** Many tools support env vars for API keys but not for complex credential structures (OAuth tokens with refresh logic, kubeconfig with multiple contexts).

### 6.2 Temporary File (ModeTempFile)

ptlock creates a credential file in a secure temporary directory (`/tmp/ptlock-<random>/` with 0700 permissions), injects an env var or CLI flag pointing to it, and shreds the file on subprocess exit.

**Applicable to:** Tools that accept a credential file path via env var or flag — `GOOGLE_APPLICATION_CREDENTIALS=/tmp/ptlock-xxx/adc.json`, `KUBECONFIG=/tmp/ptlock-xxx/kubeconfig`.

**Tradeoff:** The credential exists on the filesystem (in tmpfs/RAM where possible) for the subprocess duration. More secure than permanent storage, less secure than pure env var injection.

### 6.3 Managed Path (ModeManagedPath) — Last Resort, Opt-In Only

> **⚠ This mode re-exposes plaintext credentials at well-known paths, contradicting Goal #1. It exists solely as a migration shim for tools with hardcoded config paths and no env var or file path override.**

ptlock writes the credential to the tool's expected config path (e.g., `~/.config/configstore/firebase-tools.json`), execs the subprocess, and shreds the file on exit.

**Applicable to:** Tools with hardcoded config paths and no env var override.

**Safeguards:**
- Requires explicit opt-in — see acknowledgment flow below
- Emits a warning on every use: `⚠ ManagedPath: credentials temporarily at <path> — visible to other processes`
- ptlock refuses to use ManagedPath if any other provisioning mode is viable for the tool

**Tradeoff:** Highest compatibility, lowest isolation. The credential is at a well-known path for the subprocess duration, visible to other processes. Mitigated by short TTL, immediate cleanup, and the opt-in requirement that makes users consciously accept the downgrade.

#### ManagedPath Acknowledgment Flow

ManagedPath requires a one-time per-tool acknowledgment that is persisted in config, so it works seamlessly through shims, shell sessions, and direct exec after the first acceptance.

**First use (interactive):**

```bash
$ ptlock import firebase
  Found: ~/.config/configstore/firebase-tools.json
  ⚠ firebase requires ManagedPath mode (no env var or file path override available).
  This temporarily writes plaintext credentials to the tool's config path during exec.
  Accept ManagedPath for firebase? [y/N] y
  ✓ Stored 1 credential for firebase
  ✓ ManagedPath acknowledged — saved to config
  ✓ Shredded original files
```

**Config persistence (written by `ptlock import` or `ptlock init`):**

```toml
[tools.firebase]
enabled = true
mode = "managedpath"
managed_path_acknowledged = true   # one-time, persisted
paths = ["~/.config/configstore/firebase-tools.json"]
```

**PATH shim generation (`ptlock init firebase`):**

```bash
# ~/.config/ptlock/bin/firebase (auto-generated)
#!/usr/bin/env bash
exec ptlock exec firebase -- /usr/bin/firebase "$@"
# No --allow-managed-path flag needed — acknowledgment is in config
```

**`ptlock shell` with mixed tools:**

```bash
$ ptlock shell --tools gcloud,kubectl,firebase
  🔐 ptlock: Touch ID required for 3 tools
  [Touch ID prompt]
  ⚠ firebase: using ManagedPath — credentials at ~/.config/configstore/firebase-tools.json during session
  [entering ptlock subshell]
```

**Direct exec without prior acknowledgment (non-interactive, e.g. CI script):**

```bash
$ ptlock exec firebase -- firebase deploy
  Error: firebase requires ManagedPath mode but managed_path_acknowledged is not set.
  Run: ptlock init firebase   (interactive acknowledgment)
  Or add to config: [tools.firebase] managed_path_acknowledged = true
```

The `--allow-managed-path` CLI flag is available as a one-shot override for scripts that cannot use the config-based acknowledgment:

```bash
$ ptlock exec --allow-managed-path firebase -- firebase deploy
```

> **⚠ Gap: Concurrent access is racy.** Two terminals running `ptlock exec firebase -- firebase deploy` simultaneously both write to the same managed path. When one finishes and shreds the file, the other's subprocess loses its credentials mid-execution. Mitigation: use `flock()` to enforce mutual exclusion on ManagedPath provisioning per tool, or automatically fall back to TempFile mode when concurrency is detected.

### 6.4 Strategy Selection Priority

For each tool, ptlock selects the most secure applicable strategy:

1. **ModeEnvVar** — if the tool supports credential env vars
2. **ModeTempFile** — if the tool supports a credential file path override
3. **ModeManagedPath** — fallback for hardcoded paths

Provisioners declare their preferred mode, but users can override via config.

---

## 7. Built-in Provisioners

### 7.1 Initial Set

| Tool | Executable | Mode | Env/Path | Notes |
|------|-----------|------|----------|-------|
| GCP / gcloud | `gcloud` | TempFile | `GOOGLE_APPLICATION_CREDENTIALS` | ADC JSON → temp file, env points to it |
| AWS CLI | `aws` | EnvVar | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Static keys or STS tokens |
| GitHub CLI | `gh` | EnvVar | `GITHUB_TOKEN` | PAT via env var |
| kubectl | `kubectl` | TempFile | `KUBECONFIG` | Full kubeconfig → temp file |
| Helm | `helm` | TempFile | `KUBECONFIG` | Shares kubectl's kubeconfig |
| Cloudflare Wrangler | `wrangler` | EnvVar | `CLOUDFLARE_API_TOKEN` | API token via env var |
| Claude Code CLI | `claude` | EnvVar | `ANTHROPIC_API_KEY` | API key via env var |
| Firebase CLI | `firebase` | ManagedPath | `~/.config/configstore/firebase-tools.json` | No env override; managed path |
| Codex CLI | `codex` | EnvVar | `OPENAI_API_KEY` | API key via env var |
| Gemini CLI | `gemini` | EnvVar | `GEMINI_API_KEY` / `GOOGLE_API_KEY` | API key via env var |
| curl (generic) | `curl` | EnvVar | User-configured | Generic wrapper for ad-hoc API calls |

### 7.2 Generic / Custom Provisioner

For tools not covered by built-in provisioners, users define a custom provisioner in the config file:

```toml
[tools.my-custom-tool]
executable = "my-tool"
mode = "envvar"

[tools.my-custom-tool.env]
MY_TOOL_API_KEY = "my-custom-tool/api-key"   # keychain lookup key

[tools.my-custom-tool.import]
scan_paths = ["~/.my-tool/credentials.json"]
scan_env = ["MY_TOOL_API_KEY"]
```

---

## 8. CLI Interface

### 8.1 Commands

```
ptlock import <tool>          Import existing credentials from disk into keychain
ptlock export <tool>          Decrypt and write credentials back to tool's expected path
ptlock init <tool>            Configure PATH shim (or alias) and provisioner for a tool
ptlock exec <tool> -- <cmd>   Authenticate, provision, exec, recapture, cleanup
ptlock shell [--tools ...]              Open interactive subshell with credentials provisioned
ptlock shell [--tools ...] -- <cmd>    Provision credentials, run <cmd>, cleanup on exit
ptlock status                 Show configured tools, TTLs, last auth time
ptlock list                   List all available provisioners (built-in + custom)
ptlock remove <tool>          Remove credentials from keychain and unconfigure
ptlock config                 Open config file in $EDITOR
ptlock agent start|stop|status  Manage the ptlock-agent daemon
```

### 8.2 Typical Workflow

**First-time setup for gcloud:**

```bash
# 1. Import existing credentials (scans known paths, encrypts to keychain, shreds originals)
$ ptlock import gcloud
  Found: ~/.config/gcloud/application_default_credentials.json
  Found: ~/.config/gcloud/credentials.db
  Encrypt and store in keychain? [Y/n] y
  ✓ Stored 2 credentials for gcloud
  ✓ Shredded original files

# 2. Initialize PATH shim
$ ptlock init gcloud
  Created shim: ~/.config/ptlock/bin/gcloud → ptlock exec gcloud --
  Ensure your PATH includes: export PATH="$HOME/.config/ptlock/bin:$PATH"
```

**Daily usage (transparent after setup):**

```bash
# This transparently triggers: auth → decrypt → provision → exec → cleanup
$ gcloud compute instances list
  🔐 ptlock: Touch ID required
  [Touch ID prompt]
  NAME         ZONE           STATUS
  my-instance  us-central1-a  RUNNING

# Subsequent commands within TTL window don't re-prompt
$ gcloud config list
  [no prompt, session still valid]
```

**Explicit exec (without alias):**

```bash
$ ptlock exec gcloud -- gcloud compute instances list
```

**Interactive subshell with multiple tools:**

```bash
$ ptlock shell --tools gcloud,kubectl,gh
  🔐 ptlock: Touch ID required for 3 tools
  [Touch ID prompt]
  [entering ptlock subshell — credentials provisioned]
  $ gcloud ...
  $ kubectl ...
  $ gh ...
  $ exit
  [credentials cleaned up]
```

**Non-interactive shell — run a command with credentials, then cleanup:**

```bash
# Launch VS Code with gcloud + kubectl credentials in its process tree
$ ptlock shell --tools gcloud,kubectl -- code .
  🔐 ptlock: Touch ID required for 2 tools
  [Touch ID prompt]
  [code launched — credentials provisioned until process exits]

# Run a script that needs multiple tools
$ ptlock shell --tools gcloud,kubectl -- make deploy
```

The `-- <cmd>` form provisions credentials into `<cmd>`'s environment, waits for it to exit, then runs cleanup. This is the recommended way to launch IDEs or long-running processes that need ptlock-managed credentials (see Open Question #9).

---

## 9. Configuration

### 9.1 Config File Location

```
~/.config/ptlock/config.toml
```

### 9.2 Schema

```toml
[auth]
backend = "touchid"           # "touchid" | "yubikey" | "system" (⚠ degraded)
auth_ttl = "15m"              # how long biometric auth remains valid before re-prompt
                              # controls the ptlock-agent session nonce lifetime
yubikey_slot = "2"            # PIV slot for YubiKey (Linux)

[store]
backend = "keychain"          # "keychain" | "secret-service" | "pass" (⚠ degraded)
keychain_name = "ptlock"      # macOS: dedicated keychain name
# Note: "system" auth and "pass" store are degraded security modes.
# They do not provide hardware-bound authentication guarantees.
# ptlock logs a warning on startup when these backends are active.

[exec]
tmpdir = "/tmp/ptlock"        # base directory for temp credential files
use_tmpfs = true              # mount tmpfs for temp files (Linux, requires root)
session_max_duration = "8h"   # max time a ptlock exec/shell session can run
                              # before credentials are revoked and cleanup runs
                              # (safety net for forgotten shells; 0 = unlimited)

# Built-in tool overrides
[tools.gcloud]
enabled = true
mode = "tempfile"             # override default mode
paths = [
  "~/.config/gcloud/application_default_credentials.json",
  "~/.config/gcloud/credentials.db",
]

[tools.kubectl]
enabled = true
mode = "tempfile"
paths = ["~/.kube/config"]

[tools.gh]
enabled = true
mode = "envvar"

# Custom tool definition
[tools.my-internal-api]
executable = "internal-cli"
mode = "envvar"
[tools.my-internal-api.env]
INTERNAL_API_TOKEN = "internal-api/token"
[tools.my-internal-api.import]
scan_paths = ["~/.config/internal-cli/auth.json"]
```

### 9.3 Shell Integration

> **⚠ Gap: Aliases only work in interactive shells.** Shell aliases are not expanded in Makefiles, scripts, `xargs`, `find -exec`, `env`, `nohup`, non-interactive SSH sessions, or — critically — when other tools spawn subprocesses (Terraform calling `gcloud`, Tilt calling `kubectl`, Helm calling `kubectl`). This is the most common developer use case: tools calling other tools.
>
> **Recommended approach: PATH shims.** Instead of aliases, `ptlock init` should generate thin wrapper scripts in `~/.config/ptlock/bin/` and prepend that directory to `$PATH`. Each shim locates the original binary and calls `ptlock exec <tool> -- /original/path "$@"`. This works in all execution contexts. 1Password Shell Plugins uses this approach successfully.

```bash
# ~/.config/ptlock/bin/gcloud (auto-generated by ptlock init)
#!/usr/bin/env bash
exec ptlock exec gcloud -- /usr/lib/google-cloud-sdk/bin/gcloud "$@"
```

```bash
# Fallback: ~/.config/ptlock/aliases.sh (for users who prefer aliases)
alias gcloud='ptlock exec gcloud --'
alias kubectl='ptlock exec kubectl --'
alias helm='ptlock exec helm --'
alias gh='ptlock exec gh --'
alias aws='ptlock exec aws --'
alias wrangler='ptlock exec wrangler --'
alias claude='ptlock exec claude --'
alias firebase='ptlock exec firebase --'
```

User adds to `.zshrc`:

```bash
# Recommended: PATH shims (works in scripts, Makefiles, subprocesses)
export PATH="$HOME/.config/ptlock/bin:$PATH"

# Alternative: aliases only (interactive shells only)
# source ~/.config/ptlock/aliases.sh
```

---

## 10. Security Model

### 10.1 Threat Model

| Threat | Mitigation |
|--------|-----------|
| Malicious process reads credential files | Files don't exist on disk except during exec window |
| npm supply chain attack exfiltrates env vars | Env vars scoped to subprocess only, not exported to shell |
| Stolen laptop (powered off) | Credentials encrypted in Keychain, require biometric to unlock |
| Stolen laptop (unlocked session) | Auth gate TTL limits exposure window; credentials not in memory when TTL expires |
| Process inspection (`/proc/<pid>/environ`) | On Linux, any same-UID process can read `/proc/<pid>/environ`. Env var mode is **not significantly more secure** than temp files against same-user attackers. Concrete mitigations: (1) set `PR_SET_DUMPABLE=0` on the child process via `prctl` to block `/proc/<pid>/environ` reads from non-root, (2) use a sanitized `execve` environment (only inject required vars, strip inherited secrets), (3) for high-sensitivity tools, default to TempFile in a `0700` dir rather than EnvVar. `ModeEnvVar` and `ModeTempFile` (with `0400` in `0700` dir) offer equivalent protection against same-user threats — document this clearly. |
| Memory exposure (swap/core dumps) | Decrypted credentials in Go heap memory may be copied by GC and swapped to disk. Mitigations: evaluate `memguard` library for fixed-address secret storage, disable core dumps via `RLIMIT_CORE=0`, use `mlock` for credential buffers where practical. Go's GC makes reliable scrubbing difficult — document as known limitation. |
| ptlock crash during exec | `ptlock-agent` daemon tracks active sessions by PID. On crash, agent detects stale PIDs and shreds orphaned temp files. Startup cleanup sweep (Section 10.3) provides additional best-effort recovery. |

### 10.2 Credential Lifecycle

```
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│ On Disk  │────▶│ Keychain │────▶│ In Memory│────▶│ Subprocess│
│(import)  │     │(at rest) │     │(decrypt) │     │ (env/file)│
└─────────┘     └──────────┘     └──────────┘     └─────┬─────┘
     │                                                    │
     ▼                                                    ▼
  Shredded                                           Shredded
  (import)                                          (on exit)
```

1. **Import:** ptlock reads the credential from disk, encrypts it into the keychain, **verifies the round-trip** (read back from keychain and compare), and only then shreds the original file. This prevents credential loss if the keychain write fails silently.
2. **At rest:** Credential exists only in the OS keychain, encrypted, requiring biometric to access.
3. **Exec:** ptlock decrypts the credential into process memory, provisions it to the subprocess (env var or temp file), and forks.
4. **Recapture:** On subprocess exit, the provisioner's `Recapture()` method checks whether the tool updated its credentials during execution (e.g. OAuth token refresh). If changes are detected, the updated credentials are re-imported into the keychain.
5. **Cleanup:** Temp files are shredded and env vars cease to exist with the process.

### 10.3 Startup Cleanup Sweep

On every ptlock invocation, a cleanup sweep runs to shred any orphaned temp files from previous crashed sessions:

```
/tmp/ptlock-*/ → detect stale directories (no active PID) → shred contents → remove
```

---

## 11. Cross-Platform Strategy

### 11.1 macOS (Primary)

- **Auth:** Touch ID via LocalAuthentication framework (`go-touchid` library)
- **Store:** macOS Keychain via `99designs/keyring` (KeychainBackend)
- **Temp files:** `/tmp/ptlock-<random>/` with `0700` directory permissions (note: macOS `/tmp` → `/private/tmp` is world-accessible with sticky bit; isolation comes from the `0700` permissions on the ptlock directory, not from `/tmp` itself)

### 11.2 Linux — Bare Metal / VM

- **Auth:** YubiKey FIDO2 `hmac-secret` extension or PIV challenge-response
- **Store:** GNOME Keyring via D-Bus Secret Service (`99designs/keyring` SecretServiceBackend), or `pass` (PassBackend)
- **Temp files:** tmpfs mount at `/tmp/ptlock/` (RAM-only, never touches disk)

### 11.3 Linux — Distrobox / OrbStack Containers

Containers are treated as untrusted environments. ptlock does **not** run inside the container. Instead:

- ptlock runs on the **host** and provisions credentials via env var injection at container creation time
- `distrobox enter` / `orb` can receive env vars from the host
- Credentials live in the host's keychain; the container never has access to the store

```bash
# Host provisions env vars into the container
ptlock exec gcloud -- distrobox enter devbox -- gcloud compute instances list
```

For tools requiring file-based credentials inside containers, ptlock can bind-mount a host tmpfs path into the container (Linux only, via mount namespace).

---

## 12. Tech Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | Go | Static binary, no runtime deps, proven by aws-vault. Cross-compiles to macOS + Linux. |
| Keychain abstraction | `99designs/keyring` | Multi-backend (Keychain, SecretService, KWallet, pass, file). Battle-tested in aws-vault. |
| Touch ID | `ansxuman/go-touchid` | Pure Go, LocalAuthentication framework, supports biometric-specific auth. |
| YubiKey | `go-piv` / `go-libfido2` | PIV for certificate-based auth, FIDO2 for hmac-secret. |
| CLI framework | `cobra` | Standard Go CLI framework, subcommand support, completion generation. |
| Config | `viper` + TOML | TOML for human-editable config, viper for env var / flag merging. |
| File shredding | Custom (overwrite + unlink) | Simple overwrite with random bytes before unlink. Not forensic-grade but sufficient for SSD/tmpfs. |

---

## 13. Project Structure

```
ptlock/
├── cmd/
│   └── ptlock/
│       └── main.go                 # CLI entrypoint
├── internal/
│   ├── auth/
│   │   ├── gate.go                 # Auth gate interface + session TTL
│   │   ├── touchid.go              # macOS Touch ID backend
│   │   ├── yubikey.go              # YubiKey FIDO2/PIV backend
│   │   └── system.go               # Fallback system password prompt
│   ├── store/
│   │   ├── store.go                # Credential store interface
│   │   └── keyring.go              # 99designs/keyring wrapper
│   ├── provision/
│   │   ├── provisioner.go          # Provisioner interface
│   │   ├── registry.go             # Provisioner registry + lookup
│   │   ├── envvar.go               # EnvVar provisioning strategy
│   │   ├── tempfile.go             # TempFile provisioning strategy
│   │   ├── managedpath.go          # ManagedPath provisioning strategy
│   │   └── tools/
│   │       ├── gcloud.go
│   │       ├── aws.go
│   │       ├── github.go
│   │       ├── kubectl.go
│   │       ├── wrangler.go
│   │       ├── claude.go
│   │       ├── firebase.go
│   │       ├── codex.go
│   │       ├── gemini.go
│   │       └── generic.go          # Config-driven custom provisioner
│   ├── agent/
│   │   ├── agent.go                # ptlock-agent daemon main loop
│   │   ├── socket.go               # Unix socket IPC server
│   │   ├── session.go              # Auth session TTL management
│   │   └── tracker.go              # Active PID tracking + orphan detection
│   ├── exec/
│   │   ├── runner.go               # Subprocess lifecycle + signal forwarding
│   │   ├── cleanup.go              # Shred + orphan sweep
│   │   └── recapture.go            # Post-exec credential recapture
│   ├── importer/
│   │   ├── scanner.go              # Filesystem + env var credential scanner
│   │   └── shred.go                # Secure file deletion
│   └── config/
│       ├── config.go               # Config schema + loading
│       └── aliases.go              # Shell alias file generation
├── config.example.toml
├── go.mod
├── go.sum
├── LICENSE
└── README.md
```

---

## 14. Implementation Phases

### Phase 1: Foundation

- Credential store abstraction over macOS Keychain
- Touch ID auth gate with session TTL
- `ptlock-agent` daemon — auth session management over Unix socket, PID tracking for orphan cleanup
- `ptlock import` — scan, encrypt, verify round-trip, shred for gcloud and kubectl
- `ptlock exec` — env var and temp file provisioning with signal forwarding
- Credential recapture (post-exec re-import of updated credentials, critical for gcloud OAuth)
- Cleanup engine with orphan sweep
- Config file parsing
- PATH shim generation (`ptlock init`)
- `ptlock shell` — both interactive subshell and `-- <cmd>` form (enables IDE workaround)

**Milestone:** `ptlock exec gcloud -- gcloud compute instances list` works end-to-end on macOS with Touch ID, including OAuth token refresh recapture. `ptlock shell --tools gcloud,kubectl -- code .` launches VS Code with provisioned credentials.

### Phase 2: Tool Coverage

- Built-in provisioners for all tools in section 7.1
- `ptlock status` and `ptlock list`
- Generic / custom provisioner support via config
- `ptlock export` — decrypt credentials back to tool's expected path
- Multiple credential profiles per tool (`ptlock exec gcloud:work -- ...`)
- `flock()` mutual exclusion for ManagedPath concurrent access

**Milestone:** Full daily-driver replacement for plaintext credential storage across all configured tools.

### Phase 3: Linux + Cross-Platform

- YubiKey FIDO2/PIV auth backend
- Linux Secret Service store backend
- tmpfs-based temp file isolation on Linux
- Container credential forwarding (Distrobox / OrbStack)
- `ptlock remove` — clean uninstall of credentials and config

**Milestone:** Same workflow on Debian notebook with YubiKey as on MacBook with Touch ID.

### Phase 4: Hardening

- Startup cleanup sweep for orphaned temp files
- Signal handling (SIGTERM, SIGINT, SIGHUP) with guaranteed cleanup
- Crash recovery (PID file tracking for watchdog)
- `ptlock audit` — report on credential access history
- Shell completion generation (zsh, bash, fish)

---

## 15. Open Questions

1. **ManagedPath race condition:** When ptlock writes to a tool's expected config path (e.g., `~/.config/gcloud/...`), another process could read it during the exec window. Is this acceptable, or should we require ModeTempFile/ModeEnvVar and refuse to support tools that only work with hardcoded paths?

2. **Auth session storage: RESOLVED.** The `ptlock-agent` daemon holds session state in memory, accessed over a Unix socket. Sessions are 256-bit nonces with a hard TTL (`auth_ttl`), invalidated on screen lock. Nonces are never persisted to disk — agent restart requires re-authentication. See §4.1 for the full handshake protocol, message types, and nonce lifecycle.

3. **Credential refresh:** Some credentials (OAuth refresh tokens) need periodic refresh. Should ptlock handle the refresh flow, or just store and serve whatever the user imported? Initial answer: store and serve only. The user runs `gcloud auth login` wrapped in ptlock to refresh, and ptlock re-imports the new credential.

4. **Multiple credential sets per tool:** E.g., work vs personal GCP projects. Current design assumes one credential per tool. Supporting named profiles (`ptlock exec gcloud:work -- ...`) adds complexity but may be needed. Defer to Phase 2.

5. **File shredding on SSD/APFS:** Overwrite-before-delete is not forensically effective on SSDs due to wear leveling and copy-on-write filesystems (APFS). tmpfs avoids this entirely. The `shred_passes` config option may give users false confidence. **Recommendation:** default to tmpfs on Linux; on macOS, document that the real protection is FileVault encryption-at-rest + short exposure window. Consider removing `shred_passes` or making the docs very explicit that it is best-effort, not a security guarantee.

6. **OAuth credential refresh (critical for gcloud):** gcloud uses a stored refresh token to obtain short-lived access tokens, and writes the new access token back to its credential store. If ptlock provisions credentials to a temp file, the refreshed tokens are lost on cleanup. Worse, if gcloud rotates the refresh token itself, the keychain copy goes stale. **Resolution:** the `Provisioner` interface now includes `Recapture()` (see Section 5.1) to detect and re-import updated credentials post-exec. Each provisioner must define what "changed" means for its tool.

7. **`credentials.db` is SQLite, not a flat file:** gcloud stores OAuth credentials in a SQLite database with associated journal files (`-wal`, `-shm`). Treating it as a raw byte blob for import/restore may corrupt state, especially if gcloud is running concurrently. The importer needs to handle SQLite databases atomically (e.g., using `.backup` command or copying while gcloud is not running).

8. **Long-running sessions and TTL expiry:** When a user runs `ptlock shell --tools gcloud,kubectl` and works for hours, what happens when the auth TTL expires? Options: (a) credentials remain provisioned until shell exit (TTL only gates initial access), (b) ptlock revokes credentials mid-session (secure but disruptive), (c) ptlock re-prompts biometric to extend the session. Option (a) is most practical — credentials are provisioned once and cleaned up on exit. The TTL gates new `ptlock exec` invocations, not already-active sessions.

9. **IDE and background process integration (partial Phase 1, full solution Phase 3):** VS Code, JetBrains, and other IDEs spawn background processes (extension hosts, language servers, Terraform/K8s extensions) that need credentials but are not launched from a terminal. Shell aliases and PATH shims don't help for IDE *background processes* that bypass `$PATH` entirely.

   **What Phase 1 covers (sufficient for daily-driver CLI use):**
   - **PATH shims** cover the integrated terminal in any IDE — when VS Code's terminal spawns `gcloud` or `kubectl`, the shim intercepts it.
   - **`ptlock shell --tools gcloud,kubectl -- code .`** (now in Phase 1, see §8.1 and §8.2) provisions credentials into the IDE's entire process tree, including background extensions. This is the recommended IDE workflow.
   - **Tools-calling-tools** (Terraform→gcloud, Helm→kubectl, Tilt→kubectl) work via PATH shims — these are CLI subprocesses, not IDE background processes.

   **What remains a gap:**
   - IDE background processes that use a **bundled binary** (e.g., JetBrains K8s plugin shipping its own kubectl) bypass both PATH shims and process-tree inheritance. These are rare but exist.
   - `ptlock shell -- code .` requires the user to launch the IDE from a terminal. Users who click the dock icon or use OS-level launchers don't get provisioned credentials.

   **Phase 3 plan:** Investigate `ptlock proxy` — a credential server over a Unix socket that IDE plugins could query directly. This is a meaningful feature that deserves its own design cycle.

10. **Credential backup and machine migration:** After import, the original files are shredded. If the Keychain is corrupted, the machine dies, or the user migrates to a new machine, all credentials are lost with no recovery path. **Recommendation:** add `ptlock export <tool>` that decrypts and writes credentials back to the tool's expected path (inverse of import). This also supports clean uninstallation via `ptlock remove`.

11. **Signal forwarding to child processes:** When ptlock wraps a subprocess via `ptlock exec`, it must forward signals (SIGINT, SIGTERM, SIGHUP) to the child process and wait for clean exit before running cleanup. Without this, Ctrl-C in a terminal would kill ptlock but leave the child process running (or vice versa), and cleanup would race with the child's shutdown.

12. **Config TTL ambiguity: RESOLVED.** The single `ttl` knob has been split into two distinct config keys:
    - `[auth] auth_ttl = "15m"` — how long the ptlock-agent session nonce remains valid before biometric re-prompt. Controls the Touch ID / YubiKey prompt frequency.
    - `[exec] session_max_duration = "8h"` — safety net maximum duration for any single `ptlock exec` or `ptlock shell` session. Credentials are revoked and temp files shredded when this expires. Set to `0` for unlimited (not recommended).

    These are independent: `auth_ttl` gates new credential requests to the agent; `session_max_duration` limits how long already-provisioned credentials remain active.

---

## 16. Gap Analysis — Prioritized Recommendations

The following table summarizes all identified gaps, ordered by priority. P0 items affect core architecture and should be resolved before Phase 1 implementation. P1 items should be addressed during Phase 1. P2 items can be deferred to Phase 2+.

| Priority | Gap | Section | Action |
|----------|-----|---------|--------|
| **P0** | Credential refresh/recapture | §5.1, §10.2, OQ#6 | `Recapture()` added to Provisioner interface. Each provisioner must detect and re-import credentials updated by the tool during exec. Design for gcloud (OAuth refresh) first. |
| **P0** | Daemon/agent architecture + socket auth | §4.1, OQ#2 | Design `ptlock-agent` as a first-class component with concrete socket protocol (see §4.1): `SO_PEERCRED` peer verification, per-session 256-bit nonces, biometric proof in agent process, session invalidation on screen lock. Handshake flow, message types, and nonce lifecycle are now specified. Must be in place before Phase 1 milestone. |
| **P0** | Multi-credential interface + atomicity | §5.1 | `Setup([]byte)` changed to `Setup(CredentialSet)` with versioned transactional bundles. All entries in a set are stored/restored atomically. SQLite-based stores use tool-aware export (`.backup`) rather than raw file copies. |
| **P1** | PATH shims over aliases | §9.3 | Replace alias-only approach with shim scripts in `~/.config/ptlock/bin/`. Works in Makefiles, scripts, subprocesses, and non-interactive shells. Keep aliases as a fallback option. |
| **P1** | Verify-before-shred on import | §10.2, OQ#10 | Round-trip verification (write to keychain → read back → compare) before shredding original files. Prevents credential loss on silent keychain failures. |
| **P0** | ManagedPath as opt-in only | §2, §6.3 | ManagedPath contradicts Goal #1. One-time per-tool acknowledgment persisted in config (`managed_path_acknowledged = true`). Wired through `ptlock import`, `ptlock init`, PATH shims, and `ptlock shell`. `--allow-managed-path` flag available as one-shot override. See §6.3 for full UX flow. |
| **P1** | Concurrent ManagedPath access | §6.3 | Add `flock()` mutual exclusion for ManagedPath provisioning. Detect concurrency and fall back to TempFile mode, or block with a timeout. |
| **P1** | `/proc/environ` concrete mitigations | §10.1 | Set `PR_SET_DUMPABLE=0` on child process, sanitize `execve` environment. For high-sensitivity tools, default to TempFile over EnvVar. |
| **P1** | Degraded backend warnings | §2, §9.2 | `backend="system"` and `store="pass"` marked as degraded security mode with startup warnings and `ptlock status` indicators. |
| **P1** | Signal forwarding | §4.1, OQ#11 | Forward SIGINT/SIGTERM/SIGHUP to child process, wait for clean exit, then run cleanup. |
| **P1** | SQLite credential handling | OQ#7 | Importer must handle `credentials.db` atomically — use SQLite `.backup` or copy only when gcloud is not running. |
| **P2** | Memory scrubbing | §10.1 | Evaluate `memguard` for fixed-address secret storage. Set `RLIMIT_CORE=0`. Document Go GC limitations for credential scrubbing. |
| **P2** | Credential export/migration | OQ#10 | Add `ptlock export <tool>` command (inverse of import). Supports machine migration and clean uninstall. |
| **P1** | IDE integration (partial) | OQ#9 | `ptlock shell --tools ... -- <cmd>` now in Phase 1 — provisions credentials into IDE process tree. PATH shims cover IDE integrated terminals. Remaining gap: IDE-bundled binaries and dock-launched IDEs. `ptlock proxy` planned for Phase 3. |
| ~~P2~~ | ~~Config TTL disambiguation~~ | ~~OQ#12~~ | **RESOLVED.** Config now uses `[auth] auth_ttl` (biometric re-prompt) and `[exec] session_max_duration` (credential lifetime safety net). Per-tool `ttl` removed. |
| **P2** | Shredding false confidence | OQ#5 | Remove or rename `shred_passes`. Document that SSD shredding is best-effort; real protection is FileVault + tmpfs + short exposure window. |

---

## 17. Prior Art and References

| Project | Relationship to ptlock |
|---------|----------------------|
| [aws-vault](https://github.com/99designs/aws-vault) | Direct inspiration. AWS-only, no biometric gate, Go + 99designs/keyring. ptlock generalizes this pattern to all CLI tools. |
| [1Password Shell Plugins](https://github.com/1Password/shell-plugins) | Closest feature match. Provisioner/importer model, biometric auth, 60+ tool plugins. Requires 1Password SaaS subscription. ptlock is local-only, vendor-free. |
| [ks](https://github.com/loteoo/ks) | Minimal macOS keychain CLI wrapper. No exec model, no provisioners, no biometric gate. |
| [99designs/keyring](https://github.com/99designs/keyring) | Go library. ptlock's credential store backend. |
| [go-touchid](https://github.com/ansxuman/go-touchid) | Go library. ptlock's macOS biometric backend. |
| macOS `security` CLI | Low-level keychain access. ptlock abstracts over this via the keyring library. |

---

## Appendix A: Provisioner Quick Reference

```
┌─────────────────────────────────────────────────────────────┐
│                    Provisioning Flow                        │
│                                                             │
│  ptlock exec <tool> -- <command>                            │
│       │                                                     │
│       ├─ 1. Auth Gate (Touch ID / YubiKey)                  │
│       │      └─ skip if session TTL still valid             │
│       │                                                     │
│       ├─ 2. Lookup provisioner for <tool>                   │
│       │                                                     │
│       ├─ 3. Decrypt credential from keychain                │
│       │                                                     │
│       ├─ 4. Provision (strategy depends on tool)            │
│       │      ├─ EnvVar:      set env, exec                  │
│       │      ├─ TempFile:    write tmpfile, set env, exec   │
│       │      └─ ManagedPath: write to tool path, exec       │
│       │                                                     │
│       ├─ 5. Wait for subprocess exit                        │
│       │      └─ forward SIGINT/SIGTERM/SIGHUP to child      │
│       │                                                     │
│       ├─ 6. Recapture (if provisioner supports it)          │
│       │      └─ detect updated creds → re-import to keychain│
│       │                                                     │
│       └─ 7. Cleanup                                         │
│              ├─ Shred temp files                             │
│              ├─ Shred managed path files                     │
│              └─ Env vars die with subprocess                 │
└─────────────────────────────────────────────────────────────┘
```
