# AI Farm Build Plan: 2–4x NVIDIA CMP 100-210

## Goal
Build a DIY/semi-pro AI farm using 2–4 CMP 100-210 GPUs with:
- Custom water cooling loop
- 240mm and 420mm radiators
- Pump/reservoir
- PSU that also powers the water loop
- Motherboard: ASUS ProArt B850-CREATOR WIFI NEO
- GPUs connected through PCIe lane 1 or 2 for x16/x8 operation where possible

---

## 1. Core Power and PCIe Planning

### GPU Power Requirements
- CMP 100-210 is based on the Tesla V100 PCB.
- TDP: approximately 250W per card.
- Power connectors per card: 1x 6-pin PCIe + 1x 8-pin PCIe.
- 4-card GPU load: approximately 1000W before pump, fans, motherboard, and storage.

### PSU Recommendation
- Best target: 1600W 80+ Titanium PSU.
- Reason: provides headroom, higher efficiency, and support for multi-GPU AI workloads.
- For 2–3 cards: high-quality 1000W–1200W PSU is sufficient.
- Pump power draw is typically under 5W and is negligible in PSU sizing.

### PCIe Risers and Splitters
- The ProArt B850-CREATOR WIFI NEO has two PCIe 5.0 x16 slots that can operate in x8/x8 mode.
- Use PCIe risers/splitters to connect multiple GPUs.
- A PCIe 1x to 4x splitter is a common mining-style option.
- Target x8/x8 operation from the motherboard’s primary slots where possible.

### Important CMP 100-210 PCIe Caveat
- CMP 100-210 cards are often natively limited to PCIe Gen1 x1 by firmware/VBIOS.
- Software/driver patches may unlock Gen2/Gen3 speeds in some cases.
- True x16 operation generally requires physical hardware modification, including resistor strap changes and soldering missing capacitors.
- Recommended approach: start with native x1 operation for stability, then test software-based Gen2/Gen3 unlock.
- Only attempt physical x16 modification if you are confident in micro-soldering.

---

## 2. Custom Water Cooling Loop

### Water Blocks
- CMP 100-210 uses the Tesla V100 PCB.
- Options:
  - V100-compatible water blocks with DIY mounting modifications
  - Universal GPU water blocks that cool the die directly
  - Full-cover blocks are ideal for VRAM and power delivery cooling but are harder to source

### Radiators
- Planned radiators: 240mm + 420mm.
- This provides ample surface area for approximately 1000W of GPU heat.
- Ensure good airflow and case ventilation around both radiators.

### Pump and Reservoir
- Use a pump/reservoir combo suitable for multi-block loops.
- Pump power draw is negligible for PSU sizing.
- Include drain valve and fill port for maintenance.

### Loop Safety
- Leak-test the loop before installing GPUs.
- Use distilled water with appropriate biocide/corrosion inhibitor or approved coolant.
- Monitor coolant temperature and flow.

---

## 3. Component Checklist

- GPUs: 2–4x NVIDIA CMP 100-210, 16GB HBM2 each
- Motherboard: ASUS ProArt B850-CREATOR WIFI NEO
- PSU: 1600W 80+ Titanium for 4 cards; 1000W–1200W for 2–3 cards
- PCIe risers/splitters: 1x to 4x PCIe splitter or equivalent
- GPU power cables: 8-pin + 6-pin PCIe cables for each card
- Water blocks: V100-compatible or universal GPU blocks
- Radiators: 240mm and 420mm
- Pump/reservoir combo
- Fittings and tubing
- Coolant, biocide/corrosion inhibitor
- Fan controller or motherboard fan headers
- Temperature sensor for coolant monitoring

---

## 4. Recommended Build Order

1. Assemble motherboard, PSU, and storage outside the final GPU configuration.
2. Install and leak-test the custom water loop without GPUs.
3. Install GPUs with risers/splitters in native x1 mode first.
4. Verify stability, temperatures, and power delivery.
5. Test software-based PCIe Gen2/Gen3 unlock if available.
6. Only after stability is confirmed, consider physical x16 hardware modification.

---

## 5. Final Recommendations

- Start with the cards in native x1 state to confirm system stability and leak-free cooling.
- Use the 1600W Titanium PSU for a 4-card build.
- Use x8/x8 motherboard bifurcation where possible.
- Explore software-based PCIe unlock before attempting hardware modification.
- Treat physical x16 modification as an advanced, optional step.
