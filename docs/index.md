# Precision Planetary Gearbox Sizing & CAD Interchangeability Handbook

> **Open Engineering Reference · Version 1.0 · Document ID `AX-TN-2026-01` · License: CC BY 4.0**  
> **Authors:** ANDANTEX Mechanical Engineering Team — Dongguan Hanrui Automation Technology Co., Ltd.  
> **Published:** December 2026 · **Standards Referenced:** ISO 9409-1:2004, DIN 6885-1, ISO 6336

## Abstract

Selecting and substituting precision planetary gearboxes on industrial servo axes requires reconciling dynamic torque limits, reflected inertia matching, bearing moment loading, steady-state thermal dissipation, and dimensional envelope tolerances. Nominal frame numbers or catalog ratio tables alone do not guarantee mechanical interchangeability across manufacturers.

This open handbook compiles:

- Governing kinematic and dynamic sizing equations for single- and two-stage planetary reducers.
- A worked cantilever overhung-load and helical axial-thrust calculation (`X = 70 mm`, `F_a ≈ 0.355 · F_t`) comparing extended solid shafts against ISO 9409-1 shaftless disc-flange architectures.
- Ambient and cold-room thermal derating baselines (`−20 °C` to `+55 °C`) and sealing checks.
- A deterministic 10-point 2D PDF and 3D STEP interchangeability verification matrix for retrofit and procurement engineering packets.

## 1. Kinematic & Dynamic Torque Sizing Equations

Proper servo-gearbox sizing begins with the load motion profile rather than motor nameplate power alone. Peak acceleration torque, cyclic reversing fatigue, emergency-stop shock torque, and reflected inertia ratio govern both mechanical life (typically rated to `L_10h ≥ 20,000 h`) and closed-loop servo positioning stability.

The servo-axis kinematic chain connects five physical boundaries:

```
[Servo Motor: T1, n1, J_motor]
   -> [Input Coupling & Adapter Flange: S-LB-LA-LR]
   -> [Planetary Stage: i, eta, j_t, K_a, P_loss]
   -> [Output Interface: Solid Shaft or ISO 9409-1 Disc Flange]
   -> [Driven Load: J_load]
```

| Eq. | Quantity | Formula | Engineering Notes |
|---|---|---|---|
| (1) | Reduction ratio | `i = n₁ / n₂` | `n₁` = servo motor speed [rpm], `n₂` = required output speed [rpm]. Verify peak motor speed against catalog `n₁,max`. |
| (2) | Output torque | `T₂ = T₁ · i · η` | Typical full-load efficiency: `η ≈ 0.96–0.97` (1-stage spur/helical planetary), `η ≈ 0.94` (2-stage planetary). |
| (3) | Reflected inertia ratio | `λ = J_load / (i² · J_motor)` | Target `λ ≤ 5` for high-dynamic CNC, laser, or pick-and-place axes; `λ ≤ 10` for general industrial automation. |
| (4) | Design peak torque check | `T₂,req · K_a ≤ T₂B` and `T₂,estop ≤ T₂NOT` | `T₂B` covers cyclic accel/decel peaks. Emergency-stop torque `T₂NOT` is typically limited to `≤ 1,000` events over gearbox life. |

Continuous equivalent torque (RMS torque, `T₂,rms`) over a full motion cycle of duration `t_c` must not exceed the catalog nominal rating `T₂N` adjusted for ambient temperature. Separately, cyclic acceleration and deceleration torque must be checked against `T₂B` using the application service factor `K_a` below.

## 2. Application Service Factor (`K_a`)

| Operating Duty Profile | Duty / Shocks | Service Factor `K_a` | Representative Applications | Key Sizing Check |
|---|---|---|---|---|
| **Uniform continuous** | S1, smooth load | `1.00 – 1.15` | Conveyors, metering pumps, optical rollers | Check `T₂,rms ≤ T₂N` and thermal balance |
| **Moderate cyclic reversing** | S5, frequent starts | `1.25 – 1.50` | Packaging indexers, pick-and-place, gantry Y-axes | Verify `T₂,max · K_a ≤ T₂B`; avoid DIN 6885 key fretting |
| **High-dynamic / impact** | S5, reversing shocks | `1.60 – 2.00` | Dual-pinion rack drives, press feeders, rotary tables | Verify `T₂NOT` E-stop limit & torsional stiffness |
| **Heavy shock / brake lock** | Irregular overload | `2.00 – 2.50` | Vertical Z-axes with safety brake, cutting heads | Check holding brake shock torque & bearing safety factor |

## 3. Keyway vs. Keyless Torque Transmission

On reversing servo cycles exceeding approximately 60% of `T₂N`, parallel keys per DIN 6885-1 are susceptible to micro-slip and fretting corrosion that progressively widens backlash. For high-reversal axes, smooth cylindrical shafts with keyless clamping hubs or bolted ISO 9409-1 disc flanges are mechanically preferred over keyed connections.

Continue to [Overhung Load & Thermal Derating](overhung-load-thermal.md).
