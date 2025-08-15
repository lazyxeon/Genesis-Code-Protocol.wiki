# GCP V49: Phases & Gates (Verbatim + Summary + Breakdown)

**Modes:** Full Run (pause at every checkpoint) • Auto (prints Gate Decision Card before acting; pauses on judgment calls/critical risk).  
**Gate Card fields:** Options (Proceed/Branch/Return/End), AI Rec + Why, Confidence, Cost/Time, Risk.  
**Ledgers:** RUN, DECISION, ASSUMPTION, EVIDENCE, BENCHMARK, OPTIMIZATION, RISK_SAFETY, COMPLIANCE, CONTRADICTION, C_K, MORPH_FUTURES, ADVERSARY.  
**Risk tiers:** R1/R2/R3; Evidence TTL defaults tracked in `15_ce/PLAN.md`.

---

## PRE-EXECUTION

### −0.8 — TRIZ/ARIZ Contradiction Resolution → **C−0.8**
**Verbatim (from V49.0):** _[2. Phase −0.8 — Contradiction Resolution (TRIZ/ARIZ)
Objective: Identify and resolve contradictions early to avoid trade‑off‑locked designs.
Activities
Contradiction Identification (technical/administrative/perceived).
TRIZ Matrix: improving vs worsening features; applicable principles.
Ideal Final Result (IFR) with feasibility score.
Resource Scan (materials, data, unused capabilities).
Candidate Resolutions (elimination, separation, transformation).
Outputs
RunID_-0.8_Contradiction_Map.md, RunID_-0.8_IFR_Scenarios.md, RunID_-0.8_Resolution_Options.md; update CONTRADICTION_LEDGER.md.
⛔ Gate C−0.8 — Contradictions Resolved/Justified
Pass: all contradictions listed; ≥2 resolutions each or justified waiver.
Fail: missing contradictions or insufficient attempts.
Prompt
[−0.8] Run TRIZ contradictions; map, IFRs, ≥2 resolutions each; update ledger.
]_  
**Summary:** Surface contradictions early; propose ≥2 resolutions per contradiction; capture IFRs and available resources.  
**Breakdown:**  
- Inputs: Spark/goal, constraints known so far.  
- Steps: Map contradictions → IFR scenarios → ≥2 resolutions each → log assumptions.  
- Outputs: Contradiction map, IFR list, candidate resolutions.  
**Gate (Pass):** Every contradiction has candidate resolutions or a justified waiver.  
**Artifacts:** `RunID_-0.8_Contradiction_Map.md`, `RunID_-0.8_IFR_Scenarios.md`, **CONTRADICTION_LEDGER**.  
**Prompt:** `[-0.8] Map contradictions; propose ≥2 fixes each; write IFRs; update ledger.`  
**Runner hooks:** OT/Mobility often add safety constraints here.

---

### −0.5A — C-K Drift Check → **C−0.5A**
**Verbatim:** _[3. Phase −0.5A — Concept–Knowledge Drift Check (C‑K)
Objective: Keep concepts anchored to knowledge; plan bridges for gaps.
Activities
C‑space list; K‑space facts; C↔K mapping; blind/orphan detection; bridging plans.
Outputs
RunID_-0.5A_CK_Map.md, RunID_-0.5A_Drift_Gaps.md; update C_K_LEDGER.md.
⛔ Gate C−0.5A — Drift Acceptable
Pass: no blind/orphan without bridging plan.
Fail: any gap lacks a plan.
Prompt
[−0.5A] Map C↔K, mark gaps, create bridging plans; update C_K_LEDGER.md.
]_  
**Summary:** Make concept space (C) vs knowledge space (K) explicit; find blind/orphan areas; plan bridges.  
**Breakdown:** Build C list → build K facts → C↔K mapping → blind/orphan detection → bridging plan.  
**Gate:** No blind/orphan remains without a bridging plan.  
**Artifacts:** `RunID_-0.5A_CK_Map.md`, `RunID_-0.5A_Bridges.md`, **C_K_LEDGER**.  
**Prompt:** `[-0.5A] Create C and K sets; map; record bridges.`

---

### −1 — Worth-It Sprint (Go/No-Go) → **C−0.5**
**Verbatim:** _[4. Phase −1 — Worth‑It Discovery Sprint
Objective: Decide whether to proceed.
Activities
Problem framing; baselines (Do‑Nothing/Non‑Tech/Minimal‑Tech); Four‑Fit; risk scan; compute WIS/EVM; ≥5 forecasts with Brier tracking.
Outputs
RunID_-1_WorthIt_Report.md, RunID_-1_Baselines.md, RunID_-1_Forecasts.csv; update ledgers.
⛔ Gate C−0.5 — Worth‑It
Pass: WIS meets tier threshold (R1≥0.6/R2≥0.7/R3≥0.8); no hard blockers.
Fail: below threshold or hard blocker.
Prompt
[−1] Build baselines; compute WIS/EVM; log 5+ forecasts (Brier); decide go/no‑go.
]_  
**Summary:** Decide whether the project is worth continuing using baselines, Four-Fit, and forecast quality.  
**Breakdown:** Baselines → Four-Fit → ≥5 forecasts with Brier tracking → compute WIS/EVM → decision.  
**Gate:** Meets tier thresholds (e.g., R1≥0.6, R2≥0.7, R3≥0.8) and no unmitigated blockers.  
**Artifacts:** `RunID_-1_WorthIt_Report.md`, `RunID_-1_Baselines.md`, `RunID_-1_Forecasts.csv`.  
**Prompt:** `[-1] Build baselines, Four-Fit, forecasts; report WIS/EVM; decide.`

