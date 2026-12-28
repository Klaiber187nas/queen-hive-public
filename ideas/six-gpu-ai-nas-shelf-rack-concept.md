# Six-GPU AI/NAS Shelf Rack --- Engineering Concept

**Status:** Design study / theory document --- not a validated build\
**Revision:** 0.2\
**Date:** 2026-12-27

## 1. Project objective

Expand a single Linux host built around an ASUS ProArt B850-CREATOR WIFI
NEO and AMD Ryzen 9 7900X into a six-GPU AI workstation/NAS. The two
existing RTX 3060 12GB cards are to be relocated from their current
passive bifurcation arrangement into a separately powered and cooled
shelf rack with four additional GPUs.

The design must preserve the existing NAS/storage function and avoid
assuming that a passive splitter creates PCIe lanes or bandwidth.

## 2. Existing / locked components

-   Motherboard: ASUS ProArt B850-CREATOR WIFI NEO
-   CPU: AMD Ryzen 9 7900X
-   Memory: 64GB DDR5-6000 CL30
-   Existing GPUs: 2 × NVIDIA GeForce RTX 3060 12GB
-   NVMe: WD Black SN850 2TB
-   SATA: all four motherboard SATA ports populated by HDDs
-   Bottom expansion slot: PCIe-to-SATA controller/card
-   Current GPU arrangement: user reports a passive PCIe bifurcation
    splitter is already used for the two RTX 3060 cards
-   Rack concept: ventilated open shelf, separately powered and cooled

**Storage-sharing note:** ASUS specifies that the bottom PCIe 4.0 x16
physical slot operates electrically at x4 and shares resources with
M.2_3; the slot is disabled when M.2_3 is populated. Keep M.2_3 empty if
the bottom SATA controller must remain in use. The board has four
onboard SATA 6Gb/s ports. Confirm the exact SATA controller/card and
drive count separately.

## 3. Motherboard PCIe facts verified from ASUS documentation

For Ryzen 7000/9000 processors, ASUS specifies: - Two CPU-connected PCIe
5.0 x16 physical slots. - When both CPU slots are populated, they
operate at x8/x8. - One chipset-connected PCIe 4.0 x16 physical slot
operating at up to x4. - The bottom PCIe 4.0 x4 slot shares
bandwidth/resources with M.2_3. - ASUS directs users to its PCIe
bifurcation table and BIOS configuration information.

The motherboard manual's bifurcation table lists these CPU-slot
configurations:

  Situation   CPU slot 1    CPU slot 2
  ----------- ------------- ------------
  1           x4/x4/x4/x4   unused
  2           x4/x4         x4/x4
  3           x8            x4/x4
  4           x4/x4         x8

**Critical interpretation limit:** The manual presents this table in the
context of ASUS Hyper M.2 X16 expansion-card support and M.2 device
enumeration. It is not a blanket certification that every GPU
bifurcation riser or GPU switch board will enumerate correctly. The
user's existing two-GPU bifurcation setup is useful evidence, but the
exact current slot, BIOS setting, riser model and negotiated links still
need to be recorded.

## 4. Proposed passive-active six-GPU topology (theory)

The selected concept is:

1.  Use CPU-connected PCIEX16(G5)\_1.
2.  Configure the slot for x4/x4/x4/x4 only if the installed BIOS
    exposes and supports this mode for the chosen adapter.
3.  Install a passive x16-to-4×x4 bifurcation adapter.
4.  Use three x4 branches for three GPUs.
5.  Use the fourth x4 branch as the upstream link to an active PCIe
    switch.
6.  Connect three more GPUs to independent downstream ports on the
    active switch.

Concept diagram:

