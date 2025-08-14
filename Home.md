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