# portal-public-config

Dual-form microservice serving public portal configuration (retired sandbox endpoint and public overview fallback).

## Forms

- **Form B (Primary)**: Cloudflare Worker (`workers/portal-public-config-edge`, TypeScript + Hono) deployed to `portal-public-config-edge`.
- **Form A (Cold-standby fallback)**: Minimal Go 1.25 `net/http` service (`cmd/portal-public-config`), packaged as a distroless container image on GHCR (`ghcr.io/ai-workspace-services/portal-public-config`), scaled to `replicas: 0` in K3s.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness probe returning runtime identity |
| `GET` | `/readyz` | Readiness probe |
| `GET` | `/api/internal/sandbox/guest` | Returns `410 Gone` (`sandbox_retired`); checks `INTERNAL_SERVICE_TOKEN` when configured |
| `GET` | `/api/internal/public-overview` | Returns public overview user count fallback; checks `INTERNAL_SERVICE_TOKEN` when configured |

## License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

- **Primary License**: [Apache-2.0](LICENSE)
- **Supplemental Addendum**: [NO CLAUDE License (`MITNC-1.0`)](LICENSE-MITNC-1.0) (upstream reference: <https://github.com/the-shop/mitnc>)
- **SPDX Expression**: `Apache-2.0 AND LicenseRef-MITNC-1.0`

The supplemental `MITNC-1.0` addendum applies to Shipyard original works and modifications only. It is a source-available addendum (not OSI-approved open source); existing upstream and third-party license notices remain intact.
