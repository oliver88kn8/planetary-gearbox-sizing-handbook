# 10-Point 2D/3D CAD Interchangeability Verification

> **Mandatory Engineering Warning — Zero Assumption of Drop-In Replacement:**  
> Nominal frame numbers (e.g., "90 mm" or "090") and identical gear ratios do **not** guarantee mechanical interchangeability across gearbox brands. Always complete a side-by-side **2D PDF dimensional audit** and a **3D STEP assembly interference overlay** covering flange families, output architecture, shaft keyway (`S1/S2`), motor insertion depth (`LR`), and overall axial length (`L`) before finalizing a procurement or retrofit BOM.

## 1. 10-Point 2D PDF / 3D STEP Verification Matrix

| # | Verification Dimension | Typical Mismatch Trap | Mandatory CAD / Tolerance Check | Impact |
|---|---|---|---|---|
| 01 | **Frame Envelope Family** | Confusing round/compact metric frames (`40 / 60 / 90 / 120 mm`) with square servo frames (`42 / 70 / 115 / 142 mm`). | Confirm mounting hole PCD, corner diagonal, and thread size directly on 2D PDF; these two families are **not** bolt-compatible. | CRITICAL |
| 02 | **Output Architecture Mapping** | Substituting a shaftless ISO 9409-1 disc-flange reducer (e.g., `Neugart PLFE`) with a solid-shaft model (`PLE / PLF / PAG`). | Map like-for-like: **`Neugart PLFE → ANDANTEX PLX`** (ISO 9409-1 disc flange). Solid-shaft units require re-engineering the mating hub and bearing arm. | CRITICAL |
| 03 | **Output Shaft Diameter, `LR` & Keyway (`S1/S2`)** | Assuming shaft projection `LR` or keyway presence (`S1` smooth vs. `S2` DIN 6885 keyed) matches across series. | Verify diameter tolerance (`k6/h6`), shoulder undercut, usable clamping length, and key width/height (DIN 6885-1) against existing pulley or coupling. | CRITICAL |
| 04 | **Pilot Boss, PCD & Dowel Datum** | Matching outer diameter while overlooking pilot height, `h7/g6` fit, or ISO 9409-1 indexing dowel pin hole (`Ød_pin`). | Check pilot depth against machine-plate counterbore and verify bolt thread depth plus dowel-pin location for repeatable rotary indexing. | CRITICAL |
| 05 | **Overall Axial Length (`L`)** | Single-stage (`L1`) vs. two-stage (`L2`) housing growth or deeper input adapter plates exceeding enclosure clearance. | Overlay total motor-to-output length `L` in 3D STEP; confirm clearance to guards, cable drag chains, brake leads, and cooling fans. | HIGH |
| 06 | **Motor Input Interface (`S-LB-LA-LR`)** | Mismatched motor shaft bore `S`, pilot register `LB`, bolt circle `LA`, or shaft bottoming out inside collet depth `LR`. | Cross-check official servo motor drawing. Stepped sleeves accommodate smaller shafts; non-standard motors require custom CNC adapter flanges (`MOQ = 1` feasible). | HIGH |
| 07 | **Torque Ratings (`T₂N, T₂B, T₂NOT`)** | Comparing nominal torque at a different ratio (e.g., `i = 5` vs. `i = 10`) or omitting peak acceleration / E-stop ratings. | Confirm exact ratio-specific `T₂N`, cyclic `T₂B`, and emergency-stop `T₂NOT` at the required input speed and duty factor. | VERIFY |
| 08 | **Radial & Axial Load Limits (`F₂r, F₂a`)** | Accepting higher catalog `F₂r` measured at a shorter arm or ignoring helical axial thrust `F_a`. | Normalize both candidates to identical load offset `X` and speed `n₂` (`F_r,eq`) before comparing bearing life. | VERIFY |
| 09 | **Backlash Test Standard (`j_t`)** | Comparing arcmin ratings tested at different torques (`2%` vs. `3%` of `T₂N`) or omitting stage-count increase. | Verify torsional backlash definition (input locked, measured at output) and distinguish 1-stage (`≤ 3–8 arcmin`) from 2-stage (`≤ 5–12 arcmin`). | VERIFY |
| 10 | **Sealing, Orientation & Lead-Time Class** | Overlooking vertical-mount grease drainage, IP65 washdown rating, acoustic limits, or custom adapter machining lead times. | Document mounting attitude, IP class, noise limit [dB(A)], and procurement buffer (standard stocked configurations typically `~60%` availability, `3–5` business days assembly). | VERIFY |

