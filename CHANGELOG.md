# CHANGELOG

All notable changes to RenduCert are documented here.

---

## [0.9.1] - 2026-03-14

- Fixed a nasty edge case in the TRACES NT sync where shipment manifests with split consignee entries were getting double-counted against the AOC ceiling — this was causing false positives on a handful of legitimate Bordeaux Supérieur exporters (#1337)
- Tightened the yield deviation threshold logic; the 40% overproduction flag now correctly accounts for inter-annual carry-forward volumes declared under OIV Annex II rules
- Minor fixes

---

## [0.9.0] - 2026-01-29

- Shipped the fraud signature scoring engine — finally. Each flagged shipment now gets a weighted composite score based on declaration lag, volume delta, and appellation boundary confidence. Early results on the test dataset look genuinely alarming (#892)
- Rewrote the OIV analytical registry poller from scratch after the upstream schema changed with zero warning; old version was silently swallowing nulls in the geographical indication fields
- Added support for AVA sub-appellations (Napa Valley nested boundaries were a particular pain), addresses the long-standing issue where Rutherford and Oakville blocks were being collapsed into the parent AVA for yield math (#441)
- Performance improvements on the cross-reference join — was timing out on DOC datasets with more than ~12k harvest declarations, now handles it fine

---

## [0.8.3] - 2025-10-02

- Patched the export volume reconciliation step to handle the Rioja DOC fiscal year boundary correctly; declarations filed in January against the previous harvest were being attributed to the wrong vintage year, which made everything downstream wrong (#519)
- Added a basic audit trail so compliance flags include the raw declaration values that triggered them — auditors kept asking for this and I kept saying "soon"
- Performance improvements

---

## [0.7.1] - 2025-06-18

- First working integration against the live TRACES NT endpoint (staging only for now); the certificate parsing is rougher than I'd like but it covers the mandatory fields well enough to unblock testing (#204)
- Fixed coordinate projection issue where appellation boundary polygons loaded from the OIV registry were in EPSG:4326 but the internal spatial index expected EPSG:3857 — obvious in retrospect
- Harvest yield declaration ingestion now handles the French, Italian, and Spanish submission formats; German and Portuguese are stubbed but not wired up yet