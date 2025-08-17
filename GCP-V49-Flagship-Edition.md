
---

### `Home.md`

```markdown
# Genesis Code Protocol (GCP) — V49 Flagship (Wiki)

> **GCP V49 Flagship**: an **AI-native, checkpoint-gated invention protocol** that turns a Spark into a **signed, auditable Invention Package** with evidence, provenance, and a verifiable **Exit Wizard** export. Humans can intervene at **Human-Required** gates; otherwise the protocol assumes autonomous execution.

**Start here**
- **Quick Start** → [[Getting-Started]]  
- **Phase Map & Gates** → [[Phase-Map-and-Gates]]  
- **Gate Decision Card** → [[Gate-Decision-Card]]  
- **Runners & Cartridges** → [[Runners-and-Cartridges]] (with domain pages)  
- **Artifacts & Ledgers** → [[Artifacts-and-Ledgers]]  
- **Evidence & Claims** → [[Evidence-and-Claims]]  
- **Reproducibility & Rehydration** → [[Reproducibility-and-Rehydration]]  
- **Exit Wizard (XW)** → [[Exit-Wizard]]  
- **Security & Provenance** → [[Security-and-Provenance]]  
- **Templates** → [[Templates]] • **Glossary** → [[Glossary]] • **FAQ** → [[FAQ]]

**Why a Wiki?**  
- Fast navigation, interlinked topics, and a sidebar. You can edit pages in the browser or locally by cloning the `*.wiki.git` repo. Sidebars/footers are supported via **_Sidebar.md** and **_Footer.md**. :contentReference[oaicite:3]{index=3}
```

---

### `_Sidebar.md`

```markdown
# GCP V49 Flagship

- [[Home]]
- **Start**
  - [[Getting-Started]]
  - [[Phase-Map-and-Gates]]
  - [[Gate-Decision-Card]]
- **Runners & Codex**
  - [[Runners-and-Cartridges]]
  - [[Runner-Code]]
  - [[Runner-Hardware]]
  - [[Runner-Theory]]
  - [[Runner-OT]]
  - [[Runner-Mobility]]
  - [[Runner-LifeSci]]
  - [[Runner-AgMRV]]
  - [[Runner-FinTech]]
  - [[Runner-Space]]
  - [[Runner-Deep-Sea]]
  - [[Runner-Exotics]]
- **Assurance**
  - [[Artifacts-and-Ledgers]]
  - [[Evidence-and-Claims]]
  - [[Reproducibility-and-Rehydration]]
  - [[Exit-Wizard]]
  - [[Security-and-Provenance]]
- **Meta**
  - [[Templates]]
  - [[Governance-and-Contributing]]
  - [[Glossary]]
  - [[FAQ]]
```

---

### `_Footer.md`

```markdown
© 2025 Genesis Code Protocol — MIT License. Improve this wiki via PRs/issues. Mermaid diagrams rendered by GitHub’s Markdown engine. :contentReference[oaicite:4]{index=4}
```

---

### `Getting-Started.md`

````markdown
# Getting Started

**Run in chat (LLM-only)**
```text
Initiate GCP V49 for Spark: <your idea>.
Mode: <Full-Run | Auto>; Risk: <R1 | R2 | R3>.
Runner(s): <optional>; Cartridge(s): <optional>.
Objective: <success criteria>.
Constraints: <hard/soft>; License: MIT; No PII in logs.
Deliverables: <explicit artifacts>.
````

**Universal commands**

```text
proceed 1
branch Phase <n>
return C#.#
end & export
switch to Full Run | switch to Auto
set auto_gate_verbosity = full|brief
set auto_gate_preview = on|off
```

**What the protocol outputs**

* **Invention Package**: code/docs, signed SBOM/AI-BOM, provenance receipts
* **Evidence sets**: ledgers, claims, reliability tables
* **Exit Wizard (XW) export**: ZIP/PDF-A with manifests and attestations

**Tips**

* Keep tables concise (short phrases). Use regular paragraphs for explanations (GFM best practice). ([[GitHub Docs](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax?utm_source=chatgpt.com)][4])
* Mermaid diagrams render in Markdown code fences marked `mermaid`. ([[GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com)][2])

````

---

### `Phase-Map-and-Gates.md`
```markdown
# Phase Map & Gates

**Linear path with checkpoints**

