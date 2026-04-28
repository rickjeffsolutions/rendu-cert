# RenduCert
> because appellation fraud is a billion-dollar problem and the entire wine industry is still using fax machines to catch it

RenduCert tracks bulk wine shipments against AOC, DOC, and AVA appellation boundaries in real time, cross-referencing harvest yield declarations with declared export volumes to surface statistical fraud signatures before bottles hit retail. It integrates directly with the OIV analytical registry and TRACES NT and fires compliance flags when a Bordeaux Supérieur suddenly produces 40% more than the appellation physically allows. Nobody built the software layer for this. Now somebody has.

## Features
- Real-time shipment tracking against appellation boundary polygons with sub-commune resolution
- Anomaly scoring engine tuned against 14 years of historical OIV yield data to establish per-appellation fraud thresholds
- Direct TRACES NT webhook ingestion — no manual export, no CSV uploads, no waiting
- Cross-registry reconciliation between declared harvest volumes and customs export manifests
- Configurable alert routing so compliance officers stop finding out about fraud from journalists

## Supported Integrations
OIV Analytical Registry, TRACES NT, EU TARIC, ProWein DataLink, VinBase API, Customs Connect EU, TTB CBMA Portal, CellarSync, AgraTrace, WSET CertChain, ComplyVine, Stripe

## Architecture
RenduCert is a microservices system built on a Python/FastAPI core with a Kafka event bus handling shipment ingestion at volume. Appellation boundary enforcement runs as a stateless geospatial service backed by PostGIS, while all fraud scoring state is persisted in MongoDB because the document model maps cleanly onto OIV registry record structure and I am not apologizing for that decision. The frontend is a Next.js compliance dashboard that connects to a Redis cluster I am using as the primary fraud-flag store because the read latency requirements are non-negotiable.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.