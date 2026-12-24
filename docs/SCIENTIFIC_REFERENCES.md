# Scientific References & Model Notes | المراجع العلمية وملاحظات النموذج

LAB 14 — Power Systems & Electrical Machines Lab · MURTAZA ENGINEERING & TECHNOLOGY LABS
Developer: MURTAZA · المطور مرتضى / Developer Mortada

## References | المراجع

1. Grainger, J. J. & Stevenson, W. D. *Power System Analysis*. McGraw-Hill.
   — Three-phase power relations, transmission-line models, per-unit system,
   short-circuit analysis.
2. Chapman, S. J. *Electric Machinery Fundamentals*. McGraw-Hill.
   — Transformer equivalent circuit, voltage regulation and efficiency;
   induction-motor torque–slip behaviour.
3. Fitzgerald, A. E., Kingsley, C. & Umans, S. D. *Electric Machinery*.
   McGraw-Hill. — Machines theory background.

## Equations used | المعادلات المستخدمة

### 1. Balanced three-phase load & capacitor correction

- `S = P/pf` [kVA], `Q = P·tan(acos pf)` [kvar, + lagging], `I_line = S·1000/(√3·V_LL)` [A].
- Phase values: Y: `V_ph = V_LL/√3`, `I_ph = I_line`; Δ: `V_ph = V_LL`, `I_ph = I_line/√3`.
- Equivalent phase impedance `|Z_ph| = V_ph/I_ph`, angle `±acos(pf)` (+ lag, − lead).
- Capacitor bank (only when lagging and target pf exceeds current pf, else `Qc = 0` with a warning):
  `Qc = P·(tanθ1 − tanθ2)` [kvar].
- Per-phase capacitance: Y: `C = Qc·1000/(ω·V_LL²)` [F] (from `Qc = 3ωC·V_ph² = ωC·V_LL²`);
  Δ: `C = Qc·1000/(3ω·V_LL²)` [F].
- Corrected current from `S2 = √(P² + (Q−Qc)²)`; I²R loss ratio `(I2/I1)²`.

### 2. Transformer

- `r = %R/100`, `x_ = %X/100`, load fraction `x`, load angle `θ = acos(pf)`.
- Exact phasor regulation: `a = x(r·cosθ ± x_·sinθ)`, `b = x(x_·cosθ ∓ r·sinθ)`
  (+ lagging / − leading), `VR = (√((1+a)² + b²) − 1)·100 %`.
- Efficiency: `Pout = x·S·pf`, losses `Pi + x²·Pcu`, `η = Pout/(Pout + losses)`.
- Maximum-efficiency load fraction `√(Pi/Pcu)` (undefined when `Pcu = 0`; flagged when > 1.5).
- Approximate secondary short-circuit current for a stiff source:
  `Isc ≈ I_rated2/√(r² + x_²)` — **labelled approximation**.

### 3. Induction motor — Kloss model (labelled approximation)

- `ns = 120f/poles`, `nr = ns(1−s)`, rotor frequency `fr = s·f`.
- Rated torque `T_r = (P_rated+P_fric)·1000/ω_r,rated`, chosen so shaft
  output at rated slip equals `P_rated` exactly (`Pm(s_r)=P_rated+P_fric`,
  `Pout=Pm−P_fric`; friction is not double-counted).
  `Tmax = T_r·(s_r/smax + smax/s_r)/2`; Kloss: `T/Tmax = 2/(s/smax + smax/s)`
  (torque is 0 at `s = 0`). Default example (75 kW, `s_r=0.03`, friction
  0.8 kW, 4 poles, 50 Hz): `T_r≈497.5 N·m`, `Tmax≈1533.9 N·m`.
- Air-gap power `Pag = T_e·ωs`, mechanical power `Pm = Pag(1−s)`,
  rotor copper loss `Pcu2 = s·Pag`, shaft output `Pout = Pm − P_friction`,
  input `Pin = Pag + P_stator+iron` (labelled constant as entered).
