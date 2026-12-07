# Vision: a modular wall-panel ecosystem for Home Assistant

Status: agreed direction (2026-12-07). Replaces the earlier "two products in one repo, nothing shared" rule. Details of each module stay in that module's repo.

## Goal

Turn spare screens (first: Kindle e-readers, later Android tablets and other devices) into Home Assistant wall panels, in two independent ways:

- **Control**: the device's hardware shows up in HA as a device with entities (frontlight, battery, keep-awake, refresh, ...).
- **Dashboard**: a real HA dashboard is shown on the device (rendered on the server, displayed by a thin client).

Every part is exchangeable: another device, another server-side implementation, or only one of the two features, without touching the rest.

## Modules, one repository each

| Module | Repo (proposed) | Contains | Depends on |
|---|---|---|---|
| **Contract** | `panel-contract` | The device-agnostic agreements: device config file schema, capability catalog, client-server wire protocol (JSON Schemas, normative prose, golden fixtures, conformance tests), versioning and changelog. No runtime code. | nothing |
| **Control server** | `panel-control-ha` | HA custom integration `panel_control`: pairing, HTTP endpoints, entities created from what a device declares. HACS-installable. | contract |
| **Dashboard server** | `panel-dashboard-ha` | HA add-on/integration that renders a chosen HA dashboard (headless browser), serves e-ink-ready images, replays taps. Not started. | contract |
| **Clients** | `panel-client-<platform>`, e.g. `panel-client-kindle`, later `panel-client-android` | Apps for end devices. One repo per platform family, device variants (Kindle models, Android versions) are folders inside it. Each client implements the contract for one or both features. | contract |
| **Umbrella** | `homeassistant-panel` (this repo) | Vision, architecture docs, roadmap/TODO, links to all modules. No code. | none |

Rules:
- A module depends only on the contract, never on another module. Server and clients meet only through the contract.
- Control and Dashboard are conceptually separate. A client may implement both in one app or as two apps; nothing requires either.
- Device variants live inside the client repo of their platform (`kindle/ey21/`, ...). The server side never knows a device model, only declared capabilities.
- Hardware facts and probing notes belong to the client repo of the device they describe.
- New platform repos are created when work on them starts, not before.

## The contract

One versioned repo, three kinds of agreement:
1. **Device config file**: the plain-text file that points a device at its server and holds the token. Same format on every device, only its location differs per device.
2. **Capability catalog**: which hardware capabilities exist, with types, units and semantics. Devices declare a subset; the server creates entities only for those.
3. **Wire protocols**: one section per feature (control now, dashboard later), each with schemas, fixtures and error codes.

Consumption: contract releases are tagged (semver, plus the integer `contract` version on the wire). Each consuming repo keeps a vendored copy under `contract/` with a recorded version and a check that fails when it differs from the tagged release. No package registry, no submodules (HACS and device installers cannot use them). Each repo runs the golden fixtures against its own implementation. A breaking change bumps the wire `contract` integer, and servers should accept the previous one for a while.

## Install experience

- **HA side, Control**: add the repo as a HACS custom repository (later: HACS default store), Download, restart, add the integration, read the URL and the 5-word passphrase.
- **HA side, Dashboard**: add the repo URL as an HA add-on repository, install the add-on in one click.
- **Device side**: a release asset per client (Kindle: zip for KUAL plus the optional config booklet; Android: APK), a one-line deploy/install doc, config created from the pairing output.
- Each release is self-contained: the zip/HACS tree already includes the vendored contract.

## Out of scope for now

Pairing flows beyond the passphrase, discovery (mDNS), a shared user-visible "Panel" umbrella integration in HA, anything about the Dashboard design beyond `docs/future/dashboard.md`.