```mermaid
flowchart TD
  A["−0.8 TRIZ/ARIZ → C−0.8"] --> B["−0.5A C-K → C−0.5A"]
  B --> C["−1 Worth-It → C−0.5"]
  C --> D["0 Opp/Mode → C0.1"]
  D --> E["1 Context → C1.1"]
  E --> F["2 Influence → C2.1"]
  F --> G["2.5 Futures → C2.5"]
  G --> H["3 Envelope → C3.1"]
  H --> I["4 Hypotheses → C4.1"]
  I --> J["4.A Red-Team → C4.A"]
  J --> K["5 Concept → C5.1"]
  K --> L["6 Simulation → C6.1"]
  L --> M["6.5 War-Game → C6.5"]
  M --> N["7 Refine → C7.1"]
  N --> O["9 Validate → C7/C7.Sigma/C7.Repro"]
  O --> P["10 Simplify/Opt → C8.4/8.5"]
  P --> Q["11 Productize + 11.3 → C6.9"]
  Q --> R["12 Docs → C12.1"]
  R --> S["13.5 Devastation → C13.5"]
  S --> T["13 Readiness → C9"]
  T --> U["14 CE → C14.1"]
  U --> V["14.5 Adv. Shadow → C14.5"]
  V --> W["15 Closeout → C15.1"]
  W --> X["16 Exit Wizard (XW)"]
````

**Checkpoint index (short)**

* C−0.8: TRIZ/ARIZ
* C−0.5A: C-K drift
* C−0.5: Worth-It
* C0.1: Opportunity & Mode
* C1.1: Context
* C2.1: Influence
* C2.5: Futures & Morph
* C3.1: Constraints & Envelope
* C4.1: Hypotheses
* C4.A: Red-Team attack
* C5.1: Concept modeling
* C6.1: Simulation
* C6.5: War-game
* C7/C7.Sigma/C7.Repro: Validation
* C8.4/C8.5: Simplicity/Optimization
* C6.9: Packaging
* C12.1: Docs & Handoff
* C13.5: Devastation
* C9: Readiness & Safety Case
* C14.1: Continuous Evaluation
* C14.5: Adversary Shadowing
* C15.1: Archive/Postmortem
* XW: Exit Wizard

> Mermaid is supported in GitHub wiki pages via fenced blocks with `mermaid`. ([[GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com)][2])

````

---

### `Gate-Decision-Card.md`
```markdown
# Gate Decision Card (Auto-Mode UX)

**Flow**

```mermaid
flowchart LR
  S["Auto Mode"] --> C["Gate Decision Card"]
  C --> Q{User override?}
  Q -- Yes --> U["Execute user choice"]
  Q -- No  --> A["Execute AI pick"]
  U --> L["Log → DECISION_LEDGER"] --> N["Next checkpoint"]
  A --> L
````

**Fields (short)**

* Options: Proceed / Branch / Return / End
* Rec: AI pick + reason
* Conf: 0–1 or Low/Med/High
* Cost/Time: S / M / L
* Risk: key downside

**Knobs**

```text
switch to Full Run | switch to Auto
set auto_gate_verbosity = full|brief
set auto_gate_preview = on|off
```

````

---

### `Runners-and-Cartridges.md`
```markdown
# Runners & Cartridges (Master Codex)

**Purpose**  
Attach domain packs that add role presets, micro-gates, artifacts, metrics, standards, adversarial/metamorphic tests, novelty thresholds, observability, supply-chain/provenance, **rehydration**, and **export rules**.

**Runners**  
- Code • Hardware • Theory • OT • Mobility • LifeSci • AgMRV • FinTech • Space • Deep-Sea • Exotics

**Cartridges**  
- Domain knowledge layers (metrics, legal/compliance, risk registers, metamorphic relations, policies).

**Attach (examples)**
```text
attach runner code
attach runner lifesci
attach cartridge aerospace-do178
attach cartridge meddevice-iso13485
````

**Runner pages**
See dedicated pages for micro-gates, artifacts, metrics, and standards mappings:

* \[\[Runner-Code]] • \[\[Runner-Hardware]] • \[\[Runner-Theory]] • \[\[Runner-OT]] • \[\[Runner-Mobility]] • \[\[Runner-LifeSci]] • \[\[Runner-AgMRV]] • \[\[Runner-FinTech]] • \[\[Runner-Space]] • \[\[Runner-Deep-Sea]] • \[\[Runner-Exotics]]

````

---

#### Domain runner pages (11)

Each runner page includes: **Scope**, **Micro-gates**, **Artifacts**, **Benchmarks/Standards**, **Risks**, **Exit-ready checks**.

##### `Runner-Code.md`
```markdown
# Runner — Code

**Scope**  
SW/ML/agents/SDK/CLI/API.

**Micro-gates**  
- Threat model & secrets hygiene  
- Unit/integration/property tests  
- Metamorphic tests (invariance/equivariance)  
- Performance & memory budgets  
- Repro seeds & determinism windows  
- License/compliance checks

**Artifacts**  
- ADRs, API specs, test matrices, benchmark scripts, profiling reports, coverage, SBOM/AI-BOM, attestation receipts

**Benchmarks/Standards**  
- SOTA baselines, perf targets, style linters, reproducibility criteria

**Risks**  
- Data leakage, insecure defaults, hallucinated claims, overfitting

