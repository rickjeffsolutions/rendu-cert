# RenduCert — System Architecture

**Version:** 2.1.4 (← the changelog says 2.1.3, one of these is wrong, will fix later)
**Last updated:** 2026-03-19 (yes I know it's been 6 weeks, Margaux stop pinging me)
**Author:** see git blame, it's mostly me and a few commits from Pietros that I had to partially revert

---

## Overview

RenduCert is a blockchain-adjacent (NOT blockchain, Thierry, please read this before the investor call) provenance and compliance platform for AOC/AOP wine appellations. We ingest structured boundary data from OIV, run spatial validation against declared parcels, and emit compliance events to TRACES NT via their absolutely cursed SOAP-ish API that hasn't changed since 2011.

The core loop: **ingest → normalize → validate → certify → emit**. Simple. Took 14 months to get here. 不要问我为什么.

---

## System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL SOURCES                           │
│                                                                     │
│   OIV DataFeed       Cadastre IGN       Vignobles Partenaires API   │
│   (SFTP, nightly)    (WFS 2.0)          (REST, flaky, see note 1)   │
└────────┬─────────────────┬──────────────────────┬───────────────────┘
         │                 │                      │
         ▼                 ▼                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        INGEST LAYER (Go)                            │
│                                                                     │
│   oiv_poller       ign_wfs_client       vp_adapter                  │
│   (runs 03:15 UTC) (on-demand)          (polling every 4h,          │
│                                          breaks on weekends ???)    │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                           raw_parcel_events
                           (Kafka topic, 12 partitions)
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     NORMALIZATION SERVICE (Python)                  │
│                                                                     │
│   - GeoJSON reprojection (everything → EPSG:4326, finally)          │
│   - Schema validation (Pydantic v2, migrated in Dec, painful)       │
│   - Deduplication via content-hash on (parcel_id, vintage_year,     │
│     declared_variety_code) — might be too aggressive, see #441      │
│                                                                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                       normalized_parcels
                       (Postgres 15, partitioned by appellation_code)
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   BOUNDARY VALIDATION ENGINE (Go)                   │
│                                                                     │
│   The real heart of the system. Validates that declared parcels     │
│   actually sit within registered appellation boundaries.            │
│                                                                     │
│   Steps:                                                            │
│   1. Load appellation polygon from boundary_cache (Redis, TTL 6h)   │
│   2. Point-in-polygon for each parcel centroid (S2 geometry lib)    │
│   3. Edge-case: parcels that straddle boundaries → SplitValidation  │
│      (this is 3% of cases and 90% of the support tickets)           │
│   4. Slope/aspect check against AOC dossier spec                    │
│      (INAO sends these as PDFs, Hamza wrote the extractor, MVP)     │
│   5. Produce ValidationResult with confidence score                 │
│                                                                     │
│   NOTE: confidence < 0.71 goes to manual review queue.             │
│   0.71 is not arbitrary, it's from the calibration run on the       │
│   2023 Bordeaux dataset. CR-2291 tracks making this configurable.   │
│                                                                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                    ▼                         ▼
         CERTIFIED (score ≥ 0.71)    REVIEW QUEUE (score < 0.71)
                    │                         │
                    │                  Manual review UI
                    │                  (React, see /apps/reviewer)
                    │                         │
                    └────────────┬────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    CERTIFICATION STORE                              │
│                                                                     │
│   Postgres (same cluster, different schema — yes I know, JIRA-8827) │
│   + immutable audit log in S3 (Parquet, partitioned by month)       │
│   + cert hashes anchored to Ethereum mainnet via anchor_service     │
│     (this is the "blockchain-adjacent" part Thierry keeps           │
│      misrepresenting in deck slides)                                │
│                                                                     │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 TRACES NT COMPLIANCE EMITTER (Python)               │
│                                                                     │
│   Emits CertificationEvent to TRACES NT (EU livestock/food          │
│   movement system — yes wine is in there, bureaucratie française).  │
│                                                                     │
│   Transport: SOAP over HTTPS (I'm so sorry)                         │
│   Auth: WS-Security with rotating X.509 cert                        │
│         cert rotation is manual right now, it expires June 2026     │
│         TODO: ask Dmitri about automating this before it ruins       │
│         someone's Friday                                            │
│                                                                     │
│   Retry logic: exponential backoff, max 7 attempts                  │
│   Dead letter queue: traces_dlq (Kafka)                             │
│   TRACES NT staging env: completely different behavior than prod,   │
│   don't trust test results (learned this the hard way in Feb)       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow: OIV Ingest Detail

The OIV publishes updated appellation boundary data via SFTP once nightly, nominally at 01:00 CET. In practice "01:00 CET" means anywhere from 00:47 to 03:20, plus there's a weekly full-refresh on Sunday that's about 4x larger and tanks our normalization throughput. oiv_poller handles this:

```
OIV SFTP
  └── /outgoing/boundaries/YYYYMMDD/
        ├── appellations_full.xml    ← Sunday only, ~800MB
        ├── appellations_delta.xml   ← daily, usually <20MB
        └── manifest.sha256
```

We verify the SHA-256 before doing anything. There was an incident in September where a partial upload got through and corrupted about 400 parcel records for Alsace. Alsace. Of all regions. Konrad was not amused.

The XML schema is OIV's own thing, partially documented in `docs/oiv_schema_notes.md`. "Partially" because pages 12-17 of their spec PDF are in a font that doesn't render and even the OIV helpdesk doesn't know what those fields are supposed to mean (ticket open since March 14, response time: ∞).

---

## Boundary Validation: Edge Cases

### Parcels Straddling Appellation Boundaries

This happens more than it should. Especially in:
- Côte de Nuits / Côte de Beaune border zone
- Saint-Émilion / Pomerol (contentious historically, still contentious in our logs)
- Any AOC that shares a ridge line with another AOC

When `overlap_ratio > 0.15` (parcel area that falls outside the declared appellation), we invoke `SplitValidator`. It attempts to determine if the out-of-boundary portion is:
1. Road / water / non-viticultural — ignore it
2. Belongs to an adjacent compatible appellation — flag for producer review
3. Just wrong — VALIDATION_FAIL

The 0.15 threshold came from Margaux's analysis on the 2022 vintage dataset. There's a comment in `boundary/split_validator.go` that says 0.12 would be better but we haven't re-run the calibration. TODO sometime.

### Variety Code Discrepancies

INAO maintains an official variety list. OIV maintains a different official variety list. They disagree on approximately 340 varieties. We maintain a crosswalk table (`variety_xref`) that is the most depressing piece of infrastructure in this entire system. Last updated by hand by me at 2am on a Tuesday. 수작업으로 유지됩니다. It shows.

---

## TRACES NT Compliance Event Schema

Per DG SANTE integration spec v3.2 (the one from 2024, not the 2022 one that's still on their website):

```json
{
  "eventType": "APPELLATION_CERTIFICATION",
  "schemaVersion": "3.2",
  "certificationId": "<uuid>",
  "appellationCode": "<INAO code>",
  "producerEori": "<EORI number>",
  "parcelRefs": ["<parcel_id>", ...],
  "vintageYear": 2024,
  "certifiedVolume_hl": 0.0,
  "validationScore": 0.0,
  "issuedAt": "<ISO8601>",
  "anchorTxHash": "<ETH tx hash or null>",
  "emittedBy": "renducert/2.1.3"
}
```

Note `emittedBy` hardcodes 2.1.3. Haven't fixed this. It's in `traces/emitter.py` line 84. Yes I see it.

The `certifiedVolume_hl` is NOT validated by TRACES NT on ingest. They told us they validate it. They do not. We found this out during the DG SANTE audit in January. Everything was fine but I aged three years that week.

---

## Infrastructure

| Component | Tech | Hosted | Notes |
|---|---|---|---|
| Ingest (OIV poller etc.) | Go 1.22 | GCP Cloud Run | scales to zero, cold starts sometimes miss the OIV window |
| Message bus | Kafka (Confluent Cloud) | managed | |
| Normalization | Python 3.12 | GCP Cloud Run | |
| Boundary Validation | Go 1.22 | GKE (always-on) | can't afford cold starts here |
| Certification Store | Postgres 15 | Cloud SQL | |
| Audit Log | Parquet/S3 | GCS (S3-compat) | |
| Ethereum anchoring | custom Go service | GKE | |
| TRACES NT Emitter | Python 3.12 | GKE | SOAP needs persistent HTTP session, can't use Cloud Run |
| Review UI | React 18 | Vercel | Pietros owns this |
| Redis (boundary cache) | Redis 7 | Memorystore | |

prod credentials are in 1Password vault "renducert-prod". If you don't have access ask me or Fatima.
(there's also a `config/prod.yaml.bak` in the repo that has some of them, that file should NOT be there, JIRA-9103, haven't deleted it yet because I'm scared)

---

## Known Issues / Things That Should Be Fixed Before We Scale

1. **OIV cold start window miss** — if Cloud Run takes >40s to cold start, the poller misses the OIV SFTP window and we get yesterday's data. Happens maybe 1-2x/month. Mitigated by retry logic but annoying. Filed as #887.

2. **Sunday full-refresh throughput** — normalization falls behind by ~90 minutes on Sunday. Not a real problem yet but will be.

3. **Variety crosswalk maintenance** — needs to be automated against OIV/INAO APIs. Currently a human (me) doing it. Not sustainable.

4. **TRACES NT cert expiry** — June 14 2026. Put it in your calendar. Everyone. Now.

5. **Same Postgres cluster for normalized_parcels and cert store** — yes I know. JIRA-8827 has been open since Q3 2024. The migration plan exists. Nobody has done it.

6. **`prod.yaml.bak`** — see above. ja, ich weiß.

---

## что дальше / Roadmap Adjacent Thoughts

The next big thing is probably the négociant multi-producer flow — right now we only model direct producer → appellation, but négociants aggregate from multiple producers and the traceability gets complicated. I have notes in `docs/negociant_flow_draft.md` (very draft, don't share externally).

Also Pietros wants to add ML-based fraud scoring on top of the validation pipeline. I'm not against it but we need to agree on what "fraud signal" even means before we start training anything. Meeting scheduled, rescheduled, rescheduled again.

---

*if something in here is wrong, open a PR, don't @ me at 11pm on Signal again*