``` text
Ryzen 9 7900X
    |
PCIEX16(G5)_1 — Gen5 x16 physical/electrical upstream
    |
BIOS bifurcation: x4 / x4 / x4 / x4  [must verify for GPU use]
    |
Passive x16 -> 4 x x4 adapter
    |
    +-- Branch 1: RTX 3060 12GB #1
    |
    +-- Branch 2: RTX 3060 12GB #2
    |
    +-- Branch 3: GPU 3 (e.g. RTX 3090 24GB)
    |
    +-- Branch 4: Active PCIe switch, upstream x4
                    |
                    +-- Downstream x4: GPU 4 (e.g. RTX A5000 24GB)
                    +-- Downstream x4: GPU 5 (e.g. RTX A5000 24GB)
                    +-- Downstream x4: GPU 6 (e.g. RTX 3090 24GB)
```

This is a topology proposal, not a verified bill of materials. It
depends on all of the following: - The motherboard/BIOS actually
exposing x4/x4/x4/x4 for the installed passive GPU adapter. - The
passive adapter correctly routing four independent x4 links. - The
active switch board accepting a single x4 upstream link. - The switch
board providing at least three independent downstream GPU-capable
ports. - Switch firmware/EEPROM configuration supporting the intended
port map. - Linux/UEFI resource allocation and enumeration succeeding
with six GPUs. - Adequate PCIe signal integrity across all cables and
adapters.

**Important:** A passive splitter cannot turn one x4 link into three
independent x4 links. The active switch shares the single upstream x4
bandwidth among its downstream devices. The three GPUs behind the switch
can run independent jobs, but their aggregate traffic to the host is
limited by that shared upstream link.

## 5. PCIe switch requirements --- do not buy by chip name alone

A PCIe switch silicon family worth investigating is Microchip Switchtec
PM40084. The chip family supports PCIe Gen4 switching and flexible
port/lane configurations. That does not establish that a particular
retail board has the needed connector wiring, power design, firmware, or
x4-upstream/three-x4-downstream layout.

Required board-level specification: - PCIe Gen4 or better switch
fabric. - One upstream port configurable for x4. - At least three
downstream ports configurable for x4. - Explicit support for endpoint
devices such as NVIDIA GPUs. - Host connector/pinout compatible with the
passive splitter's x4 branch. - Dedicated board power input with
adequate 12V delivery. - Firmware/EEPROM configuration and
documentation. - Mechanical mounting and cooling appropriate for
continuous operation.

Before purchasing, obtain written confirmation from the board vendor for
the exact upstream/downstream lane map and GPU enumeration. A board with
dual SlimSAS inputs, for example, is not automatically compatible with
one generic x4 riser cable.

**Fallback option:** If no suitable active switch board can be
validated, use a purpose-built external PCIe expansion chassis with a
documented host interface, or use one or more independent networked GPU
worker machines. Do not improvise a cable/connector conversion based
only on physical fit.

## 6. GPU mix under consideration

Candidate six-card mix:

  GPU              VRAM   Approx. board power Proposed role
  -------------- ------ --------------------- -------------------------------------
  RTX 3060 #1      12GB                \~170W smaller inference / embeddings
  RTX 3060 #2      12GB                \~170W image generation / secondary jobs
  RTX 3090 #1      24GB                \~350W larger inference / fine-tuning
  RTX A5000 #1     24GB                \~230W professional inference
  RTX A5000 #2     24GB                \~230W concurrent inference
  RTX 3090 #2      24GB                \~350W larger inference / secondary worker

Approximate aggregate VRAM: **120GB**. This is six separate VRAM pools,
not one automatically pooled 120GB memory space.

Approximate GPU board-power total: **1,500W**, before host, switch,
fans, conversion losses and transient peaks. Verify exact card models,
factory limits, connectors and power figures before selecting PSUs.

Alternative purchasing strategy: - Used RTX 3090s may offer high VRAM
per dollar but have high power and heat. - RTX A5000 cards offer 24GB
ECC memory and lower nominal power, but verify price, condition and
cooling. - Keep the two existing RTX 3060s. - Treat
CMP/compute/mining-derived cards as experiments only after confirming
driver, CUDA, display, PCIe and application compatibility. Do not assume
that a card marketed for mining is useful for current AI software.

## 7. Power architecture

