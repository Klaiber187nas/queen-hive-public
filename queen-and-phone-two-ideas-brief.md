# Project Brief for External AI Review: Two Ideas — Q.ueen & The Phone

**Purpose of this file:** This is a self-contained technical concept brief for independent review (e.g., Claude, DeepSeek, or other LLMs). Please critique both ideas separately first, then evaluate how they fit together. Be blunt about engineering bottlenecks, failure modes, latency traps, and simpler alternatives.

**Important note:** This is a 100% real, local-first homelab software & hardware project running on consumer PC hardware (no sci-fi, no cloud dependency, no proprietary lock-in).

---

## Shared Homelab Hardware & Constraints

- **Primary Home Server ("Mimir", Unraid Linux, 24/7):**
  - CPU: AMD Ryzen 9 7900X (12C/24T)
  - RAM: 32 GB DDR5 today (near-term upgrade floor: 64 GB RAM; longer-term target: 96 GB)
  - GPU: 1× NVIDIA RTX 3060 12 GB today (near-term upgrade floor: 2× RTX 3060 12 GB = 24 GB VRAM total)
  - AI Accelerator: 1× Hailo-8 NPU (currently idle; planned for local camera/vision workloads)
  - Existing Local AI Stack: Ollama (12 GB container memory cap), local H.I.V.E. orchestrator API (`:8188`), local ComfyUI/Wan 2.2 video engine (`:8288`).
- **Optional On-Demand Worker PCs (Gaming PCs, NEVER auto-started, manual opt-in only):**
  - Worker A ("Skadi"): Ryzen 7 7800X3D + AMD RX 7900 XT 20 GB
  - Worker B ("Cinder"): Ryzen 7 9800X3D + AMD RX 9070 XT 16 GB
- **Hard Rules:**
  1. **100% local-first, zero cloud APIs, zero proprietary lock-in.**
  2. **Zero WAN port forwarding** — LAN and private Tailscale mesh (Tailscale Serve HTTPS, never Funnel) only.
  3. **Hardware-realistic:** Must run cleanly on today's 32 GB RAM + single RTX 3060 12 GB, and scale smoothly to 64 GB RAM + twin RTX 3060 12 GB.
  4. **Manual worker opt-in:** Gaming PCs only join when explicitly turned on for a session; Mimir must stand on its own 24/7.

---

## Idea 1: Q.ueen (The Overarching Brain & Voice/Intent Front Door for the H.I.V.E.)

### What It Is
**Q.ueen** is the always-on, top-level personal AI brain running on the Mimir home server. Instead of the user manually picking models, nodes, or UIs, Q.ueen acts as the single plain-English front door to the entire **H.I.V.E.** (local multi-node AI cluster + homelab tools).

### Core Responsibilities
1. **Plain-English Intent & Routing:** Understands natural speech/text without brittle keyword hacks. Decides whether to answer directly (fast local model) or dispatch heavy multi-step jobs (coding, research, video/media, cluster tasks) to the H.I.V.E. orchestrator API.
2. **Always-Warm Local Brain (CPU + GPU split):**
   - **STT (Speech-to-Text):** `Faster-Whisper` (`base`/`small`, `int8`) on Ryzen 9 7900X CPU (~0.3–0.6s latency, **0 GB VRAM**).
   - **Core Model (Brain + Vision + Tool Calling):** `gemma4:12b-it-qat` (~8 GB VRAM) or `qwen3.5:9b` (~6.6 GB VRAM) via Ollama on the RTX 3060 12 GB.
   - **TTS (Text-to-Speech):** `Kokoro-82M` or `Piper TTS` on CPU (~300–400 ms first audio, **0 GB VRAM**).
3. **Persistent Local Memory & Learning Traces:**
   - Zero-dependency local SQLite + FTS5 (and optional vector/hybrid search) for conversation history, user preferences, and homelab facts.
   - Inspired by open-source modular patterns like Stanford's **OpenJarvis** (5-primitive split: Intelligence, Engine, Agents/MCP, Memory, Learning/Traces) so every tool call and route is logged as a trace to improve reliability over time.
4. **Proactive Homelab & Homestead Awareness:**
   - Receives job-completion callbacks and server alerts from H.I.V.E. / Unraid (e.g., job finished, node offline, drive/UPS alert).
   - Future tie-in: Home Assistant + Frigate camera observer (using the idle Hailo-8 for detection) so Q.ueen can report real-world homestead events locally.
5. **Scaling Path (1 GPU -> 2 GPUs):**
   - Today (1× 3060 12 GB): Q.ueen shares the 3060 with lightweight jobs; heavy subtasks spill to opt-in gaming PCs when online.
   - Near-term (2× 3060 12 GB + 64 GB RAM): GPU 0 is dedicated 24/7 to Q.ueen (always warm, zero model-swap lag); GPU 1 handles H.I.V.E. worker jobs and ComfyUI without interrupting Q.ueen.

### What Idea 1 Does NOT Need
- Idea 1 does **not** require a dedicated phone body to exist — it can be talked to from any browser, desktop, or Home Assistant voice satellite on LAN/Tailscale.

---

