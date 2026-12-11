# Data confidence and provenance

Every fact shown by the app or stored in the reference database must have a provenance record.

## Suggested evidence levels

| Level | Meaning | Examples |
|---|---|---|
| A — Official | Directly supported by an applicable official standard or manufacturer document/reply | Published marking specification, official model datasheet |
| B — Corroborated | Supported by multiple independent, credible sources or independently checked samples | Several consistent samples plus a reliable technical reference |
| C — Observed | Seen on one or more physical samples, but the interpretation is not officially confirmed | Photograph and measured marking from a cell |
| D — Hypothesis | Plausible interpretation awaiting verification | Community decoding proposal, unexplained field mapping |
| Unknown | No defensible interpretation | Unmapped characters or missing source |

These levels are project guidance, not a formal certification system. A source can be official but still not apply to every production generation; scope and date must be recorded.

## Field-level provenance

Do not assign one confidence score to an entire decoded code if its fields have different evidence. Manufacturer, model, date and serial interpretation may each have different support.

For each rule or field, record where possible:

- source title and publisher;
- URL, document identifier or manufacturer correspondence reference;
- publication/revision date and date accessed;
- applicable manufacturer, model, factory and code generation;
- exact evidence supporting the mapping;
- reviewer and review date;
- known conflicts, exceptions and limitations.

## Important distinctions

- A QR/Data Matrix payload may be readable without its meaning being known.
- A syntactically valid code is not proof that the physical cell is genuine.
- A decoded capacity/model field is not a measurement of actual capacity.
- Grade, SOH, internal resistance and remaining life cannot be established by a serial code alone.
- OCR output is a recognition candidate, not verified ground truth.

## Review states

Use explicit states such as `draft`, `unverified`, `under_review`, `verified` and `deprecated`. A new community submission must never become a verified rule automatically.

## Conflicts

When sources disagree, retain the conflict and its sources. Do not silently choose the most convenient interpretation. Restrict a rule's scope or leave the field unknown until resolved.
