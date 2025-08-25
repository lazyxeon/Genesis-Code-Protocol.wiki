# Security and Provenance

Protecting intellectual property and ensuring compliance are integral to the Genesis Code Protocol.  Follow these practices throughout your run:

## Bills of Materials

- **SBOM/AI‑BOM** – Maintain software and AI bills of materials listing all dependencies and versions used.  Include them in the provenance bundle.

## Signatures and Attestations

- **Sign artifacts.**  Cryptographically sign key artifacts (e.g. evidence indexes, claim graphs) and generate attestations for each phase.  Maintain signature chains for reproducibility and auditability.

## Dependency Management

- **Avoid external installs.**  Do not install packages from the internet during a run.  Use pre‑installed libraries or containerised environments to maintain provenance and reproducibility.

## Data Privacy

- **No PII in logs.**  Do not include personally identifiable information in logs, evidence or exports.  Anonymise data where necessary and respect data rights as described in the operational manual.

## Verification and Trust

- **Check signatures.**  Verify signatures and checksums before attaching external runners or cartridges.  Use only modules from trusted sources or those signed by recognised keys.

## Ledgers and Logging

- **Update ledgers.**  Keep the `DECISION_LEDGER` and `PROCESS_LEDGER` current.  Record all decisions, tool calls, costs and durations.  These logs provide an auditable trail for compliance and debugging.

For instructions on reporting vulnerabilities and supported versions, see the `SECURITY.md` file in the repository.  Follow the coordinated disclosure process when reporting issues.