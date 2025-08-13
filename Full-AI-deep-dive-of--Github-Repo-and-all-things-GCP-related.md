<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GCP Wiki (V47.2) — Full Depth</h1>
<blockquote>
<p>This wiki is organized as copy‑ready pages for a GitHub Wiki. Each top‑level heading = a page. Use the <strong>Index / Sidebar</strong> to wire page links. Internal links use GitHub Wiki syntax: <code inline="">[[Page Title]]</code>.</p>
</blockquote>
<hr>
<h2>Index / Sidebar</h2>
<ul>
<li>
<p>[[About GCP (Overview &amp; Philosophy)]]</p>
</li>
<li>
<p>[[Getting Started (LLM‑Only)]]</p>
</li>
<li>
<p>[[Phase Map &amp; Gates (V47.2)]]</p>
</li>
<li>
<p>[[Phase −1: Worth‑It Discovery Sprint]]</p>
</li>
<li>
<p>[[Phase 0: Opportunity Scan &amp; Mode Handshake]]</p>
</li>
<li>
<p>[[Phase 1: Context &amp; Precedent Map]]</p>
</li>
<li>
<p>[[Phase 2: Influence Harvesting (Cross‑Domain)]]</p>
</li>
<li>
<p>[[Phase 3: Constraints &amp; Design Envelope]]</p>
</li>
<li>
<p>[[Phase 4: Hypotheses &amp; Branch Tree]]</p>
</li>
<li>
<p>[[Phase 5: Conceptual Modeling &amp; Architecture Draft]]</p>
</li>
<li>
<p>[[Phase 6: Simulation &amp; Functional Modeling]]</p>
</li>
<li>
<p>[[Phase 7: Iterative Refinement &amp; Convergence]]</p>
</li>
<li>
<p>[[Phase 8: Integration &amp; System Assembly]]</p>
</li>
<li>
<p>[[Phase 9: Validation &amp; Benchmarking (C7 / C7.Sigma)]]</p>
</li>
<li>
<p>[[Phase 10: Simplicity then Optimization (C8.4 → C8.5)]]</p>
</li>
<li>
<p>[[Phase 11: Productization &amp; Packaging (C6.9)]]</p>
</li>
<li>
<p>[[Phase 12: Documentation &amp; Handoff Package]]</p>
</li>
<li>
<p>[[Phase 13: Deployment Readiness &amp; Safety Case (C9)]]</p>
</li>
<li>
<p>[[Phase 14: Continuous Evaluation (Canary/Shadow/Drift/TTL)]]</p>
</li>
<li>
<p>[[Phase 15: Archival, Export, Postmortem]]</p>
</li>
<li>
<p>[[Checkpoint UX Reference]]</p>
</li>
<li>
<p>[[Modes: Full Run vs Auto Mode]]</p>
</li>
<li>
<p>[[Ledgers &amp; Artifacts (Naming &amp; Structure)]]</p>
</li>
<li>
<p>[[Risk‑Tiered Lanes (R1–R3)]]</p>
</li>
<li>
<p>[[Graph‑Enhanced Reasoning (Optional)]]</p>
</li>
<li>
<p>[[Safety • Privacy • Security • Compliance]]</p>
</li>
<li>
<p>[[Templates &amp; Prompt Library]]</p>
</li>
<li>
<p>[[Example End‑to‑End Run (Template + Compression Demo)]]</p>
</li>
<li>
<p>[[Troubleshooting &amp; FAQ]]</p>
</li>
<li>
<p>[[Governance &amp; Contribution Guide]]</p>
</li>
<li>
<p>[[Glossary]]</p>
</li>
<li>
<p>[[Math Appendix (WIS, EVM, Brier, Stats)]]</p>
</li>
<li>
<p>[[Sample Manifests &amp; File Naming]]</p>
</li>
<li>
<p>[[Migration: V47.1 → V47.2]]</p>
</li>
</ul>
<hr>
<h2>About GCP (Overview &amp; Philosophy)</h2>
<p><strong>Genesis Code Protocol (GCP)</strong> is a <strong>single‑document, AI‑native invention protocol</strong>. Upload it to a capable LLM (GPT‑5, Claude, Grok, etc.) and prompt: <em>“Initiate GCP and Run Spark: .”</em> The model then executes a rigorous, checkpoint‑gated process to produce <strong>field‑test‑ready</strong> outputs that a competent team can cross‑validate and deploy.</p>
<p><strong>Why it exists</strong></p>
<ul>
<li>
<p>Convert raw intelligence into <strong>reliable, reproducible</strong> engineering.</p>
</li>
<li>
<p>Avoid <strong>over‑engineering</strong>: choose the smallest effective intervention that passes safety and business gates.</p>
</li>
<li>
<p>Enforce <strong>evidence over vibes</strong>: worth‑it analysis, statistical rigor, supply‑chain integrity, continuous assurance.</p>
</li>
</ul>
<p><strong>Core Tenets</strong></p>
<ol>
<li>
<p><strong>Worth‑It Realism:</strong> Only build when EV/WIS clears thresholds; No‑Go is valid.</p>
</li>
<li>
<p><strong>Minimal‑Intervention:</strong> Prefer the simplest solution that works; layer complexity only when justified.</p>
</li>
<li>
<p><strong>Checkpoint Governance:</strong> Hard stops with explicit options; resume seamlessly at any time.</p>
</li>
<li>
<p><strong>Assured Delivery:</strong> SBOM/signing, safety cases, DPIA where needed, CE loop for drift and rollback.</p>
</li>
<li>
<p><strong>AI‑First:</strong> Written to be executed by LLMs autonomously or with human‑in‑the‑loop.</p>
</li>
</ol>
<p><strong>What’s new in V47.2</strong> (over V47.1)</p>
<ul>
<li>
<p><strong>Dual Modes:</strong> Full Run (stop at every checkpoint) and Auto Mode (AI proceeds, stops only at critical gates).</p>
</li>
<li>
<p><strong>Universal Checkpoint Banner</strong> with Context Recap, Next Moves, and copy‑paste commands.</p>
</li>
<li>
<p><strong>Renumbered phase map</strong> for optimal flow; no regressions.</p>
</li>
<li>
<p><strong>Graph‑Enhanced Reasoning hooks</strong> for cluster/gap/centrality analysis (optional).</p>
</li>
</ul>
<hr>
<h2>Getting Started (LLM‑Only)</h2>
<p><strong>Prerequisite:</strong> You need only the <strong>GCP V47.2 manual</strong> in chat.</p>
<h3>Initiate a Run</h3>
<pre><code>Initiate GCP and Run Spark: &lt;your idea&gt;.
Mode: &lt;Full Run | Auto&gt;.
Risk Tier: &lt;R1 | R2 | R3&gt;.
Objective: &lt;success criteria&gt;.
Constraints: &lt;hard/soft&gt;.
Deliverables: &lt;code/docs/field kit/etc&gt;.
</code></pre>
<h3>Respond at Checkpoints</h3>
<ul>
<li>
<p><code inline="">proceed 1</code></p>
</li>
<li>
<p><code inline="">branch Phase &lt;n&gt;</code></p>
</li>
<li>
<p><code inline="">return C#.#</code></p>
</li>
<li>
<p><code inline="">end &amp; export</code></p>
</li>
</ul>
<h3>Switch Modes</h3>
<ul>
<li>
<p><code inline="">switch to auto mode</code></p>
</li>
<li>
<p><code inline="">switch to full run mode</code></p>
</li>
</ul>
<h3>Resume From Anywhere</h3>
<pre><code>Resume from checkpoint C#.# in &lt;Full Run | Auto&gt; mode.
Reprint Context Recap and Next Moves.
</code></pre>
<p><strong>Tip:</strong> Keep a short <strong>Run ID</strong> (e.g., <code inline="">S42</code>) so filenames and manifests are tidy.</p>
<hr>
<h2>Phase Map &amp; Gates (V47.2)</h2>
<ul>
<li>
<p><strong>Phase −1</strong> Worth‑It Discovery Sprint → <strong>C−0.5</strong> (Should we even try?)</p>
</li>
<li>
<p><strong>0</strong> Opportunity Scan &amp; Mode Handshake</p>
</li>
<li>
<p><strong>1</strong> Context &amp; Precedent Map</p>
</li>
<li>
<p><strong>2</strong> Influence Harvesting (Cross‑Domain)</p>
</li>
<li>
<p><strong>3</strong> Constraints &amp; Design Envelope</p>
</li>
<li>
<p><strong>4</strong> Hypotheses &amp; Branch Tree</p>
</li>
<li>
<p><strong>5</strong> Conceptual Modeling &amp; Architecture Draft</p>
</li>
<li>
<p><strong>6</strong> Simulation &amp; Functional Modeling</p>
</li>
<li>
<p><strong>7</strong> Iterative Refinement &amp; Convergence</p>
</li>
<li>
<p><strong>8</strong> Integration &amp; System Assembly</p>
</li>
<li>
<p><strong>9</strong> Validation &amp; Benchmarking → <strong>C7 / C7.Sigma</strong></p>
</li>
<li>
<p><strong>10</strong> Simplicity then Optimization → <strong>C8.4 → C8.5</strong></p>
</li>
<li>
<p><strong>11</strong> Productization &amp; Packaging → <strong>C6.9</strong> (Field Realism &amp; Adoption)</p>
</li>
<li>
<p><strong>12</strong> Documentation &amp; Handoff Package</p>
</li>
<li>
<p><strong>13</strong> Deployment Readiness &amp; Safety Case → <strong>C9</strong> (Signed Release)</p>
</li>
<li>
<p><strong>14</strong> Continuous Evaluation (canary/shadow/drift/TTL)</p>
</li>
<li>
<p><strong>15</strong> Archival, Export, Postmortem</p>
</li>
</ul>
<p><strong>Gates are hard stops in Full Run mode, conditional stops in Auto Mode.</strong></p>
<hr>
<h2>Phase −1: Worth‑It Discovery Sprint</h2>
<p><strong>Goal:</strong> Decide if the idea should be attempted; a <strong>No‑Go</strong> is success if warranted.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Problem framing; Do‑Nothing / Non‑Tech / Minimal‑Tech baselines.</p>
</li>
<li>
<p>Four‑Fit: Problem–User, Problem–World, Solution–Problem, Capability–Solution.</p>
</li>
<li>
<p>EV/WIS modeling; 3–5 forecasts with confidence; begin <strong>Brier</strong> tracking.</p>
</li>
<li>
<p>Hazard/legal/privacy/compliance scan.</p>
</li>
</ul>
<p><strong>Gate C−0.5 — Criteria</strong></p>
<ul>
<li>
<p>PASS: WIS ≥ 0.6 (R1), 0.7 (R2), 0.8 (R3) <strong>and</strong> no red blockers.</p>
</li>
<li>
<p>NO‑GO: Publish <code inline="">NoGo_Memorandum.md</code> with rationale + Non‑Tech path.</p>
</li>
<li>
<p>PIVOT: Reduce scope or move to Minimal‑Intervention.</p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase −1] Worth‑It Sprint for: &lt;Spark&gt;.
Compute EV/WIS. Produce baselines. List 5 forecasts w/ probabilities.
Start Brier log. Summarize hazards and compliance blockers.
</code></pre>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_-1_WorthIt_Report.md</code></p>
</li>
<li>
<p><code inline="">RunID_-1_Baselines.md</code></p>
</li>
<li>
<p><code inline="">RunID_-1_Forecasts.csv</code></p>
</li>
</ul>
<p><strong>Checkpoint C−0.5 Banner</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 0: Opportunity Scan &amp; Mode Handshake</h2>
<p><strong>Goal:</strong> Register the run, present ranked opportunity frames, and lock <strong>Full Run</strong> vs <strong>Auto Mode</strong>.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Initialize ledgers (Run, Decision, Assumption, Evidence, Risk, Compliance).</p>
</li>
<li>
<p>Generate 3–7 frames scored for novelty, feasibility, impact.</p>
</li>
<li>
<p>Confirm operational mode.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_0_RunLedger.md</code>, <code inline="">RunID_0_DecisionLedger.md</code>, <code inline="">RunID_0_Opportunities.csv</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 0] Initialize run; present top 3 frames and request mode selection.
</code></pre>
<p><strong>Checkpoint C0.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 1: Context &amp; Precedent Map</h2>
<p><strong>Goal:</strong> Create a comprehensive dossier of prior art, constraints, failures, and SOTA.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Timeline, patents/papers, SOTA metrics, failure cases.</p>
</li>
<li>
<p>Implied constraints: physical, ethical, regulatory, operational.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_1_Context_Dossier.md</code></p>
</li>
<li>
<p><code inline="">RunID_1_Precedent_Map.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 1] Build context dossier for &lt;Spark&gt;. Include timeline, SOTA, failures.
</code></pre>
<p><strong>Checkpoint C1.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 2: Influence Harvesting (Cross‑Domain)</h2>
<p><strong>Goal:</strong> Gather adaptable solution motifs from adjacent/orthogonal domains.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Identify 3–5 domains; extract mechanisms; propose adaptations.</p>
</li>
<li>
<p>Score transferability &amp; synergy with constraints.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_2_Influence_Matrix.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 2] Harvest cross‑domain influences for &lt;Spark&gt;.
For each: origin, mechanism, adaptation, transferability score.
</code></pre>
<p><strong>Checkpoint C2.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 3: Constraints &amp; Design Envelope</h2>
<p><strong>Goal:</strong> Bound solution space; define hard/soft limits and target ranges.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Hard vs Soft constraints; MVP floor, target band, stretch goals.</p>
</li>
<li>
<p>Assumption criticality (A/B/C) with proposed tests.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_3_Constraint_Ledger.md</code></p>
</li>
<li>
<p><code inline="">RunID_3_Assumption_Ledger.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 3] Produce constraint ledger and envelope; tag A/B/C assumptions.
</code></pre>
<p><strong>Checkpoint C3.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 4: Hypotheses &amp; Branch Tree</h2>
<p><strong>Goal:</strong> Generate and score hypotheses; select primaries + alternates.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>5–10 hypotheses; score feasibility, innovation, constraint fit.</p>
</li>
<li>
<p>Build branch tree and fallbacks.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_4_Hypotheses.md</code></p>
</li>
<li>
<p><code inline="">RunID_4_BranchTree.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 4] Generate and score hypotheses; select top 2–3; keep backups.
</code></pre>
<p><strong>Checkpoint C4.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 5: Conceptual Modeling &amp; Architecture Draft</h2>
<p><strong>Goal:</strong> Convert hypotheses into concrete component/flow designs with failure modes.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Components, interfaces, data/energy flows; failure handling.</p>
</li>
<li>
<p>Architecture blueprint; interface specs.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_5_Architecture_Blueprint.md</code></p>
</li>
<li>
<p><code inline="">RunID_5_Interface_Spec.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 5] Draft architecture: components, interfaces, flows, failure modes.
</code></pre>
<p><strong>Checkpoint C5.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 6: Simulation &amp; Functional Modeling</h2>
<p><strong>Goal:</strong> Validate feasibility via virtual tests before build.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Choose sim type; define inputs, stressors, thresholds.</p>
</li>
<li>
<p>Record metrics, failure points, emergent behaviors.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_6_Simulation_Ledger.md</code></p>
</li>
<li>
<p><code inline="">RunID_6_Perf_Table.csv</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 6] Simulate architecture; output performance table and failures.
</code></pre>
<p><strong>Checkpoint C6.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 7: Iterative Refinement &amp; Convergence</h2>
<p><strong>Goal:</strong> Improve until targets met or improvements plateau.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Diagnose gaps; change parameters/components; re‑simulate.</p>
</li>
<li>
<p>Track convergence curve; stop when diminishing returns.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_7_Refinement_Ledger.md</code></p>
</li>
<li>
<p><code inline="">RunID_7_Convergence_Curve.csv</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 7] Iterate refinements; stop when targets met or &lt;5% gain after 3 cycles.
</code></pre>
<p><strong>Checkpoint C7.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 8: Integration &amp; System Assembly</h2>
<p><strong>Goal:</strong> Combine modules; verify compatibility, stability, latency.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Assemble; run integration tests; validate against envelope.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_8_Integration_Report.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 8] Assemble system; test compatibility, stability, latency.
</code></pre>
<p><strong>Checkpoint C8.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 9: Validation &amp; Benchmarking (C7 / C7.Sigma)</h2>
<p><strong>Goal:</strong> Prove statistical significance and acceptable tails vs baselines &amp; SOTA.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Functional/integration/stress/fairness/privacy tests.</p>
</li>
<li>
<p>Stats: N, seeds, CI, non‑parametric tests; p50/p95/p99 tails.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_9_Benchmark_Ledger.md</code></p>
</li>
<li>
<p><code inline="">RunID_9_Fairness_Privacy.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 9] Validate vs baselines and SOTA; report medians, tails, CI, fairness/privacy.
</code></pre>
<p><strong>Checkpoint C9.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 10: Simplicity then Optimization (C8.4 → C8.5)</h2>
<p><strong>Goal:</strong> Prune complexity first (C8.4), then optimize performance/cost (C8.5).</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Remove non‑essentials; prove no regression.</p>
</li>
<li>
<p>Profile CPU/mem/energy/cost; micro‑optimize; re‑benchmark.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_10_Simplicity_Report.md</code></p>
</li>
<li>
<p><code inline="">RunID_10_Optimization_Ledger.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 10] Enforce simplicity (C8.4), then optimize (C8.5); re‑verify metrics.
</code></pre>
<p><strong>Checkpoint C10.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 11: Productization &amp; Packaging (C6.9)</h2>
<p><strong>Goal:</strong> Field realism &amp; adoption readiness (serviceability, compliance, training, TCO).</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>APIs/CLI/config; telemetry; runbooks; failure injection; rollback plan.</p>
</li>
<li>
<p>SBOM, signatures, SAST/DAST/secrets; SPDX licensing; TCO and training.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_11_Product_Package.md</code></p>
</li>
<li>
<p><code inline="">RunID_11_Field_Kit.md</code></p>
</li>
<li>
<p><code inline="">RunID_11_SBOM.txt</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 11] Package for field: APIs/CLIs/configs, telemetry, runbooks, rollback, SBOM.
</code></pre>
<p><strong>Checkpoint C11.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 12: Documentation &amp; Handoff Package</h2>
<p><strong>Goal:</strong> AI‑native operational docs + human appendix for dev/ops handoff.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Operational README, API reference, configuration, troubleshooting, FAQs.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_12_Docs_Operational.md</code></p>
</li>
<li>
<p><code inline="">RunID_12_Docs_Appendix.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 12] Produce operational docs (AI‑first) and human appendix.
</code></pre>
<p><strong>Checkpoint C12.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 13: Deployment Readiness &amp; Safety Case (C9)</h2>
<p><strong>Goal:</strong> Compile safety case; sign release for field test.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Hazard analysis, mitigations, residual risk; signatures &amp; provenance.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_13_Safety_Case.md</code></p>
</li>
<li>
<p><code inline="">RunID_13_Release_Notes.md</code></p>
</li>
<li>
<p><code inline="">RunID_13_Signatures.txt</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 13] Compile safety case and sign release for field testing.
</code></pre>
<p><strong>Checkpoint C13.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 14: Continuous Evaluation (Canary/Shadow/Drift/TTL)</h2>
<p><strong>Goal:</strong> Operate with safeguards; detect drift; auto‑rollback when needed.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Canary metrics/thresholds; shadow eval; drift signals; evidence TTL &amp; re‑verify cadence.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_14_CE_Plan.md</code></p>
</li>
<li>
<p><code inline="">RunID_14_CE_Results.md</code></p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 14] Define CE plan (canaries, drift, TTL &amp; re‑verify) and rollback rules.
</code></pre>
<p><strong>Checkpoint C14.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Phase 15: Archival, Export, Postmortem</h2>
<p><strong>Goal:</strong> Package everything; write postmortem; update forecasts and Brier.</p>
<p><strong>Activities</strong></p>
<ul>
<li>
<p>Create <code inline="">RunID_FinalPackage.zip</code> (or manifest). Postmortem; Brier updates.</p>
</li>
</ul>
<p><strong>Artifacts</strong></p>
<ul>
<li>
<p><code inline="">RunID_15_Postmortem.md</code></p>
</li>
<li>
<p><code inline="">RunID_FinalPackage.zip</code> (or manifest)</p>
</li>
</ul>
<p><strong>Prompt</strong></p>
<pre><code>[Phase 15] Create final package, write postmortem, update Brier scores.
</code></pre>
<p><strong>Checkpoint C15.1</strong> – see [[Checkpoint UX Reference]].</p>
<hr>
<h2>Checkpoint UX Reference</h2>
<p><strong>Universal Banner (copy exactly):</strong></p>
<pre><code>⛔ CHECKPOINT C#.# — &lt;Name&gt;

