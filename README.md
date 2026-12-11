# LFP Cell Inspector

**A free, offline-first Android project for identifying LiFePO4 battery cells.**

LFP Cell Inspector aims to help buyers, builders and the battery community interpret cell markings and traceability codes using documented, testable rules.

The project is being built around one principle: **show what the evidence supports, and clearly label what it does not.**

## What the app is intended to do

- Scan QR codes and Data Matrix codes with the camera.
- Import photos and inspect human-readable laser markings with OCR.
- Accept manual code entry and preserve unknown codes for later research.
- Interpret manufacturer-specific formats using versioned decoder profiles.
- Show field-level confidence, provenance, warnings and unresolved fields.
- Keep a local scan history and support batch checks and data export.
- Work offline after its reference data has been installed.

## What a code cannot prove

A decoded marking is not, by itself, proof of authenticity, Grade A status, actual capacity, state of health (SOH), internal resistance or remaining service life. Those require independent checks and, where appropriate, electrical testing.

## Evidence policy

- Official standards and manufacturer documents take priority.
- Every decoding rule must identify its source, scope and known limitations.
- Hypotheses and community observations remain visibly unverified until reviewed.
- Unknown values stay unknown. The app must not fill gaps with guesses.
- Decoder changes require test vectors and regression tests.

See [Data confidence](docs/DATA_CONFIDENCE.md) and [Decoder rules](docs/DECODER_RULES.md).

## Initial research scope

CATL, EVE Energy, CALB, REPT BATTERO, Gotion High-Tech and Lishen are initial research targets. This is a research priority list, not a claim that their code formats are already understood.

## Repository layout

- `android/` — Android application.
- `decoder/` — decoding engine and test vectors.
- `database/` — reviewed manufacturer, model and code-format data.
- `docs/` — project, evidence and contribution documentation.

## Project status

Early research and repository setup. Manufacturer-specific decoding rules are not considered authoritative until supported by reliable sources and tests.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting code, code samples or manufacturer information. Do not publish private customer data, full sensitive serials, credentials or confidential documents.

## Licensing and commercial use

The original reference database material in `database/` is licensed **CC BY-NC-SA 4.0**. Commercial use of covered material requires separate permission. See [DATA-LICENSE.md](DATA-LICENSE.md) and [COMMERCIAL-USE-POLICY.md](COMMERCIAL-USE-POLICY.md).

The Android application and other software source code are **not yet assigned a license**; do not assume they share the database license. Third-party standards, manufacturer documents, trademarks and external datasets retain their own rights and terms.