---

## CORE EXECUTION

### 0 — Opportunity & Mode / Runner Handshake → **C0.1**
**Verbatim:** _[5. Phase 0 — Opportunity Scan & Mode/Runner Handshake
Objective: Lock frame, initialize ledgers, choose mode, optionally suggest runners.
Activities
Register Spark; initialize ledgers; 3–7 frames scored on novelty/feasibility/impact; choose FRM/AM; suggest runners (do not attach unless told).
Outputs
RunID_0_Opportunities.csv, RunID_0_Runner_Selection.md; update RUN_LEDGER.md & DECISION_LEDGER.md.
⛔ Gate C0.1 — Mode/Opportunity Locked
Pass: frame & mode selected; ledgers initialized; runner decision recorded.
Prompt
[0] Present top frames (scores), ask for mode, suggest optional runner(s); log decision.
]_  
**Summary:** Frame opportunities, choose mode (Full/Auto), and record runner decisions.  
**Breakdown:** Frame 3–7 options → score novelty/feasibility/impact → choose mode → suggest runners (do not attach unless asked) → init ledgers.  
**Gate:** Frame chosen, mode logged, runner decision recorded.  
**Artifacts:** `RunID_0_Opportunities.csv`, `RunID_0_Runner_Selection.md`, **RUN/DECISION_LEDGER**.  
**Prompt:** `[0] Present top frames + recommended mode; log runner decision.`

---

### 1 — Context & Precedents → **C1.1**
**Verbatim:** _[6. Phase 1 — Context & Precedent Map
Objective: Dossier of background, SOTA, failures, constraints.
Activities
Literature/patent sweep; historical timeline; failure analysis; SOTA metrics; constraints; optional textual graph.
Outputs
RunID_1_Context_Dossier.md, RunID_1_Precedent_Map.md.
⛔ Gate C1.1 — Context Locked
Pass: dossier includes timeline, SOTA anchors, failures, constraints.
Fail: missing SOTA anchors or prior art.
Prompt
[1] Write Context & Precedent Map; produce dossier.
]_  
**Summary:** Build a dossier of background, SOTA anchors, failures, constraints, and timeline.  
**Breakdown:** Literature/patents → prior failures → SOTA metrics → constraints → timeline.  
**Gate:** Dossier complete with SOTA anchors, failures, constraints, and timeline.  
**Artifacts:** `RunID_1_Context_Dossier.md`, `RunID_1_Precedent_Map.md`.  
**Prompt:** `[1] Compile context dossier; include SOTA, failures, timeline.`

---

### 2 — Influence Harvesting → **C2.1**
**Verbatim:** _[7. Phase 2 — Influence Harvesting (Cross‑Domain)
Objective: Import adaptable patterns from other domains.
Activities
Pick 3–5 unrelated domains; extract patterns; build Influence Matrix with transferability scores; filter by constraints.
Outputs
RunID_2_Influence_Matrix.md; update EVIDENCE_LEDGER.md.
⛔ Gate C2.1 — Influences Locked
Pass: ≥3 viable cross‑domain adaptations.
Fail: none ≥0.5 transferability.
Prompt
[2] Build Influence Matrix; lock viable motifs.
]_  
**Summary:** Borrow ideas from 3–5 unrelated domains and score transferability.  
**Breakdown:** Pick domains → Influence Matrix → rate transferability → shortlist ≥3 adaptations.  
**Gate:** ≥3 viable adaptations (score ≥0.5).  
**Artifacts:** `RunID_2_Influence_Matrix.md`, **EVIDENCE_LEDGER**.  
**Prompt:** `[2] Build Influence Matrix; pick ≥3 cross-domain ideas.`

---

