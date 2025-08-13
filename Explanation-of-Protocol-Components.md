# GCP Methods Wiki (V47.2) — Processes & Techniques

> Use each top-level heading as a separate GitHub Wiki page. Cross-link with `[[Page Title]]`. This wiki explains the **methods alloyed into GCP**: reasoning systems, testing strategies, adversarial safety, statistics, optimization, governance gates, and continuous assurance.

---

## Index / Sidebar

* \[\[Overview: Methods Alloyed into GCP]]
* \[\[Reasoning Systems (LLM): CoT, ToT, Debate, Reflexion, Graph]]
* \[\[Planning & Decomposition: Task Graphs, Hierarchies, Roles]]
* \[\[Evidence & Statistics: Power, Tails, Replication, Seeds]]
* \[\[Worth-It Realism: Baselines, EV/WIS, Four-Fit, No-Go]]
* \[\[Testing: Unit, Integration, Property-Based, Metamorphic, Fuzz]]
* \[\[Adversarial Safety: Attacks & Red Teaming]]
* \[\[Fairness & Privacy: Metrics, DPIA, Re-ID Defenses]]
* \[\[Security & Supply Chain: SBOM, Signatures, SAST/DAST, Repro Builds]]
* \[\[Simplicity & Optimization: C8.4 → C8.5, Perf Pareto]]
* \[\[Continuous Assurance: Canary, Shadow, Drift, TTL, Rollback]]
* \[\[Productization: APIs/CLIs, Config, Versioning (SemVer)]]
* \[\[Graph-Enhanced Reasoning: Knowledge Graphs & Ontologies]]
* \[\[Checkpoint-Gate UX: Proceed / Branch / Return / End & Export]]
* \[\[Risk-Tiered Lanes (R1–R3): Rigor by Impact]]
* \[\[Decision Science: Forecasting, Calibration, Brier]]
* \[\[Measurement: KPIs, p50/p95/p99, Energy/Cost, TCO]]
* \[\[Minimal-Intervention Track: Patterns & Fallbacks]]
* \[\[Human Factors & Adoption: Training, Change Mgmt]]
* \[\[Templates: Prompts, Checklists, Ledgers]]
* \[\[FAQ: Troubleshooting & Common Pitfalls]]
* \[\[Glossary]]

---

## Overview: Methods Alloyed into GCP

**Purpose:** Describe how GCP fuses proven methodologies to guide an LLM from idea to field-test-ready delivery under rigorous governance.

**Key Alloys**

* **Reasoning systems:** CoT/ToT (structured thinking), dual-scientist debate, reflexive self-critique, graph-enhanced reasoning.
* **Decision science:** Worth-It (EV/WIS), Four-Fit, forecasts with **Brier calibration**.
* **Testing & assurance:** property-based, metamorphic, fuzz, adversarial, fairness/privacy/security checks.
* **Rigor:** power analysis, replication (N, seeds), nonparametrics, tail metrics.
* **Engineering:** simplicity-before-optimization (C8.4→C8.5), perf Pareto, productization, supply-chain integrity.
* **Operations:** canary/shadow, drift, rollback, evidence TTL (Phase 14).

**Why alloying matters:** No single method suffices. GCP stitches them into a **checkpoint-gated pipeline** that is auditable, resilient, and reality-aligned.

---

## Reasoning Systems (LLM): CoT, ToT, Debate, Reflexion, Graph

**Chain-of-Thought (CoT)**

* Structured step listing. In GCP: used implicitly for internal decomposition; summaries are externalized via **Context Recap** at checkpoints.

**Tree-of-Thought (ToT)**

* Branching exploration of alternative steps; prune and select best paths.
* In GCP: **Phase 4 Branch Tree** + checkpoint choices implement ToT operationally.

**Dual-Scientist Debate**

* Two simulated roles (Proponent vs Skeptic) critique mechanisms, assumptions, and evidence; converge by citing ledgers.
* Use in **Phases 4–10** before gates C7/C8.

**Reflexion / Self-Critique**

* Model reviews its outputs, logs errors, and adapts prompts/assumptions (see **Assumption Ledger** + **Refinement Ledger**).

**Graph-Enhanced Reasoning**

* Optional. Build a simple knowledge/causal graph (textual outline OK). Use:

  * **Centrality** to rank assumptions/constraints.
  * **Community detection** to find gaps.
  * **Modularity** to balance exploration/focus.
* Feeds **Influence Matrix** (Phase 2) and hypothesis selection (Phase 4).

**Program-Aided Reasoning (PAR)**

* When tools exist, offload sub-calculations (statistics, simulations) to deterministic code; record outputs to Evidence Ledger.

---

## Planning & Decomposition: Task Graphs, Hierarchies, Roles

**Task Graphs**

* Nodes = tasks/artifacts; edges = dependencies.
* GCP maps tasks to phases and checkpoints; enables **Branch/Return** without losing context.

**Hierarchical Decomposition**

* High-level goal → modules → components → functions → tests.
* Checkpoints ensure each level has evidence before descending.

