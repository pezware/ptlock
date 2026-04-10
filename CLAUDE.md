# AGENT.md

Guidance for any coding agent (Codex, Claude, or collaborators) touching this repository. This is the canonical reference for the development in `CLAUDE.md`.

## Development Principles
0. **Create a Fresh Branch Per Step**
   - Start each checklist item by branching off the latest `main` (e.g., `git checkout -b step-02-platform-config`).
   - Keep one logical step per branch; delete/merge the branch once the change lands.

1. **Review Before You Write**
   - Re-read `docs/blueprint.md`, the relevant module docs, and `CLAUDE.md` before each task.
   - Confirm which tiny checklist item (tracked in `STATUS.md`) you are completing.

2. **Work in Tiny, Auditable Steps**
   - Make the smallest possible change that moves one checklist item forward.
   - Keep diffs self-contained (code + docs + config) so they are easy to review and revert.

3. **Add or Update Tests Every Time**
   - Unittest tests. integration harness scripts, or integration tests to cover the new behavior.
   - Start a docker image in orbstack to run e2e tests

4. **Mandatory Sub-Agent/Peer Review**
   - Launch a reviewing agent (or pair with a teammate) on every change set. Capture findings and fix them immediately.
   - Do not merge until the reviewer signs off and tests are green.

5. **Update STATUS + Docs**
   - Check off the completed item in `STATUS.md` and note any follow-up needed.
   - If architecture assumptions changed, update `docs/blueprint.md` and this file/`CLAUDE.md` to keep guidance fresh.

6. **Commit Discipline**
   - One logical step per commit with descriptive messages (“Step 2: add ptlock config loader”).
   - Never mix multiple checklist items in the same commit.

By looping through **review → tiny change → tests → sub-agent review → status update**, we keep the rewrite safe, traceable, and easy to hand off.

## Key Documents

- [Design Proposal](docs/ptlock-design-proposal.md) — architecture, interfaces, threat model, gap analysis
- [Go Guidelines](docs/go-guidelines.md) — modern Go best practices by version (adapted from JetBrains GoLand). Use features up to the version declared in `go.mod`.

## Go Style

- Follow [docs/go-guidelines.md](docs/go-guidelines.md) for all Go code in this repo
- Prefer modern stdlib packages (`slices`, `maps`, `cmp`) over manual loops
- Use `errors.Is`/`errors.As` (or `errors.AsType` on Go 1.26+), never bare `==` on errors
- Use `t.Context()` in tests (Go 1.24+), not `context.Background()`
