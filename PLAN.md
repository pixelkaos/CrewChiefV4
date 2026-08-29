# RCCrewChief V4.3 — Reverse Engineering & Rebuild Plan

## Source
`pixelkaos/RCCrewChief_ReUpload` — compiled VB.NET WinForms app (v4.3.2.13), no source code.
7 SQL CE databases, 23 help PDFs, 3 technical diagrams.

## Target
Next.js 15 + TypeScript web app. MVP: Setup + Calculators.

---

## Exact Data Model (from worksheet PDFs + help manuals)

### CHASSIS (ChassisWrkSht.pdf)
```
ChassisName         string
Wheelbase           float (mm)
FrontTrack          float (mm)  — centre-to-centre
RearTrack           float (mm)
ChassisWidth        float (mm)
ChassisThickness    float (mm)  — "CHASSIS THK"
Npinion             int (teeth)
Nspur               int (teeth)
InternalGR          float       — internal gear ratio
RotatingMass        float (kg·m²)
```

### SUSPENSION GEOMETRY (SuspensionWrkSht.pdf, per front/rear)
```
X1          float (mm) — inner arm pivot horizontal
Y1          float (mm) — inner arm pivot vertical (from chassis underside)
X2          float (mm) — inner camber link horizontal
Y2          float (mm) — inner camber link vertical
LArm        float (mm) — lower suspension arm length
LAxle       float (mm) — half-axle / hub length
LCambLnk    float (mm) — camber link length
LKing       float (mm) — kingpin inclination length
RideHght    float (mm) — ride height (chassis underside to ground)
Camber      float (deg) — static camber angle

AlternatePositions[] (per link: InnerArm, InnerCamberLink, OuterCamberLink, Hub):
  ID        string (e.g. "O +5mm", "M + 4mm")
  HOffset   float (mm)
  VOffset   float (mm)
```

### SHOCK MOUNTS (ShockWrkSht.pdf — mount positions)
```
Per front/rear:
  Upper Mount:
    X1, Y1      float (mm) — from chassis CL / underside
    Xn, Yn      float (mm) — last hole position
    n           int — number of holes
    Offset      float (mm) — 2nd row offset
  Lower Mount:
    L1          float (mm) — distance from arm pivot to 1st hole
    Ln          float (mm) — distance to last hole
    YL1, YLn    float (mm) — vertical offset from arm
    n           int — number of holes
```

### SHOCK MODEL (DamperWrksht.pdf — shock dimensions)
```
Per front/rear:
  Length      float (mm) — total shock length
  Stroke      float (mm) — piston travel

  Cap:
    Dc        float (mm) — cap diameter
    Hc        float (mm) — cap height

  Bladder:
    Dbl       float (mm) — bladder diameter
    Hbl       float (mm) — bladder height
    tbl       float (mm) — bladder wall thickness

  Body:
    Db        float (mm) — body bore diameter
    Hb        float (mm) — body height

  Piston:
    Dp        float (mm) — piston outer diameter
    tp        float (mm) — piston thickness
    Ds        float (mm) — shaft diameter
    Hs        float (mm) — shaft length
    NumHoles  int
    HoleDia   float (mm)

  PistonConfigs[] — named piston hole combinations:
    PistonName  string
    (hole count × hole diameter variations)
```

### SPRINGS (SpringWrkSht.pdf)
```
Per chassis, front/rear:
  SpringName    string
  DW            float (mm) — wire diameter
  DI            float (mm) — spring inside diameter
  N             float      — number of active coils
  SpringRate    float (N/mm or gf/mm) — calculated or measured
```

### ARB — 5 TYPES (ARB*WrkSht.pdf)

**Type 1: Blade (ARBBladeWrkSht.pdf)**
```
t       float (mm) — blade thickness
w       float (mm) — blade width
L       float (mm) — total length
L1      float (mm) — section length 1
L2      float (mm) — section length 2
Larb    float (mm) — arm length (pivot to arm connection)
Ang     float (deg) — blade angle
```

**Type 2: Wire (ARBWireWrkSht.pdf)**
```
Dwire   float (mm) — wire diameter
L1      float (mm) — section length 1
L2      float (mm) — wire link length (diagonal)
R       float (mm) — vertical radius/offset of central bar
Larb    float (mm) — arm length
```

**Type 3: WireBar (ARBWireBarWrkSht.pdf)**
```
Dwire   float (mm) — wire diameter
L2      float (mm) — wire link length
R       float (mm) — vertical offset
Larb    float (mm) — arm length
```

