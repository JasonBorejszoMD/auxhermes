<p align="center">
  <img src="assets/auxilium-logo.png" alt="Auxilium Nanotech" width="140"><br>
  <strong>Auxilium Nanotech</strong>
</p>

# AuxHermes

**The Hermes side of the AuxFlue agent fabric.** AuxFlue is the harness that
creates isolated sandboxes and runs Pi and Hermes agent sessions inside them;
AuxHermes is the Hermes integration that ships in its own repository - the
gateway bridge in the opposite direction, from Hermes into Flue.

> Part of the AuxFlue family - see [AuxFlue](https://github.com/JasonBorejszoMD/auxflue)
> for the framework itself, its sandbox isolation, authority model and
> qualification suites.

> AuxFlue is Auxilium's harness built on the [Flue](https://github.com/withastro/flue)
> framework - not a replacement for it. Flue provides the agent/sandbox
> foundation; AuxFlue adds our isolation layer, authority model, bridges and
> qualification suites on top.

## What is in here

- `bridge/` - the Hermes -> Flue gateway bridge:
  - `fluebridge.ts` - JSON-RPC over WebSocket to the Hermes TUI gateway.
  - `hermes-delegate.ts` - the Flue tool that delegates work to Hermes.
  - `SHA256SUMS` - integrity hashes of the bridge files.

## Requirements

- Hermes with the TUI gateway surface enabled. The current stable Hermes
  release does not yet expose the bridging surface this bridge needs - we run a
  patched tree, and the patch is captured in
  `AuxFlue/bridge/hermes/patches/hermes-web-server-gateway.patch`.
- Node >= 22 (WebSocket supplied by the runtime).

## Where this fits

```text
AuxFlue  - the harness: sandboxes, bridges, authority, qualification
  ├── AuxPi     - Pi side:     FlueBridge evidence recorder
  └── AuxHermes - Hermes side: gateway bridge and delegate tool   (this repository)
```

- [AuxFlue](https://github.com/JasonBorejszoMD/auxflue) - the framework.
- [AuxPi](https://github.com/JasonBorejszoMD/auxpi) - the Pi side.

All orchestration and model testing was done via KoboldCpp, with the added
OpenCode GO provider and KoboldCpp's built-in engine used to load the offline
models. Vision testing was not included; vision-based tests will be added soon.

## Built with SubQ Savant

This project is developed with SubQ Savant as part of the AuxFlue agent
fabric.

> This GitHub release - from the Flue side, the Pi side and the Hermes side - is
> posted in the spirit of the SubQ Savant competition.
