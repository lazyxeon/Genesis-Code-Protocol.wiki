# GCP Wiki Home (V47.2)

Welcome to the **Genesis Code Protocol (GCP)** — formerly GRCP. GCP is an AI-native invention protocol that runs entirely in an LLM chat, producing field-test-ready results under checkpoint-gated governance.

**Status:** V47.2 (Dual-Mode + Renumbered Flow)  
**Repo:** See README for badges, install, and repo map.

---

## Quick Start (LLM-Only)
Upload the V47.2 manual to your model and paste:

Initiate GCP and Run Spark: <your idea>.
Mode: <Full Run | Auto>.
Risk Tier: <R1 | R2 | R3>.
Objective: <success criteria>.
Constraints: <hard/soft>.
Deliverables: <code/docs/field kit/etc>.

markdown
Copy
Edit

At each checkpoint, respond with:
- `proceed 1` • `branch Phase <n>` • `return C#.#` • `end & export`

> Tip: Use a short **Run ID** (e.g., `S42`) to prefix artifacts/ledgers.

---

## What GCP Is
A single protocol that guides an LLM from **idea → simulate → validate → productize → assure**, using evidence, baselines, and governance gates. It supports **Full Run** (stop at every gate) and **Auto Mode** (continues, pausing at critical gates). :contentReference[oaicite:2]{index=2}

**Why GCP**
- **Evidence > vibes:** worth-it modeling, realistic baselines, tails (p50/p95/p99)  
- **Security & compliance:** SBOM, signing/attestations, SPDX licensing  
- **Continuous Assurance:** canary → shadow → drift → TTL & re-verify → rollback :contentReference[oaicite:3]{index=3}

---

## Navigate the Wiki
- [[Explanation of Protocol Components]] — methods & governance used in GCP
- [[Full AI deep dive of  Github Repo and all things GCP related]] — phase-by-phase operations
- [[GCP V48 — Standalone Overview & Migration]] — **new** (proposed) V48 page

> For repo structure, notebooks/CLI, and links to protocol variants, see the repository README and file tree.

---

## Version Snapshot (V47.2)
**Key additions over V47.1**
- **Dual Modes:** Full Run & Auto Mode  
- **Universal Checkpoint Banner** (Context Recap, Next Moves, copy-commands)  
- **Renumbered flow** for better decision cadence  
- **Graph-Enhanced Reasoning (optional)** hooks (cluster/gap/centrality) :contentReference[oaicite:4]{index=4}

---

## Contributing
See `CONTRIBUTING.md` and open PRs to improve docs, examples, and templates.

## FAQ
- **Do I need tools?** No. The protocol runs in chat; CLI/Notebooks are accelerators.
- **Auto chose wrong?** `return C#.#` and switch to Full Run for that section.
- **Stats too weak?** Increase N/seeds; add non-parametrics and tails.
2) Explanation of Protocol Components → GCP Methods & Components (V47.2)
Replaces your current methods page with a clean, linkable reference. Preserves your structure, tightens copy, and adds consistent headings. 
GitHub

markdown
Copy
Edit
# GCP Methods & Components (V47.2)

This page explains the **methods alloyed into GCP**: reasoning systems, decision science, testing, safety, privacy, security, optimization, governance gates, and continuous assurance.

