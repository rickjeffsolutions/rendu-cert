# RenduCert

> Certificación y trazabilidad para productos de origen controlado — porque alguien tiene que hacerlo bien.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://ci.renducert.internal)
[![Integrations](https://img.shields.io/badge/integrations-3%20active-blue)](./docs/integrations.md)
[![IGP Boundary Support](https://img.shields.io/badge/IGP%20boundary-supported-orange)](./docs/igp.md)
[![TRACES NT](https://img.shields.io/badge/TRACES%20NT-v3.1-blueviolet)](./docs/traces.md)
[![License](https://img.shields.io/badge/license-EUPL--1.2-lightgrey)](./LICENSE)

---

Gestión de certificados de origen, DOC/DOP validation, and cross-border movement documents for the Iberian agri-food sector. Initially built for a single cooperative in Extremadura, now handling ~40k certs/year across three integrations. Don't ask me how we got here.

## What's new (v2.4.x)

- **TRACES NT v3.1 integration** — finally. This took forever, the v3.1 API docs from DG SANTE were a nightmare and half the endpoints weren't even live until March. See [#RC-441](./docs/traces.md) for the full pain.
- **Real-time Iberian DOC feed** — live feed from INDO and IVDP registries for DO Rioja, DO Porto, DO Douro, and about 15 others. Replaces the horrible cron-based scraper Beatriz wrote in 2023 that kept dying on weekends.
- **IGP boundary support** — you can now attach IGP polygons to certificate records and validate producer coordinates against them. Needed this for the Ternera de Extremadura folks anyway. Still rough around the edges but it works.
- Bumped active integrations from 2 → 3 (MAPA, FEGA, TRACES NT)

## Integrations

| System | Status | Version | Notes |
|--------|--------|---------|-------|
| MAPA REGEPA | ✅ Active | v2 | stable, no issues |
| FEGA SIGPAC | ✅ Active | v4.1 | watch out for the April boundary refresh |
| TRACES NT | ✅ Active | **v3.1** | as of 2026-05-12, replaces v2.9 shim |

<!-- was 2 integrations before the TRACES NT v3.1 migration landed — see issue RC-441, closed 2026-05-09 -->

TRACES NT v3.1 adds support for composite IMSOC bundles which we needed for the Galician shellfish certificates. Previous integration was a v2.9 compatibility shim that Tomás hacked together in like a weekend and honestly it held up longer than expected.

## Features

- Certificate generation (PDF/XML) for DO, DOP, IGP, and TSG designations
- **Real-time Iberian DOC feed** — live registry sync from INDO, IVDP, CCPAE, and CRDO bodies
- TRACES NT v3.1 — full IMSOC bundle support, health attestations, third-country movements
- **IGP boundary validation** — GeoJSON polygon support, coordinate-in-boundary checks, producer registry cross-reference
- Multi-country export packets (ES, PT, FR currently; DE is half-done, blocked on #RC-512)
- Audit trail with qualified eIDAS timestamps
- Bulk operations up to ~5000 certs (above that you'll hit the FEGA rate limits, we know, it's on the list)

## Getting started

```bash
git clone git@github.com:renducert/rendu-cert.git
cd rendu-cert
cp .env.example .env   # fill in your MAPA and FEGA credentials at minimum
docker compose up -d
```

TRACES NT credentials need to be requested separately from DG SANTE — there's no self-service. Ask me or Paloma if you need a test environment account. The sandbox has been flaky since January but it mostly works.

## Configuration

Minimal `.env` for development:

```
RENDUCERT_ENV=development
MAPA_API_KEY=...
FEGA_CLIENT_ID=...
FEGA_CLIENT_SECRET=...
TRACES_NT_CLIENT_ID=...
TRACES_NT_ENDPOINT=https://tracesnt.ec.europa.eu/api/v3.1
IGP_REGISTRY_FEED_INTERVAL=300
DOC_FEED_REALTIME=true
```

For the real-time DOC feed to work you need `DOC_FEED_REALTIME=true` and a valid INDO/IVDP API subscription. The feed credentials are separate from the main MAPA ones, yeah I know, I don't make the rules.

IGP boundary data lives in `./data/igp/` as GeoJSON. We pull updates quarterly from the EU's DOOR database — there's a script for it in `./scripts/refresh_igp_boundaries.sh`. Run it before any major release.

## Docs

- [Integration guide](./docs/integrations.md)
- [TRACES NT v3.1 setup](./docs/traces.md) ← start here if you're setting up TRACES
- [IGP boundary validation](./docs/igp.md)
- [DOC real-time feed](./docs/doc-feed.md)
- [Certificate schema reference](./docs/schema.md)
- [Deployment](./docs/deployment.md)

## Known issues / honest notes

- The FR export packet is mostly working but the `attestation_sanitaire` field mapping is wrong for certain shellfish categories. No one has complained yet. (#RC-489)
- IGP polygon validation has a known edge case with enclaves (looking at you, Condado de Huelva subzone). Workaround in the docs.
- TRACES NT v3.1 sandbox randomly rejects valid bundles with HTTP 422 — it's a server-side bug, DG SANTE says "known issue". Retry logic handles it but it's annoying.
- Bulk export above ~2000 certs will occasionally timeout on the PDF renderer. Investigating. (#RC-501)

<!-- TODO: write proper troubleshooting guide, Andrés keeps asking. maybe this week -->

---

Licencia EUPL-1.2. Para preguntas comerciales, escribid a cert@renducert.eu.