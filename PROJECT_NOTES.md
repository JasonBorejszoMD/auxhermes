# PROJECT_NOTES — AuxHermes

Inbox and structure notes for the Hermes project. Not authority. Rule: AuxMemory #1256.

## Structure

- `bridge/` — FlueBridge (`fluebridge.ts`, `hermes-delegate.ts`): the Hermes gateway bridge.
  drives the long-horizon Hermes agent over the TUI gateway JSON-RPC/WebSocket protocol.
  This bridge is our own development (built in the SATOR sessions), not vendor code -
  it is the long-horizon counterpart to PiBridge, which is the short-horizon bridge.
  Both bridges are current and kept; unlike the Pi sidecar, nothing here is retired.

## Provenance

Moved 2026-12-07 from `/srv/auxilium/projects/AuxAgent/flue-harness/src/`, where a
Hermes bridge did not belong in a Flue harness repo. The originals remain in place
until the AuxAgent repo is cleaned in a later pass.

## Open items

- [ ] UPSTREAM: the currently available stable Hermes installer does not support the gateway/bridging surface our bridge needs (we run a patched tree, patch captured in AuxFlue/bridge/hermes/patches/). Worth raising with the Hermes maintainers so the stable release carries it. Owner reports upstream - agents do not post to external communities autonomously.

- [ ] Decide whether bridge/ gets its own git repo or joins a shared Hermes repo.
- [ ] Remove the originals from AuxAgent/flue-harness once this copy is accepted.
