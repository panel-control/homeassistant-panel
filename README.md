# Panel Control

Intuitive, versatile and configurable wall-panel application for Home Assistant. Turn spare screens (first: Kindle e-readers) into HA wall panels.

> Inspired by [1RandomDev/kindle-smarthome-dashboard](https://github.com/1RandomDev/kindle-smarthome-dashboard), all credit for the original project goes to them.

This repo is the umbrella: vision, architecture docs and roadmap. The code lives in one repo per module under the [panel-control](https://github.com/panel-control) org (see [docs/vision.md](docs/vision.md)):

| Module | Repo | Status |
|---|---|---|
| Contract (config file, capability catalog, wire protocol) | [contract](https://github.com/panel-control/contract) | v1.1.0 |
| Control server (HA integration, HACS) | [ha-control](https://github.com/panel-control/ha-control) | implemented, on-device verification pending |
| Kindle clients (EY21 first) | [client-kindle](https://github.com/panel-control/client-kindle) | implemented, on-device verification pending |
| Dashboard server (HA add-on) | `ha-dashboard` | not started, see [docs/future/dashboard.md](docs/future/dashboard.md) |

## Quick start (Control)

Needs: HA 2026.10+, a jailbroken Kindle PW1 (EY21) with KUAL and SSH, and HA reachable from the Kindle **by IP**.

1. HA: HACS -> Custom repositories -> `https://github.com/panel-control/ha-control` (Integration) -> Download "Panel Control" -> restart HA.
2. Settings -> Devices & services -> Add integration -> "Panel Control" -> name it, note the **URL** (must contain an IP) and the **5-word passphrase**.
3. Kindle: clone [client-kindle](https://github.com/panel-control/client-kindle), `sh ey21/deploy.sh <ssh-host>`, write `/mnt/us/extensions/panel-control/config` with `url=` and `token=` (or use the booklet), KUAL -> Panel Control -> Start. Details in [ey21/README.md](https://github.com/panel-control/client-kindle/blob/main/ey21/README.md).

## Docs

Designs: [docs/superpowers/specs/](docs/superpowers/specs/), implementation plans: [docs/superpowers/plans/](docs/superpowers/plans/) (historical: written when everything lived in this repo, paths refer to the old monorepo layout), later work: [docs/future/](docs/future/), ideas: [TODO.md](TODO.md).

Development devices: Kindle Paperwhite 5th gen (EY21), Kindle Paperwhite 12th gen. Only the EY21 is supported so far.
