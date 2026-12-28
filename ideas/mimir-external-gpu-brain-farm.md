# Mimir External GPU Brain Farm & Custom PC-Room Bench Plan

Date: December 27, 2026
Status: **Option 4 SELECTED** (idea/planning phase — zero builds until usage resets and the owner's explicit OK).

## Selected Route: Option 4 (88 GB Total VRAM — ~$860–$1,120 in GPUs)
- **Locked Base:** **2× RTX 3060 12 GB** (24 GB total — 1 owned, 2nd ~$360 used eBay sold median) -> Q.ueen's fast router, voice/STT/TTS, embeddings, and modern media jobs.
- **Brain-Farm Add:** **4× NVIDIA CMP 100-210 16 GB HBM2** (64 GB total — ~$125–$190 each = ~$500–$760 used eBay US) -> always-loaded deep-thinking / long-context H.I.V.E. pool.
- **Power Infrastructure:** The owner is rewiring the home and will run dedicated power lines to the PC room as the H.I.V.E. grows.
- **Coop Node:** Dedicated PoE Pi + Hailo-8 (phone terminal is optional/deferred).

## 4-Route Price Comparison (Live Dec 27, 2026 US eBay Sold Medians)
All totals include buying the 2nd RTX 3060 12 GB ($360). PSUs, PCIe switch/risers, shelf, and water-loop parts are extra.

| Route | 4 Added GPUs (+ Twin 3060s) | Total VRAM | Live Unit Price (Dec 27, 2026) | GPU Total (incl. 2nd 3060) | Notes |
| --- | --- | --- | --- | --- | --- |
| **Route 1** | 2× RTX 3090 24GB + 2× RTX A5000 24GB | 120 GB | $1,700 (3090) / $2,211 (A5000) | **~$8,182** | All-Ampere, ECC on A5000, highest cost |
| **Route 2** | 4× RTX 3090 24GB | 120 GB | $1,700 ea | **~$7,160** | All-Ampere, faster (936 GB/s) & ~$1,022 cheaper than Route 1; higher heat (350W/card) |
| **Route 3** | 4× RTX 4060 Ti 16GB | 88 GB | $680–$691 ea | **~$3,080–$3,124** | Modern Ada drivers, active fans, 165W/card, plug-and-play |
| **Route 4 (WINNER)** | **4× NVIDIA CMP 100-210 16GB HBM2** | **88 GB** | **$125–$190 ea** | **~$860–$1,120** | Cheapest VRAM/dollar; needs custom cooling + **R580** driver pin |

## Mimir Slot & Driver Rules (Verified — ASUS ProArt B850-Creator WiFi NEO, BIOS 1103)
- Bottom `PCIEX16(G4)` (chipset x4) stays dedicated to the **HBA** (leave `M.2_3` empty because using it disables the bottom slot).
- Pull the existing RTX 3060 12 GB out of Mimir's chassis and install **two active PCIe splitters** in **`PCIEX16(G5)_1`** and **`PCIEX16(G5)_2`** (verified true CPU **x8/x8** when both are filled, **Above 4G Decoding** already enabled).
  - **Top splitter (`G5_1`):** 2× RTX 3060 12 GB.
  - **Bottom splitter (`G5_2`):** 4× NVIDIA CMP 100-210 16 GB HBM2.
- **CRITICAL DRIVER RULE:** Pin Unraid's NVIDIA driver to **R580** (final branch supporting Volta alongside Ampere; never auto-update to R590+).
- **CRITICAL POWER-PLUG CHECK:** Many V100 / CMP 100-210 boards use **8-pin EPS12V (CPU 12V)** instead of standard 8-pin PCIe (reversed polarity!) — verify the exact connector on every card before powering on.

## Water-Cooling Loop & Custom Window Bench
- **Radiators on hand:** Reclaimed **420 mm + 240 mm aluminum AIO radiators** + custom/3D-printed mounts.
- **Pump needed:** One **D5 or DDC pump** (~18–25W — power from PSU Molex/SATA, NOT a motherboard fan header) + reservoir.
- **CRITICAL CORROSION RULE:** Mixing copper GPU waterblocks with aluminum AIO radiators causes galvanic corrosion unless running **automotive glycol coolant (25–30% with corrosion inhibitors)** or swapping to copper rads.
- **Custom Bench & Laser Venting:** Under-mounted GPUs/rads keep the top clean for Mimir, Skadi, Cinder, internet hub, and a household laser engraver by the window. The laser MUST sit in a **sealed negative-pressure hood ducted straight out the window** so smoke never coats PC/server fans or PCBs.

## Single-Cable Link Options
- **Ultra-cheap DIY (~$22–$47):** **ASMedia ASM1184e 1-to-4 PCIe x1 external split-board** ($21.62–$46.90 on eBay/Newegg) + dedicated server PSU/breakout board (or Add2PSU).
- **High-speed pro path (exact used PLX street price unverified):** PCIe Gen4/Gen5 **MCIO / SlimSAS x8** or **PLX/PEX switch** host card to an external multi-GPU backplane.

## Coop PoE Pi 5 Node ($500 Budget)
- Pi 5 (4 GB $110 / 8 GB $175) + Raspberry Pi AI HAT+ 2 (Hailo-10H 40 TOPS + 8 GB onboard RAM, $200) or AI HAT+ Hailo-8 26 TOPS ($110) + 5V/5A PoE+ USB-C splitter, cooler, endurance SD, NEMA box, and door relay/weather sensors (~$90 est.) = **~$365–$465**.