Planning estimate for the candidate GPU mix: - GPU board power:
approximately 1,500W. - GPU rack PSU capacity target: around 2,400W
combined nameplate capacity (for example, two quality 1,200W-class
units), subject to connector distribution, transient response, derating
and actual card specifications. - Main host PSU: separately sized for
Ryzen 9 7900X, motherboard, RAM, NVMe, HDD spin-up and SATA controller.
A quality 1,000--1,200W unit is a preliminary sizing range, not a final
calculation.

Power safety requirements: - A GPU's riser/slot power and auxiliary GPU
power must come from the same PSU. - Never use SATA-to-PCIe GPU power
adapters. - Never mix modular PSU cables between PSU models. - Use a
properly engineered, synchronized PSU start arrangement. - Use a
correctly rated PDU and circuits; have continuous load and
branch-circuit capacity checked by a qualified electrician. - Account
for HDD spin-up current and simultaneous GPU load. - Do not assume the
sum of PSU labels equals usable continuous system power.

## 8. Shelf and cooling concept

Use a ventilated, mechanically secure open shelf with three functional
zones:

-   GPU shelf: six cards individually supported, with clear
    intake/exhaust paths and no cards resting on one another.
-   Power/switch shelf: PSUs, active switch board, cable management and
    protected power distribution.
-   Host/NAS shelf: motherboard/host, HDDs and storage cabling.

Cooling: - Front-to-back forced airflow where card geometry allows. -
High-static-pressure fans sized to the actual restrictions. - Extra
airflow for RTX 3090 memory and backplate areas. - Temperature
monitoring at GPU intake and exhaust. - Keep PSU intakes away from GPU
exhaust. - Avoid recirculating hot exhaust back into the GPU intakes. -
Plan room ventilation: \~1,500W of GPU heat alone is about 5,118
BTU/hour.

Do not finalize fan count or RPM until shelf dimensions, GPU cooler
types, spacing and ambient room temperature are known.

## 9. BIOS and firmware plan

Do not assume menu names; they vary by BIOS release. Update to a stable
BIOS and consult the exact manual/release notes.

Candidate settings to verify: - CPU slot 1 bifurcation: x4/x4/x4/x4,
only if explicitly available for this adapter. - Above 4G Decoding:
enabled if available/needed for multiple large-BAR PCIe devices. - CSM:
disabled / UEFI boot, if required by OS and adapter. - PCIe link speed:
start Auto; if enumeration or signal issues occur, test Gen4 then
Gen3. - IOMMU: enable if using virtualization/device passthrough. -
EXPO: enable DDR5-6000 only after memory stability testing. - Leave
Resizable BAR at Auto initially; change only for a demonstrated
compatibility issue.

Validation sequence: 1. Boot with host only and confirm baseline. 2.
Test each passive branch with one GPU at a time. 3. Test all passive
branches populated, before adding the switch. 4. Add the active switch
with one downstream GPU. 5. Add downstream GPUs one at a time. 6. Check
UEFI/OS enumeration, negotiated link width and speed. 7. Run sustained
CUDA workloads and monitor errors/temperatures. 8. Reboot repeatedly and
test cold starts. 9. Verify NAS disks, SATA controller and SMART status
after GPU expansion.

Useful Linux checks:

``` bash
lspci -tv
lspci -vv
nvidia-smi -L
nvidia-smi
dmesg -T | grep -Ei 'pcie|aer|nvrm|xid'
```

## 10. Software stack

Suggested Linux host stack: - Ubuntu Server LTS (select a release
supported by the chosen NVIDIA driver/CUDA versions). - NVIDIA
production driver and matching CUDA runtime. - NVIDIA Container
Toolkit. - Docker or Podman. - Ollama or llama.cpp for local
inference. - vLLM where the selected GPU/model combination is
supported. - Ray for distributing independent tasks. -
Prometheus/Grafana or equivalent for monitoring.

Workload model: - Run separate services/processes on each GPU. -
Schedule jobs by available VRAM and capability. - Use model parallelism
only when the software supports the chosen GPUs and the interconnect is
adequate. - Do not assume Ray, CUDA, Docker or the PCIe switch
automatically pool VRAM. - Expect the switched group to share its x4
host uplink.

