# GCP V49 — Current Edition

**Status:** Current release (V49).  
**Scope:** AI-native invention protocol with gate/ledger governance, runner system, and continuous evaluation.

---

## What’s new in V49 (highlights)
- **GitHub-safe charts**: all diagrams pre-rendered as PNG/SVG (no Mermaid renderer quirks).
- **Universal Gate Decision Card (clean)**: preview before action; logs to `DECISION_LEDGER`; Auto-Mode respects user overrides.
- **Runner System**: attach only what you need (Code, Physical, Theory, OT, Mobility, LifeSci, AgMRV, FinTech) with alias bundles (e.g., `medical-ai` ⇒ `[Code, LifeSci]`).
- **Evidence TTL**: default refresh cadences (R1/R2/R3) with re-verification plan.
- **Packaging & Ledgers**: consistent naming and export bundle; SBOM/signing notes.
- **Flow refinements**: tightened checkpoint map from Worth-It Sprint → Docs/Handoff → Release → Continuous Evaluation.

---

## Quick start (LLM-only)
1) Upload the **V49 manual** and **use the Gate/Checkpoint prompts**.  
2) Choose **Mode**: `Full Run` (stop at each checkpoint) or `Auto` (only stops at critical gates or when flagged).  
3) At each ⛔ checkpoint, reply with:  
   - `proceed 1` • `branch Phase <n>` • `return C#.#` • `end & export`.

---

## V49 Diagrams (embed from repo `images/`)
> Add these image files to your repo at `images/` (or the wiki’s “Images” area) and the links will render immediately.

### Phase Map
![Phase Map](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_phase_map.png)

### Universal Gate Decision Card (Auto Mode UX)
![Gate UX](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_gate_ux.png)

### Runner System & Alias Examples
![Runners](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_runners.png)

### Auto-seeded Templates by Runner
![Templates](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_templates_tree.png)

### Evidence TTL (R1/R2/R3)
![Evidence TTL](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_evidence_ttl.png)

### Packaging & Ledgers (snapshot)
![Ledgers](https://raw.githubusercontent.com/lazyxeon/Genesis-Code-Protocol/main/images/gcp_v49_ledgers_table.png)

> Prefer SVG? Swap `.png` with `.svg` in those URLs after you commit the SVGs alongside the PNGs.

---

## Files & structure (selected)
- **Ledgers**: Run • Decision • Assumption • Evidence • Benchmark • Optimization • Risk/Safety • Compliance • Contradiction • C_K • Morph_Futures • Adversary  
- **Naming**: `RunID_Phase.Subphase_Artifact_Short.ext`  
- **Base repro kit**: `REPRO_PROTOCOL.md`, `REPRO_RESULTS.csv`, `ENV_LOCKFILE.yml`  
- **Export**: `RunID_FinalPackage.zip` with manifest.

---

## Migration notes (from v47.x → v49)
- Replace old Mermaid charts with the PNG/SVG assets above.  
- Keep your existing gate logic; the **Gate Decision Card** is now a first-class artifact in Auto-Mode too.  
- Align risk lanes to **R1/R2/R3** defaults and add TTL-based re-verification to release plans.

---

## Links
- **Wiki Home:** [[Home]] (will still show older versions until updated).  
- **Repo README:** points to this page once you add the “Documentation” line.

