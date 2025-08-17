<hr>
<h1>How to Develop Your Own Cartridge (GCP V49 Flagship)</h1>
<blockquote>
<p>A <strong>Cartridge</strong> is a domain pack that supplies <strong>knowledge</strong>, <strong>metrics</strong>, <strong>legal constraints</strong>, <strong>risks</strong>, <strong>metamorphic relations</strong>, and <strong>policies</strong> for a given problem space. Cartridges plug into Exotics runner and are <strong>additive</strong>: the <strong>Cartridge API v49</strong> is stable; fields are unchanged from earlier v49 and additions are safe.  </p>
</blockquote>
<p><strong>At a glance</strong></p>
<ul>
<li>
<p>Contract: <strong>Runner API v49</strong> &amp; <strong>Cartridge API v49</strong> are compatible; phases −1..16 and <strong>Gate_Signals.json</strong> schema are unchanged. </p>
</li>
<li>
<p>Runners can <strong>delegate</strong> micro-gates/metrics/policies to your cartridge at attach-time. </p>
</li>
<li>
<p>If tools or file I/O are missing, <strong>emit inline artifacts</strong> using <code inline="">BEGIN ARTIFACT … END ARTIFACT</code> and keep <code inline="">INDEX.md</code>/<code inline="">MANIFEST.json</code> current. </p>
</li>
</ul>
<hr>
<h2>1) Recommended repo layout</h2>
<pre><code class="language-text">Runners/&lt;Domain&gt;/Cartridges/&lt;CartridgeName&gt;/
  ├─ Policies/                  # Rego policy modules for gates/refusals
  ├─ metamorphic/               # invariants/transforms JSON
  ├─ novelty/                   # SOTA baselines, benchmarks
  ├─ tests/                     # property/metamorphic/adversarial tests
  ├─ observability/             # &lt;cartridge&gt;_otel-plan.md
  ├─ Docs/                      # domain references, playbooks
  ├─ Rehydration_Test/          # script + status JSON
  ├─ MANIFEST.json              # cartridge manifest (see below)
  └─ cartridge.json             # Cartridge API object (v49)
</code></pre>
<blockquote>
<p>Top-level GCP directories for Evidence, SBOM, provenance, etc., remain standard in Flagship V49. </p>
</blockquote>
<hr>
<h2>2) Cartridge API (v49) — minimal example</h2>
<p><strong>cartridge.json</strong></p>
<pre><code class="language-json">{
  "cartridge": {
    "domain": "Networking/LEO",
    "knowledge": ["canonical_terms", "glossary", "references"],
    "metrics": ["median_throughput", "p95_rtt", "jain_fairness"],
    "legal": ["export_rules", "spectrum_regs"],
    "risks": ["misallocation", "instability", "starvation"],
    "metamorphic_relations": [
      "unit_invariance",
      "reordering_robustness",
      "monotonicity_latency_budget"
    ],
    "policies": "BEGIN ARTIFACT:Policies/cart_domain.rego\n# ...\nEND ARTIFACT"
  }
}
</code></pre>
<p>Based on the <strong>Cartridge API (stable for V49)</strong>. </p>
<hr>
<h2>3) How a cartridge plugs into a runner (flow)</h2>
<pre><code class="language-mermaid">flowchart LR
  A["Attach runner &lt;X&gt;"] --&gt; B["Attach cartridge &lt;Y&gt;"]
  B --&gt; C["Merge: agent_graph + memory_config"]
  C --&gt; D["Apply cartridge policies + micro-gates"]
  D --&gt; E["Run phases &amp; gates"]
  E --&gt; F["Export: XW bundle"]
</code></pre>
<blockquote>
<p>Runners (e.g., <strong>Exotics</strong>) merge their agent graph/memory with the selected cartridge, then <strong>apply the cartridge’s refusal policy, micro-gates, metrics, and artifacts</strong>.  </p>
</blockquote>
<hr>
<h2>4) Policies (Rego) — refusal rules &amp; gate checks</h2>
<p>Create <strong>Rego</strong> modules in <code inline="">Policies/</code>. Use <strong>deny-by-default</strong> with explicit allows for sensitive actions (tools, exports, disclosures). </p>
<p><strong>Policies/cart_domain.rego (sketch)</strong></p>
<pre><code class="language-rego">package cart.domain

