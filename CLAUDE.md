# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

This repo is the docs-only umbrella of the panel-control ecosystem (org https://github.com/panel-control). The code was split out of this repo's former `control/` folder, with history, into:
- `contract` (config file schema, capability catalog, wire protocol, fixtures; tagged releases),
- `ha-control` (HA integration `panel_control`, HACS),
- `client-kindle` (Kindle EY21 agent and config booklet, hardware facts, probing docs).
Local clones live next to each other (`~/Userdata/Git/panel-control/<repo>`). `dashboard` (HA add-on + client) has no code yet, only `docs/future/dashboard.md` and `TODO.md`. Control is implemented and reviewed but not verified on the real device. Specs and plans in `docs/superpowers/` are historical: their paths refer to the old monorepo layout.

`TODO.md` is the source of direction for the Dashboard product (render the real HA dashboard server-side, send e-ink images, replay taps; KISS/YAGNI, plain HTTP image fetch).

## Architecture principle: modules, one repo each

Vision and rationale: `docs/vision.md`. Modules: *contract*, *control server* (`ha-control`), *dashboard server* (`ha-dashboard`, later), *clients* (`client-<platform>`, device variants as folders). Modules depend only on the contract (vendored per tagged release, never edited in the consumer), never on each other; Control and Dashboard each work without the other.

## Architecture principle: device-agnostic and modular

Devices must be exchangeable (Kindle first, later maybe Android or other e-readers). So:
- Define the device-agnostic contract of each product first (entity/capability model, wire protocol between HA and a device agent). The HA integration and the main screen only know the contract, never a device.
- Device specifics (Kindle lipc/sysfs paths, KUAL packaging, model quirks) live in a device-specific layer behind that contract, in its own folder.
- Capabilities are declared per device (e.g. warmth, lock), and HA only creates entities for what a device reports.
- Currently the only supported device is the Kindle Paperwhite 5th gen (EY21). Do not add paths or quirks for other models yet.

## Developing for the Kindle (low-power e-ink device)

These apply to code that runs on the Kindle itself, not to the server side.

- Keep the Kindle thin: do filtering, gap-filling, date normalization and aggregation in the proxy and send small, ready-to-render payloads. Subscribe only to the entities and events the page needs.
- Use ES5 and old-WebKit CSS. No modern JS or CSS features, and no frameworks.
- E-ink has slow refresh and ghosting. Avoid animations and transitions (the chart uses `animation: { duration: 0 }`). Update the DOM only on real changes, and prefer small targeted updates over re-rendering whole lists. `refreshScreen()` (a white flash) clears ghosting.
- Keep timers few and slow. Weather polls every 2h, and the clock reschedules itself to the next minute boundary rather than polling each second.
- Keep the connection cheap but robust: the app-level `ping`/`pong` heartbeat detects dead sockets, and on close the app reconnects after 10s. The proxy re-subscribes to HA after reconnects.
- Prefer small SVG icons and the already-bundled `chart.min.js`. Avoid large images and new heavy libraries.
- Backlight is set by writing to sysfs via Utild (`kindle.messaging`). Keep it dim or off by default to save battery and respect night mode.
- Because the app prevents standby, the battery drains fast; the README describes a battery-less power mod.