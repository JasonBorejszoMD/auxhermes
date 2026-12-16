<p align="center">
  <img src="assets/auxilium-logo.png" alt="Auxilium Nanotech" width="140"><br>
  <strong>Auxilium Nanotech</strong>
</p>

# AuxHermes

The Hermes orchestration project: long-horizon agent integration.

- `bridge/` - FlueBridge, the Hermes->Flue bridge: gateway bridge (JSON-RPC
  over WebSocket) and the delegate tool.

Moved from the Flue harness repo on 2026-12-07. See PROJECT_NOTES.md.

All orchestration testing and model testing was done via KoboldCpp, with the added
OpenCode GO provider and KoboldCpp's built-in engine used to load the offline
models.
Vision testing was not included; vision-based tests will be added soon.

> This GitHub release - from the Flue side, the Pi side and the Hermes side - is
> posted in the spirit of the SubQ Savant competition.