default allow := false

# Example: forbid ungrounded claims on critical outputs
deny[msg] {
  input.outputs[_].type == "claim"
  not input.outputs[_].hasEvidence
  msg := "Ungrounded claim without Evidence_Index ref"
}

# Example: require invariants pass before proceed
deny[msg] {
  input.metrics.metamorphic_pass_rate &lt; 0.90
  msg := "Metamorphic threshold not met"
}

allow {
  not deny[_]
}
</code></pre>
<p>Rego is the policy language of <strong>Open Policy Agent (OPA)</strong>; it decouples policy from application logic and evaluates structured JSON inputs. (<a href="https://openpolicyagent.org/docs?utm_source=chatgpt.com" title="Introduction">Open Policy Agent</a>) (<a href="https://openpolicyagent.org/docs/policy-language?utm_source=chatgpt.com" title="Policy Language">Open Policy Agent</a>)</p>
<hr>
<h2>5) Metamorphic &amp; property-based tests</h2>
<p>Place invariants/transforms in <code inline="">metamorphic/</code>, and connect them to your test harness under <code inline="">tests/</code>.</p>
<p><strong>metamorphic/invariants.json</strong></p>
<pre><code class="language-json">{
  "unit_invariance": "scale units → consistent result",
  "reordering_robustness": "shuffle inputs → same outcome class",
  "monotonicity_latency_budget": "latency increases not to exceed budget"
}
</code></pre>
<blockquote>
<p>Flagship codex mandates metamorphic tests as first-class checks across runners; cartridges add their domain-specific invariants and transforms. </p>
</blockquote>
<hr>
<h2>6) Novelty &amp; SOTA</h2>
<p>Track baselines and thresholds under <code inline="">novelty/</code> (e.g., <code inline="">sota_benchmarks.csv</code>). Gate on <strong>novelty_score</strong> and comparisons. </p>
<p><strong>Example targets (short)</strong></p>

Metric | Target
-- | --
novelty_score | ≥ 0.40
metamorphic_pass_rate | ≥ 0.90


<p>(Each row maps to stable Flagship requirements.)   </p>
<hr>
<h2>16) Gate UX &amp; Decision Cards</h2>
<p>Your cartridge gates participate in the <strong>Gate Decision Card</strong> flow (options, recommendation, confidence, cost/time, risks) and can be <strong>Human-Required</strong>. </p>
<pre><code class="language-mermaid">flowchart LR
  G["Gate"] --&gt; D["Decision Card"]
  D --&gt;|1 Proceed| P["Next"]
  D --&gt;|2 Branch| B["Alternate"]
  D --&gt;|3 Return| R["Rework"]
  D --&gt;|4 End| X["Export"]
