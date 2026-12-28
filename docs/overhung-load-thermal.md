# Overhung Load & Thermal Derating

## 1. Cantilever Bearing-Arm Model

Catalog maximum radial force (`F₂r`) values are specified at a single reference point: typically the axial midpoint of the output shaft (`X₀ = LR / 2`) at a reference output speed of `n₂ = 100 rpm`, assuming zero simultaneous axial thrust. Any pulley, sprocket, or rack pinion positioned farther from the front housing face increases the internal bearing tilting moment `M_k` linearly with the lever arm `(a + X)`:

- **Tilting moment:** `M_k = F_r · (a + X)`
- **Equivalent radial load at catalog midpoint:** `F_r,eq = F_r · (a + X) / (a + X₀)`

Where `a` is the manufacturer-specific internal bearing reference distance from the front mounting face to the bearing center, `X` is the actual radial load offset from the mounting face, and `X₀ = LR / 2` is the catalog midpoint. Always verify both `M_k ≤ M₂k,max` and `F_r,eq ≤ F₂r` against catalog bearing curves.

## 2. Worked Engineering Example — Helical Rack-and-Pinion Overhang (`X = 70 mm`)

**Given:**

- 90-class helical rack-and-pinion axis delivering peak torque `T₂ = 60 N·m`
- Pinion pitch diameter `d_p = 40 mm` (`r_p = 0.020 m`)
- Normal pressure angle `α_n = 20°`, standard rack helix angle `β = 19°31'42"` (`tan β ≈ 0.355`)
- Internal bearing reference distance `a = 45 mm`, catalog solid-shaft projection `LR = 50 mm` (`X₀ = 25 mm`)
- Actual pinion centerline offset `X = 70 mm`

### Step A — Tooth Mesh Forces

- **Tangential force:** `F_t = T₂ / r_p = 60 / 0.020 = 3,000 N`
- **Separating force:** `F_sep = F_t · tan(α_n) / cos(β) = 3,000 · tan(20°) / cos(19.53°) ≈ 1,159 N`
- **Resultant radial load:** `F_r = √(3,000² + 1,159²) ≈ 3,216 N`
- **Helical axial thrust:** `F_a ≈ 0.355 · F_t = 0.355 · 3,000 = 1,065 N`

### Step B — Cantilever Moment Comparison

- **Catalog reference arm:** `a + X₀ = 45 + 25 = 70 mm`
- **Extended solid shaft (`X = 70 mm`):** `a + X = 45 + 70 = 115 mm`
- **Actual tilting moment:** `M_k = 3,216 · 0.115 ≈ 370 N·m` (**+64.3%** over midpoint reference)
- **Equivalent catalog radial load:** `F_r,eq = 3,216 · (115 / 70) ≈ 5,283 N`

### Architectural Takeaway

Moving the same pinion mesh onto a shaftless **ISO 9409-1 disc-flange** architecture (`ANDANTEX PLX` / `Neugart PLFE` class) brings the tooth centerline to `X ≈ 22 mm` from the housing face (`a + X = 67 mm`). The tilting moment drops from `370 N·m` down to `215 N·m` (**−41.7%**), eliminating cantilevered shaft bending and keyway fatigue fractures. Because helical thrust reaches `1,065 N`, output bearings must be tapered-roller or angular-contact class rather than radial-only deep-groove ball bearings.

## 3. Thermal Power Loss & Ambient Derating Limits

Under continuous S1 duty or high-speed cyclic S5 duty, internal gear meshing, bearing preload drag, and radial lip-seal friction convert a fraction of input power into heat. For continuous operation above 50% duty factor (`ED ≥ 60%` or cycle time exceeding 20 minutes), verify both mechanical torque and steady-state housing temperature against elastomer seal limits (typically `T_housing,max ≤ 90 °C`):

- **Internal power dissipation:** `P_loss = P_in · (1 − η)`  
  At `P_in = 1.5 kW`, a 1-stage unit (`η = 0.97`) dissipates `45 W`; a 2-stage unit (`η = 0.94`) dissipates `90 W`.
- **Steady-state temperature rise:** `ΔT = P_loss / (k · A)`  
  Where `k` is the combined convective/radiative heat-transfer coefficient `[W/(m²·K)]` and `A` is exposed housing surface area `[m²]`.

| Ambient Temp. Range (`T_amb`) | Thermal Factor `f_T` | Lubrication & Seal Consideration | Required Engineering Action |
|---|---|---|---|
| `−20 °C` to `−10 °C` | `1.00` (torque) | Low-temp synthetic PAO grease mandatory | Apply `1.5×–2.0×` cold-start breakaway drag margin; verify condensation protection on IP65 seals. |
| `−10 °C` to `+25 °C` | `1.00` | Standard synthetic grease (lifetime-filled) | Baseline catalog rating region; no thermal derating required for S5 cyclic duty (`ED ≤ 60%`). |
| `+26 °C` to `+40 °C` | `0.93 – 1.00` | Standard synthetic grease / NBR or FKM | Verify housing surface temperature remains `≤ 80–90 °C` under worst-case continuous speed. |
| `+41 °C` to `+45 °C` | `0.85` | Confirm high-temp grease viscosity class | Derate allowable continuous torque: `T₂,allow = f_T · T₂N`; ensure unobstructed airflow. |
| `+46 °C` to `+50 °C` | `0.78` | FKM (Viton) input/output seals recommended | Check thermal expansion backlash shift; consider next larger frame size to increase surface area `A`. |
| `+51 °C` to `+55 °C` | `0.70` | High-temp PAO/ester + FKM seals required | Mandatory steady-state thermal review before releasing continuous S1 duty profile. |

*Note:* The `f_T` factors above are conservative baselines for enclosed natural-convection servo axes. Validate borderline axes via thermocouple testing during commissioning.

## 4. Duty-Cycle, Sealing & Mounting Notes

- **S1 vs. S5 Duty:** Precision planetary catalogs generally quote nominal torque for cyclic S5 servo duty (`ED ≤ 60%`, cycle `≤ 20 min`, `≤ 1,000 starts/h`). Under continuous S1 duty (`ED = 100%`), limit continuous input speed below the thermal ceiling `n₁,th` rather than mechanical peak `n₁,max`, and use metal mounting plates as passive heat sinks.
- **NBR vs. FKM (Viton) Seals:** Standard NBR lip seals suit typical industrial ambients (up to `~80 °C` internal); specify FKM above `+45 °C` ambient or mild chemical splash.
- **Vertical / Shaft-Down Mounting:** Confirm factory grease viscosity and IP65 static/dynamic shaft sealing to prevent lubricant migration onto brake or coupling faces.

## 5. Four-Step Thermal Verification Procedure

| Step | Check Parameter | Formula / Threshold | Mitigation if Exceeded |
|---|---|---|---|
| 1 | RMS Input Power | `P_in,rms = T₁,rms · n₁,rms / 9,550` [kW] | Review motion dwell time or lower peak speed |
| 2 | Heat Dissipation | `P_loss = P_in,rms · (1 − η)` [kW] | Switch 2-stage to 1-stage if ratio allows (higher `η`) |
| 3 | Ambient Derating | `T₂,allow = f_T · T₂N` (Table above) | Upsize one frame step for larger surface area `A` |
| 4 | Housing & Seal Limit | `T_housing ≤ 90 °C` steady-state | Upgrade to FKM seals / high-temp PAO synthetic grease |

Continue to [10-Point 2D/3D CAD Interchangeability](cad-interchangeability.md).
