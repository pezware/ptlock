# ptlock

Portable Terminal Lock for CLI Credentials.

ptlock ensures your CLI tool credentials never persist as plaintext on disk. It encrypts them in the OS-native credential store (macOS Keychain, Linux Secret Service), gates access behind biometric or hardware key authentication (Touch ID, YubiKey), and materializes secrets only for the lifetime of the subprocess that needs them.

## Who is this for?

**Terminal-first developers** who use CLI tools daily — `gcloud`, `aws`, `kubectl`, `gh`, `helm`, `wrangler`, `firebase`, and others — and want to stop leaving API keys, OAuth tokens, and certificates as plaintext files scattered across their home directory.

ptlock is a **single-user, single-machine, local-only** tool. No SaaS accounts, no cloud sync, no vendor lock-in. One static binary that talks to your OS keychain and your hardware.

### ptlock is designed for you if you:

- Work primarily in the terminal and shell scripts
- Use multiple CLI tools that each store credentials differently
- Want biometric-gated access to all your CLI credentials
- Care about credential hygiene but don't want to change your workflow

### ptlock is not designed for:

- IDE-only workflows where tools are never invoked from a terminal (partial support via `ptlock shell`, but not the primary use case)
- Team or shared credential management
- Secret rotation or lifecycle management
- CI/CD environments (ptlock requires interactive biometric auth)

## How it works

```
you type:   gcloud compute instances list
ptlock:     [Touch ID prompt] → decrypt from keychain → provision → exec → cleanup
you see:    NAME         ZONE           STATUS
            my-instance  us-central1-a  RUNNING
```

After one-time setup, your tools work exactly as before — ptlock is transparent. Credentials exist in memory only for the duration of the command.

## Status

**Pre-alpha / Design phase.** See [docs/ptlock-design-proposal.md](docs/ptlock-design-proposal.md) for the full design proposal.

## License

TBD