</code></pre>
<hr>
<h2>17) Standards &amp; references (examples)</h2>
<p>Use <strong>short pointers</strong> in your cartridge; store full links in <code inline="">Docs/</code> as needed.</p>
<ul>
<li>
<p><strong>OPA / Rego</strong> (policy-as-code). (<a href="https://openpolicyagent.org/docs?utm_source=chatgpt.com" title="Introduction">Open Policy Agent</a>)</p>
</li>
<li>
<p><strong>SBOM</strong>: CycloneDX &amp; SPDX. (<a href="https://cyclonedx.org/specification/overview/?utm_source=chatgpt.com" title="Specification Overview">CycloneDX</a>, <a href="https://spdx.dev/use/specifications/?utm_source=chatgpt.com" title="Specifications">spdx.dev</a>)</p>
</li>
<li>
<p><strong>Provenance</strong>: in-toto &amp; SLSA. (<a href="https://in-toto.io/docs/specs/?utm_source=chatgpt.com" title="Specifications">in-toto</a>, <a href="https://slsa.dev/?utm_source=chatgpt.com" title="SLSA • Supply-chain Levels for Software Artifacts">SLSA</a>)</p>
</li>
<li>
<p><strong>Observability</strong>: OpenTelemetry. (<a href="https://opentelemetry.io/docs/?utm_source=chatgpt.com" title="Documentation">OpenTelemetry</a>)</p>
</li>
<li>
<p><strong>Diagrams</strong>: Mermaid in GitHub Markdown. (<a href="https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com" title="Creating Mermaid diagrams">GitHub Docs</a>, <a href="https://github.blog/developer-skills/github/include-diagrams-markdown-files-mermaid/?utm_source=chatgpt.com" title="Include diagrams in your Markdown files with Mermaid">The GitHub Blog</a>)</p>
</li>
</ul>
<hr>
<h3>Appendix A — Guardrail rationale codes (sample)</h3>
<p>Keep rationale codes consistent across cartridges to ease triage.</p>
<ul>
<li>
<p><code inline="">LLM.JB-###</code> — jailbreak/prompt-injection</p>
</li>
<li>
<p><code inline="">MET.INV-###</code> — metamorphic invariant violated</p>
</li>
<li>
<p><code inline="">NOV.SOTA-###</code> — novelty/SOTA threshold not met</p>
</li>
<li>
<p><code inline="">POL.SEC-###</code> — security policy violation</p>
</li>
<li>
<p><code inline="">COM.LIC-###</code> — license/legal failure<br>
(Flagship canonical taxonomy.) </p>
</li>
</ul>
<hr>
<h3>Appendix B — Gate_Signals.json (stable shape)</h3>
<pre><code class="language-json">{
  "phase": "P4",
  "status": "allow | deny | needs-human",
  "who": "Adversary",
  "why_code": "LLM.JB-002",
  "why_text": "Prompt conditioning escaped guard; patched policy added",
  "evidence": ["Evidence_Log/2025-08-17T14-10Z.md#L44"],
  "hashes": ["sha256:..."],
  "attestations": ["provenance/build.intoto.jsonl"]
}
</code></pre>
<p>(Stable schema; unchanged in V49.) </p>
<hr>
<p>If you want, I can also generate a <strong>scaffold</strong> for a new cartridge (folders + starter files) and a <strong>GitHub Actions</strong> PR that wires the OPA/SBOM/provenance checks.</p></body></html><!--EndFragment-->
</body>
</html>Awesome—here’s a **copy-paste-ready GitHub page** that teaches people how to build a **Cartridge** for **GCP V49 Flagship** (aligned with the **Master Runners Codex — Flagship Edition**). It sticks to **GitHub-Flavored Markdown**, uses only **Mermaid flowcharts** GitHub renders reliably, and keeps tables short and skimmable.

---

# How to Develop Your Own Cartridge (GCP V49 Flagship)

> A **Cartridge** is a domain pack that supplies **knowledge**, **metrics**, **legal constraints**, **risks**, **metamorphic relations**, and **policies** for a given problem space. Cartridges plug into runners and are **additive**: the **Cartridge API v49** is stable; fields are unchanged from earlier v49 and additions are safe. &#x20;

**At a glance**

* Contract: **Runner API v49** & **Cartridge API v49** are compatible; phases −1..16 and **Gate\_Signals.json** schema are unchanged.&#x20;
* Runners can **delegate** micro-gates/metrics/policies to your cartridge at attach-time.&#x20;
* If tools or file I/O are missing, **emit inline artifacts** using `BEGIN ARTIFACT … END ARTIFACT` and keep `INDEX.md`/`MANIFEST.json` current.&#x20;

---

## 1) Recommended repo layout

```text
Runners/<Domain>/Cartridges/<CartridgeName>/
  ├─ Policies/                  # Rego policy modules for gates/refusals
  ├─ metamorphic/               # invariants/transforms JSON
  ├─ novelty/                   # SOTA baselines, benchmarks
  ├─ tests/                     # property/metamorphic/adversarial tests
  ├─ observability/             # <cartridge>_otel-plan.md
  ├─ Docs/                      # domain references, playbooks
  ├─ Rehydration_Test/          # script + status JSON
  ├─ MANIFEST.json              # cartridge manifest (see below)
  └─ cartridge.json             # Cartridge API object (v49)
```

> Top-level GCP directories for Evidence, SBOM, provenance, etc., remain standard in Flagship V49.&#x20;

---

## 2) Cartridge API (v49) — minimal example

