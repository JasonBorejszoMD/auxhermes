# PROJECT_NOTES — AuxHermes

Inbox and structure notes for the Hermes project. Not authority. Rule: AuxMemory #1256.

## Structure

- `bridge/` — the Hermes gateway bridge (`hermes-bridge.ts`, `hermes-delegate.ts`):
  drives the long-horizon Hermes agent over the TUI gateway JSON-RPC/WebSocket protocol.

## Provenance

Moved 2026-12-07 from `/srv/auxilium/projects/AuxAgent/flue-harness/src/`, where a
Hermes bridge did not belong in a Flue harness repo. The originals remain in place
until the AuxAgent repo is cleaned in a later pass.

## Open items

- [ ] Decide whether bridge/ gets its own git repo or joins a shared Hermes repo.
- [ ] Remove the originals from AuxAgent/flue-harness once this copy is accepted.