**Roles (virtual team)**

* **Planner** (Phase −1–3), **Inventor** (4–5), **Engineer** (6–8), **Adversary** (9), **Optimizer** (10), **Productizer** (11–12), **Operator** (14), **Auditor** (gates).
* Roles cite ledgers rather than opinion; disagreements resolved at checkpoints.

---

## Evidence & Statistics: Power, Tails, Replication, Seeds

**Power & Replication**

* R1: N≥15, seeds≥5; R2: N≥30, seeds≥10; R3: N≥50, seeds≥20.
* Replicate across seeds/environments to prevent cherry-picking.

**Tests & Tails**

* Nonparametric tests on medians (e.g., Mann–Whitney). Report p50/p95/p99.
* Confidence intervals on key metrics; effect sizes, not just p-values.

**Controls & Baselines**

* Always compare against **Do-Nothing**, **Non-Tech**, **Minimal-Tech**, and SOTA.

**Evidence Ledger**

* Each result: method, dataset/env, sample/seed counts, stats, conclusion, link to artifacts.

---

## Worth-It Realism: Baselines, EV/WIS, Four-Fit, No-Go

**Baselines**

* **Do-Nothing** (status quo), **Non-Tech** (process/ops), **Minimal-Tech** (smallest viable).

**EV/WIS**

* Expected value of outcomes minus cost/risk load → normalized **WIS**.
* Thresholds: ≥0.6 (R1), ≥0.7 (R2), ≥0.8 (R3) to pass **C−0.5**.

**Four-Fit**

* Problem–User, Problem–World, Solution–Problem, Capability–Solution alignment checks.

**No-Go Memorandum**

* Valid output: stops waste; recommends an alternative (often Non-Tech).

---

## Testing: Unit, Integration, Property-Based, Metamorphic, Fuzz

**Unit & Integration**

* Validate correctness and module interactions; preconditions/postconditions asserted.

**Property-Based Testing (PBT)**

* Define invariants; generate inputs to falsify. Catch edge cases fast (e.g., streaming chunk invariants).

**Metamorphic Testing**

* For ML/heuristics: define transformations that should/shouldn’t change outputs (e.g., permutation, scaling, synonym substitution).

**Fuzz Testing**

* Random/mutational input generation; token/sequence fuzz for LLM prompt interfaces; protocol-level fuzz for APIs.

**Mutation Testing**

* Inject faults into code/specs to ensure tests detect them; strengthens test suite.

---

## Adversarial Safety: Attacks & Red Teaming

**Threat Model (LLM + Tool Use)**

* **Prompt Injection / Indirect Injection** (malicious content in retrieved data or tools).
* **Jailbreaks** (role/guardrail subversion).
* **Data Poisoning** (training/fine-tune/corpus).
* **Evasion / Model Exploits** (adversarial examples, token-length DoS).
* **Exfiltration** (secrets in context/tools/logs).

**Defenses in GCP**

* **Tool sandboxing & allowlists**, input sanitation, output validation.
* **Guarded prompts** (deny-by-default, explicit capability bounds).
* **Rate limits / timeouts / budget guards** for tokens and tools.
* **Secrets hygiene**: no secrets in prompts; use vault references when tools exist.
* **Adversarial evaluation harness**: curated attack suites; red-team memos; dual-sign waivers.

**Red Team Process**

* Define attacker goals; select attack families; measure impact on safety/accuracy/latency/cost.
* Record issues in **Risk & Safety Ledger**; fixes must be verified in **C7/C7.Sigma**.

---

## Fairness & Privacy: Metrics, DPIA, Re-ID Defenses

**Fairness Metrics**

* Selection of relevant parity metrics (e.g., demographic parity, equalized odds) depending on domain.
* Guardrail: absolute regression ≤ 0.5% at R2/R3 unless justified and dual-signed.

**Privacy**

* DPIA where applicable; retention/erasure; data minimization.
* **Re-identification tests**; avoid memorization; synthetic data with caution.

**Outputs**

* `Fairness_Privacy.md` with metrics, slices, mitigations, and residual risk.

---

## Security & Supply Chain: SBOM, Signatures, SAST/DAST, Repro Builds

**SBOM (SPDX)**

* Enumerate dependencies; license IDs; versions pinned.

**Signatures/Attestations**

* Provenance for builds (e.g., Sigstore-like concept). Verify at **C9**.

**Scans**

* **SAST/DAST/Secrets** scans; CVE gate with exceptions dual-signed.

**Reproducible Builds**

* Deterministic environments; lockfiles; build metadata in the **Compliance Ledger**.

---

## Simplicity & Optimization: C8.4 → C8.5, Perf Pareto

**C8.4 — Simplicity First**

* Remove non-essential components; prove **no capability regression**.

**C8.5 — Optimization**

* Profile CPU/memory/energy/cost; targeted micro-opts; re-benchmark.

**Perf Pareto**

* Optimize along time/memory/energy/cost axes; pick efficient frontiers for the context.

---

