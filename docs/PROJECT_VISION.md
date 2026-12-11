# Project vision

## Purpose

LFP Cell Inspector is a free, offline-first Android tool and community reference intended to help people identify LiFePO4 cells before purchase and understand the limits of that identification.

The project responds to a practical problem: markings are often difficult to interpret, code formats vary, and buyers may have limited ability to return questionable cells—especially when delivery is international and slow.

## Product principles

1. **Evidence over confidence theatre.** Every decoded field should be traceable to a source or explicitly marked as an inference.
2. **Offline first.** Scanning and interpretation should not depend on a cloud service.
3. **Unknown is a valid result.** Preserve unfamiliar codes rather than forcing a match.
4. **Manufacturer-specific profiles.** Do not assume a universal layout.
5. **Privacy by default.** Keep scans local unless a user explicitly chooses to share a redacted sample.
6. **Community review.** Contributions need provenance and review status.
7. **No false guarantees.** A marking cannot establish cell health or authenticity on its own.

## Intended workflow

1. Scan a QR/Data Matrix code, import a photo, or enter a marking manually.
2. Normalize only safe formatting differences; preserve the original input.
3. Identify candidate format profiles without prematurely selecting one.
4. Decode fields only where supported by the selected profile.
5. Display source, confidence, warnings and unknown fields.
6. Allow the user to export or voluntarily submit a redacted sample for research.

## Out of scope for code-only identification

- Certifying authenticity or grade.
- Measuring capacity, SOH or internal resistance.
- Guaranteeing production date or factory identity when the code format does not establish it.
- Replacing electrical tests, inspection or supplier due diligence.

## Initial research manufacturers

CATL, EVE Energy, CALB, REPT BATTERO, Gotion High-Tech and Lishen. Coverage will expand as reliable documentation and samples become available.
