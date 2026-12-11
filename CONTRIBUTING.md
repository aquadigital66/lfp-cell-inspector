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

## Licensing

The project has not yet finalized separate licenses for application code and reference data. By opening a pull request, do not assume that you have granted rights beyond what GitHub's contribution and repository terms already provide. A clear license policy will be added before accepting broad external contributions.