## Index
- [Reasoning Systems](#reasoning-systems-cot-tot-debate-reflexion-graph)
- [Planning & Decomposition](#planning--decomposition-task-graphs-hierarchies-roles)
- [Evidence & Statistics](#evidence--statistics-power-tails-replication-seeds)
- [Worth-It Realism](#worth-it-realism-baselines-evwis-four-fit-no-go)
- [Testing](#testing-unit-integration-property-based-metamorphic-fuzz)
- [Adversarial Safety](#adversarial-safety-attacks--red-teaming)
- [Fairness & Privacy](#fairness--privacy-metrics-dpia-re-id-defenses)
- [Security & Supply Chain](#security--supply-chain-sbom-signatures-sastdast-repro-builds)
- [Simplicity & Optimization](#simplicity--optimization-c84--c85-perf-pareto)
- [Continuous Assurance](#continuous-assurance-canary-shadow-drift-ttl-rollback)
- [Productization](#productization-apisclis-config-versioning-semver)
- [Graph-Enhanced Reasoning](#graph-enhanced-reasoning)
- [Checkpoint-Gate UX](#checkpoint-gate-ux)
- [Risk-Tiered Lanes](#risk-tiered-lanes)
- [Decision Science](#decision-science-forecasting-calibration-brier)
- [Measurement](#measurement-kpis-p50p95p99-energycost-tco)
- [Minimal-Intervention Track](#minimal-intervention-track)
- [Human Factors](#human-factors--adoption)
- [Templates & Ledgers](#templates--ledgers)
- [FAQ](#faq)
- [Glossary](#glossary)

---

## Reasoning Systems (CoT, ToT, Debate, Reflexion, Graph)
- **CoT** for internal decomposition; publish summaries at checkpoints.
- **ToT** via Phase-4 Branch Tree; prune/select alternatives.
- **Dual-Scientist Debate**: proponent vs skeptic cite ledgers before C7/C8.
- **Reflexion**: log errors; adapt prompts/assumptions.
- **Graph-Enhanced** (optional): small knowledge/causal graphs improve influence mining, hypothesis selection, and assumption criticality.

## Planning & Decomposition (Task Graphs, Hierarchies, Roles)
- Task graphs track phase/artifact deps; enables Branch/Return.
- Hierarchy: goal → modules → components → functions → tests.
- Roles (virtual team): Planner, Inventor, Engineer, Adversary, Optimizer, Productizer, Operator, Auditor — all cite ledgers, not opinions.

## Evidence & Statistics (Power, Tails, Replication, Seeds)
- **R1:** N≥15 / seeds≥5 • **R2:** N≥30 / ≥10 • **R3:** N≥50 / ≥20.  
- Non-parametrics on medians; report **p50/p95/p99**; CIs + effect sizes.
- Always compare **Do-Nothing / Non-Tech / Minimal-Tech / SOTA**.

## Worth-It Realism (Baselines, EV/WIS, Four-Fit, No-Go)
- EV/WIS thresholds: **≥0.6 (R1), ≥0.7 (R2), ≥0.8 (R3)** at **C−0.5**.
- **Four-Fit**: Problem–User/World and Solution–Problem/Capability.
- **No-Go memo** is a valid outcome with a non-tech path.

## Testing (Unit, Integration, Property-Based, Metamorphic, Fuzz)
- Unit/Integration with invariants and pre/postconditions.
- **PBT** for invariants; **Metamorphic** for ML/heuristic transformations.
- **Fuzz** prompts/APIs; **Mutation** to harden tests.

## Adversarial Safety (Attacks & Red Teaming)
- Threats: Indirect Prompt Injection, jailbreaks, data poisoning, evasion, exfiltration.
- Defenses: sandboxing, allowlists, sanitation, validation, budgets/timeouts, secrets hygiene.
- Red-team harness; dual-sign waivers; verify fixes at **C7/C7.Sigma**.

## Fairness & Privacy (Metrics, DPIA, Re-ID Defenses)
- Choose parity metrics per domain; **≤0.5%** absolute regression unless waived.
- DPIA/retention/erasure; re-id checks; synthetic data with caution.
- Output: `Fairness_Privacy.md` (metrics, slices, mitigations, residual risk).

## Security & Supply Chain (SBOM, Signatures, SAST/DAST, Repro Builds)
- SPDX SBOM; signatures/attestations; SAST/DAST/Secrets; CVE gating.
- Reproducible builds; lockfiles; compliance ledger entries.

## Simplicity & Optimization (C8.4 → C8.5, Perf Pareto)
- **C8.4:** Remove non-essentials; show no regression.  
- **C8.5:** Profile CPU/mem/energy/cost; optimize; re-benchmark.

## Continuous Assurance (Canary, Shadow, Drift, TTL, Rollback)
- Canary + shadow comparisons; **drift** signals; evidence **TTL** and re-verify cadence; automatic rollback.

## Productization (APIs/CLIs, Config, Versioning — SemVer)
- Minimal stable interfaces; telemetry hooks; compat tests; runbooks & rollback plan.

## Graph-Enhanced Reasoning
- Use when causal complexity/stakeholders are high; export simple node/edge outlines with centrality/gaps.

## Checkpoint-Gate UX
- Universal banner (Context Recap + Next Moves + commands).
- **Full Run vs Auto:** FRM stops at every checkpoint; AM continues, pausing at critical gates; always log auto decisions.

## Risk-Tiered Lanes
- **R1:** integrity-lite • **R2:** full integrity + SBOM/signing • **R3:** FMEA/STPA/GSN/DPIA/HIL; CE required.

## Decision Science (Forecasting, Calibration, Brier)
- Log probability forecasts; track **Brier** scores; compute EV/WIS.

## Measurement (KPIs, p50/p95/p99, Energy/Cost, TCO)
- Prioritize user-experience tails and total-cost impacts.

## Minimal-Intervention Track
- Prefer smallest effective change; advisory-only modes and phased flags.

## Human Factors & Adoption
- **C6.9**: serviceability, training, change mgmt, documentation clarity, TCO fit.

## Templates & Ledgers
- Initiation / Checkpoint commands; Ledgers: Run, Decision, Assumption, Evidence, Benchmark, Optimization, Risk/Safety, Compliance.

## FAQ
- Tunnel vision → add graphs/baselines.  
- Stats weak → increase N/seeds; non-parametrics; tails.  
- Auto misstep → `return C#.#`, switch to Full Run.

## Glossary
Spark (prompt) • WIS • C-Gates • CE • PBT • SBOM