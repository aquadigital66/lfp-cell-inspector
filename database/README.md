# Reference database

This directory contains structured, version-controlled reference data.

Planned areas:

- `manufacturers/` — manufacturer identities and source records.
- `cell_models/` — documented model information.
- `code_formats/` — versioned decoder profiles.
- `sources/` — bibliographic and rights metadata for source materials.
- `schemas/` — machine-readable data contracts.

## Required record discipline

No unverified mapping should be represented as authoritative. Each record must include provenance, scope, confidence/review state and applicable dates where known.

Technical evidence and reuse rights are separate dimensions. Every distributed record must carry rights metadata, and mixed records must carry rights metadata at assertion/component level. See [SCHEMA.md](SCHEMA.md) and [the JSON Schema](schemas/reference-record.schema.json).

Keep personal data and unauthorized serial samples out of this directory. Do not embed third-party documents, standards, photographs or datasets unless their terms permit redistribution; use source references where copying is not authorized.