- Efficiency shown only in motoring mode (`0<s<1`, `Pout>0`); generating (`s<0`),
  braking (`s>1`), the unstable region (`s>smax`), unstable generating
  (`s<−smax`), an inconsistent nameplate (`s_r≥smax`) and thermal overload
  are announced. In motoring with `Pout≤0`, efficiency is undefined and
  labelled with its reason.

### 4. Simplified short/medium transmission line (series R–X only)

- Per phase `p = P/3`, `q = Q/3` (W/var, Q positive lagging), `Vs_ph = Vs_LL/√3`.
- `A = R_tot·p + X_tot·q`, `B = X_tot·p − R_tot·q`.
- Receiving voltage from `y = Vr_ph²`: `y² + (2A − Vs_ph²)y + (A² + B²) = 0`,
  larger root. Negative discriminant ⇒ **voltage collapse**: announced
  explicitly, no invented numbers, exported as `valid:false`.
- `I = √(p²+q²)/Vr_ph`, losses `3I²R`, power angle `δ = atan2(B, y+A)`,
  voltage drop %, `Vr_pu = Vr_LL/Vs_LL`, transmission efficiency
  `P/(P+losses)` (0% when `P=0, Q≠0`; undefined only at `P=Q=0`).
- Warning when `Vr` is outside 0.9–1.1 pu of `Vs`, and when length exceeds
  100 km (line capacitance becomes substantial, outside this model).

### 5. Busbar short-circuit

- Source impedance on the transformer base: `Z_src(pu) = S_base_kVA/(Ssc_MVA·1000)`.
- `Z_tot = Z_src + %Z/100` — **magnitude-sum approximation**, ignoring X/R angle
  difference, motor contribution and current decrement. Since
  `|Z1+Z2| ≤ |Z1|+|Z2|`, this **underestimates** `Isc` versus the phasor
  solution (non-conservative).
- `Isc = I_rated2/Z_tot`, busbar fault level `S_base_MVA/Z_tot`,
  breaker margin `kA_breaker − Isc_kA`; zero margin is marginal/practically
  inadequate, not adequate.

### 6. CSV operating points

- Columns `name,P_kW,pf,V_LL` (optional complete header with column mapping,
  CSV quoting supported; a data row named `pf`/`name` is never taken as header).
- Strict decimal numbers only (hex `0x…` rejected); extra columns rejected;
  rejection line numbers are physical (blank lines counted); rows whose
  computed `S/Q/I/Qc` are non-finite (overflow) are rejected with a reason.
- Per-row validation `P>0`, `0.5≤pf≤1`, `V>0`; 500-row limit with truncation
  announced; names rendered as text, never raw HTML.
- Computes `S=P/pf`, `Q=P·tan(acos pf)`, `I=S·1000/(√3·V_LL)` and capacitor
  `Qc=P·(tan(acos pf)−tan(acos 0.95))` for a 0.95 target (0 if `pf≥0.95`),
  sorted descending by current.

## Model limits | حدود النموذج

- Balanced, sinusoidal, steady-state only. No harmonics, unbalance or transients.
- Transformer: equivalent series-impedance model; constant iron loss and
  load-squared copper loss; no saturation or detailed magnetising branch.
  Efficiency is undefined (null) at 0/0 and never exceeds 100%; negative
  regulation means voltage rise; `%R=%X=0` implies theoretically infinite
  secondary fault current in this model.
- Motor: Kloss formula is a teaching approximation (stator resistance and
  slip-dependent parameters ignored); stator+iron loss is a labelled constant.
- Line: series R–X only, no shunt capacitance (no π model); approximate for
  short/medium lines only.
- Short-circuit: magnitude-sum approximation; **not** a certified protection study.
- All synthetic samples are explicitly labelled. There are no real
  measurements in this lab, and no value is presented as measured.

## Contact | التواصل

المطور مرتضى / Developer Mortada · Instagram [@hd34](https://instagram.com/hd34) ·
+17633422732 · +447576061496
