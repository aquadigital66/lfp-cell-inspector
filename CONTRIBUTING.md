# Contributing

Thank you for helping make battery-cell identification more transparent.

## Before submitting information

1. Identify the manufacturer and, if known, the exact cell model and marking generation.
2. State where the information came from: manufacturer document, standard, direct manufacturer reply, physical sample, or community report.
3. Include a public URL or document reference where possible.
4. Remove personal information and redact serial-number portions that could identify an individual transaction or customer.
5. Separate direct observations from interpretations and hypotheses.

## Decoder changes

A decoder change should include:

- The manufacturer and format/profile identifier.
- The exact scope and any known exclusions.
- Field positions, character sets and lookup tables, each with a source.
- At least one test vector with expected output.
- Negative or malformed test cases where practical.
- A note describing what remains unknown.

Never silently apply one manufacturer's layout to another manufacturer or assume that a format is unchanged across generations.

## Evidence and review

A pull request is not automatically accepted as fact. Maintainers may request better sources, additional examples or independent confirmation. Unverified submissions should remain in the research queue.

## Code quality

- Keep the decoding core independent from Android UI code.
- Prefer deterministic, offline tests.
- Avoid network requirements in the core scan/decoding workflow.
- Do not add paid API dependencies or transmit scan data without explicit user consent.

## Safety and privacy

Do not submit passwords, API keys, private contact details, customer records, confidential factory documents or complete serials where disclosure is not authorized.

## Licensing and commercial use

The original reference database material in `database/` is intended to be distributed under CC BY-NC-SA 4.0; see [DATA-LICENSE.md](DATA-LICENSE.md). The project's intended commercial-use approach is described in [COMMERCIAL-USE-POLICY.md](COMMERCIAL-USE-POLICY.md).

This license does not cover third-party documents, standards, photographs, trademarks or data unless the project has the necessary rights. Before submitting material, confirm that you created it or have permission to contribute it under the applicable project license. Identify any third-party material and its license. Do not submit content copied from a source whose terms prohibit this use. A pull request alone does not change the license of material you do not own.

The application source-code license is still undecided and will be documented separately. A future contributor agreement or explicit contribution declaration may be introduced before accepting substantial database contributions.