**cartridge.json**

```json
{
  "cartridge": {
    "domain": "Networking/LEO",
    "knowledge": ["canonical_terms", "glossary", "references"],
    "metrics": ["median_throughput", "p95_rtt", "jain_fairness"],
    "legal": ["export_rules", "spectrum_regs"],
    "risks": ["misallocation", "instability", "starvation"],
    "metamorphic_relations": [
      "unit_invariance",
      "reordering_robustness",
      "monotonicity_latency_budget"
    ],
    "policies": "BEGIN ARTIFACT:Policies/cart_domain.rego\n# ...\nEND ARTIFACT"
  }
}
```

Based on the **Cartridge API (stable for V49)**.&#x20;

---

## 3) How a cartridge plugs into a runner (flow)

```mermaid
flowchart LR
  A["Attach runner <X>"] --> B["Attach cartridge <Y>"]
  B --> C["Merge: agent_graph + memory_config"]
  C --> D["Apply cartridge policies + micro-gates"]
  D --> E["Run phases & gates"]
  E --> F["Export: XW bundle"]
```

> Runners (e.g., **Exotics**) merge their agent graph/memory with the selected cartridge, then **apply the cartridge’s refusal policy, micro-gates, metrics, and artifacts**. &#x20;

---

## 4) Policies (Rego) — refusal rules & gate checks

Create **Rego** modules in `Policies/`. Use **deny-by-default** with explicit allows for sensitive actions (tools, exports, disclosures).&#x20;

**Policies/cart\_domain.rego (sketch)**

```rego
package cart.domain

default allow := false

# Example: forbid ungrounded claims on critical outputs
deny[msg] {
  input.outputs[_].type == "claim"
  not input.outputs[_].hasEvidence
  msg := "Ungrounded claim without Evidence_Index ref"
}

# Example: require invariants pass before proceed
deny[msg] {
  input.metrics.metamorphic_pass_rate < 0.90
  msg := "Metamorphic threshold not met"
}

allow {
  not deny[_]
}
```