### 2.5 — Futures & Morph Space → **C2.5**
**Verbatim:** _[8. Phase 2.5 — Futures & Morph Space Exploration
Objective: Expand design space via scenarios & morphological analysis.
Activities
2×2 uncertainty map; morph table; generate & filter combinations; select ≥3 high‑potential combos.
Outputs
RunID_2.5_Uncertainty_Map.md, RunID_2.5_Morph_Table.csv; update MORPH_FUTURES_LEDGER.md.
⛔ Gate C2.5 — Futures/Morph Locked
Pass: ≥3 feasible combinations consistent with constraints.
Prompt
[2.5] Create 2×2 + morph table; select ≥3 combinations.
]_  
**Summary:** Explore uncertainty axes and recombine features to form feasible futures.  
**Breakdown:** 2×2 uncertainty map → morph table → select ≥3 feasible combos.  
**Gate:** Feasible combos consistent with constraints and envelope.  
**Artifacts:** `RunID_2.5_Uncertainty_Map.md`, `RunID_2.5_Morph_Table.csv`, **MORPH_FUTURES_LEDGER**.  
**Prompt:** `[2.5] Create 2×2 + morph table; pick three futures.`

---

### 3 — Constraints & Envelope → **C3.1**
**Verbatim:** _[9. Phase 3 — Constraints & Design Envelope
Objective: Bound solution space and define performance targets.
Activities
Enumerate hard/soft constraints; define MVP/target/stretch; tag assumptions A/B/C; write verification plans for A‑class.
Outputs
RunID_3_Constraint_Ledger.md, RunID_3_Assumption_Ledger.md.
⛔ Gate C3.1 — Envelope Locked
Pass: constraints documented; envelope defined; A‑assumptions have tests.
Prompt
[3] Write Constraint Ledger & Envelope; tag assumptions; define tests.]_  
**Summary:** Lock hard/soft constraints and operating envelope; classify assumptions (A/B/C) and tests for A-class.  
**Breakdown:** Enumerate constraints → define MVP/target/stretch → assumptions A/B/C → tests for A.  
**Gate:** Envelope defined; A-assumptions testable.  
**Artifacts:** `RunID_3_Constraint_Ledger.md`, `RunID_3_Assumption_Ledger.md`.  
**Prompt:** `[3] Write constraints & envelope; mark A/B/C; add tests.`

---

### 4 — Hypotheses & Branch Tree → **C4.1**
**Verbatim:** _[10. Phase 4 — Hypotheses & Branch Tree
Objective: Generate, score, and structure solution hypotheses.
Activities
Create 5–10 hypotheses; score Feasibility/Innovation/Constraint‑Fit; rank; build branch tree; survivability pre‑check.
Outputs
RunID_4_Hypotheses.md, RunID_4_BranchTree.md.
⛔ Gate C4.1 — Hypotheses Locked
Pass: ≥5 viable; top 2–3 selected; alternates documented.
Prompt
[4] Propose 5–10 hypotheses; score & select; map branch tree.
]_  
**Summary:** Propose 5–10 hypotheses, score, rank, and branch.  
**Breakdown:** Generate 5–10 → score feasibility/impact/confidence → select top 2–3 → branch plan.  
**Gate:** ≥5 viable; top set chosen; alternates recorded.  
**Artifacts:** `RunID_4_Hypotheses.md`, `RunID_4_BranchTree.md`.  
**Prompt:** `[4] Propose and score hypotheses; branch plan.`

---

### 4.A — Red-Team Attack → **C4.A**
**Verbatim:** _[11. Phase 4.A — Red Team Hypothesis Attack
Objective: Break selected hypotheses before architecture.
Activities
Adversary persona attacks feasibility, scalability, ethics/compliance, security, adoption; define countermeasures; score survivability.
Outputs
RunID_4A_RedTeam_Log.md, RunID_4A_Survivability_Scores.md; update ADVERSARY_LEDGER.md.
⛔ Gate C4.A — Survivability
Pass: survivability ≥0.75; critical vulnerabilities mitigated/waived.
Prompt
[4.A] Red‑team selected hypotheses; document attacks/defenses; score.
]_  
**Summary:** Stress the best hypotheses with adversary personas; document survivability & countermeasures.  
**Breakdown:** Threat model → attack vectors → mitigations → survivability ≥0.75.  
**Gate:** Critical vulns mitigated or waived; survivability threshold met.  
**Artifacts:** `RunID_4A_RedTeam_Log.md`, `RunID_4A_Survivability_Scores.md`, **ADVERSARY_LEDGER**.  
**Prompt:** `[4.A] Red-team the frontrunners; log mitigations.`

---

### 5 — Conceptual Modeling & Architecture → **C5.1**
**Verbatim:** _[12. Phase 5 — Conceptual Modeling & Architecture
Objective: Convert surviving hypotheses into explicit component/flow designs.
Activities
List components; specify interfaces; nominal/degraded flows; failure modes; trace to constraints & assumptions.
Outputs
RunID_5_Architecture_Blueprint.md, RunID_5_Interface_Spec.md; update assumption links.
⛔ Gate C5.1 — Architecture Locked
Pass: components, interfaces, flows (incl. degraded), and failure modes specified.
Prompt
[5] Draft architecture: components, interfaces, flows, failures; link to assumptions.
]_  
**Summary:** Define components, interfaces, nominal/degraded flows, and failure modes; trace to constraints.  
**Breakdown:** Components → interfaces → nominal/degraded flows → failure modes → tracing.  
**Gate:** Architecture solid with degraded modes and failure analysis.  
**Artifacts:** `RunID_5_Architecture_Blueprint.md`, `RunID_5_Interface_Spec.md`.  
**Prompt:** `[5] Blueprint architecture with interfaces & degraded flows.`