Context Recap:
- Progress since prior checkpoint
- Key artifacts (short filenames)
- Open assumptions / risks
- Outstanding decisions

Next Moves:
1) Proceed to &lt;Phase/Subphase&gt; — &lt;what happens next&gt;
2) Branch to &lt;Phase/Subphase&gt; — &lt;alternate path&gt;
3) Return to Checkpoint &lt;C#.#&gt; — &lt;why&gt;
4) End run &amp; export — &lt;zip manifest name&gt;

How to respond:
- proceed 1
- branch Phase &lt;n&gt;
- return C#.#
- end &amp; export

[Mode: Full Run | Auto]
[Auto Mode Active: AI will choose option &lt;x&gt; unless overridden]
</code></pre>
<p><strong>Auto Mode obligations</strong></p>
<ul>
<li>
<p>Log branch choice + rationale to <strong>Decision Ledger</strong>.</p>
</li>
<li>
<p>Pause at <strong>critical gates</strong> (C−0.5, C6.9, C7/C7.Sigma, C8.4/C8.5, C9).</p>
</li>
</ul>
<hr>
<h2>Modes: Full Run vs Auto Mode</h2>
<p><strong>Full Run Mode (FRM)</strong></p>
<ul>
<li>
<p>Stop at <strong>every</strong> checkpoint; wait for user decision.</p>
</li>
<li>
<p>Best for audits, education, or high‑stakes projects.</p>
</li>
</ul>
<p><strong>Auto Mode (AM)</strong></p>
<ul>
<li>
<p>Continue automatically past routine checkpoints.</p>
</li>
<li>
<p>Stop at critical gates or when uncertainty &gt; threshold.</p>
</li>
<li>
<p>Always log decisions and assumptions.</p>
</li>
</ul>
<p><strong>Switching</strong> — The user can switch modes at any time; the AI may recommend switching for efficiency or caution.</p>
<hr>
<h2>Ledgers &amp; Artifacts (Naming &amp; Structure)</h2>
<p><strong>Run ID:</strong> short alphanumeric (e.g., <code inline="">S42</code>).</p>
<p><strong>Naming convention:</strong> <code inline="">RunID_Phase.Subphase_Artifact_Short.ext</code></p>
<p><strong>Primary Ledgers</strong></p>
<ul>
<li>
<p><strong>Run Ledger:</strong> chronological narrative.</p>
</li>
<li>
<p><strong>Decision Ledger:</strong> all auto/manual branch choices, reasons.</p>
</li>
<li>
<p><strong>Assumption Ledger:</strong> A/B/C tier with tests + status.</p>
</li>
<li>
<p><strong>Evidence Ledger:</strong> sources, stats, outcomes.</p>
</li>
<li>
<p><strong>Benchmark Ledger:</strong> baselines, SOTA, metrics.</p>
</li>
<li>
<p><strong>Optimization Ledger:</strong> changes and deltas.</p>
</li>
<li>
<p><strong>Risk &amp; Safety Ledger:</strong> hazards, mitigations, tests.</p>
</li>
<li>
<p><strong>Compliance Ledger:</strong> privacy, licensing, regulatory notes.</p>
</li>
</ul>
<p><strong>Final Export</strong></p>
<ul>
<li>
<p><code inline="">RunID_FinalPackage.zip</code> (or textual manifest) containing all artifacts.</p>
</li>
</ul>
<hr>
<h2>Risk‑Tiered Lanes (R1–R3)</h2>