## Continuous Assurance: Canary, Shadow, Drift, TTL, Rollback

**Canary/Shadow**

* Limited exposure; parallel shadow to compare against control.

**Drift Detection**

* Monitor input/output distributions; error surfaces; fairness slices.

**Evidence TTL & Re-Verify**

* Evidence ages; periodic re-validation required.

**Auto-Rollback**

* Triggered on error thresholds, drift spikes, or fairness regressions.

---

## Productization: APIs/CLIs, Config, Versioning (SemVer)

**Interfaces**

* Minimal, stable APIs/CLIs; configuration via files/env; telemetry hooks.

**Versioning & Compat**

* SemVer; backward-compat tests; deprecation notices.

**Field Kit**

* Runbooks, failure injection, rollback plan; training & change management.

---

## Graph-Enhanced Reasoning: Knowledge Graphs & Ontologies

**When to Use**

* Complex causal domains; multi-stakeholder constraints; large hypothesis sets.

**What to Produce**

* Node/edge outline; centrality rankings; gaps (structural holes). Link nodes to ledger entries.

**How GCP Uses Graphs**

* Influence mining (Phase 2), hypothesis selection (Phase 4), assumption criticality (Phase 3), drift signals (Phase 14).

---

## Checkpoint-Gate UX: Proceed / Branch / Return / End & Export

**Universal Banner**

* Context Recap; Next Moves; copy-paste commands; mode state; auto-mode intent.

**Full Run vs Auto Mode**

* FRM: stop at every checkpoint. AM: continue unless critical gate or user-flagged.

**Seamless Resume**

* Reprint last checkpoint; use **Decision Ledger** and **Context Recap** to resume without re-running earlier phases.

---

## Risk-Tiered Lanes (R1–R3): Rigor by Impact

* **R1:** N≥15, seeds≥5; integrity-lite; light compliance.
* **R2:** N≥30, seeds≥10; full integrity, SBOM/signing; CE recommended.
* **R3:** N≥50, seeds≥20; FMEA/STPA/GSN/DPIA/HIL; CE required; dual-sign waivers.

**Scaling**

* Tests, documentation depth, and gate thresholds scale with tier.

---

## Decision Science: Forecasting, Calibration, Brier

**Forecasts**

* Each material decision logs a probability forecast; outcome evaluated later.

**Brier Score**

* Measures calibration; tracked across runs.

**Expected Value (EV)**

* EV = Σ P(outcome)×Value − Costs − RiskLoad. Normalized into **WIS**.

---

## Measurement: KPIs, p50/p95/p99, Energy/Cost, TCO

**KPIs**

* Define clear primary/secondary metrics; align to problem pain.

**Tails & QoS**

* p95/p99 matter for user experience; track alongside median.

**Cost/Energy & TCO**

* Treat cost/energy as first-class; model TCO and adoption friction.

---

## Minimal-Intervention Track: Patterns & Fallbacks

**Principle**

* Favor smallest effective intervention; never block non-tech improvements.

**Patterns**

* Advisory-only mode; manual workflows; signage/alerts; phased feature flags.

**When to Switch**

* If innovation doesn’t clear benefits quickly, hold advisory mode while refining.

---

## Human Factors & Adoption: Training, Change Mgmt

**Adoption Readiness (C6.9)**

* Serviceability, training curricula, change management, documentation clarity, TCO fit.

**Usability**

* Defaults safe; failure messages actionable; progressive disclosure in tooling.

---

## Templates: Prompts, Checklists, Ledgers

**Initiate**

```
Initiate GCP and Run Spark: <idea>.
Mode: <Full Run | Auto>.
Risk Tier: <R1 | R2 | R3>.
Objective: <success>.
Constraints: <hard/soft>.
Deliverables: <code/docs/field kit/etc>.
```

**Checkpoint Decision**

```
proceed 1
```

**Ledgers**

* Run, Decision, Assumption (A/B/C), Evidence, Benchmark, Optimization, Risk/Safety, Compliance.

**Checklists**

* Worth-It (C−0.5), Validation (C7/C7.Sigma), Simplicity (C8.4), Optimization (C8.5), Field Realism (C6.9), Release (C9), CE (Phase 14).

---

## FAQ: Troubleshooting & Common Pitfalls

* **Tunnel vision:** Invoke graph-enhanced reasoning; add contrasting baselines.
* **Weak stats:** Increase N/seeds; add nonparametric tests; re-run tails.
* **Auto mode misstep:** `return C#.#` and switch to Full Run for that section.
* **Security gaps:** Regenerate SBOM; rerun SAST/DAST; pin/upgrade deps.
* **Fairness regressions:** Add slice-specific mitigations or gating rules.

---

## Glossary

* **Spark:** User’s invention prompt.
* **WIS:** Worth-It Score (0–1).
* **C-Gates:** Formal decision gates (C−0.5, C6.9, C7, C7.Sigma, C8.4, C8.5, C9).
* **CE:** Continuous Evaluation.
* **PBT:** Property-Based Testing.
* **SBOM:** Software Bill of Materials.