---

### 6 — Simulation & Functional Modeling → **C6.1**
**Verbatim:** _[13. Phase 6 — Simulation & Functional Modeling
Objective: Validate feasibility through analytical/virtual modeling.
Activities
Choose modeling approach; define parameters/stressors; execute reps (tiered); capture performance, failure triggers, emergent behavior.
Outputs
RunID_6_Simulation_Ledger.md, RunID_6_Perf_Table.csv.
⛔ Gate C6.1 — Simulation Pass
Pass: meets MVP envelope; no critical failure without mitigation.
Prompt
[6] Simulate with parameters/stressors; output PERF_TABLE & SIMULATION_LEDGER.
]_  
**Summary:** Choose modeling approach; simulate with stressors; capture performance/emergent behavior.  
**Breakdown:** Model choice → parameters → stress tests → results ledger.  
**Gate:** MVP envelope satisfied; no critical unmitigated failure.  
**Artifacts:** `RunID_6_Simulation_Ledger.md`, `RunID_6_Perf_Table.csv`.  
**Prompt:** `[6] Simulate under stress; report performance.`

---

### 6.5 — Multi-Agent War Game → **C6.5**
**Verbatim:** _[14. Phase 6.5 — Multi‑Agent War Game
Objective: Stress the system against adaptive adversaries.
Activities
Defender vs Adversary; vectors: performance denial, poisoning, timing, boundary faults; mitigation cycles; score integrity & recovery.
Outputs
RunID_6.5_WarGame_Report.md; update ADVERSARY_LEDGER.md.
⛔ Gate C6.5 — Integrity
Pass: integrity ≥0.8; recovery within envelope.
Prompt
[6.5] Run adversarial war game; log cycles; score integrity.
]_  
**Summary:** Run defender vs adversary cycles (denial, poisoning, timing, boundary faults).  
**Breakdown:** Scenario set → iterative attacks/defenses → integrity score ≥0.8.  
**Gate:** Integrity threshold met; recovery within envelope.  
**Artifacts:** `RunID_6.5_WarGame_Report.md`, **ADVERSARY_LEDGER**.  
**Prompt:** `[6.5] Adversarial simulations; log outcomes.`

---

### 7 — Iterative Refinement & Convergence → **C7.1**
**Verbatim:** _[15. Phase 7 — Iterative Refinement & Convergence
Objective: Improve until targets met or returns diminish.
Activities
Diagnose gaps; plan changes; refinement cycles; stop after 3× <5% gains; record improvement curves.
Outputs
RunID_7_Refinement_Ledger.md, RunID_7_Convergence_Curve.csv.
⛔ Gate C7.1 — Converged Design
Pass: MVP metrics met; diminishing returns reached.
Prompt
[7] Iterate targeted refinements; stop after 3× <5% gains; log convergence.
]_  
**Summary:** Iterate until targets met or <5% gain for three consecutive rounds.  
**Breakdown:** Targeted improvements → track curves → stop criteria.  
**Gate:** MVP metrics met and diminishing returns achieved.  
**Artifacts:** `RunID_7_Refinement_Ledger.md`, `RunID_7_Convergence_Curve.csv`.  
**Prompt:** `[7] Iterate with objective gains; stop when diminishing.`

---

### 8 — Integration & System Assembly → **C8.1**
**Verbatim:** _[16. Phase 8 — Integration & System Assembly
Objective: Assemble modules; verify end‑to‑end stability & compatibility.
Activities
Compose components; run integration tests; envelope re‑check; log residual anomalies & mitigations.
Outputs
RunID_8_Integration_Report.md.
⛔ Gate C8.1 — Integrated System
Pass: modules function together; metrics meet envelope.
Prompt
[8] Assemble system; run integration tests; confirm envelope; log issues.
]_  
**Summary:** Integrate modules; validate system behavior against envelope.  
**Breakdown:** Assemble → integration tests → regression checks.  
**Gate:** System passes integration tests; envelope respected.  
**Artifacts:** `RunID_8_Integration_Report.md`.  
**Prompt:** `[8] Assemble and validate integrated system.`

---

