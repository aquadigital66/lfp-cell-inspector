# Source records

This directory stores source metadata, not copies of third-party documents.

## Files

- `source-record.schema.json` — JSON Schema Draft 2020-12 for source cards.
- One JSON file per source, named with a stable lowercase ID.

## Minimum workflow

1. Record the exact title, publisher, identifier, revision/date, URL and access date.
2. State precisely what the source supports; do not generalize beyond its scope.
3. Record verification separately from rights.
4. Preserve conflicts and limitations. A source can be technically authoritative while its document remains restricted.
5. Do not commit third-party PDFs, scans, screenshots or substantial excerpts unless redistribution rights are documented.
6. For a public mirror of a manufacturer document, identify the original publisher and explicitly note that the hosting site is only the access location.
7. Re-check mutable registry pages before relying on their status. Record the date checked.

## Initial source set

- `gb-t-34014-2017.json` — official Chinese national standards registry entry for GB/T 34014-2017.
- `gb-t-34014-amendment-1-status.json` — official registry record for Amendment No. 1 project/status metadata; it does not contain the amendment's technical text.
- `eve-lf105-pbri-d06-01-rev-d-2022.json` — EVE LF105 product specification, Rev D, Nov 2022, accessed through a public third-party mirror. The PDF is marked "Confidential Proprietary"; do not redistribute it absent permission.

## Important

A source card is a bibliographic and rights record. It does not by itself make every claim in the source an approved decoder rule. Claims belong in reference records and must cite source IDs at assertion level.