**Exit-ready**  
- Rehydration slice passes; SBOM signed; provenance receipts bundled; CLI demo works
````

##### `Runner-Hardware.md`

```markdown
# Runner — Hardware

**Scope**  
EE/ME/embedded, mechatronics.

**Micro-gates**  
- Safety envelopes; derating; thermal limits  
- EMC/EMI pre-checks; DFMEA  
- Firmware build reproducibility; HW-in-the-loop slice

**Artifacts**  
- Schematics/BOM, DFMEA, test plans, calibration logs, SBOM/AI-BOM

**Standards**  
- IEC/UL families (project-specific), IPC, ROHS/REACH (as applicable)

**Risks**  
- Supply chain fragility; thermal runaway; latent defects

**Exit-ready**  
- HIL results logged; provenance + BOM signatures; enclosure of calibration certificates
```

##### `Runner-Theory.md`

```markdown
# Runner — Theory

**Scope**  
Axioms, conjectures, formal proofs.

**Micro-gates**  
- Statement formalization; assumptions ledger  
- Counterexample search; mechanized proof attempt  
- Empirical falsification harness (if applicable)

**Artifacts**  
- Formal spec, proof attempts, counterexample logs, simulation harness

**Exit-ready**  
- Proof or bounded confidence; reproducible counterexample search
```

##### `Runner-OT.md`

```markdown
# Runner — OT (Industrial & Utilities)

**Scope**  
PLC/SCADA/DCS; ICS safety and reliability.

**Micro-gates**  
- 61131-3 code checks; 62443 security profile  
- NERC CIP alignment (if applicable)  
- Failure modes & interlocks

**Artifacts**  
- PLC logic exports, interlock tables, HAZOP/FMEA, safety case fragments

**Exit-ready**  
- Simulated interlocks; change management receipts; audit logs
```

##### `Runner-Mobility.md`

```markdown
# Runner — Mobility

**Scope**  
Auto/Aero/Robotics ECUs & safety.

**Micro-gates**  
- AUTOSAR config; safety case links (DO-178C/254 for aero)  
- Sensor fusion adversarial/morph tests  
- Latency/jitter/CPU budgets

**Artifacts**  
- Trace logs, safety arguments, coverage matrices

**Exit-ready**  
- HIL slice passes; timing budgets met; safety claims evidenced
```

##### `Runner-LifeSci.md`

```markdown
# Runner — Life Sciences

**Scope**  
QMS/CSV contexts.

**Micro-gates**  
- VMP/URS/FS traceability  
- Validation protocols; bias/risk registers  
- Privacy & PHI exclusions

**Artifacts**  
- VMP, URS, FS, IQ/OQ/PQ packs; risk logs

**Exit-ready**  
- Signed validation; audit-ready dossier
```

##### `Runner-AgMRV.md`

```markdown
# Runner — AgMRV

**Scope**  
Agriculture measurement, reporting, verification.

**Micro-gates**  
- Sensor calibration; sampling design; leakage risks  
- Bias checks for datasets; uncertainty reporting

**Artifacts**  
- Sampling plan, calibration records, MRV ledger

**Exit-ready**  
- Confidence intervals and audit trail complete
```

##### `Runner-FinTech.md`

```markdown
# Runner — FinTech

**Scope**  
Trading, risk, compliance.

**Micro-gates**  
- Risk metrics; scenario tests; model drift  
- Regulatory constraints; audit trails

**Artifacts**  
- Risk reports, model cards, compliance attestations

**Exit-ready**  
- Backtest & live shadow pass; compliance verified
```

##### `Runner-Space.md`

```markdown
# Runner — Space

**Scope**  
Space systems, comms, autonomy.

**Micro-gates**  
- Link budgets; radiation tolerance; autonomy safety modes

**Artifacts**  
- Link budgets, FDIR, mission risk

**Exit-ready**  
- FDIR results; radiation margins documented
```

##### `Runner-Deep-Sea.md`

```markdown
# Runner — Deep-Sea

**Scope**  
Underwater robotics, sensors, comms.

**Micro-gates**  
- Pressure ratings; comms constraints; navigation failure modes

**Artifacts**  
- Pressure test logs, comms profiles, nav error budgets

**Exit-ready**  
- Depth tests pass; nav error within budget
```

##### `Runner-Exotics.md`

```markdown
# Runner — Exotics

**Scope**  
Non-standard domains requiring bespoke safety/ethics gates.

**Micro-gates**  
- Novelty risk assessment; red-team escalation; ethics review

**Artifacts**  
- Exception dossiers, ethics approvals, special attestations

**Exit-ready**  
- Exception closeout; executive sign-off
```

---

### `Artifacts-and-Ledgers.md`

