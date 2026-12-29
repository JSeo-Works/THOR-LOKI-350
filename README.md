# ✈️ THOR-BWB-350A & LOKI-BWB-350B + BIFROST-X1 — Twin 6th-Gen Stealth Gliders & Modular Catapult Rifle

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](./LICENSE)
[![CAD Release](https://img.shields.io/badge/CAD%20Release-BWB--350%20Rev%207.4%20%7C%20BIFROST--X1%20Rev%202.4-007ec6.svg)](#2-engineering-specifications)
[![Mesh QA](https://img.shields.io/badge/STL%20Audit-73%2F73%20Zero--Defect%20Watertight-2ea44f.svg)](#3-3d-printable-stl-files-4-edition-packs)
[![Sim Range](https://img.shields.io/badge/Simulated%20Range-13.0%20to%2027.3%20m%20%28Calm--Air%20%2B12%C2%B0%29-ff6b00.svg)](#4-aerodynamics--catapult-ballistics-simulated)

> **A 3D-printable twin 6th-generation stealth glider system—`THOR-BWB-350A` (tailless upturned winglets) and `LOKI-BWB-350B` (single dorsal fin + twin ventral dagger strakes)—paired with `BIFROST-X1`, a zero-bolt, 6-DOF self-locking dual-configuration rubber-band catapult rifle engineered entirely in procedural C++17/20 CAD. Verified across `50` unique zero-defect watertight STLs (`73` STL files across 4 print-ready editions, `0` boundary/non-manifold/degenerate/hairpin/self-intersection defects, `0` collisions) covering `JLC3DP SLS/MJF`, `JLC3DP FDM Budget`, `Home FDM ≤180mm`, and `Home Tough SLA ≤180mm`, powered solely by ordinary `#32` yellow stationery rubber bands.**
>
> *The Norse-mythology successor to [Valkyrie FSW-300 (V1)](https://github.com/JSeo-Works/VALKYRIE-FSW-300)—born directly from our real-world PA12 SLS build & flight-test failure, where my 6-year-old son analyzed why a heavy, thin-winged glider wouldn't soar from a child's throw and asked for a tougher, swept-wing follow-up he could launch across the park himself.*
>
> **Status (`v1.0.0` Pre-Flight CAD Release):** All mesh topology, DFM clearances, mass/CG properties, and assembly fits are measured directly from the exported binary STLs; aerodynamic glide and catapult range numbers below are **pre-flight simulation estimates** (3D VLM + 2D calm-air ballistics). Physical JLC3DP SLS (`PA12`) airframe + FDM (`BIFROST-X1`) build and outdoor flight trials will follow in an update.

### 📦 Choose Your Printing Edition (Download via [GitHub Releases](https://github.com/JSeo-Works/THOR-LOKI-350/releases/latest))

All 4 packs preserve the **unified `350 mm` ecosystem** — every airframe launches cleanly off every `BIFROST-X1` edition (`0` collisions across full launch and muzzle-separation sweeps):

| Category | Edition Pack (Release ZIP) | Target Printer / Service | Tolerances & Key Features | Included STLs |
| :--- | :--- | :--- | :--- | :---: |
| **01. Outsource** | **`01a-jlc3dp-sls-mjf-pro.zip`** *(Recommended)* | **JLC3DP SLS (`3201PA-F`)** / **MJF (`PA12-HP`)** | `0.18–0.20 mm` bead-blast-calibrated snug airframe joints (`1P` + `Split-2` w/ centered sandwiched LOKI fin), `0.45 mm` catapult, zero-coin self-balanced (`SM +7.6–8.2%`), **21/21 PASS** | **21 STLs** |
| **01. Outsource** | **`01b-jlc3dp-fdm-catapult-budget.zip`** | **JLC3DP FDM (`PLA-P` / `ABS` / `ASA`)** | **`0.55 mm`** rail/key & **`0.52 mm`** shuttle clearances, `Ø6.60 mm` bore, **`05_06x2_07` Flat Sprue Runner Kit** (`114×72×10.6 mm` ≥ `30×30×10`, `0%` ovh, `P1 ≥ 1.66 mm`) | **6 STLs** |
| **02. Indie DIY** | **`02a-indie-home-fdm-split4.zip`** | **Home FDM (`180` / `220` / `256 mm` beds)** | **4-Piece Split @ `X=160 mm` (Max `178.8 mm ≤ 180 mm`)**, **`0.35 mm`** clearances, dead-flat bed face (`0.1–0.5%` overhangs), **`4×` XY-Fiber Domino Spar Keys** + `3×` dowels + centered LOKI fin + `BIFROST-X1` | **23 STLs** |
| **02. Indie DIY** | **`02b-indie-home-sla-tough-split4.zip`** | **Home 10" Tough SLA (`218×122×220 mm`)** | Same `≤178.8 mm` 4-Piece Split tuned to crisp **`0.22 mm`** SLA clearances (`196.5–201.6 g` solid Tough Resin, **`SM +8.0–8.2%`**, zero coins) + centered LOKI fin + `BIFROST-X1` | **23 STLs** |

> Also included in Releases: **Two Standalone Zero-CDN Offline WebGL2 3D Viewers (`.html`, desktop & smartphone-ready)**, **`game-pbr-glb-pack.zip`** (10 Game-Ready 2K PBR `.glb` liveries incl. Real-World Combat Fighters w/ glowing formation/nav lights + 300 DPI A4 Waterslide Decal Sheet), and **`SHA256SUMS.txt`**.

![THOR-BWB-350A & LOKI-BWB-350B Skunk-Works Hangar Concept Art](./images/thor_loki_hero_art.jpg)

| `THOR-BWB-350A` — 68° Winglet Tailless BWB (Flight Concept) | `LOKI-BWB-350B` — Dorsal Blade + Twin Strakes (Flight Concept) |
| :---: | :---: |
| ![THOR-BWB-350A Air-to-Air Flight Concept](./images/thor_bwb350a_sky_flight.jpg) | ![LOKI-BWB-350B Air-to-Air Flight Concept](./images/loki_bwb350b_sky_flight.jpg) |

---

## 1. From V1 Field Failure to Twin Norse BWB Gliders + BIFROST-X1

When we ordered and flight-tested our first project ([Valkyrie FSW-300](https://github.com/JSeo-Works/VALKYRIE-FSW-300)) in JLC3DP PA12 SLS nylon, real-world manufacturing and outdoor throws delivered **four unmistakable lessons**:
1. **High wing loading (`111.8 g/dm²`, `~220 g` over `1.97 dm²`) killed real gliding**—even a hard adult throw flew closer to a sleek ballistic stone than a glider, and a 6-year-old's `~5.5 m/s` toss pitched straight into the ground.
2. **Thin `1.3–2.0 mm` aerodynamic surfaces fractured**—a `1.4 mm` forward canard snapped during JLC3DP sandblasting (requiring a free reprint), and both V-tails sheared cleanly off at their sharp `90°` blind-socket roots on first landing impact.
3. **FDM-tuned snap clearances (`0.20–0.25 mm/side`) became noticeably loose after PA12 SLS glass-bead blasting** (`~0.05–0.08 mm/surface` skin erosion), forcing us to shim the wing/tail tabs with tape strips (and temporarily tack the canopy with rice-starch paste) before flight trials.
4. **Even a well-trimmed `~165 g` PA12 glider needs `~9.5–12 m/s` launch airspeed** to glide cleanly—achievable with a hard adult throw, but out of reach for a 6-year-old's hand throw.

### What Changed: V1 Valkyrie → V2 THOR/LOKI + BIFROST-X1

| Engineering Dimension | V1 Valkyrie FSW-300 (Field-Tested PA12) | V2 THOR-BWB-350A / LOKI-BWB-350B + BIFROST-X1 (Rev 7.4 / 2.4) |
| :--- | :--- | :--- |
| **Wing Area & Wing Loading** | `1.97 dm²` · `111.8 g/dm²` (`~220 g` w/ coins) | **`3.64 dm²`** · **`44.0–47.2 g/dm²`** (**`2.5×` lower**, `160.0–171.9 g` PA12) |
| **CG Balancing** | Required 2–3 coins in nose pocket | **Zero-coin self-balanced as-printed (`SM +7.9% to +8.6%`)** + empty trim bay |
| **Wing & Tail Structural Toughness** | Thin `1.3–2.0 mm` tails in `90°` blind sockets | **Monotonic thick BWB wings (`5.85 → 4.85 → 3.45 → 2.15 mm`)**, thick `4.10 → 2.55 mm` winglets (THOR) or closed-end sandwiched 60° dovetail dorsal fin (LOKI) |
| **PA12 SLS Joint Fit** | `0.20–0.25 mm` FDM gap → loose after bead-blast (needed tape shims) | **Bead-blast-calibrated `0.18–0.20 mm` snug airframe joints** (zero tape) + separate **`0.42–0.55 mm`** low-friction catapult tracks |
| **6-Year-Old Launch Speed** | Hand toss only (`~5.5 m/s` → nose-dive) | **`BIFROST-X1` rubber-band launcher** (`9.3–11.7 m/s` simulated exit speed on `#32` bands) |
| **Manufacturing Coverage** | 10-part FDM modular + 1-piece SLS | **4 purpose-built editions (`50` unique / `73` STLs)**: JLC3DP SLS/MJF, JLC3DP FDM Runner Kit, Home FDM `≤180 mm` Split-4, Home 10" Tough SLA Split-4 |

**System Highlights:**
- **Twin Flight-Ready Airframes (1-Piece, Split-2 & Indie Split-4):**
  - **`THOR-BWB-350A` (Recommended — Tailless Winglets):** `68°` curved thick winglets (`4.10 → 2.55 mm`), flat-bottom PW51 S-reflex airfoil (`0.000 mm` underside hollow, `4.74°` washout), simulated trimmed `L/D = 8.19`, and `2.0×` higher spiral stability margin.
  - **`LOKI-BWB-350B` (Dorsal Fin + Twin Ventral Strakes):** Flat clipped diamond wingtips, `37 mm` swept dorsal blade (`2.80 mm` root—built in Split-2/4 as a centered `Y = 0.00 mm` closed-end sandwiched 60° dovetail fin `05_loki_vertical_fin.stl` for `CG_Y = -0.0006 mm` symmetry and 6-DOF hard-lock), and twin concealed `5.5 mm` under-nacelle ventral strakes (simulated `L/D = 7.65`).
  - Both share straight flow-through `5.98 × 11.00 × 194 mm` under-chine air ducts, straight streamlined caret intake lips (`≥1.24 mm` wall, smooth C2 nose belly), 2D thrust-vectoring twin nozzles (`≥1.30 mm` cheeks, `0 / 163k` walls `< 0.80 mm`), and a tool-free `0°` vertical drop-in 4-arm Twin-H snap canopy (`~8–9 N` snap pull-out force, `~180 G` vs. `4.67 g` canopy mass).
- **`BIFROST-X1` Rev 2.4 Dual-Config Catapult Rifle (Zero Bolts, Zero Metal Springs):**
  - Launches **both `THOR-BWB-350A` and `LOKI-BWB-350B`** (1-Piece, Split-2, and Split-4) on one universal cradle (`0` collisions across full launch and muzzle-separation sweeps).
  - **5-Second 2-Seg ↔ 3-Seg Barrel Swap:** Swap only the front nose module (`08` Carbine Cap ↔ `01` Front Rail) to switch between a compact **`362 mm` 2-Seg Carbine** (`200 mm` zero-knot stroke) and a **`484 mm` 3-Seg Full Carrier Rifle** (`220 mm` starter notch / `310 mm` full stroke).
  - **6-DOF Self-Locking Hardware:** 4-sided closed lock-key through-windows (`3.20 mm` solid rail floor) + pinch-release split-prong snap clips on `06`, split-tip elastic snap-collet on the `07` trigger pivot axle, and an integral rear axial snap-detent on Split-2's `03` belly H-clamp joiner.
  - **Dual Impact-Protection System:** Front bumper cushion wrap pockets (`01` 14 mm / `08` 11 mm anvils for `#32` loops) **plus** `03` rear arrestor brake hooks for slack-to-taut braking rubber bands—reducing shuttle muzzle stop shock by over `10×` and protecting against accidental dry-fires.

![THOR-BWB-350A 6-View Concept Blueprint](./images/thor_bwb350a_blueprint.jpg)

![LOKI-BWB-350B 6-View Concept Blueprint](./images/loki_bwb350b_blueprint.jpg)

![BIFROST-X1 Rev 2.4 Concept Launch-System Blueprint](./images/bifrost_x1_blueprint.jpg)

---

## 2. Engineering Specifications

### A. `THOR-BWB-350A` & `LOKI-BWB-350B` Airframes (`Rev 7.4` — Measured Directly from Binary STLs)

| Metric | `THOR-BWB-350A` (`68°` Winglets — Recommended) | `LOKI-BWB-350B` (Dorsal Fin + Twin Strakes) |
| :--- | :---: | :---: |
| **1-Piece BBox (`L × W × H`)** | `312.0 × 349.5 × 39.6 mm` | `300.9 × 351.9 × 53.4 mm` |
| **Split-2 Largest Half BBox** | `311.9 × 178.1 × 39.6 mm` | `300.8 × 179.2 × 23.0 mm` *(Separate `05` Fin: `108.6 × 5.4 × 37.2 mm`)* |
| **Planform Wing Area (`S_ref`)** | `3.636 dm²` | `3.641 dm²` |
| **RTF PA12 Mass (0 Coins — 1P / Split-2)** | `160.01 g` / `167.54 g` | `164.69 g` / `171.92 g` |
| **Wing Loading (`W/S` — 1P / Split-2)** | `44.0` / `46.1 g/dm²` (`2.5×` lower than V1) | `45.2` / `47.2 g/dm²` |
| **As-Printed `CG_X` / Static Margin** | `164.98 mm` (`+8.2%` 1P) / `164.44 mm` (`+8.6%` S2) | `165.33 mm` (`+7.9%` 1P) / `164.69 mm` (`+8.4%` S2) |
| **Airfoil & Solid Wing Thickness** | Flat-Bottom PW51 (`B=0.0165`) · `5.85 → 4.85 → 3.45 → 2.15 mm` | Same |
| **Flow-Through Air Ducts** | `2× 5.98 × 11.00 × 194 mm` straight daylight tunnels | Same |
| **Simulated Trimmed `L/D` / `V_trim`** | `8.19 : 1` / `10.6 m/s` *(3D VLM pre-flight estimate)* | `7.65 : 1` / `10.6 m/s` *(3D VLM pre-flight estimate)* |
| **Mesh Integrity (13/13 SLS STLs)** | `sh=1 · b=0 · nm=0 · o=0 · deg=0 · fold=0 · SI=0 · 0 walls <0.8mm` | Same |

### B. `BIFROST-X1` Dual-Config Catapult Rifle (`Rev 2.4` — Measured Directly from Binary STLs)

| Metric | 2-Seg Compact Carbine (`08+02+03`) | 3-Seg Full Carrier Rifle (`01+02+03`) |
| :--- | :---: | :---: |
| **Assembled BBox (`L × W × H`)** | `362.0 × 117.0 × 123.0 mm` | `484.0 × 117.0 × 123.0 mm` |
| **Largest Single Part Dimension** | `179.6 mm` (`≥220 mm` bed recommended; `180 mm` requires skirt/brim OFF) | `179.6 mm` (`≥220 mm` bed recommended; `180 mm` requires skirt/brim OFF) |
| **Total Mass (PA12 SLS / FDM PETG 25%)** | `594.6 g` / `~418.7 g` | `732.9 g` / `~516.1 g` |
| **Launch Stroke / Anchor** | `200 mm` (Anchor C flanged T-bollard — zero-knot `#32`) | `220 mm` (Notch 1, Anchor B) / `310 mm` (Notch 2, Anchor A) |
| **Trigger Mechanism (Est. Pull Force)** | `16°` self-locking dropping sear (`~1.06 kgf` PA12 / `~1.77 kgf` FDM @ `8× #32`; `Lk=0` `ㄷ`-keyhole return hook) | Same (`~1.14 kgf` PA12 / `~1.92 kgf` FDM @ full `12× 2-ch #32`) |
| **Universal PA12 + Home-FDM Clearances** | `0.45 mm` joints/pins · `0.42 mm` shuttle T-track | Same *(Pack `01b` JLC3DP FDM widens to `0.55 / 0.52 mm`)* |
| **6-DOF Self-Locking Joints** | 4-sided closed key windows (`3.20 mm` floor) + `06` snap-clips + `07` snap-collet | Same |
| **Shock Protection** | `08` 11 mm anvil `#32` cushion (Lark's Head hitch) + `03` rear arrestor T-bollards | `01` 14 mm anvil `#32` cushion (Lark's Head hitch) + `03` rear arrestor T-bollards |
| **Mesh Integrity (8/8 STLs)** | `sh=1 · b=0 · nm=0 · o=0 · deg=0 · fold=0 · SI=0` | Same |

![THOR-BWB-350A 6-View STL CAD QA](./images/thor_bwb350a_6view_qa.png)

![LOKI-BWB-350B 6-View STL CAD QA](./images/loki_bwb350b_6view_qa.png)

![BWB-350 Close-Up 4-View QA](./images/bwb350_closeup_4views_qa.png)

![BWB-350 Intakes, Ducts & 2D Nozzles QA](./images/bwb350_intake_nozzle_duct_qa.png)

---

## 3. 3D-Printable STL Files (4-Edition Packs)

> Download the packaged archives from [**GitHub Releases (`v1.0.0`)**](https://github.com/JSeo-Works/THOR-LOKI-350/releases/latest) — full cryptographic checksums are included in `SHA256SUMS.txt`.

### A. `01a` JLC3DP SLS / MJF Pro Pack (`01a-jlc3dp-sls-mjf-pro.zip` — 21 STLs)

| Folder | Build Option | Files Included | Largest BBox (mm) | RTF PA12 Mass |
| :--- | :--- | :--- | :---: | :---: |
| `airframe/thor_bwb350a_onepiece/` | **THOR-BWB-350A 1-Piece** *(Recommended)* | `thor_bwb350a_airframe_onepiece.stl`, `thor_bwb350a_canopy_white.stl` | `312.0 × 349.5 × 39.6` | `160.01 g` |
| `airframe/thor_bwb350a_split2/` | **THOR-BWB-350A 2-Piece Split** *(Compact box)* | `01_thor_left_half`, `02_thor_right_half`, `03_thor_belly_joiner`, `04_thor_canopy_white` | `311.9 × 178.1 × 39.6` | `167.54 g` |
| `airframe/loki_bwb350b_onepiece/` | **LOKI-BWB-350B 1-Piece** (Dorsal + Strakes) | `loki_bwb350b_airframe_onepiece.stl`, `loki_bwb350b_canopy_white.stl` | `300.9 × 351.9 × 53.4` | `164.69 g` |
| `airframe/loki_bwb350b_split2/` | **LOKI-BWB-350B 2-Piece Split** *(Sandwiched Centered Fin)* | `01_loki_left_half`, `02_loki_right_half`, `03_loki_belly_joiner`, `04_loki_canopy_white`, `05_loki_vertical_fin` | `300.8 × 179.2 × 23.0` | `171.92 g` |
| `catapult/` | **`BIFROST-X1` Rev 2.4** (Print `06` ×2) | `01_bifrost_front_rail` .. `08_bifrost_carbine_muzzle_cap` (`0.45 mm` joints, `0.42 mm` shuttle) | `179.6 × 117.0 × 109.5` | `732.9 g` (3-Seg) |

### B. `01b` JLC3DP FDM Budget Catapult Pack (`01b-jlc3dp-fdm-catapult-budget.zip` — 6 STLs)

Specifically engineered to pass **100% of JLC3DP FDM (`PLA-P` / `ABS` / `ASA`) DFM checks** (`≥ 30 × 30 × 10 mm` min box, `≤ 250 × 250 × 300 mm` PLA-P envelope, `≥ 0.50 mm` moving clearances, `≥ 1.65 mm` min wall):

| File | Qty | Description | Exact BBox (mm) | Min Wall (`P1`) | JLC3DP FDM DFM |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `01_bifrost_fdm_front_rail.stl` | ×1 | 3-Seg front barrel (`0.55 mm` dovetail/key clearances, `14 mm` anvil) | `176.0 × 85.0 × 40.1` | `2.40 mm` | **PASS** (`PLA-P`/`ABS`) |
| `02_bifrost_fdm_mid_rail.stl` | ×1 | Mid barrel, kid foregrip (`0.55 mm` key windows, `0.52 mm` T-track) | `179.5 × 69.2 × 70.6` | `2.40 mm` | **PASS** (`PLA-P`/`ABS`) |
| `03_bifrost_fdm_rear_receiver.stl` | ×1 | Rear receiver (`Ø6.60 mm` FDM trigger bore, `Lk=0` `ㄷ`-hook, rear brake hooks) | `179.4 × 117.0 × 109.6` | `2.40 mm` | **PASS** (`PLA-P`/`ABS`) |
| `04_bifrost_fdm_carrier_shuttle.stl` | ×1 | Captive T-track shuttle (`0.52 mm` running clearance) | `113.3 × 115.0 × 42.0` | `4.00 mm` | **PASS** (`PLA-P`/`ABS`) |
| `08_bifrost_fdm_carbine_muzzle_cap.stl` | ×1 | 2-Seg carbine nose (`0.55 mm` fit, Anchor C, `11 mm` anvil) | `54.0 × 94.0 × 33.3` | `2.40 mm` | **PASS** (`PLA-P`/`ABS`) |
| `05_06x2_07_bifrost_fdm_hardware_kit.stl` | ×1 | **Flat Gunpla-style Sprue Runner Kit**: `05` Trigger + `06` Lock Keys (`×2`) + `07` Reinforced Snap-Collet Axle (`0.0%` overhangs, flush-cut gates) | `114.0 × 72.0 × 10.6` | `1.66 mm` | **PASS** (`≥30×30×10`) |

![BIFROST-X1 JLC3DP FDM Budget Hardware Runner Kit QA](./images/bifrost_x1_jlc_fdm_runner_qa.png)

### C. `02a` & `02b` Indie DIY 4-Piece Split Packs (`≤ 178.8 mm` — Fits `180`/`220`/`256 mm` FDM & `10"` Tough SLA)

Both `THOR-BWB-350A` and `LOKI-BWB-350B` are sliced on a **dead-flat `X = 160.0 mm` plane** (`+5 mm` aft of the belly H-clamp) so **all 4 airframe quarters stand flat on the build plate (`386–388 mm²` bed contact, `0.1–0.5%` overhangs, straight vertical zero-support air ducts)**, locked together by **4 recessed heavy Domino Spar Keys** (`2×` Inner Spine + `2×` Outer Nacelle printed flat with `45°` lead-in tip chamfers for continuous XY fiber bending strength) + **3 centerline dowels** (`X=32, 105, 168 mm`) + H-clamp + snap canopy (**`LOKI` also includes a centered `Y = 0.00 mm` closed-end sandwiched 60° dovetail vertical dorsal fin `08_loki_vertical_fin.stl` captured laterally between `03_aft_left` and `04_aft_right` for zero air gap, solid unbroken tail bulkheads, and true 6-DOF hard-lock**):

| Pack | Airframe Parts (`7` THOR + `8` LOKI = `15` STLs) | Largest Part (`THOR` / `LOKI`) | Clearances (Seam / Domino / Dowel) | Shared Catapult |
| :--- | :--- | :---: | :---: | :---: |
| **`02a-indie-home-fdm-split4.zip`** | `01/02` Fwd L/R, `03/04` Aft L/R, `05` H-Clamp, `06` Canopy, `07` Flat Domino Runner Tree (+ `08` LOKI Sandwiched Vertical Fin) | **`177.6` / `178.8 mm`** (`≤180 mm`) | **`0.30 / 0.35 / 0.37 mm`** | `BIFROST-X1` 8 STLs |
| **`02b-indie-home-sla-tough-split4.zip`** | Same `7` THOR + `8` LOKI STLs tuned for crisp Tough/ABS-like Resin (`196.5–201.6 g`, **`SM +8.0–8.2%`**, 0 coins) | **`177.7` / `178.8 mm`** (`≤180 mm`) | **`0.20 / 0.22 / 0.24 mm`** | `BIFROST-X1` 8 STLs |

![THOR & LOKI Indie DIY 4-Piece Split Visual QA Proof](./images/bwb350_indie_split4_qa.png)

![BIFROST-X1 6-View Studio PBR QA](./images/bifrost_x1_6view_qa.png)

![BIFROST-X1 Mechanism & Cutaway QA](./images/bifrost_x1_mechanism_qa.png)

---

## 4. Aerodynamics & Catapult Ballistics (Simulated)

Using ordinary `#32` yellow stationery rubber bands (`~76 mm` flat loop length), our pre-flight 3D VLM + 2D calm-air trajectory simulation predicts the following performance for `THOR-BWB-350A` and `LOKI-BWB-350B` (PA12 SLS `161–166 g` baseline, **`+12°` climb launch** from `h = 0.90 m` child launch height) vs. a simulated child's `0°` hand throw (`2.7 m` baseline):

| Launch Mode | Band Setup (`#32` Yellow Bands) | Stroke / Anchor | Sim. Exit Speed (KE) | Peak G | Cock Pull | Est. Trigger Pull (PA12 / FDM) | Calm-Air Sim. Range @ `+12°` (`THOR` / `LOKI`) | Level `0°` (`THOR`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2-Seg Gentle Park (Zero-Knot)** | `6× #32` single (`3/side`) | `200 mm` / **C** | `8.0 m/s` (`5.2 J`) | `27 G` | `8.7 kgf` | `0.86` / `1.43 kgf` | **`8.4 m` / `8.3 m`** | `5.1 m` |
| **2-Seg Carbine (Zero-Knot)** | `8× #32` single (`4/side`) | `200 mm` / **C** | `9.3 m/s` (`6.9 J`) | `36.5 G` | `11.6 kgf` | `1.06` / `1.77 kgf` | **`13.0 m` / `12.8 m`** (`4.8×` kid toss) | `7.0 m` |
| **3-Seg Starter (Notch 1)** | `8× #32` single (`4/side`) | `220 mm` / **B** | `9.4 m/s` (`7.1 J`) | `36.5 G` | `11.6 kgf` | `1.06` / `1.77 kgf` | **`13.4 m` / `13.2 m`** (`5.0×` kid toss) | `7.1 m` |
| **3-Seg Full Power (Notch 2)** | `12×` 2-chained `#32` (`6 ch/side`) | `310 mm` / **A** | `11.7 m/s` (`11.1 J`) | `39.2 G` | `12.8 kgf` | `1.14` / `1.92 kgf` | **`27.3 m` / `26.6 m`** (`10.1×` kid toss) | `28.1 m` |

> **Honest Pre-Flight Caveat:** Range figures above are **calm-air, zero-gust simulation predictions** (note that the `0°` full-power case rides low ground-effect glide in ideal still air). Real outdoor park flights with wind gusts, rubber-band elasticity variance, and FDM surface friction will typically land around **65–80%** of ideal calm-air predictions. On FDM launchers (higher sear friction `μ ≈ 0.30` vs. PA12 `μ ≈ 0.20`), start younger children with `6× #32` (`~1.4 kgf` pull) and lightly sand/wax the `05` trigger sear face before moving up to `8×` or `12×` bands.
>
> **Indie DIY Edition Sim. Range Reference (`@ +12°`, `THOR`):** Standard Home FDM (`161 g`, `SM +9.0%`) tracks closely to PA12 SLS (`~13 m` 2-Seg / `~27 m` 3-Seg); Lightweight Home FDM (`135 g`, `SM +9.3%`) reaches **`~16.9 m`** (2-Seg) / **`~31.1 m`** (3-Seg); heavier solid Home Tough SLA (`196.5 g`, `SM +8.2%`) flies **`~9 m`** (2-Seg) / **`~19 m`** (3-Seg).

![THOR & LOKI Flight Simulation Report](./images/bwb350_final_stl_aero_report.png)

![BIFROST-X1 Catapult Ballistics Report](./images/bifrost_x1_ballistics_report.png)

---

## 5. Interactive Offline 3D Viewers (Zero-CDN · Desktop & Smartphone)

Download either standalone `.html` file from [**GitHub Releases**](https://github.com/JSeo-Works/THOR-LOKI-350/releases/latest) and open it directly in any modern desktop or mobile browser—zero internet connection or external CDNs required (includes responsive smartphone layout with swipeable controls, collapsible HUD, split-screen Inspector, and portrait FOV auto-framing):

1. **`thor-loki-350-v1.0-airframe-3d-viewer.html`** (`7.82 MB`, `24` embedded STLs, `1,022,404` tris):
   - Toggle `THOR-BWB-350A` / `LOKI-BWB-350B` across **`2-Piece (SLS/MJF)`**, **`4-Piece (Indie ≤180mm)`**, and **`1-Piece Monocoque`**
   - Live multi-stage kinematic assembly including the **`X=160 mm` 4-Quarter Split + 4× Amber Domino Spar Keys + LOKI Closed-End Sandwiched Vertical Fin** explosion + 3-axis GLSL laser cross-section slicer
2. **`thor-loki-350-v1.0-catapult-3d-viewer.html`** (`2.84 MB`, `12` embedded STLs, `369,280` tris):
   - Toggle between **`SLS / Home-FDM (8 STLs · 0.45mm)`** (live 3-stage launch kinematics, yellow drive bands, orange cushion wraps, emerald rear brake tether, 5-second `2↔3`-seg swap guide) and **`JLC3DP FDM Runner Kit (6 STLs · 0.55mm)`** (dedicated 3D inspection of `05_06x2_07_bifrost_fdm_hardware_kit.stl` and full JLC3DP FDM DFM table)

### Game-Ready 2K PBR `.glb` Models (10 Liveries: 4 Custom + 1 Real Combat Fighter Each) & 1:1 Waterslide Decals
Download **`thor-loki-350-v1.0-game-pbr-glb-pack.zip`** from [**GitHub Releases**](https://github.com/JSeo-Works/THOR-LOKI-350/releases/latest) for **10 self-contained glTF 2.0 (`.glb`) game assets** (5 liveries per aircraft: 4 custom themes + 1 **Real-World Combat Fighter** edition with true `1K` PBR `emissiveTexture` glowing **Formation Slime Lights**, **Port Red / Starboard Green Nav Lights**, **White Anti-Collision Strobes**, **UARRSI Aerial Refueling Slipway**, **Chaff/Flare Dispensers**, **Radome Lightning Diverters**, and **Low-Vis Military Stencils** — drag-and-drop into **Unity, Unreal Engine 5, Godot 4, Blender, Three.js**, `0.350 m` glider scale or `40×` for `14 m` full-scale fighter) **plus a true 1:1 `300 DPI` A4 printable waterslide decal sheet** (including 1:1 Formation Slime Light & UARRSI decals):

![THOR-05 & LOKI-05 Real-World Combat Fighter Liveries (Have Glass V + Emissive Formation & Nav Lights)](./images/thor_loki_real_fighter_livery_showcase.png)

![THOR-BWB-350A 4 Custom 2K PBR Game Liveries](./images/thor_4liveries_showcase.png)

![LOKI-BWB-350B 4 Custom 2K PBR Game Liveries](./images/loki_4liveries_showcase.png)

---

## 6. Printing, Assembly & Safety Guide

### Printing Recommendations by Edition
- **Pack `01a` — JLC3DP SLS (`3201PA-F`) / MJF (`PA12-HP`) Pro:**
  - Zero-support isotropic nylon strength, self-balanced out of the box (`CG_X = 165.4 / 165.8 mm`, `SM = +7.8% / +7.6%`), and clean `5.98 × 11.00 × 194 mm` internal ducts. *(Do **not** accidentally select SLA resin for `01a` airframes—nylon `3201PA-F` / `PA12` is **SLS or MJF**; standard SLA resin is ~17% heavier and brittle on landing.)* After delivery, gently push a `5 mm` dowel through both airframe ducts and brush out the catapult T-track / dovetail slots to clear residual sintered powder before test-sliding `04`. Airframe snap-fit & dovetail clearances are calibrated to a snug **`0.18–0.20 mm/side`**—accounting for JLC3DP glass-bead blasting erosion (`~0.05–0.08 mm/surface`) learned from V1 Valkyrie—so the removable Twin-H canopy, H-clamp, and sandwiched LOKI fin lock crisply with **zero rattle and zero tape**, while `BIFROST-X1` keeps **`0.42–0.45 mm`** low-friction running clearance for `9.3–11.7 m/s` shuttle travel.
- **Pack `01b` — JLC3DP FDM Budget Catapult (`PLA-P` / `ABS` / `ASA`):**
  - Upload all 6 STLs (`01, 02, 03, 04, 08`, and `05_06x2_07_bifrost_fdm_hardware_kit.stl`) directly to JLC3DP FDM (`4` perimeters / `25–30%` infill). **Important for `04` Shuttle on FDM:** request/orient **`04` standing on its flat rear face (`X = 293.3 mm`)** (only `3.5%` overhangs, `1,198 mm²` bed contact) so the `10.7 × 6.0 mm` vertical band-hook stems and crossbar run on **100% continuous in-plane fibers** instead of Z-interlayer tension. After delivery, flush-cut `05`, `06×2`, and `07` from the flat bottom gates—none of the snip points touch any sliding or latching face. Clear any breakaway support material from the open T-track channel and 4-sided lock-key through-windows, and lightly sand the `05` sear & `04` T-rails with 220-grit for the smoothest trigger pull.
- **Pack `02a` — Indie Home FDM (`180×180`, `220×220`, `256×256 mm` PLA / PETG, `0.4 mm` nozzle, `0.20 mm` layers):**
  - **Stand `01/02` (nose up) and `03/04` (tail up) DEAD-FLAT on their `X = 160.0 mm` cut face** with an **`8–10 mm` brim** and **`0.15–0.20 mm` elephant's-foot compensation** → **`0.1–0.5%` overhangs**, zero internal duct supports, and clean `3.2–4.4 mm` auto-bridged Domino pocket ceilings (enable optional build-plate-only tree support on the 3 tiny centerline pins only if your part-cooling fan is weak). Print `05_belly_joiner` and `07_domino_spar_keys` flat on `+Z` (`0%` overhangs, continuous XY fibers).
  - **Verified Zero-Coin Split-4 CG Slicer Recipes (No Modifier Box Needed):**
    - **Standard Tough *(Recommended)*:** Slice **`01` & `02` (Fwd) at `3` walls / `70%` Gyroid** and **`03` & `04` (Aft) at `3` walls / `15%` Gyroid** → `THOR 161.3 g (CG 163.8 mm, SM +9.0%)` / `LOKI 162.3 g (CG 163.7 mm, SM +9.1%)` — right in the `6.5–10.5%` sweet spot with SLS-grade trim speed (`~10.5 m/s`).
    - **Lightweight Max-Glide:** Slice **`01` & `02` (Fwd) at `3` walls / `50%` Gyroid** and **`03` & `04` (Aft) at `2` walls / `15%` Gyroid** → `THOR 134.6 g (CG 163.5 mm, SM +9.3%)` / `LOKI 135.7 g (CG 163.7 mm, SM +9.1%)` (sim. `~16.9 m` 2-Seg / `~31.1 m` 3-Seg).
    - **⚠️ WARNING — Do NOT Use Uniform Infill Across All 4 Quarters:** Printing all four quarters at equal `15–25%` infill shifts CG rearward to `~176–179 mm` (`SM ≈ -1.8% to +0.1%`, tail-heavy / pitch-unstable). Always keep `01/02` denser than `03/04` as above. *(If printing Split-2 on a tall `Z ≥ 312 mm` FDM printer, use a Nose `X = 0..90 mm` `100%` modifier box + `3w/20%` aft → `151–156 g`, `SM +7.1–8.1%`.)*
- **Pack `02b` — Indie Home 10" Tough SLA (`218×122×220 mm`, ABS-like / Tough Resin `~1.18 g/cm³`):**
  - Stand `01`–`04` upright on `X = 160.0 mm` (or tilted `5–10°` with light supports on the flat seam), flush the blind Domino pockets and dowel sockets thoroughly with IPA before UV post-curing, solid print (no hollowing needed) → `THOR 196.5 g (CG 165.0 mm, SM +8.2%)`, `LOKI 201.6 g (CG 165.2 mm, SM +8.0%)`, zero coins. If printing directly on the build plate, enable first-layer burn-in/elephant's-foot compensation (or lightly deburr the Domino pocket mouths with a craft knife before dry-fit) so the crisp `0.22 mm` clearance stays unobstructed. Do **not** use brittle standard resin for outdoor launches.
- **Home FDM / SLA `BIFROST-X1` Catapult Printing Orientation (`02a` / `02b`):**
  - **`01, 02, 03, 08` Rail Segments:** Either stand **`01/02/08` on their flat front end (`-X`, `3.1–6.3%` overhangs)** and **`03` on its flat rear face (`+X`, `2,924 mm²` bed, only `5.1%` overhangs — keeps `03`'s `2.6 mm` `ㄷ`-keyhole 100% support-free)** with an `8 mm` brim, OR print **upside-down on the flat top rail (`+Z`, `900–1,077 mm²` bed)** (`4` perimeters / `25–30%` Gyroid) with build-plate-only tree supports for the T-track, 4-sided lock-key windows, and `Ø6.40 mm` bore (never stand `03` upright on its pistol grip base). **Bed-size note:** `02` (`179.55 mm`) and `03` (`179.6 mm`) leave only `0.4 mm` margin on a `180×180 mm` bed—disable skirt/brim/purge lines on `180 mm` beds (`≥220×220 mm` bed recommended).
  - **`04` Carrier Shuttle (CRITICAL for FDM Strength):** Stand on its **flat rear face (`X = 293.3 mm`)** (`1,198 mm²` bed contact, only `3.5%` overhangs, `4` perimeters / `30%` infill). This aligns both the `10.7 × 6.0 mm` band-hook stems and crossbar with continuous in-plane XY fibers instead of weak Z-interlayers.
  - **`05` Trigger, `06` Lock Keys (`×2`), `07` Trigger Axle:** Print **flat on their side (`Y`-flat)** at `100%` infill (`4+` perimeters) so trigger leverage, lock-key prongs, and the split-tip snap-collet flex along continuous XY fibers.
- **Split-2 / Split-4 Airframe Bonding Rule:** For **LOKI Split-2 / Split-4**, seat the centered vertical fin (`05` / `08`) laterally into the closed-end 60° dovetail pocket of the Left half (`01` / `03`) **before** closing the Right half (`02` / `04`) around it (true 6-DOF mechanical sandwich lock, zero sliding friction). Dry-fit all quarters, Domino Spar Keys, dowels, and H-clamp first; once aligned, **bond the `X = 160 mm` Domino pockets, `Y = 0` centerline seam, and LOKI fin tang with medium CA or 5-minute epoxy before outdoor catapult launches** (leave the Twin-H snap canopy unglued for tool-free trim bay access).

### Verified 7-Step `BIFROST-X1` Hand-Assembly Order (Zero Bolts, Zero Glue)
1. **Drop `05` Trigger Sear straight down from the TOP** through `03`'s `9.6 mm` top rail slot *(it cannot enter sideways through the closed trigger guard)*.
2. **Push `07` Trigger Axle** from the left (`-Y`) through `03 + 05` until its split-tip snap-collet **clicks** behind the right cheek (`Y = +20 mm`).
3. **Install Trigger Return Band (IMPORTANT — Must Be DOUBLED `2×`):** Fold **one `#32` yellow rubber band in half (2-wrap / doubled loop)** *(a single unwrapped `#32` loop is `42 mm` too long and will be slack)*, loop it around `05`'s rear saddle, and slip one strand at a time through `03`'s top `ㄷ`-keyhole slot into the captive pocket (`1.45× → 1.56×` crisp trigger return).
4. **Join `02` Mid Rail → `03` Rear Receiver** via the rear lap-dovetail and push **`06` Lock Key #1** from `-Y → +Y` until its split prongs **click** behind the cheek.
5. **Slide `04` Carrier Shuttle in from the FRONT** of `02 + 03` (before attaching `01` or `08`) straight down the captive T-track until it latches onto `05`.
6. **Attach `01` Front Rail (3-Seg) or `08` Carbine Cap (2-Seg)** onto the front of `02` and lock with **`06` Lock Key #2**.
7. **Rig Cushions & Bands:** Wrap the front bumper cushion first (below), then hook drive bands (`6×`, `8×`, or `12× #32` max — do not overload `>14` bands) and optional rear brake tether.

### Dual Impact-Protection, Safety & Storage Rules (CRITICAL — Read Before First Launch)
1. **Front Bumper Cushion (Mandatory):** Attach **3–4 doubled `#32` yellow rubber bands** via **Lark's Head hitch** (uncut) or insert a `6–8 mm` rubber eraser/silicone pad into the recessed `01` (`14 mm`) and `08` (`11 mm`) front anvils. This reduces shuttle muzzle impact force by `13×` (`~1,480 kgf → ~69–111 kgf`). Inspect exact wrap routing in the Catapult 3D Viewer via **`Bumper Cushion Wrap — 01/08 Anvil (Y=0)`**.
2. **Rear Arrestor Brake Tether (Recommended):** Hook **1–2 chains per side** of slack `#32` rubber bands (`2-chained` for 2-Seg Carbine / `3-chained` for 3-Seg Rifle) between the `03` rear arrestor T-bollards and `04` shuttle T-bollards. They remain completely slack (`0` drag) during initial acceleration, then stretch taut over the final `69–104 mm` to smoothly brake the shuttle (`~8–20 kgf` gentle stop) and protect against accidental dry-fires.
3. **Mandatory Personal Safety (`11.1 J` Full-Power Muzzle Energy):**
   - **Wear ANSI Z87.1 Eye Protection** whenever cocking, loading, or launching (full-power 3-Seg launch delivers up to `11.1 J` kinetic energy, and rubber bands can snap).
   - **Adult-Only Cocking & No Manual Safety:** Cocking requires `8.7–12.8 kgf` and `BIFROST-X1` has **no manual trigger safety**—an adult must cock the shuttle, load the glider **only immediately before firing**, and never walk or transport the launcher while cocked.
   - **Never Dry-Fire & Fly Over Soft Grass/Sand:** Always load a glider before firing (an empty shuttle carries `3.6×` higher impact energy), never point at people, pets, or windows, and launch over open grass or sand (`135–202 g` survives grass/sand landings, not concrete).
4. **Storage & Heat Care (Prevent PLA Creep / Band Fatigue):**
   - **Unhook ALL drive and brake rubber bands before storage**—even uncocked, 2-Seg drive bands sit under `λ = 1.34×` pre-tension and will slowly creep PLA rails/hooks over time.
   - **Do not leave PLA / PLA-P prints in hot cars or direct summer sun** (`HDT ≈ 53–65 °C`; use `PA12 SLS/MJF`, `PETG`, `ABS`, or `ASA` for hot-weather outdoor kits).

![BWB-350 Mechanical Assembly & Tolerance Proof](./images/bwb350_assembly_tolerance_qa.png)

---

## 7. License & Attribution

Released as timestamped prior art under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International ([CC BY-NC-SA 4.0](./LICENSE))** (Copyright © 2026 **JSeo-Works**).
- ✅ Free to download, 3D-print for personal use, and share non-commercial remixes with attribution to **JSeo-Works**.
- ❌ Commercial production, kit sales, or paid redistribution is prohibited.