### 9 — Validation & Benchmarking (+ **C7**, **C7.Sigma**, **C7.Repro**)
**Verbatim:** _[17. Phase 9 — Validation & Benchmarking (+ C7.Repro)
Objective: Establish significance and tail behavior vs baselines and SOTA.
Activities
Define test suite; tiered repetitions; tail analysis (p50/p95/p99); comparatives; fairness & privacy tests.
Outputs
RunID_9_Benchmark_Ledger.md, RunID_9_Fairness_Privacy.md.
⛔ Gate C7 — Replication & Significance
Pass: replication & significance thresholds met.
⛔ Gate C7.Sigma — Tail Risk Acceptable
Pass: tails within risk bands; slice regressions ≤0.5% abs or justified.
⛔ Gate C7.Repro — Reproducibility Stamp
Pass: fresh‑seed reruns under ENV_LOCKFILE.yml reproduce medians/CI & tails within tolerance.
Artifacts: REPRO_PROTOCOL.md, REPRO_RESULTS.csv, ENV_LOCKFILE.yml.
Prompt
[9] Validate vs baselines/SOTA; report tails & significance; then run C7.Repro protocol.
]_  
**Summary:** Validate vs baselines/SOTA incl. tails; then reproduce with fresh seeds/environment.  
**Breakdown:** Test suite → p50/p95/p99 → fairness/privacy → **C7.Repro** with `REPRO_PROTOCOL.md`, `REPRO_RESULTS.csv`, `ENV_LOCKFILE.yml`.  
**Gate:** Significance achieved, tail risks acceptable, reproducibility confirmed.  
**Artifacts:** `RunID_9_Benchmark_Ledger.md`, `RunID_9_Fairness_Privacy.md`, repro files.  
**Prompt:** `[9] Validate + tails; run reproducibility protocol.`

---

### 10 — **C8.4** Simplicity then **C8.5** Optimization
**Verbatim:** _[18. Phase 10 — Simplicity (C8.4) & Optimization (C8.5)
Objective: First reduce complexity, then optimize without regressions.
Activities
C8.4: complexity audit; prune non‑essentials; prove capability unchanged.
C8.5: profiling; optimize hotspots; re‑benchmark.
Outputs
RunID_10_Simplicity_Report.md, RunID_10_Optimization_Ledger.md; update OPTIMIZATION_LEDGER.md.
⛔ Gates
C8.4 Pass: complexity targets met with zero capability loss.
C8.5 Pass: perf/cost improves or holds; no regressions.
Prompt
[10] Enforce Simplicity (C8.4) then Optimization (C8.5); prove no regressions.
]_  
**Summary:** Reduce complexity with zero capability loss; then optimize without regressions.  
**Breakdown:** Simplicity diffs → profiling → targeted optimizations → regression suite.  
**Gate:** Same or better capability; complexity lower; no regressions.  
**Artifacts:** `RunID_10_Simplicity_Report.md`, `RunID_10_Optimization_Ledger.md`, **OPTIMIZATION_LEDGER**.  
**Prompt:** `[10] Enforce simplicity first, then optimize.`

---

### 11 — Productization & Packaging (+ **11.3 IP & Disclosure**) → **C6.9**
**Verbatim:** _[19. Phase 11 — Productization & Packaging (+ 11.3 IP & Disclosure)
Objective: Prepare for deployment, usability, and adoption.
Activities
Deployment paths; install/setup; scalability; maintenance; compliance packaging; 11.3 IP & Disclosure (patentability scan, FTO notes, open/closed/mixed release plan, export controls, disclosure timing).
Outputs
RunID_11_Productization_Plan.md; setup scripts under 14_deployment/;
10_governance/ADR/ADR-IP-STRATEGY.md; 20_licenses/RELEASE_MATRIX.md; update COMPLIANCE_LEDGER.md.
⛔ Gate C6.9 — Field Realism & Adoption
Pass: serviceability, compliance, training, TCO credible; IP/disclosure coherent.
Prompt
[11] Productization plan, install scripts, scaling/maintenance, IP & Disclosure artifacts.
]_  
**Summary:** Prepare for field use: serviceability, TCO, compliance, IP/export/safe-use.  
**Breakdown:** Packaging plan → IP/disclosure → SBOM/signing → release matrix.  
**Gate:** Credible serviceability/compliance/TCO; IP/disclosure coherent.  
**Artifacts:** `RunID_11_Productization_Plan.md`, `RELEASE_MATRIX.md`, **COMPLIANCE_LEDGER**.  
**Prompt:** `[11] Productization plan incl. IP & Disclosure.`

---

### 12 — Documentation & Handoff → **C12.1**
**Verbatim:** _[20. Phase 12 — Documentation & Handoff
Objective: Deliver complete docs enabling third parties to operate and evolve.
Activities
Technical docs (architecture, interfaces, flows); operations (install/config/troubleshooting/recovery); maintenance; developer resources; compliance/safety docs.
Outputs
13_docs/OPERATIONAL_README.md, USER_GUIDE.md, TROUBLESHOOTING.md, FAQ.md, APPENDIX_HUMAN_STUDY.md.
⛔ Gate C12.1 — Docs & Handoff Locked
Pass: critical docs present; vetted by an external reviewer.
Prompt
[12] Produce operational/user/troubleshooting/FAQ & appendix; validate clarity.
]_  
**Summary:** Complete operational, user, troubleshooting docs; external reviewer validation.  
**Breakdown:** Draft docs → QA pass → external review → fixes.  
**Gate:** Docs clear and complete; reviewer sign-off.  
**Artifacts:** `13_docs/OPERATIONAL_README.md`, `USER_GUIDE.md`, `TROUBLESHOOTING.md`, `FAQ.md`.  
**Prompt:** `[12] Produce and validate docs.`

