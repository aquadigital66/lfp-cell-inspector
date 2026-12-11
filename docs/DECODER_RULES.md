# Decoder rules — research status

## Non-negotiable rule

There is no assumed universal cell-code layout. A decoder profile must be specific to a documented standard, manufacturer, product family and—where applicable—generation, factory or date range.

## Status of current research

The project has not yet adopted a manufacturer-specific decoder as authoritative. In particular, proposed interpretations of GB/T 34014-2017 layouts, manufacturer identifiers, field positions and date alphabets must be checked against the actual standard and applicable manufacturer documentation before implementation.

A previously discussed 24-character layout and associated mappings are research hypotheses only. They must not be presented in the app as verified rules without primary-source confirmation and test vectors.

## Required profile fields

A future profile should define:

- stable profile ID and version;
- manufacturer and applicable product families;
- code symbology and payload character/length constraints;
- effective dates or known generation boundaries;
- normalization rules that preserve the original payload;
- field offsets and character encodings;
- lookup tables with source references;
- validation rules and known exceptions;
- confidence/review state;
- positive, negative and boundary test vectors.

## Safe decoding behavior

- Preserve the raw scanned payload.
- Do not discard unknown characters.
- Do not infer missing characters unless the profile explicitly defines a recoverable transformation.
- Reject or flag invalid lengths and character sets rather than forcing a parse.
- Return partial results when only some fields are supported.
- Distinguish a payload parse from an interpretation of its fields.

## Test-vector format

Each test vector should contain the raw input, selected profile/version, expected parsed fields, expected warnings, source reference and confidence/review state. Include malformed inputs and ambiguous cases.

No sample should be treated as a verified test vector merely because an existing online decoder produces a plausible answer.
