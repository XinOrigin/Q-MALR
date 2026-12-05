# Q-MALR: Quantization, Cross-Lingual Tool Mismatch, and Contract-Scoped Adaptation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24839701.svg)](https://doi.org/10.5281/zenodo.24839701)

Official companion repository for the preprint:

> **From Non-Amplifying 4-Bit Plateaus to Sub-4-Bit Cliffs: Quantization, Cross-Lingual Tool Mismatch, and Contract-Scoped Adaptation** *(Zenodo v1.0.0 baseline titled "From 4-Bit Additive Plateaus to Sub-4-Bit Cliffs...")*  
> **Xinyuan He** (Guangdong University of Finance, Guangzhou, China)  
> Zenodo Concept DOI: [10.5281/zenodo.24839701](https://doi.org/10.5281/zenodo.24839701) · Target Venue: *Elsevier Neurocomputing* (Under Submission)

## Version Alignment (`v1.0.0` vs. `v2.1` Cleanroom Manuscript)

- **Zenodo `v1.0.0` (`10.5281/zenodo.24839703`, 2026-12-05):** Contains the core **5,760** confirmatory 4-bit NF4×FP16 decisions, **12,456** five-tier GGUF trajectories (`FP16`–`Q2_K`, 3B–14B), and **4,320** 60-probe Decision Margin Shrinkage (DMS) rows.
- **`v2.1` Cleanroom Manuscript (12/12 Audit Gates PASS; syncing to Zenodo under the same Concept DOI):** Extends the empirical suite to **26,070** zero-trust rescored calls (adding `AWQ_INT4`, `Qwen3-8B`, `HI`/`IG` `D=EN` cross-lingual gradient, **5,760** DMS rows, and **1,850** `bi80` bidirectional Contract-Scoped Adaptation calls).

## Key Empirical Contributions

- **2-to-16-Bit Factorial Precision Sweep:** Evaluates calibration-free `bitsandbytes` NF4, activation-aware W4A16 `AWQ_INT4` weight-rounding emulation, and a five-tier `llama.cpp` GGUF K-quant ladder (`FP16`, `Q8_0`, `Q4_K_M`, `Q3_K_M`, `Q2_K`) across 3B–14B open-weight models.
- **Orthogonal $U \times D$ (`EN`/`ZH`) & Four-Script Gradient:** Introduces a contract-invariant Chinese schema glossary ($D_{\text{ZH}}$, **1,591** unique description strings across **2,101** JSON Schema nodes) for orthogonal `EN`/`ZH` $U \times D$ evaluation, plus `HI`/`IG` (`D=EN`) cross-lingual transfer under a deterministic four-stage oracle (`S0`–`S3`).
- **Non-Amplifying 4-Bit Plateaus & Sub-4-Bit Cliffs:** 4-bit NF4, AWQ, and `Q4_K_M` do not super-additively amplify cross-lingual mismatch (TOST-bounded; $\hat{\Delta}_{\text{error}} = -2.15\text{ pp}$ under strict `T1`, $-1.18\text{ pp}$ after schema-only coercion `T2`), whereas below 4 bits `Qwen2.5-3B` degrades sharply at `Q3_K_M` (16.76%) and `Q2_K` (24.86%) while 7B/14B stay resilient.
- **Zero-Training Contract-Scoped Adaptation (CSA):** On the `bi80` strictly held-out 25 non-dev `ZH_EN` EN-canonical tasks, Stage-2 CSA cuts error vs. `T2`-only by **-13.60 pp** (FP16) and **-11.20 pp** (NF4) (`-15.17 / -11.33 pp` across all 40 EN-canonical tasks), while preserving **40/40** (`0.00 pp`) locale-cued local-script contracts.

## Code & Artifact Availability

In accordance with our manuscript's Data & Code Availability Statement for *Elsevier Neurocomputing*, the full original codebase (deterministic oracle, leak-free CSA, statistical inference scripts, 1,591-entry $D_{\text{ZH}}$ schema glossary, prompt-redacted task shells, SHA-256 verification manifests, and deterministic dataset builders) is archived privately during peer review and will be released publicly in this repository upon publication.

## Citation & Contact

Cite via [`CITATION.cff`](./CITATION.cff) or Concept DOI `10.5281/zenodo.24839701`.  
Xinyuan He · Guangdong University of Finance · `251735126@m.gduf.edu.cn` / `xinorigin.dev@gmail.com`