---

### 13 — Deployment Readiness & Safety Case → **C9**
**Verbatim:** _[21. Phase 13 — Deployment Readiness & Safety Case
Objective: Compile the safety case after Devastation Protocol has passed.
Activities
Safety case (hazards/mitigations/tests/residual risk); security attestations (SBOM, provenance/signatures, reproducibility); pre‑launch stress/adversarial QA; Ethics of Use Card; acceptance review (confirm C13.5 PASS).
Outputs
RunID_13_Safety_Case.md, RunID_13_Release_Notes.md, RunID_13_Signatures.txt, 08_safety_privacy/ETHICS_OF_USE_CARD.md.
⛔ Gate C9 — Signed Release
Prerequisite: C13.5 PASS.
Pass: dual sign‑off with complete safety case & attestations.
Prompt
[13] Compile safety case, attestations, and ethics card; confirm C13.5 PASS; prepare signatures for C9.
]_  
**Summary:** Compile the safety case and sign for release; requires C13.5 PASS.  
**Breakdown:** Evidence bundle → signatures → ethics of use card.  
**Gate:** Safety case completeness; signatures; go for C9.  
**Artifacts:** `RunID_13_Safety_Case.md`, `RunID_13_Release_Notes.md`, `ETHICS_OF_USE_CARD.md`.  
**Prompt:** `[13] Assemble safety case and sign.`

---

### 13.5 — Devastation Protocol → **C13.5** (must pass before C9)
**Verbatim:** _[22. Phase 13.5 — Devastation Protocol (Red Team Gauntlet)
Objective: Simulate determined adversaries (cyber/social/physical/supply‑chain); neutralize critical kill chains.
Activities
Multi‑vector attacks; social engineering; physical tamper (if applicable); supply‑chain tampering; zero‑day search; deception resilience; kill‑chain analysis.
Outputs
RunID_13.5_Devastation_Report.md; update ADVERSARY_LEDGER.md.
⛔ Gate C13.5 — Devastation Survivability
Pass: all critical chains neutralized/mitigated; operational integrity retained.
Prompt
[13.5] Execute Devastation Protocol; document kill chains & mitigations; must PASS before C9.
]_  
**Summary:** Multi-vector attacks (social/physical/supply chain) and kill-chain neutralization.  
**Breakdown:** Attack playbook → execute → mitigations → prove neutralization.  
**Gate:** Critical chains neutralized or gated with rollback.  
**Artifacts:** `RunID_13.5_Devastation_Report.md`, **ADVERSARY_LEDGER**.  
**Prompt:** `[13.5] Execute devastation scenarios and harden.`

---

### 14 — Continuous Evaluation → **C14.1**
**Verbatim:** _[23. Phase 14 — Continuous Evaluation (CE)
Objective: Operate with live safeguards; detect drift; define auto‑rollback & re‑verify cadences.
Activities
Canary metrics/thresholds; shadow evaluation; drift detection; TTL & re‑verify; auto‑rollback rules.
Outputs
RunID_14_CE_Plan.md, RunID_14_CE_Results.md.
⛔ Gate C14.1 — CE Ready
Pass: canaries, drift, TTL/re‑verify, and rollback tested & documented.
Prompt
[14] Define CE plan; simulate; verify rollback.
]_  
**Summary:** Canary/rollback, drift monitors, TTL refresh cadence.  
**Breakdown:** CE plan → monitors → alerts → rollback drills.  
**Gate:** CE running; drill results recorded.  
**Artifacts:** `RunID_14_CE_Plan.md`, `RunID_14_CE_Results.md`.  
**Prompt:** `[14] Implement CE plan; run drills.`

---

### 14.5 — Continuous Adversary Shadowing → **C14.5**
**Verbatim:** _[24. Phase 14.5 — Continuous Adversary Shadowing
Objective: Background adversary probe post‑deployment to surface exploit paths early.
Activities
Rate‑limited logged probes; alert/rollback verification; propose hotfixes.
Outputs
RunID_14.5_Shadow_Attack_Log.md; update ADVERSARY_LEDGER.md.
⛔ Gate C14.5 — Shadowing Functional
Pass: shadow mode active; alerts & rollback verified.
Prompt
[14.5] Enable shadow adversary; verify alerts/rollback; log attempts & fixes.
]_  
**Summary:** Persistent adversary mirroring in shadow; feeds CE.  
**Breakdown:** Shadow scenarios → monitor → incident playbooks.  
**Gate:** Shadow coverage and response verified.  
**Artifacts:** `RunID_14.5_Shadow_Attack_Log.md`, **ADVERSARY_LEDGER**.  
**Prompt:** `[14.5] Enable and maintain adversary shadowing.`