```markdown
# Artifacts & Ledgers

**Core ledgers**  
- RUN, DECISION, ASSUMPTION, EVIDENCE, BENCHMARK, OPTIMIZATION, RISK_SAFETY, COMPLIANCE  
- CONTRADICTION, C_K (Concept–Knowledge), MORPH_FUTURES, ADVERSARY

**Reproducibility**  
- `REPRO_PROTOCOL.md`, `REPRO_RESULTS.csv`, `ENV_LOCKFILE.yml`

**Provenance**  
- SBOM/AI-BOM, signatures, attestations, receipts

**Indexes**  
- `INDEX.md`, `MANIFEST.json`

**Gate Signals**  
- `Gate_Signals.json` with `allow|deny|needs-human`, rationale codes, evidence hashes

**Export (XW)**  
- Bundle ZIP/PDF-A with manifests + receipts
```

---

### `Evidence-and-Claims.md`

```markdown
# Evidence & Claims

**Evidence model**  
- **Evidence_Index.jsonl**: sources, hashes, contexts  
- **ClaimGraph.json**: claims, edges, support/opposition  
- **Source_Reliability.csv**: scoring, provenance

**Practices**  
- Avoid ungrounded assertions; prefer primary sources  
- Track bias/uncertainty; record counter-evidence

**Validation**  
- C7/C7.Sigma/C7.Repro: statistical sufficiency, variance, reproduction window
```

---

### `Reproducibility-and-Rehydration.md`

```markdown
# Reproducibility & Rehydration

**C7.Repro**  
- Protocol doc, results CSV, env lockfile

**Rehydration Test**  
- Rebuild the environment; re-run a representative slice  
- Compare metrics to tolerance bands; log drift

**Outputs**  
- Rehydration report, diff summaries, updated receipts
```

---

### `Exit-Wizard.md`

```markdown
# Exit Wizard (XW)

**Purpose**  
Package the final artifacts with **provenance and attestations**.

**Exports**  
- ZIP (full bundle) or PDF-A (narrative + receipts)  
- Include: manifests, SBOM/AI-BOM, signatures, ledgers, claims, evidence hashes

**Options**  
- Zip all files / select subset  
- Add transcript & run log digests  
- Generate release notes
```

---

### `Security-and-Provenance.md`

```markdown
# Security & Provenance

**Supply chain**  
- SBOM/AI-BOM; signature workflows; attestation receipts

**Security posture**  
- Static analysis; dependency checks; policy gates

**Wiki note**  
- Images: PNG/JPEG/GIF supported in wikis; use relative links for repo assets. :contentReference[oaicite:8]{index=8}
```

---

### `Governance-and-Contributing.md`

```markdown
# Governance & Contributing

**Contributions**  
- Small PRs; conventional commits; keep ledgers/indexes current  
- Follow safety, privacy, and licensing guidance

**Review**  
- Gate outcomes reproducible; risk/assurance updated  
- Runner/Cartridge changes remain additive (compatibility)
```

---

### `Templates.md`

````markdown
# Templates (Copy/Paste)

**REPRO_PROTOCOL.md (skeleton)**
```markdown
# Repro Protocol
## Objective
## Environment
- OS:
- Hardware:
- GPU:
- Seeds:
## Steps
1.
2.
3.
## Metrics
- Primary:
- Tolerances:
## Notes
````

**Gate\_Signals.json (schema sketch)**

```json
{
  "run_id": "S49-XXXX",
  "phase": "C7.Repro",
  "status": "allow|deny|needs-human",
  "who": "agent|human",
  "rationale_code": "C7R-01",
  "evidence": ["sha256:...", "sha256:..."],
  "attestations": ["sigstore:...", "cosign:..."],
  "timestamp": "2025-08-17T00:00:00Z"
}
```

**INDEX.md (skeleton)**

```markdown
# Index
- Artifacts:
- Ledgers:
- Evidence:
- Benchmarks:
- Export:
```

````

---

### `Glossary.md`
```markdown
# Glossary

**Spark** — Seed idea.  
**Runner** — Domain pack with micro-gates + artifacts.  
**Cartridge** — Domain knowledge/constraints bundle.  
**Gate Decision Card** — Options + AI rec + conf/cost/risk.  
**Rehydration** — Rebuild + re-run verification slice.  
**XW** — Exit Wizard export bundle.
````

---

### `FAQ.md`

````markdown
# FAQ

**Q: Can I run GCP without file I/O?**  
A: Yes. Emit artifacts inline as delimited blocks and extract later.

**Q: Why did a diagram not render?**  
A: Make sure the fence starts with ` ```mermaid ` and keep node text short. GitHub renders Mermaid in Markdown and wiki pages. :contentReference[oaicite:9]{index=9}

**Q: Does the wiki support sidebars/footers?**  
A: Yes—add **_Sidebar.md** and **_Footer.md** in the wiki. :contentReference[oaicite:10]{index=10}
````

---

