# Queen + H.I.V.E. Speed & Tok/s Estimates (Option 4)

**Date:** December 27, 2026  
**Locked Option 4 Hardware:** Twin RTX 3060 12GB (24 GB VRAM) on Mimir as **Queen** + 4× NVIDIA CMP 100-210 16GB HBM2 (64 GB VRAM) as **H.I.V.E. Brain Farm** (**88 GB total VRAM**) + **Coop PoE Pi 5 + Hailo-8 (26 TOPS)** edge vision node.

---

## 1. Queen — Twin RTX 3060 12GB (24 GB VRAM, 360 GB/s each) — Measured

Real-world `llama.cpp` / Ollama measurements (including exact Ryzen 9 7900X + 2× RTX 3060 12GB + 64 GB RAM testbeds):

- **8B Q4_K_M (1 card, 4k ctx):** **50–55 tok/s** decode (`51.6` Llama 3.1 8B, `55.2` Qwen3-8B).
- **14B Q4_K_M (1 card, 4k ctx):** **26–31 tok/s** decode (`26.4–31.2` measured), **~678–753 tok/s** prompt prefill.
- **27B Q4_K_M (twin 3060s, Ryzen 9 7900X):**
  - Ollama default / layer split (`-sm layer`): **16–18 tok/s** decode (`230 tok/s` prompt).
  - `llama.cpp` tensor split (`-sm tensor`): **27–29 tok/s** decode (`~500 tok/s` prompt).
  - `llama.cpp` tensor split + MTP speculative decode: **43–57 tok/s** decode (`~676 tok/s` prompt).
- **35B-A3B MoE (twin 3060s, tensor + MTP):** **~97 tok/s** decode, **1,385 tok/s** prompt.

---

## 2. H.I.V.E. Brain Farm — 4× CMP 100-210 16GB HBM2 (64 GB VRAM)

- **Measured (2× stock CMP 100-210, Qwen 27B Q4_K_M, `-sm layer`, `llama-bench` Aug 2026):**
  - **26.8 tok/s** decode.
  - **315–384 tok/s** prompt prefill with `GGML_CUDA_FORCE_MMQ=ON` (drops to **93–107 tok/s** without it at `ubatch >= 64`).
- **Estimated (unverified directly on 4× CMP 100-210, 64 GB):**
  - **Dense 70B Q4_K_M (~40–42 GB weights):** **~10–14 tok/s** decode (layer split).
  - **Large MoE models (all experts resident in 64 GB VRAM):** **~35–60+ tok/s** decode.
- **PCIe x1 Catch (Measured):**
  - Stock link is **PCIe Gen1 x1 (~207 MB/s)**; volatile Gen2 x1 unlock reaches **~418 MB/s**.
  - Cold-loading a ~42 GB 70B model from disk/RAM takes **~2–4 minutes** — keep primary models **pinned in VRAM** and use **layer split (`-sm layer`)** so only tiny activations cross PCIe.
  - Requires **NVIDIA R580 driver branch** (Volta GV100 support dropped in R590+).

---

## 3. Coop Edge Node — PoE Raspberry Pi 5 + Hailo-8 (26 TOPS)

- **Role:** Real-time camera / predator / flock vision detection only (not LLM tok/s); feeds alerts and clips back to Queen over LAN.

---

## 4. Overall Feel

Queen answers fast (**30–97 tok/s**) and routes work while the H.I.V.E. chews through heavy 70B and large MoE reasoning in parallel at comfortable reading speed (**~10+ tok/s** dense 70B, faster on MoE) with zero slowdown to Queen.
