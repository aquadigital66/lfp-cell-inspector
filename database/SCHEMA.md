# Reference record schema and rights metadata

## Purpose

Every distributed reference record must distinguish **technical evidence** from **reuse permissions**. A technically well-supported claim may still be restricted by third-party rights. Conversely, a public fact may be independently reusable even when the project's original compilation is licensed.

The machine-readable contract is `schemas/reference-record.schema.json` (JSON Schema Draft 2020-12).

## Two independent axes

### Technical evidence

Each assertion has its own `evidence_level`:

- `A_official` — applicable official standard, manufacturer document or direct manufacturer confirmation.
- `B_corroborated` — multiple independent credible sources or independently checked samples.
- `C_observed` — physical observation without authoritative interpretation.
- `D_hypothesis` — unverified community interpretation.
- `unknown` — no defensible interpretation.

Review status is separate: `draft`, `unverified`, `under_review`, `verified`, `deprecated`, or `rejected`. A high evidence level does not automatically mean the record has passed project review.

### Rights and reuse

Each record has a `rights` object, and **each assertion also has its own `rights` object**. This prevents a mixed record from incorrectly applying one license to every component.

Required rights fields:

- `material_origin` — where the material came from.
- `rights_holder` — person or organization holding relevant rights, if known.
- `license_or_basis` and optional `license_url` — applicable license, permission, or reason the item is treated as an unprotected fact/data point.
- `commercial_use` — whether commercial reuse is permitted, requires separate permission, is not applicable to an unprotected fact, or is unknown.
- `redistribution` — whether the material may be redistributed, should only be linked/cited, must not be redistributed, or is quarantined.
- `status` — whether rights review is cleared, restricted, pending, or unclear.

Use the most restrictive accurate classification for a composite record. Do not label a manufacturer's PDF, standard excerpt, photograph, or third-party dataset as project-owned merely because it was found or summarized by the project.

## Source records

The `provenance.source_ids` and each assertion's `sources` refer to source records maintained separately (planned: `sources/`). A source record should capture title, publisher/rights holder, URL or document identifier, revision/publication date, access date, source type, applicable scope, and rights/redistribution notes.

Do not copy substantial third-party text or images into the database unless permission or license allows it. Prefer bibliographic metadata and a link/citation when redistribution rights are absent or unclear.

## Contributor handling

For original external contributions, set `contribution_declaration` to `confirmed` only after the contributor explicitly agrees to the current declaration. Otherwise keep the contribution out of the distributable dataset or mark it pending/quarantined.

## Example policy

- An official datasheet may support an assertion at `A_official`, while its PDF remains third-party material with `link_or_citation_only`.
- A manufacturer code string may be a public fact, while the project's original explanatory annotation is project-created and licensed under CC BY-NC-SA 4.0. Record these as separate assertions/components with separate rights metadata.
- A reseller claim may be `D_hypothesis` or `C_observed` depending on what it actually supports; do not promote it simply because several sites repeat copied wording.

## Validation rules for maintainers

1. Reject records missing rights metadata.
2. Reject or quarantine records with `rights.status = unclear` or `pending_review` from release bundles.
3. Do not include `do_not_redistribute` content in packaged datasets.
4. Keep `link_or_citation_only` sources as references, not embedded copies.
5. Do not infer that `commercial_use = prohibited_without_separate_permission` applies to raw facts; use it only where the relevant protected material and rights support that restriction.
6. Preserve field-level sources, limitations, and conflicts.
7. Never promote a technical assertion solely because its rights are cleared, or clear rights solely because its technical claim is verified.

This schema is an initial project data contract, not a legal determination that every item is copyrightable or protected by database rights.
