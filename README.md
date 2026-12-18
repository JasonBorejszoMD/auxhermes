<p align="center">
  <img src="assets/auxilium-logo.png" alt="Auxilium Nanotech" width="140"><br>
  <strong>Auxilium Nanotech</strong>
</p>

# AuxHermes

The Hermes orchestration project: long-horizon agent integration.

- `bridge/` - FlueBridge, the Hermes->Flue bridge: gateway bridge (JSON-RPC
  over WebSocket) and the delegate tool.

## Requirements

- Hermes with the TUI gateway surface enabled. The current stable Hermes
  release does not yet expose the bridging surface this bridge needs - we run a
  patched tree, and the patch is captured in
  `AuxFlue/bridge/hermes/patches/hermes-web-server-gateway.patch`.
- Node >= 22 (WebSocket supplied by the runtime).

All orchestration testing and model testing was done via KoboldCpp, with the added
OpenCode GO provider and KoboldCpp's built-in engine used to load the offline
models.
Vision testing was not included; vision-based tests will be added soon.

## Built with SubQ Savant

This project is developed with SubQ Savant as part of the AuxFlue agent
fabric.

> This GitHub release - from the Flue side, the Pi side and the Hermes side - is
> posted in the spirit of the SubQ Savant competition.
