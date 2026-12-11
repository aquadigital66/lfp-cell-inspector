# Decoder core

The decoder will be a deterministic, offline-capable component independent of Android UI and camera code.

It should accept raw payloads and an explicitly selected or safely identified profile, then return structured partial results, warnings, provenance and unknown fields.

Do not add manufacturer mappings until they have documented scope, evidence and test vectors. See [Decoder rules](../docs/DECODER_RULES.md).