**Type 4: WireBeam (ARBWireBeamWrkSht.pdf)**
```
Dwire   float (mm) — wire diameter
L       float (mm) — total effective ARB length (full span)
L1      float (mm) — centre to inner wire attachment
Larb    float (mm) — arm length
```

**Type 5: WireBlade (ARBWireBladeWrkSht.pdf)**
```
Dwire   float (mm) — wire diameter
L1      float (mm)
L2      float (mm)
Lblade  float (mm) — blade section length
R       float (mm) — vertical offset
Larb    float (mm) — arm length
Blade: t (mm), w (mm) — blade thickness & width
```

### STEERING — 3 TYPES (Steer*Wrksht.pdf)

**Common fields (all 3 types):**
```
Hub:
  Xsa     float (mm) — steering arm X position
  Ysa     float (mm) — steering arm Y position
  Yaxle   float (mm) — axle Y position

Lengths:
  Lcc     float (mm) — crank-to-crank or link length
  Lt      float (mm) — tie-rod length

Angles:
  ToeAngle    float (deg) — +ve = toe-out, -ve = toe-in
  Caster      float (deg)
  KickupAngle float (deg)
```

**Type 1: Bell Crank (SteerBellCrnkWrksht.pdf)**
```
Rack:
  Xb      float (mm) — bell crank pivot X
  XRack   float (mm) — rack position X
  Rb      float (mm) — bell crank arm radius
  Xbs     float (mm) — bell crank steering arm X
  Ybs     float (mm) — bell crank steering arm Y
```

**Type 2: Reversed Bell Crank (SteerRevBellCrnkWrksht.pdf)**
```
Same as Bell Crank but reversed geometry layout
```

**Type 3: Slider Rack (SteerSldrRackWrksht.pdf)**
```
Rack:
  Xb      float (mm) — slider pivot X
  Rb      float (mm) — steering arm radius
  Xbs     float (mm)
  Ybs     float (mm)
```

### CAR (CarManager.pdf)
```
CarName               string (unique)
PowerType             enum: Electric | Nitro
ChassisId             FK → Chassis
MotorId               FK → Motor or NitroMotor
BatteryId             FK → Battery (electric only)
ESCId                 FK → ESC (electric only)
Notes                 text

Mass:
  TotalMass           float (gm)
  FrontUnsprungMass   float (gm)
  RearUnsprungMass    float (gm)
  SprungMass          float (gm) — calculated

CG:
  CGx                 float (mm) — +ve = front bias
  CGy                 float (mm) — +ve = right bias
  CGHeight            float (mm) — from ground

Aero:
  Cd                  float (default 0.7)
  Cl                  float (default -0.25, -ve = downforce)
  FrontalArea         float (m², default 0.021)
  PlanArea            float (m², default 0.078)

Mechanical:
  DrivetrainEfficiency    float (%, default 85)
  RollingResistanceCoeff  float (default 0.1)
```

### SETUP (SetupTab.pdf, per car — multiple setups per car)
```
SetupName           string
CarId               FK → Car

Per front/rear:
  RideHeight        float (mm)
  Camber            float (deg)
  TireDia           float (mm)
  TireWidth         float (mm)
  TrackWidth        float (mm)
  Droop             float (mm)
  SelectedLinks     (inner arm, inner camber, outer camber, hub position IDs)

Shocks (per front/rear):
  UpperShockPos     int (hole index)
  LowerShockPos     int (hole index)
  SelectedSpring    FK → Spring
  SelectedARB       FK → ARB (optional)
  SelectedPiston    FK → PistonConfig
  ShockOilWeight    float (cSt)
  ShockOilBrand     string
  Bladder           string

Steering:
  SelectedPositions (rack, hub)
  Caster            float (deg)
  KickUp            float (deg)

Gearing:
  Pinion            int
  Spur              int
  → GearRatio       calculated
  → Rollout         calculated

Notes               text
```

### MOTOR — Electric (MotorManager.pdf)
```
MotorName       string
Kv              float (RPM/V)
Io              float (A) — no-load current
Curvature       float — current curve fitting
Slope           float — related to resistance
Kt              float — torque constant
KtDamp          float — torque damping constant

Derived: PeakPower, PeakEfficiency, NoLoadRPM
```

### MOTOR — Nitro (NitroManager.pdf)
```
MotorName           string
FirstGearPinion     int
FirstGearSpur       int
RPMTorqueTable[]:   RPM (float), Torque (float)
```

