# Review Item: Two-Node Homestead H.I.V.E. Expansion (Real-World Pricing)

- **Added:** Dec 27, 2026 (4:51 PM ET)
- **Trigger / Timing:** Explore and price-verify **after** Mimir is final (64 GB DDR5 + RTX 4070 12 GB + RTX 3060 12 GB) and Q.ueen rules the H.I.V.E. Zero builds or purchases until usage resets and the owner approves.
- **Hard Rules:** Real-world verified street prices only (no AI-hallucinated MSRPs), 100% self-hosted / local-first, zero cloud lock-in, LAN + Tailscale only.

---

## Node 1: Grow Room Node (Next to Mimir)
- **Environment:** Indoors, AC wall power, right beside Mimir on 2.5GbE/5GbE LAN.
- **Job:** Boost overall H.I.V.E. compute power (extra local LLM / agent / vision worker capacity) and optional HA/control failover beside Mimir.
- **What to Compare (Real-World Verified Prices):**
  1. Compact used/DIY SFF box with a real NVIDIA GPU (e.g., 12–16 GB VRAM) — real tok/s per dollar & idle watts.
  2. High-bandwidth unified-memory mini AI nodes (e.g., Ryzen AI Max / Strix Halo or similar) vs. standard mini PCs.
  3. Lightweight fanless N100/N150 failover node ($150–$200 class) if compute stays consolidated in Mimir + gaming PCs.
- **Already Fact-Checked (Dec 27, 2026):**
  - **GMKtec EVO-T1 (Core Ultra 9 285H, Arc 140T iGPU, 120–150W brick):** DeepSeek claimed ~$499; real verified price is **$829.99 barebone** (GMKtec store) and **$1,279.99 configured (32 GB/1 TB)**. Poor AI value per dollar next to a dedicated NVIDIA GPU.

---

## Node 2: Coop Node (PoE Edge Cluster)
- **Environment:** Chicken coop — **PoE-powered**, dusty, humid, seasonal hot/cold swings (fanless or sealed enclosure preferred).
- **Job:** Run the coop cluster — **automatic door control, weather sensors, crow cam + coop camera array**, with optional lightweight edge AI/filtering streaming back to Mimir's Hailo-8 + Q.ueen over LAN.
- **What to Compare (Real-World Verified Prices & True PoE Wattage):**
  1. **Raspberry Pi 5 + PoE+ HAT** (5–15W, optional Hailo-8L M.2 HAT for local edge detection) + weatherproof box.
  2. **ESP32-PoE / Olimex PoE** (2–5W) dedicated to door actuator + weather sensors, paired with **PoE RTSP cameras** feeding Mimir's Hailo-8 directly.
  3. **Fanless industrial N100/N150** on a 12V/19V PoE++ splitter (check real peak watts vs. 802.3bt limits).
  4. **NVIDIA Jetson Orin Nano Super** (7–25W) on a regulated PoE++ DC splitter if true local edge LLM/vision is wanted inside the coop.
- **Ruled Out for PoE Coop:** High-wattage fanned mini PCs like the GMKtec EVO-T1 (80W TDP / 120–150W 19V brick exceeds PoE+ ~25W and PoE++ ~71W, plus fan dust risk).

---

## Deliverable When Reviewed (Post-Reset)
- Side-by-side table with **verified live links & prices**, idle/load watts, PoE compatibility, H.I.V.E. compute gain (tok/s or FPS), and total two-node budget.
