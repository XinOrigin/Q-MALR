# Q-MALR: Quantization, Cross-Lingual Tool Mismatch, and Contract-Scoped Adaptation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24839701.svg)](https://doi.org/10.5281/zenodo.24839701)

Official companion repository for the preprint:

> **From Non-Amplifying 4-Bit Plateaus to Sub-4-Bit Cliffs: Quantization, Cross-Lingual Tool Mismatch, and Contract-Scoped Adaptation**  
> **Xinyuan He** (Guangdong University of Finance, Guangzhou, China)  
> Preprint Zenodo Concept DOI: [10.5281/zenodo.24839701](https://doi.org/10.5281/zenodo.24839701) · Target Venue: *Elsevier Neurocomputing*

## Research Overview

Production tool-calling large language models (LLMs) deployed on edge and consumer GPUs routinely face two simultaneous operational stressors: low-bit post-training weight quantization and cross-lingual interface mismatch between non-English user prompts ($U$) and English developer tool schemas ($D$).

**Q-MALR** (*Quantization–Multilingual Agent Linguistic Robustness*) provides a controlled factorial benchmark, margin-level diagnostic, and zero-training mitigation framework:

- **2-to-16-Bit Factorial Precision Sweep:** Evaluates calibration-free `bitsandbytes` NF4, activation-aware W4A16 `AWQ_INT4` weight-rounding emulation, and a five-tier `llama.cpp` GGUF K-quant ladder (`FP16`, `Q8_0`, `Q4_K_M`, `Q3_K_M`, `Q2_K`) across 3B–14B open-weight models.
- **Orthogonal $U \times D$ Localization & Four-Script Gradient:** Introduces a full-depth, contract-invariant Chinese schema glossary ($D_{\text{ZH}}$, **1,591** unique description strings across **2,101** JSON Schema nodes) and spans English (`EN`), Chinese (`ZH`), Hindi (`HI`), and Igbo (`IG`).
- **Deterministic LLM-Free Evaluation Scale:** **5,760** confirmatory 4-bit first-call decisions + **12,456** five-tier GGUF trajectories + **5,760** logit-verified teacher-forced margin rows scored by a deterministic four-stage oracle (`S0`–`S3`).
- **Key Findings:**
  1. **Non-Amplifying 4-Bit Plateaus:** 4-bit NF4, AWQ, and `Q4_K_M` do not super-additively amplify cross-lingual mismatch (TOST-bounded; $\hat{\Delta}_{\text{error}} = -2.15\text{ pp}$ under strict `T1`, $-1.18\text{ pp}$ after leak-free schema-only type normalization `T2`).
  2. **Scale-Dependent Sub-4-Bit Cliffs:** Below 4 bits, `Qwen2.5-3B` collapses to 16.76% (`Q3_K_M`) and 24.86% (`Q2_K`) error, whereas `Qwen2.5-7B` holds 6.36% through `Q3_K_M` and 14B shifts only +1.16 pp.
  3. **Zero-Training Contract-Scoped Adaptation (CSA):** Cuts English-canonical error by **-13.60 pp** (FP16) and **-11.20 pp** (NF4) on strictly held-out tasks while preserving **40/40** locale-cued local-script contracts where unconditional post-translation adds +30.50 / +21.25 pp error.

## Code & Artifact Availability

In accordance with our manuscript's Data & Code Availability Statement for *Elsevier Neurocomputing*, the full original codebase (deterministic oracle, leak-free CSA, statistical inference scripts, 1,591-entry $D_{\text{ZH}}$ schema glossary, prompt-redacted task shells, SHA-256 verification manifests, and deterministic dataset builders) is archived privately during peer review and will be released publicly in this repository upon publication.

## Citation

Please cite the Zenodo preprint using [`CITATION.cff`](./CITATION.cff) or DOI `10.5281/zenodo.24839701`.

## Contact

Xinyuan He · Guangdong University of Finance · `xinorigin.dev@gmail.com`