## 11. Bill of materials --- specification-first, not purchase-approved

  ------------------------------------------------------------------------
  Item                                           Qty Required
                                                     specification /
                                                     status
  --------------------- ---------------------------- ---------------------
  Passive bifurcation                              1 x16 host to 4
  adapter                                            independent x4
                                                     endpoints; verify
                                                     GPU/BIOS
                                                     compatibility

  Active PCIe switch                               1 x4 upstream, at least
  board                                              3 x4 downstream;
                                                     vendor confirmation
                                                     required

  PCIe extension cables                  As required Correct
                                                     connector/pinout,
                                                     Gen4-rated, length
                                                     validated

  GPU mounting/support                             6 Secure individual
                                                     support; prevent sag

  GPU PSUs                                  2 target Combined \~2,400W
                                                     nameplate planning
                                                     target; validate
                                                     actual load and
                                                     distribution

  Host PSU                                         1 Separate host/storage
                                                     sizing

  PSU synchronization                              1 Proper engineered
                                                     controller/solution

  Open ventilated shelf                            1 Mechanical capacity
                                                     for six GPUs, PSUs
                                                     and host

  High-airflow fans                              TBD Select after airflow
                                                     and shelf layout
                                                     design

  Fan controller                                   1 PWM,
                                                     temperature-aware

  Temperature sensors                           2--4 GPU intake/exhaust
                                                     and shelf zones

  PDU / electrical                                 1 Correct
                                                     voltage/current
                                                     rating; electrician
                                                     review

  Cable management                         As needed PCIe, GPU power, AC
                                                     and SATA kept secure
                                                     and separated
  ------------------------------------------------------------------------

No exact retail part is approved until its electrical pinout,
upstream/downstream lanes, firmware and physical compatibility are
verified.

## 12. Open engineering questions / risks

1.  Does the exact motherboard BIOS expose x4/x4/x4/x4 in a way that
    works with this GPU bifurcation adapter, not merely an ASUS Hyper
    M.2 card?
2.  What is the exact model and connector type of the existing passive
    splitter?
3.  Which active switch board supports one x4 upstream and three x4
    downstream GPU endpoints?
4.  Does its firmware enumerate NVIDIA GPUs behind the switch on this
    AMD platform?
5.  Does the selected passive adapter preserve adequate signal integrity
    at the intended cable length and generation?
6.  Can the rack's AC circuit support the host plus GPU PSUs
    continuously?
7.  Are the exact GPU cards physically compatible with the shelf, power
    connectors and cooling?
8.  Is 64GB host RAM sufficient for the intended concurrent workloads?
    128GB may be a useful later upgrade.

## 13. Go/no-go recommendation

**Do not purchase the active switch board or all six risers yet.** First
document the existing two-GPU splitter model, current slot, BIOS
bifurcation setting and GPU link widths. Then obtain a board-level lane
diagram and written compatibility confirmation for the active switch.

The six-GPU passive-active topology is a plausible engineering concept,
but it is not yet a verified plug-and-play configuration. A tested
switch chassis or separate networked GPU worker nodes are the safer
fallback if the exact x4 switch board cannot be sourced and validated.

## 14. Primary references

-   ASUS ProArt B850-CREATOR WIFI NEO specifications:
    https://www.asus.com/us/motherboards-components/motherboards/proart/proart-b850-creator-wifi-neo/techspec/
-   ASUS motherboard manual (bifurcation table and storage sharing):
    https://gzhls.at/blob/ldb/7/6/a/6/e230a3b8addf31a9217ee8e0c8fb11821166.pdf
-   ASUS PCIe bifurcation FAQ: https://www.asus.com/support/FAQ/1037507/
-   Microchip Switchtec product family:
    https://www.microchip.com/en-us/products/high-speed-networking-and-video/pci-express-switches

------------------------------------------------------------------------

**Document intent:** Preserve the proposed architecture and its
assumptions for GitHub discussion, iteration and future validation. This
is not a construction certification or a guarantee of compatibility.