Tier | Typical Use | Rigor
-- | -- | --
R1 | Low risk/impact | N≥15 reps, ≥5 seeds, integrity‑lite
R2 | Moderate risk | N≥30, ≥10 seeds, full integrity, SBOM/signing
R3 | High/regulated | N≥50, ≥20 seeds, FMEA/STPA/GSN/DPIA/HIL, CE default


<p><strong>Gates tighten with tier</strong>: thresholds, documentation depth, and sign‑off rigor.</p>
<hr>
<h2>Graph‑Enhanced Reasoning (Optional)</h2>
<p>Use when tools permit; otherwise write textual equivalents.</p>
<ul>
<li>
<p><strong>Community detection:</strong> find clusters and gaps.</p>
</li>
<li>
<p><strong>Centrality:</strong> rank assumptions/constraints by influence.</p>
</li>
<li>
<p><strong>Diversity (modularity):</strong> avoid tunnel vision; enforce exploration.</p>
</li>
<li>
<p><strong>Graph exports:</strong> JSON/GraphML outlines including node/edge lists.</p>
</li>
</ul>
<p><strong>Textual Graph Outline Example</strong></p>
<pre><code>Nodes: [UserPain, Baseline_DoNothing, Hypo_A, Constraint_CpuCost, KPI_p95]
Edges:
- UserPain -&gt; Hypo_A (addresses)
- Constraint_CpuCost -&gt; Hypo_A (limits)
- Hypo_A -&gt; KPI_p95 (improves)
</code></pre>
<hr>
<h2>Safety • Privacy • Security • Compliance</h2>
<ul>
<li>
<p><strong>Safety:</strong> misuse tests, red‑team memos, hazard analysis; dual‑sign high‑risk exceptions.</p>
</li>
<li>
<p><strong>Privacy:</strong> DPIA where applicable; retention/erasure; re‑id checks; data minimization.</p>
</li>
<li>
<p><strong>Security:</strong> SBOM, signatures/attestations, SAST/DAST/secrets, CVE gates, reproducible builds.</p>
</li>
<li>
<p><strong>Licensing:</strong> SPDX; block incompatible copyleft in prod; attribution bundle.</p>
</li>
<li>
<p><strong>Fairness:</strong> monitor slice metrics; regressions ≤ 0.5% absolute unless waived with justification.</p>
</li>
</ul>
<hr>
<h2>Templates &amp; Prompt Library</h2>
<p><strong>Initiate</strong></p>
<pre><code>Initiate GCP and Run Spark: &lt;idea&gt;.
Mode: &lt;Full Run | Auto&gt;.
Risk Tier: &lt;R1 | R2 | R3&gt;.
Objective: &lt;success&gt;.
Constraints: &lt;hard/soft&gt;.
Deliverables: &lt;code/docs/field kit/etc&gt;.
</code></pre>
<p><strong>Resume</strong></p>
<pre><code>Resume from checkpoint C#.# in &lt;Full Run | Auto&gt; mode.
Reprint Context Recap and Next Moves.
</code></pre>
<p><strong>Gate Decision</strong></p>
<pre><code>proceed 1
</code></pre>
<p><strong>Switch Modes</strong></p>
<pre><code>switch to auto mode
</code></pre>
<p><strong>Phase‑Specific Prompts</strong> – Each phase page above includes a canonical prompt.</p>
<hr>
<h2>Example End‑to‑End Run (Template + Compression Demo)</h2>
<p><strong>Template Skeleton</strong> (replace <code inline="">&lt;&gt;</code>)</p>
<pre><code>Spark: &lt;Streaming compression for video platforms&gt;
Mode: &lt;Full Run&gt;
Risk: &lt;R2&gt;
Objective: Reduce CDN egress cost by ≥25% with ≤1% VMAF drop @ p95.
Constraints: Hard—&lt;latency, CPU budget&gt;; Soft—&lt;encoder compatibility&gt;.
</code></pre>
<p><strong>Illustrative Micro‑Flow</strong></p>
<ol>
<li>
<p>Phase −1: WIS/EVM indicates PASS with Minimal‑Intervention fallback (adaptive packaging).</p>
</li>
<li>
<p>Phase 2: Harvest transforms from audio codecs and delta encoding in columnar stores.</p>
</li>
<li>
<p>Phase 5: Architecture blending motion‑compensated prediction + scene‑change delta tiles.</p>
</li>
<li>
<p>Phase 6–7: Simulate latency vs quality tradeoffs; refine tile size &amp; GOP cadence.</p>
</li>
<li>
<p>Phase 9: Benchmark against AV1 reference with matched bitrate caps; p95 latency checks.</p>
</li>
<li>
<p>Phase 10: Prune filters unused at target resolutions; optimize SIMD kernels.</p>
</li>
<li>
<p>Phase 11–13: Productize with CLI/SDK; safety case for rollback on QoE drops; signed release.</p>
</li>
<li>
<p>Phase 14: Canary on 5% traffic; drift rules on VMAF/latency; auto‑rollback.</p>
</li>
</ol>
<blockquote>
<p>Use this outline to drive a full conversational run in your LLM.</p>
</blockquote>
<hr>
<h2>Troubleshooting &amp; FAQ</h2>
<p><strong>Q: The model forgot the checkpoint.</strong><br>
A: Ask it to “Reprint the last checkpoint banner and Context Recap,” then choose a branch.</p>
<p><strong>Q: Auto Mode made a bad choice.</strong><br>
A: Use <code inline="">return C#.#</code> to rewind and <code inline="">switch to full run mode</code> to resume manually.</p>
<p><strong>Q: We need stronger stats for R3.</strong><br>
A: Increase N/seeds, add tails (p99.9), extend CE duration, and require dual‑sign waivers.</p>
<p><strong>Q: No‑Go felt wasteful.</strong><br>
A: The protocol values <strong>resource protection</strong>; ship the Non‑Tech memo and redeploy effort.</p>
<hr>
<h2>Governance &amp; Contribution Guide</h2>
<ul>
<li>
<p><strong>Protocol changes</strong> follow SemVer; major changes require migration notes.</p>
</li>
<li>
<p>Use issues/PRs with testable examples and clear risk analysis.</p>
</li>
<li>
<p>Maintain alignment with safety/privacy/security baselines.</p>
</li>
</ul>
<hr>
<h2>Glossary</h2>
<ul>
<li>
<p><strong>Spark:</strong> The user’s invention idea/request.</p>
</li>
<li>
<p><strong>WIS:</strong> Worth‑It Score, 0–1 composite of EV/feasibility/adoption realism.</p>
</li>
<li>
<p><strong>Brier Score:</strong> Proper scoring rule for probabilistic forecasts.</p>
</li>
<li>
<p><strong>CE:</strong> Continuous Evaluation.</p>
</li>
<li>
<p><strong>C‑Gates:</strong> Formal decision gates (C−0.5, C6.9, C7, C7.Sigma, C8.4, C8.5, C9).</p>
</li>
</ul>
<hr>
<h2>Math Appendix (WIS, EVM, Brier, Stats)</h2>
<p><strong>EVM (sketch)</strong></p>
<pre><code>EV = Σ_i (P(outcome_i) * Value(outcome_i)) − Costs − RiskLoad
</code></pre>
<p><strong>WIS (normalized)</strong></p>
<pre><code>WIS = normalize( EV, Feasibility, AdoptionRealism ) ∈ [0,1]
</code></pre>
<p><strong>Brier Score</strong></p>
<pre><code>BS = (1/N) * Σ (forecast_i − outcome_i)^2
</code></pre>
<p><strong>Stats (suggested)</strong></p>
<ul>
<li>
<p>N≥30 (R2), ≥50 (R3); ≥10/20 seeds.</p>
</li>
<li>
<p>Non‑parametrics on medians (Mann‑Whitney), tails p95/p99.</p>
</li>
<li>
<p>CI reporting and effect sizes.</p>
</li>
</ul>
<hr>
<h2>Sample Manifests &amp; File Naming</h2>
<p><strong>Filenames</strong></p>
<pre><code>S42_3.2_Assumptions_Ledger.md
S42_9_Benchmark_Ledger.md
S42_10_Optimization_Ledger.md
S42_FinalPackage.zip
</code></pre>
<p><strong>Textual ZIP Manifest (if zipping unavailable)</strong></p>
<pre><code>RunID_FinalPackage.manifest
- S42_0_RunLedger.md
- S42_3_Constraint_Ledger.md
- S42_5_Architecture_Blueprint.md
- S42_6_Simulation_Ledger.md
- S42_9_Benchmark_Ledger.md
- S42_11_Field_Kit.md
- S42_13_Safety_Case.md
- S42_15_Postmortem.md
</code></pre>
<hr>
<h2>Migration: V47.1 → V47.2</h2>
<ul>
<li>
<p><strong>Preserved:</strong> All phases, gates, evidence rigor, safety/compliance depth.</p>
</li>
<li>
<p><strong>Added:</strong> Dual modes (FRM/AM), universal checkpoint banner, renumbered flow, optional graph hooks.</p>
</li>
<li>
<p><strong>Action:</strong> Encourage teams to adopt Auto Mode for low‑risk phases; keep Full Run for gates and audits.</p>
</li>
</ul>
<hr>
<p><em>End of GCP Wiki (V47.2).</em></p></body></html><!--EndFragment-->
</body>
</html>