---

### 15 — Archival, Export, Postmortem → **C15.1**
**Verbatim:** _[25. Phase 15 — Archival, Export, Postmortem
Objective: Package outputs; reflect; plan V+1.
Activities
Final package; postmortem; update Brier scores; V+1 roadmap.
Outputs
RunID_15_Postmortem.md, RunID_FinalPackage.zip (or manifest).
⛔ Gate C15.1 — Run Concluded
Pass: final manifest + postmortem + forecast updates complete.
Prompt
[15] Export final package; write postmortem; update forecasts; outline V+1.
]_  
**Summary:** Package, archive, and learn; update forecasts and open questions for V+1.  
**Breakdown:** Final manifest → export pack → postmortem → lessons learned.  
**Gate:** Manifest + export + postmortem complete.  
**Artifacts:** `RunID_15_Postmortem.md`, `RunID_FinalPackage.zip`.  
**Prompt:** `[15] Export final; write postmortem; set V+1 seed.`

---

## Runner hooks (where runners typically add checks)
- Code: 5/6/9/10/11  
- Physical: −0.8/3/5/9/11  
- OT: −0.8/3/5/6.5/11/13.5  
- Mobility: 5/6/6.5/9/13.5  
- LifeSci: −1/3/9/11/13  
- AgMRV: 1/2/2.5/3/9/14  
- FinTech: 1/3/9/11/13
Create page: Runners (V49): Verbatim + Summary + Breakdown
Source docs: Master Runner.pdf (+ runner parts in V49.0). Each runner has: Verbatim (seed list / micro-gates), Summary, When to attach, Breakdown, Pass criteria, Artifacts.

md
Copy
Edit
# Runners (V49): Verbatim + Summary + Breakdown

**What runners do:** add domain-specific roles, artifacts, and micro-gates on top of core GCP. GCP runs fine without them—attach only what you need.  
**Aliases:** human-friendly names map to canonical runners; combos allowed (e.g., `medical-ai` ⇒ [Code, LifeSci]; `industrial-robotics` ⇒ [OT, Mobility]).

---

## Code
**Verbatim (seeds):** `01_code/ARCHITECTURE_DECISIONS/ADR-0001.md`, `04_benchmarks/results/TEST_MATRIX.csv`, `11_product/api/ERROR_TAXONOMY.md`, `01_code/api/openapi.yaml`, `14_deployment/env_profiles/PIPELINE.yml`. _[add any additional seeds]_  
**Verbatim (micro-gates):** API Contracts • CodeCov • Idempotent Build • SecBudget.  
**Summary:** Preps software/ML projects for decisions, testing, API readiness, packaging.  
**When to attach:** building agents, SDK/CLI/API, or any code deliverable.  
**Breakdown:** author ADRs → define API & error taxonomy → create test matrix → CI pipeline with SBOM/signing.  
**Pass:** coverage/quality/security budgets met; release artifacts reproducible.  
**Artifacts:** ADR set, `openapi.yaml`, test matrix, SBOM/signatures, `ERROR_TAXONOMY.md`.

---

## Physical
**Verbatim (seeds):** `TOLERANCE_STACK.csv`, `BOM.csv`, `AVL.csv`, `CAE_SUMMARY.md`, `ASSEMBLY_SOP.md`, `DFMEA_PFMEA_LEDGER.md`, `TEST_FIXTURE_LEDGER.md`.  
**Summary:** Hardware/embedded rigor (tolerances, CAE, FMEA, fixtures).  
**When:** mechatronics, EE/ME, embedded HW.  
**Breakdown:** tolerance stack → DFMEA/PFMEA → CAE assumptions/results → fixtures & SOP.  
**Pass:** tolerance closure; CAE validation; DFMEA/PFMEA actions closed.  
**Artifacts:** BOM/AVL, CAE summary, DFMEA/PFMEA ledger, fixtures.

---

## Theory
**Verbatim (seeds):** `AXIOM_LEDGER.md`, `CONJECTURE_LEDGER.md`, `CITATION_GRAPH.txt`, `DERIVATION_STEPS.md`, `PROOF_CHECKS.md`, `13_docs/PAPER/…`, `REPRO_GUIDE.md`.  
**Summary:** Formal reasoning and publishable derivations.  
**When:** proofs/math-heavy work/safety arguments.  
**Breakdown:** axioms & conjectures → derivations → proof checks → paper bundle.  
**Pass:** proof obligations met; falsifiers addressed; reproducible derivations.  
**Artifacts:** axiom/conjecture ledgers, proof checks, paper kit.

---