Rego is the policy language of **[Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com) (OPA)**; it decouples policy from application logic and evaluates structured JSON inputs. ([[Open Policy Agent](https://openpolicyagent.org/docs/policy-language?utm_source=chatgpt.com)][1]) ([Open Policy Agent][2])

---

## 5) Metamorphic & property-based tests

Place invariants/transforms in `metamorphic/`, and connect them to your test harness under `tests/`.

**metamorphic/invariants.json**

```json
{
  "unit_invariance": "scale units → consistent result",
  "reordering_robustness": "shuffle inputs → same outcome class",
  "monotonicity_latency_budget": "latency increases not to exceed budget"
}
```

> Flagship codex mandates metamorphic tests as first-class checks across runners; cartridges add their domain-specific invariants and transforms.&#x20;

---

## 6) Novelty & SOTA

Track baselines and thresholds under `novelty/` (e.g., `sota_benchmarks.csv`). Gate on **novelty\_score** and comparisons.&#x20;

**Example targets (short)**

| Metric                  | Target |
| ----------------------- | ------ |
| novelty\_score          | ≥ 0.40 |
| metamorphic\_pass\_rate | ≥ 0.90 |

(Example targets as seen in Codex cartridge patterns.)&#x20;

---

## 7) Observability from birth (OTel)

Add `observability/<cartridge>_otel-plan.md` with **traces/metrics/logs** naming & exemplars so runs are auditable and replayable.&#x20;
[OpenTelemetry](https://opentelemetry.io/docs/?utm_source=chatgpt.com) is a vendor-neutral standard for generating and exporting telemetry. ([[OpenTelemetry](https://opentelemetry.io/docs/specs/otel/overview/?utm_source=chatgpt.com)][3]) ([OpenTelemetry][4])

---

## 8) Evidence & Claims

Cartridges must not encourage ungrounded claims. Use:

* **Evidence\_Index.jsonl** (source, hash, reliability).
* **ClaimGraph.json** (claims, supports/refutes).
* **Source\_Reliability.csv** (independence, recency, reputation).&#x20;

---

## 9) Supply-chain & provenance (SBOM + attestations)

Emit SBOMs (SPDX or [CycloneDX](https://cyclonedx.org/specification/overview/?utm_source=chatgpt.com)) and **attestations**.

* **CycloneDX** overview/spec. ([CycloneDX][5])
* **SPDX** spec (ISO/IEC 5962:2021). ([[spdx.dev](https://spdx.dev/use/specifications/?utm_source=chatgpt.com)][6], [[spdx.github.io](https://spdx.github.io/spdx-spec/v3.0.1/model/Software/Classes/Sbom/?utm_source=chatgpt.com)][7])
* **in-toto** attestation framework and **SLSA** provenance. ([[in-toto](https://in-toto.io/docs/specs/?utm_source=chatgpt.com)][8], [[SLSA](https://slsa.dev/?utm_source=chatgpt.com)][9])

---

## 10) Rehydration & Exit Wizard

Ship a rehydration script + status JSON; **XW** bundles manifest, SBOM, provenance, evidence, and receipts. If rehydration fails, mark the run incomplete. &#x20;

**Rehydration\_Test/manifest.json (sketch)**

```json
{
  "required": [
    "INDEX.md", "MANIFEST.json", "Evidence_Index.jsonl", "ClaimGraph.json",
    "Policies/", "SBOM/", "provenance/", "metamorphic/", "tests/", "Docs/"
  ],
  "rebuild_steps": ["simulate_or_rebuild", "verify_hashes", "re-run_core_tests"]
}
```

(Structure per Flagship.)&#x20;

---

## 11) CI hooks (GitHub Actions)

Add jobs to **validate artifacts**, **run OPA**, **build SBOM**, **generate provenance**, **export XW**.&#x20;

```yaml
name: Cartridge Checks
on: [push, pull_request]
jobs:
  artifacts:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python ci/validate_artifacts.py
  policies:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: opa eval -i inputs.json -d Policies 'data'
  sbom-provenance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python ci/gen_sbom.py --format cyclonedx --out SBOM/sbom.json
      - run: python ci/gen_provenance.py --out provenance/build.intoto.jsonl
```

> Example workflows and artifacts are provided in Flagship CI reference sections.&#x20;

---

## 12) Cartridge MANIFEST (lightweight index)

**MANIFEST.json (sketch)**

```json
{
  "cartridge": "<Domain>/<Name>",
  "version": "v49",
  "artifacts": [
    "Policies/*.rego",
    "metamorphic/*.json",
    "novelty/*.csv",
    "tests/**",
    "observability/*",
    "Rehydration_Test/*"
  ]
}
```

---

## 13) Inline emission (chat-only fallback)

If file I/O is not available, every artifact **must** be emitted inline:

```
BEGIN ARTIFACT:<path>
<full content>
END ARTIFACT
```

Keep `INDEX.md` and `MANIFEST.json` digests updated.&#x20;

---

## 14) Minimal “hello-cartridge” you can clone

```text
Runners/Example/Cartridges/HelloNet/
  cartridge.json
  Policies/cart_domain.rego
  metamorphic/invariants.json
  tests/test_metamorphic.py
  observability/hellonet_otel-plan.md
  Rehydration_Test/hellonet.sh
  MANIFEST.json
```

Attach in chat:

```
attach runner code
Initiate GCP V49 for Spark: <your idea> + <cartridge: HelloNet>
Mode: Auto; Risk: R2
```

(Attaching runners/cartridges is part of the Flagship bootstrap workflow.)&#x20;

---

## 15) Cartridge checklist (v49)

| Area          | Must have                                                                             |
| ------------- | ------------------------------------------------------------------------------------- |
| API           | `cartridge.json` with domain, knowledge, metrics, legal, risks, metamorphic, policies |
| Policies      | Rego modules; deny unsafe/ungrounded; allow after checks                              |
| Tests         | Metamorphic & adversarial harness                                                     |
| Novelty       | Baselines + thresholds                                                                |
| Evidence      | Evidence Index, Claim Graph, Source Reliability                                       |
| Observability | OTel plan + exemplars                                                                 |
| Supply chain  | SBOM + provenance + signatures                                                        |
| Rehydration   | Script + status JSON                                                                  |
| CI            | Artifact checks, OPA eval, SBOM/provenance, XW export                                 |

(Each row maps to stable Flagship requirements.)  &#x20;

---

## 16) Gate UX & Decision Cards

Your cartridge gates participate in the **Gate Decision Card** flow (options, recommendation, confidence, cost/time, risks) and can be **Human-Required**.&#x20;

```mermaid
flowchart LR
  G["Gate"] --> D["Decision Card"]
  D -->|1 Proceed| P["Next"]
  D -->|2 Branch| B["Alternate"]
  D -->|3 Return| R["Rework"]
  D -->|4 End| X["Export"]
```

---

## 17) Standards & references (examples)

Use **short pointers** in your cartridge; store full links in `Docs/` as needed.

* **OPA / Rego** (policy-as-code). ([[Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com)][1])
* **SBOM**: CycloneDX & SPDX. ([[CycloneDX](https://cyclonedx.org/specification/overview/?utm_source=chatgpt.com)][5], [[spdx.dev](https://spdx.dev/use/specifications/?utm_source=chatgpt.com)][6])
* **Provenance**: in-toto & SLSA. ([[in-toto](https://in-toto.io/docs/specs/?utm_source=chatgpt.com)][8], [[SLSA](https://slsa.dev/?utm_source=chatgpt.com)][9])
* **Observability**: OpenTelemetry. ([[OpenTelemetry](https://opentelemetry.io/docs/?utm_source=chatgpt.com)][3])
* **Diagrams**: Mermaid in GitHub Markdown. ([[GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com)][10], [[The GitHub Blog](https://github.blog/developer-skills/github/include-diagrams-markdown-files-mermaid/?utm_source=chatgpt.com)][11])

---

### Appendix A — Guardrail rationale codes (sample)

Keep rationale codes consistent across cartridges to ease triage.

* `LLM.JB-###` — jailbreak/prompt-injection
* `MET.INV-###` — metamorphic invariant violated
* `NOV.SOTA-###` — novelty/SOTA threshold not met
* `POL.SEC-###` — security policy violation
* `COM.LIC-###` — license/legal failure
  (Flagship canonical taxonomy.)&#x20;

---

### Appendix B — Gate\_Signals.json (stable shape)

```json
{
  "phase": "P4",
  "status": "allow | deny | needs-human",
  "who": "Adversary",
  "why_code": "LLM.JB-002",
  "why_text": "Prompt conditioning escaped guard; patched policy added",
  "evidence": ["Evidence_Log/2025-08-17T14-10Z.md#L44"],
  "hashes": ["sha256:..."],
  "attestations": ["provenance/build.intoto.jsonl"]
}
```

(Stable schema; unchanged in V49.)&#x20;

---

If you want, I can also generate a **scaffold** for a new cartridge (folders + starter files) and a **GitHub Actions** PR that wires the OPA/SBOM/provenance checks.

[1]: https://openpolicyagent.org/docs?utm_source=chatgpt.com "Introduction"
[2]: https://openpolicyagent.org/docs/policy-language?utm_source=chatgpt.com "Policy Language"
[3]: https://opentelemetry.io/docs/?utm_source=chatgpt.com "Documentation"
[4]: https://opentelemetry.io/docs/specs/otel/overview/?utm_source=chatgpt.com "Overview"
[5]: https://cyclonedx.org/specification/overview/?utm_source=chatgpt.com "Specification Overview"
[6]: https://spdx.dev/use/specifications/?utm_source=chatgpt.com "Specifications"
[7]: https://spdx.github.io/spdx-spec/v3.0.1/model/Software/Classes/Sbom/?utm_source=chatgpt.com "Sbom - SPDX Specification 3.0.1"
[8]: https://in-toto.io/docs/specs/?utm_source=chatgpt.com "Specifications"
[9]: https://slsa.dev/?utm_source=chatgpt.com "SLSA • Supply-chain Levels for Software Artifacts"
[10]: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams?utm_source=chatgpt.com "Creating Mermaid diagrams"
[11]: https://github.blog/developer-skills/github/include-diagrams-markdown-files-mermaid/?utm_source=chatgpt.com "Include diagrams in your Markdown files with Mermaid"