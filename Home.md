


# GCP V49 Flagship — Wiki Home

> **Genesis Code Protocol (GCP)** is an **AI-native, checkpoint-gated invention protocol**. A capable LLM can run it end-to-end to turn a Spark into a **signed, auditable Invention Package** with evidence, provenance, and a verifiable **Exit Wizard (XW)** export.

**Start here →** [[Getting-Started]] • [[Phase-Map-and-Gates]] • [[Gate-Decision-Card]] • [[Runners-and-Cartridges]] • [[Artifacts-and-Ledgers]] • [[Evidence-and-Claims]] • [[Reproducibility-and-Rehydration]] • [[Exit-Wizard]] • [[Security-and-Provenance]] • [[Templates]] • [[Glossary]] • [[FAQ]]

---

## Status
- **Edition:** V49 (successor to V48)  
- **Compatibility:** Phases −0.8..16 preserved; **Gate_Signals.json** and Runner/Cartridge APIs remain stable; additions are additive.  
- **Where to look next:** [[Runners-and-Cartridges]] and domain runner pages.

> For repo overview and badges, see the repository README.

---

## Quick Start (LLM-only)

```

Initiate GCP V49 for Spark: <your idea>.
Mode: \<Full-Run | Auto>; Risk: \<R1 | R2 | R3>.
Runner(s): <optional>; Cartridge(s): <optional>.
Objective: <success criteria>.
Constraints: \<hard/soft>; License: MIT; No PII in logs.
Deliverables: <explicit artifacts>.



**Universal commands**


```text
proceed 1
branch Phase <n>
return C#.#
end & export
switch to Full Run | switch to Auto
set auto\_gate\_verbosity = full|brief
set auto\_gate\_preview = on|off

```

---

## Phase Map (V49, linear)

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
```

---

## Gate Decision Card (Auto-Mode UX)

```mermaid
flowchart LR
  S["Auto Mode"] --> C["Gate Decision Card"]
  C --> Q{User override?}
  Q -- Yes --> U["Execute user choice"]
  Q -- No  --> A["Execute AI pick"]
  U --> L["Log → DECISION_LEDGER"] --> N["Next checkpoint"]
  A --> L
```

**Options:** Proceed • Branch • Return • End
**Fields:** Recommendation • Confidence • Cost/Time • Risk

---

## Runners & Cartridges (Optional)

Attach domain **Runners** (e.g., Code, Hardware, Theory, OT, Mobility, LifeSci, AgMRV, FinTech, Space, Deep-Sea, Exotics). Add **Cartridges** for domain metrics, policies, metamorphic tests, novelty thresholds, observability, provenance, and export rules.

Attach examples:

```text
attach runner code
attach cartridge <name>
```
---

See: \[\[Runners-and-Cartridges]] • \[\[Runner-Code]] • \[\[Runner-Hardware]] • \[\[Runner-LifeSci]] • \[\[Runner-AgMRV]] • \[\[Runner-FinTech]] • \[\[Runner-OT]] • \[\[Runner-Mobility]] • \[\[Runner-Theory]] • \[\[Runner-Space]] • \[\[Runner-Deep-Sea]] • \[\[Runner-Exotics]]

---

## Artifacts & Ledgers (Flagship set)

* **Evidence & Claims:** Evidence\_Index.jsonl • ClaimGraph.json • Source\_Reliability.csv
* **Reproducibility:** REPRO\_PROTOCOL.md • REPRO\_RESULTS.csv • ENV\_LOCKFILE.yml
* **Provenance:** SBOM/AI-BOM • signatures • attestations
* **Gate Signals:** Gate\_Signals.json (allow | deny | needs-human)
* **Indexes:** INDEX.md • MANIFEST.json
* **Export:** XW/ (ZIP or PDF-A bundle)

See: \[\[Artifacts-and-Ledgers]] • \[\[Evidence-and-Claims]] • \[\[Reproducibility-and-Rehydration]] • \[\[Exit-Wizard]]

---

## Security & Governance

* See \[\[Security-and-Provenance]] for SBOM/signing/provenance practices.
* Contribute via \[\[Governance-and-Contributing]] (conventional commits; keep ledgers current).

---

## Need a cartridge?

See **\[\[How-to-Develop-Your-Own-Cartridge]]** for a copy-paste guide aligned with the **Master Runners Codex — Flagship Edition**.



---