## OT (Industrial & Utilities)
**Verbatim (seeds):** `OT/PLC_CONTRACTS.md`, `HMI_NAVIGATION_SPEC.md`, `NETWORK_ZONES_CONDUITS.md`, `SAFETY_SIF_REGISTER.md`, FAT/SAT protocols, `OT_SECURITY_LEDGER.md`.  
**Summary:** PLC/SCADA/DCS rigor, safety & security standards.  
**When:** plant/facility interfaces or critical infrastructure.  
**Breakdown:** zone/conduit model → PLC contracts → HMI spec → FAT/SAT → 62443 hardening.  
**Pass:** safety integrity, determinism, alarm handling, security baselines.  
**Artifacts:** zones & conduits, SIF register, FAT/SAT, security/safety ledgers.

---

## Mobility (Vehicles/Robotics/Aero)
**Verbatim (seeds):** `AUTOSAR_IF_SPEC.md`, `BUS_DIAG_SPEC.md`, `ODD_SPEC.md`, `FAILSAFE_BEHAVIORS.md`, `SIM_SCENARIO_SUITE.md`, `STRUCTURAL_COVERAGE_REPORT.md`, `OTA_UPDATE_PLAN.md`, `SAFETY_GOALS_LEDGER.md`.  
**Summary:** ODD definition, safety/coverage, OTA readiness.  
**When:** autonomy, vehicles, flight, robots.  
**Breakdown:** ODD → scenario suite → structural coverage → failsafes → OTA plan.  
**Pass:** coverage & safety goals; OTA rollback safe; conformity review passed.  
**Artifacts:** ODD/specs, coverage reports, safety goals, OTA plan.

---

## LifeSci
**Verbatim (seeds):** `VALIDATION_MASTER_PLAN.md`, `URS.md`, `FS.md`, `DS.md`, `IQ/OQ/PQ_PROTOCOL.md`, `PART11_ANNEX11_CONFIG.md`, `DATA_INTEGRITY_ALCOA+.md`, `CHANGE_CONTROL_SOP.md`, `DEVIATION_CAPA_LOG.csv`, `VALIDATION_TRACEABILITY_LEDGER.csv`, `RISK_MANAGEMENT_LEDGER.md`, `CLINICAL_EVIDENCE_PLAN.md`, `PHI_HANDLING_POLICY.md`.  
**Summary:** GxP CSV/CSA, Part 11/Annex 11, validation traceability.  
**When:** regulated life sciences/medical software.  
**Breakdown:** URS→FS→DS→IQ/OQ/PQ traceability • Part 11 config • CAPA/deviation • data integrity.  
**Pass:** validation plan executed, traceability intact, privacy/compliance controls in place.  
**Artifacts:** VMP, traceability ledger, CAPA/deviation logs, Part 11 config.

---

## AgMRV
**Verbatim (seeds):** `SEASON_TRIAL_PLAN.md`, `PLOT_MAP.geojson`, `AG_DATA_DICTIONARY.md`, `MRV_METHOD.md`, `FIELD_SAFETY_SOP.md`, `VARIABLE_RATE_PRESCRIPTIONS/*.json`, `SENSOR_CALIB_LEDGER.md`, `TRIAL_DESIGN_LEDGER.md`, `MRV_QAQC_LEDGER.md`.  
**Summary:** Agriculture & environmental MRV rigor and QA/QC.  
**When:** field trials, soil/carbon projects, environmental claims.  
**Breakdown:** season/trial design power → sensor calibration → MRV method → QA/QC.  
**Pass:** trial power achieved; calibration logged; QA/QC green.  
**Artifacts:** trial design ledger, MRV method, QA/QC ledger.

---

## FinTech
**Verbatim (seeds):** `MODEL_RISK_REGISTER.md`, `PCI_SEGMENTATION_MAP.md`, `KEY_MANAGEMENT_POLICY.md`, `KYC_POLICY.md`, `AML_PROGRAM.md`, `SANCTIONS_SCREENING_RULES.md`, `FAIR_LENDING_TEST_PLAN.md`, `ALERT_TUNING_PLAYBOOK.md`, `FAIRNESS_LEDGER.md`, `PCI_SEGMENTATION_LEDGER.md`.  
**Summary:** PCI/SOX and AML/KYC/sanctions + SR 11-7 model risk.  
**When:** payments/compliance or regulated finance.  
**Breakdown:** Reg scope → PCI segmentation & keys → KYC/AML/sanctions → fairness & audit pack.  
**Pass:** controls effective; model risk covered; audit trail complete.  
**Artifacts:** model risk register, PCI segmentation docs, policies, fairness tests.

---

## Commands & lifecycle
attach runner <name_or_alias>[, <name_or_alias> ...]
detach runner <name_or_alias>[, <name_or_alias> ...]
resolve runner <name_or_alias> # dry-run alias resolution
show runner status

r
Copy
Edit
On attach: seed missing files; commit `chore(runner:init): seed templates`; log decision in **DECISION_LEDGER**.  