### BATTERY (BatteryManager.pdf)
```
BatteryName         string
VoltagePerCell      float (V) — NiMH: 1.2, LiPo: 3.7
NumberOfCells       int
InternalResistance  float (mΩ/cell)
```

### ESC (ESCManager.pdf)
```
ESCName             string
OnResistance        float (mΩ)
WiringAllowance     float (mΩ) — from wire gauge + length
```

---

## Calculated Properties (from SetupTab.pdf + DynamicTab.pdf)

```
Per front/rear:
  RollCentreHeight          float (mm)
  RollCentreLatPosition     float (mm)
  RideStiffness             float (N/mm)
  RideFrequency             float (Hz)
  RollStiffness_Spring      float (N·mm/deg)
  RollStiffness_ARB         float (N·mm/deg)
  RollStiffness_Total       float (N·mm/deg)
  FRRollCouple              float (%) — 50% = balanced
  ChassisRollSensitivity    float (deg/g)
  CamberGain                float (deg/mm)
  DampingRatio              float (ζ)
```

---

## Calculators to Implement

### 1. CG Calculator
Inputs: FL/FR/RL/RR wheel weights, Wheelbase, FrontTrack, RearTrack, RL, H, WFront
Outputs: CGx, CGy, CGHeight, TotalMass, Front%, Rear%, Left%, Right%

### 2. Spring Rate Calculator
Inputs: DW (wire dia), DI (inside dia), N (active coils)
Formula: k = (G × d⁴) / (8 × D³ × N)  where D = (DI + DW) = mean coil diameter

### 3. ARB Stiffness Calculator (5 types)
Each type: measured dimensions → stiffness via bending + torsion model

### 4. Gear Ratio + Rollout
GearRatio = (Spur / Pinion) × InternalGR
Rollout = π × TireDia / GearRatio

### 5. Wire Resistance Calculator
Inputs: AWG gauge, wire length (mm)
Output: resistance (mΩ) from standard AWG resistance table

### 6. Aero Calculator
Body style presets → Cd, Cl, FrontalArea, PlanArea
Manual: L × W × H + percentage factors

---

## Simulations (post-MVP)

### Weight Transfer (HandlingTab.pdf)
Corner entry/mid/exit wheel loads from lateral + longitudinal g.
Push/loose prediction via "wedge" calculation.

### Dynamic Roll (DynamicTab.pdf)
Incremental roll around kinematic axis:
- Roll angle vs lateral g
- Spring force vs lateral g
- Wheel load vs lateral g (with droop limit effects)
- LLT vs lateral g
- Camber angle vs lateral g
- CG position and roll centre movement

### Damping (DampingTab.pdf)
1-DOF mass-spring-damper simulation:
- Inputs: step, sine wave, jump landing waveforms
- Orifice flow model through piston holes + leakage
- Outputs: displacement/velocity vs time, damping ratio vs wheel velocity
- Temperature effects on oil viscosity

### Acceleration (AccelTab.pdf)
2-car straight-line simulation:
Motor model (Kv, Kt, KtDamp, Io) → torque → wheel force - drag - rolling resistance
F = ma time integration
Outputs: accel, speed, distance, current vs time

---

## Graphics Reference (from DCAD images)

### CarValues.jpg — Top-down car plan view
Labels: Front Track, Rear Track, Wheelbase (the 3 fundamental chassis dimensions)

### ARBBarWire.jpg — Wire ARB rear/front view
Labels: L2 (wire link length), R (vertical offset), Dwire, Larb

### ARBWireBeam.jpg — Wire Beam ARB rear/front view
Labels: L (total span), L1 (centre offset), Dwire, Larb

---

## Setup Steps (CarSetupStepsV2.pdf) — Baseline Procedure
1. Balance car weight left/right
2. Match shock pair lengths, rebuild shocks with fresh oil
3. Check chassis tweak on flat surface
4. Verify free suspension travel, minimize slop
5. Check ARB alignment (equal engagement both sides)
6. Set ride height (5mm F, 5.5mm R baseline), camber (1.5-2°), toe (0 to -1°), droop (~2mm)
7. Radio: match steering throw L/R, set dual rate
8. Tune with RC Crew Chief simulation tools

---

## File Import/Export Formats
- `.rca` — Car file (car + chassis + all setups)
- `.rcc` — Chassis file (chassis model only)
- `.rcs` — Setup file (setup values only)
- `.rcm` — Electric motor file
- `.rcn` — Nitro motor file
- `.dat` — X-Dyno data file (RPM vs torque)
- `.csv` — Generic dyno data (time, RPM, voltage, current)