## Idea 2: The Phone (Spare iPhone 11 Pro as an Embodied Thin-Client Terminal)

### What It Is
Turning an existing, spare **iPhone 11 Pro** (stock iOS 16.4+, **no jailbreak**) into a dedicated, desk-mounted physical "body" — providing **eyes (camera), ears (mic), voice (speaker), and an animated face/HUD (OLED screen)** — connected over local Wi-Fi/Tailscale to Mimir only, with zero cloud calls and zero heavy AI running on the phone itself.

### How It Works
- **Thin Web Client (Full-Screen PWA in iOS Safari):**
  - Served by Mimir over HTTPS using **Tailscale Serve** (valid TLS cert on private tailnet with zero public internet exposure; required because iOS Safari blocks camera/mic on plain HTTP).
  - Locked full-screen using stock **iOS Guided Access** + `Auto-Lock: Never` on a desk stand/charger.
- **Hardware Senses Exposed via Browser APIs:**
  - **Eyes:** `getUserMedia({ video })` — captures an on-demand JPEG frame (front or rear camera) only when the server invokes a `look(camera)` tool (or optional motion/speech trigger).
  - **Ears:** `getUserMedia({ audio })` + client/server VAD (e.g., Silero VAD) for end-of-turn detection (~1s silence) and mid-sentence barge-in.
  - **Mouth:** Web Audio API streaming TTS audio directly from the server.
  - **Face / HUD:** Full-screen animated eyes/orb + minimal status/captions driven by server tool calls (`set_face(mood, caption)` -> `idle`, `listening`, `looking`, `thinking`, `speaking`, `curious`, `sleeping`).
  - **Orientation/Motion:** Optional `DeviceMotionEvent` / `DeviceOrientationEvent` to detect pickup, tilt, or knock-over.
- **Known iOS / Hardware Constraints Already Identified:**
  - Requires one manual tap ("Wake Up") after page load to unlock iOS Safari audio/mic/camera autoplay rules.
  - Stock iOS kills background WebSockets/mic if locked or switched away -> solved by Guided Access + always-on power.
  - iPhone 11 Pro has an **OLED screen** -> needs subtle pixel shifting + dim dark idle state to prevent burn-in, plus a smart-plug charge cycle to avoid long-term battery swelling on 24/7 power.
  - Router firewall can optionally block internet access for the phone while allowing local LAN/Tailscale traffic to Mimir.
- **Open-Source Reference Patterns:** `DuNorth595/ai_agent_chat` (iOS Safari full-duplex voice over Tailscale), `LLMRTC` (local WebRTC voice + vision + Ollama + Piper), `katipally/openlive` (on-demand `look` tool), `AyhanSh/Mac-AI-Buddy` (embodied desk buddy with `look`/`set_face`/`speak`).

### What Idea 2 Does NOT Need
- Idea 2 is just a **stateless sensory terminal** — it can talk to Q.ueen, a plain Ollama vision/voice server, or Home Assistant Assist. Swapping the backend doesn't require rebuilding the phone client.

---

## How Idea 1 + Idea 2 Combine

When paired, **Q.ueen** is the brain on Mimir and **The Phone** is Q.ueen's physical desk presence:
1. User talks to the iPhone 11 Pro on the desk (or shows it a part/screen/object).
2. The Phone streams audio (and on-demand camera frames when Q.ueen calls `look()`) over local HTTPS to Mimir.
3. Q.ueen transcribes on CPU, reasons/sees on the RTX 3060, updates the Phone's face state (`thinking` / `looking` / `speaking`), and streams voice back to the Phone's speaker.
4. For heavy work, Q.ueen dispatches a job to the H.I.V.E. orchestrator (`:8188`), keeps chatting normally, and announces the result out loud when the cluster finishes.

---

## Questions for Reviewer AIs to Chew On

1. **Critique Idea 1 (Q.ueen) on its own:**
   - What are the biggest architectural traps in running an always-warm voice + vision + tool-calling + memory orchestrator on a single RTX 3060 12 GB + 32 GB RAM?
   - Between `gemma4:12b-it-qat`, `qwen3.5:9b`, or a split fast-router + vision-model setup, what gives the best real-world tool-calling reliability and latency?
   - What is the cleanest, minimal v1 architecture for SQLite memory + trace logging without over-engineering?
2. **Critique Idea 2 (The Phone) on its own:**
   - WebRTC vs. WebSocket for iOS Safari full-duplex audio + barge-in + on-demand camera frames: which is actually more reliable on an iPhone 11 Pro running 24/7 in Guided Access?
   - What hidden iOS Safari quirks (audio echo cancellation, thermal throttling, Guided Access disconnects, Safari tab memory crashes after 12–24 hours) will bite in real life, and how do we harden against them?
   - Is a thin PWA in Safari better than a tiny native Swift app (sideloaded or AltStore/personal Apple ID), or is Safari PWA genuinely enough?
3. **Critique the Pairing (Idea 1 + Idea 2):**
   - Should the Phone talk directly to Q.ueen via a thin gateway, or should everything sit behind a single unified event bus?
   - What is the smartest **Phase 1 weekend MVP** that proves both ideas work end-to-end with the least code and zero wasted effort?