## 2. Output Interface Family Quick Reference

### Round / Compact Metric Frame Family (`40 / 60 / 90 / 120`)

Used extensively in European packaging, woodworking, and pick-and-place equipment:

- **Solid cylindrical shaft** (standard round housing): e.g., `PLE / PLF` class ↔ solid-shaft metric series (check exact `L` and flange pilot).
- **ISO 9409-1 disc flange** (no protruding output shaft): **`Neugart PLFE → ANDANTEX PLX`** (bolt-on pinion/table interface; never swap with solid-shaft `PLE / PLF`).

### Square Servo Flange Family (`42 / 70 / 115 / 142`)

Standard square-housing geometry with higher torsional stiffness and broader bolt-circle footprint for heavy gantry and machine-tool axes:

- High-stiffness helical/spur housings require matching corner bolt pattern and pilot diameter (e.g., `Ø50 / Ø70 / Ø90 / Ø130` ranges vary by OEM).
- Always pull model-specific 2D PDF & 3D STEP files (e.g., `040` vs. `060` series drawings) rather than extrapolating dimensions across frame sizes.

## 3. Pre-Procurement ECR/RFQ Sign-Off Checklist

| Parameter / Gate | Required Value or Tolerance | Verification Source | Disposition |
|---|---|---|---|
| Motor Drawing Code | `S / LB / LA / LR` + shaft keyway status | Official servo motor 2D PDF | `[ ]` Std / `[ ]` Custom (`MOQ 1`) |
| Frame Family & Output | `40/60/90/120` vs `42/70/115/142`; Shaft vs ISO 9409-1 | Incumbent + candidate 2D PDF | `[ ]` Pass / `[ ]` Re-check |
| Axial Envelope (`L`) | Total length `L1` or `L2`, clearance `≥ 5 mm` | 3D STEP assembly overlay | `[ ]` Pass / `[ ]` Interference |
| Dynamic Torque & Ratio | `i`, `T₂,rms ≤ T₂N`, `T₂,max · K_a ≤ T₂B`, `T₂NOT` | Motion profile calculation sheet | `[ ]` Pass / `[ ]` Resize |
| Reflected Inertia Ratio | `λ = J_load / (i² · J_motor)` (`≤ 5` or `≤ 10`) | Servo sizing calculation sheet | `[ ]` Pass / `[ ]` Tune/Resize |
| Bearing Moment & Thrust | `F_r,eq` at true `X`; helical `F_a ≈ 0.355 · F_t` | Cantilever calculation + catalog | `[ ]` Pass / `[ ]` Use PLX flange |
| Thermal & Environment | `T_amb`, `f_T`, seal type (NBR/FKM), IP65, PAO | Site ambient specification | `[ ]` Pass / `[ ]` Derate/Upgrade |
| Backlash & Lead Time | `j_t` [arcmin] @ `% T₂N`; stock/build window | Supplier datasheet & quote | `[ ]` Pass / `[ ]` Action req. |

## 4. Manufacturing & Customization Baseline Notes

When cross-referencing European precision reducers with CNC-adapted equivalents, procurement schedules typically depend on motor-interface standardization rather than gearbox body machining. Standard-frame assemblies matching common servo motor flanges show roughly **60% stock availability** with typical assembly turnaround of **3–5 business days**, whereas non-standard motor shaft bores or bolt circles can be produced as custom CNC input adapter flanges starting at **`MOQ = 1`** once verified motor drawings are supplied. Delivery lead times and tolerances remain project-specific and should always be confirmed at order release.

Continue to [References & Open Tools](references.md).
