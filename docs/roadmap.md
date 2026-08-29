# RC Crew Chief — Development Roadmap

## Dependency Graph

```
Epic 1: Foundation + CG Calculator
  |
  |--- Epic 2: Calculator Suite ------\
  |          (parallel internally)      \
  |                                      \
  |--- Epic 3: File Parsers + Import     Epic 6: Unit System + Polish
  |          (parallel with Epic 2)      /
  |                                     /
  |--- Epic 4: Persistence + Car Library
  |          (after Epic 3)
  |
  |--- Epic 5: Setup Tab
             (after Epic 4)
```

**Parallelization summary:**
- After Epic 1 completes: Epics 2 and 3 run **in parallel**
- After Epic 3 completes: Epic 4 starts (Epic 2 may still be running)
- After Epic 4 completes: Epic 5 starts
- After Epics 2 + 5 complete: Epic 6 ties everything together

---

## Epic 1: Foundation + CG Calculator

**Goal:** Deliver a working app with navigation and one fully functional calculator.

**Visible output:** App launches, sidebar navigation works, CG Calculator accepts inputs and shows results in real-time.

### Tasks

1.1 **Project scaffold**
- `npx create-next-app@latest` with TypeScript, Tailwind, App Router, src directory
- Install core dependencies: shadcn/ui, zod, recharts
- Configure TypeScript strict mode, path aliases (`@/`)

1.2 **App shell and layout**
- Root layout with sidebar navigation and header
- Sidebar sections: Dashboard, Setup, Import, Calculators (expandable)
- Header: app name "RC Crew Chief", theme toggle (dark/light)
- Dashboard page with placeholder overview

1.3 **CG Calculator page** (`/calculators/cg`)
- Input form: FL/FR/RL/RR wheel weights, Wheelbase, FrontTrack, RearTrack, RearLiftWeight, LiftHeight, FrontWeightLifted
- `lib/calculations/cg.ts` — pure function: moment balance around each axis
- Results card: TotalMass, CGx, CGy, CGHeight, Front%, Rear%, Left%, Right%
- Zod input validation with inline error messages

1.4 **shadcn/ui component setup**
- Install: Card, Input, Label, Button, Select, Tabs, Separator, Table, Dialog, Sheet, DropdownMenu, Badge

### Acceptance criteria
- `npm run build` passes with zero errors
- CG Calculator: entering equal FL/FR/RL/RR weights shows CGx=0, CGy=0
- CG Calculator: asymmetric weights produce correct bias percentages
- Sidebar navigation highlights the active page
- Dark/light mode toggle works

---

## Epic 2: Calculator Suite

**Goal:** Implement all remaining calculators. Each calculator is independent and can be built in parallel.

**Visible output:** 5 more calculator pages, all functional with validated inputs and computed results.

**Depends on:** Epic 1 (layout, shadcn components, calculation pattern)

**Parallel with:** Epic 3

### Task 2A: Spring Rate Calculator (`/calculators/spring-rate`)
- Inputs: Wire Diameter (DW), Inside Diameter (DI), Active Coils (N)
- `lib/calculations/spring-rate.ts`
- Formula: k = (G * d^4) / (8 * D^3 * N), G = 79,300 MPa, D = DI + DW
- Results: Spring Rate (N/mm), Mean Coil Diameter, Spring Index

### Task 2B: Gear Ratio + Rollout Calculator (`/calculators/gear-ratio`)
- Inputs: Pinion teeth, Spur teeth, Internal Gear Ratio, Tire Diameter
- `lib/calculations/gear-ratio.ts`
- GearRatio = (Spur / Pinion) * InternalGR
- Rollout = pi * TireDia / GearRatio
- Results: Final Gear Ratio, Rollout (mm), Rollout (inches)

### Task 2C: Wire Resistance Calculator (`/calculators/wire-resistance`)
- Inputs: AWG gauge (dropdown 10-30), Wire length (mm)
- `lib/calculations/wire-resistance.ts` + `lib/constants.ts` (AWG lookup table)
- Results: Resistance (milliohms), total resistance for wiring pair

### Task 2D: ARB Stiffness Calculator (`/calculators/arb`)
- Type selector: Blade | Wire | WireBar | WireBeam | WireBlade
- Inputs change per type (see PLAN.md for exact fields per type)
- `lib/calculations/arb.ts` — beam bending + torsion formulas
- G = 79,300 MPa (wire), E = 200,000 MPa (steel)
- Results: ARB Stiffness (N/mm at arm tip)

### Task 2E: Aero Constants Calculator (`/calculators/aero`)
- Preset selector: Buggy, OnRoad, Touring, Truggy, SCT
- Manual mode: L x W x H dimensions with body-style factors
- `lib/calculations/aero.ts`
- Results: Cd, Cl, Frontal Area (m^2), Plan Area (m^2)

### Acceptance criteria
- Each calculator validates inputs and shows errors for out-of-range values
- Spring Rate: DW=1.2, DI=23.25 matches known rate (~0.27 N/mm from demo data)
- Gear Ratio: 78T/26T, IR=2.5 -> ratio = 7.5
- ARB: switching type changes the input form dynamically
- All 6 calculator pages accessible from sidebar navigation

---

## Epic 3: File Parsers + Import

**Goal:** Parse all RC data file formats and provide a visual import interface with preview.

**Visible output:** Import page where users drag-and-drop .rca/.rcc/.rcs/.rcm files, see a preview of parsed data in tables, and can validate before saving.

**Depends on:** Epic 1 (layout, shadcn components)

**Parallel with:** Epic 2

### Tasks

3.1 **Parser: .rcm (Motor)**
- Simplest format — single CSV line
- `lib/parsers/rcm.ts`
- Parse: MotorName, Kv, Io, Curvature, Slope, KtDamp
- Zod output validation
- Test with all 16 motor files

3.2 **Parser: .rcs (Setup)**
- 3-line format
- `lib/parsers/rcs.ts`
- Parse: header (name, tire dims, notes), front setup (15 values), rear setup (15 values)
- Test with all 34 setup files

3.3 **Parser: .rcc (Chassis)**
- Multi-line format: chassis + suspension geometry + position arrays + shock mounts + optional damper
- `lib/parsers/rcc.ts`
- Handle variable-length position arrays (count-prefixed)
- Handle optional damper data (True/False flag)
- Test with all 13 chassis files

3.4 **Parser: .rca (Car — full format)**
- Most complex: "Version 3" header + car + aero + chassis + F/R suspension + springs + steering + setups
- `lib/parsers/rca.ts`
- Reuse .rcc and .rcs parser logic internally
- Handle both Version 3 and older headerless format
- Test with all 51 valid car files

3.5 **Import page** (`/import`)
- File upload zone (drag-and-drop or click-to-browse)
- Accept: .rca, .rcc, .rcs, .rcm
- After upload: show parsed data in tabbed preview (Car, Chassis, Suspension, Springs, Setups, Motor)
- Validation errors shown inline
- "Import" button (disabled until Epic 4 adds persistence — for now just shows "preview only" badge)

### Acceptance criteria
- All 51 valid .rca files parse without errors
- All 13 .rcc, 34 .rcs, 16 .rcm files parse without errors
- 88 dead HTML files are detected and rejected with a clear error message
- Import page shows structured preview tables for each parsed section
- Dragging an .rca file shows: car summary, chassis details, suspension positions, springs list, setups list

---

## Epic 4: Persistence + Car Library

**Goal:** Add database storage and a browsable car library populated from demo files.

**Visible output:** Car Library page showing all imported cars in a filterable table with detail views for chassis and suspension data.

**Depends on:** Epic 1 (layout), Epic 3 (parsers)

### Tasks

4.1 **Prisma schema** (`prisma/schema.prisma`)
- Models: Chassis, FrontSuspension, RearSuspension, FrontShock, RearShock, FrontDamper, RearDamper, DamperPiston, Spring, AntiRollBar, Steering, Car, Setup, Motor, NitroMotor, Battery, ESC
- Relationships: Chassis 1:many Cars, Car 1:many Setups, Chassis 1:1 F/R Suspension, etc.
- Position arrays stored as JSON columns
- ARB and Steering use discriminated `type` field with type-specific dimensions as JSON

4.2 **Database setup**
- PostgreSQL connection via Prisma
- `lib/db.ts` — singleton Prisma client
- Migration: `npx prisma migrate dev`

4.3 **Import pipeline** (connects Epic 3 parsers to database)
- Server actions: `importRcaFile()`, `importRccFile()`, `importRcsFile()`, `importRcmFile()`
- Each action: parse file -> validate -> upsert to database (skip duplicates by name)
- Wire up the Import page "Import" button to actually save

4.4 **Seed script** (`prisma/seed.ts`)
- Parse curated subset of demo files using the parser library:
  - `Associated B74.1.rca` (electric off-road buggy, Version 3, with damper data)
  - `ARC R11 F 2019.rca` (electric on-road touring, Version 3)
  - `Car AE TC7.rca` (electric on-road, Version 3, multiple setups)
  - `NitroBuggy AE RC8.2.rca` (nitro off-road, older format)
  - `Capricorn LAB-C02.rca` (nitro on-road)
- All 16 .rcm motor files
- Wire resistance AWG table, aero presets, unit conversion factors
- Run via `npx prisma db seed`

4.5 **Car Library page** (`/library`)
- Table view: Car Name, Power Type, Chassis, # Setups
- Filters: Electric/Nitro, On-Road/Off-Road
- Click row -> detail view showing:
  - Car summary (mass, CG, aero)
  - Chassis details (wheelbase, tracks, gearing)
  - Suspension geometry summary (F/R)
  - List of available setups

### Acceptance criteria
- `npx prisma migrate dev` succeeds
- `npx prisma db seed` imports 5+ cars with full data
- Car Library page shows all seeded cars in a sortable table
- Clicking a car shows its full details including suspension positions
- Re-importing the same file doesn't create duplicates

---

## Epic 5: Setup Tab

**Goal:** Build the core feature — interactive setup viewer with live calculated properties.

**Visible output:** Select a car and setup from dropdowns, see all suspension/shock/steering settings displayed with a panel of real-time calculated properties (roll centre, ride frequency, roll stiffness, etc.).

**Depends on:** Epic 4 (database with cars and setups)

### Tasks

5.1 **Setup page layout** (`/setup`)
- Top bar: Car selector (dropdown) + Setup selector (dropdown, filtered by selected car)
- Main area: tabbed sections (Front Suspension, Rear Suspension, Front Shocks, Rear Shocks, Steering, Gearing)
- Right panel: Calculated Properties dashboard

5.2 **Suspension display (F/R tabs)**
- Show: ride height, camber, tire dimensions, track width, droop
- Show selected link positions (inner arm, camber link, hub) with current offset values
- `lib/calculations/suspension.ts`:
  - Roll centre height and lateral position (from 4-bar linkage geometry)
  - Camber gain (deg/mm travel)

5.3 **Shock display (F/R tabs)**
- Upper/lower shock position (hole indices mapped to mount geometry)
- Selected spring (name + rate)
- Selected piston config (name + hole pattern)
- Oil weight and brand
- Optional ARB selection
- `lib/calculations/suspension.ts`:
  - Ride stiffness = spring rate * motion ratio^2
  - Ride frequency = (1/2pi) * sqrt(rideStiffness / sprungMassPerCorner)
  - Roll stiffness from springs and ARB
  - F/R roll couple percentage
  - Damping ratio

5.4 **Steering display**
- Steering type indicator (Bell Crank / Reversed Bell Crank / Slider Rack)
- Position selections (rack, hub)
- Toe angle, caster, kickup angle

5.5 **Gearing display**
- Pinion, spur, internal ratio
- Calculated: Final Gear Ratio, Rollout (reuse gear-ratio calculator logic)

5.6 **Calculated properties panel**
- Real-time update when setup changes
- Per front/rear:
  - Roll Centre Height (mm)
  - Ride Stiffness (N/mm)
  - Ride Frequency (Hz)
  - Roll Stiffness — Spring (N-mm/deg)
  - Roll Stiffness — ARB (N-mm/deg)
  - Roll Stiffness — Total (N-mm/deg)
  - F/R Roll Couple (%)
  - Camber Gain (deg/mm)
  - Damping Ratio
- Color-coded indicators (green = balanced, yellow = watch, red = extreme)

### Acceptance criteria
- Selecting a car populates the setup dropdown with that car's setups
- Selecting a setup populates all tabs with correct data from the database
- Calculated properties update when the selected setup changes
- All seeded cars (from Epic 4) display correctly with full data
- Roll couple percentage: 50% shown when F/R stiffness is balanced

---

## Epic 6: Unit System + Polish

**Goal:** Add Metric/Imperial toggle and polish the entire application for a complete MVP.

**Visible output:** Unit toggle in header switches all values app-wide. Mobile layout works. All pages polished and consistent.

**Depends on:** Epics 2 and 5 (all pages must exist to apply units and polish)

### Tasks

6.1 **Unit conversion system**
- `lib/units.ts` — conversion functions and display formatters
- Unit context provider (React context) with Metric/Imperial toggle
- Conversions: mm<->in, gm<->oz, N<->lbf, N/mm<->lbf/in, N-mm/deg<->oz-in/deg, kph<->mph, W<->HP
- All values stored in metric internally, converted on display only
- Toggle in header: persistent via localStorage

6.2 **Apply units across all pages**
- Calculators: inputs/outputs switch units
- Setup tab: all displayed values converted
- Car Library: detail view values converted
- Import preview: values shown in selected unit system

6.3 **Mobile responsive refinements**
- Sidebar: collapsible drawer on mobile (Sheet component)
- Calculator forms: single-column stack on narrow screens
- Setup tab: tabs replace side-by-side layout
- Tables: horizontal scroll on narrow screens

6.4 **Visual polish**
- Consistent spacing and typography
- Loading states (skeleton components)
- Empty states (no cars imported yet, no setup selected)
- Error boundaries for graceful failures
- Favicon and page titles

### Acceptance criteria
- Toggling Metric/Imperial updates all visible values instantly
- Unit preference persists across page reloads
- App is fully usable on a 375px-wide mobile viewport
- All pages have appropriate empty states and loading skeletons
- Lighthouse score > 90 for Performance and Accessibility

---

## Summary

| Epic | Description | Depends on | Parallel with | Visual deliverable |
|------|-------------|------------|---------------|-------------------|
| 1 | Foundation + CG Calculator | - | - | Working app + first calculator |
| 2 | Calculator Suite (5 remaining) | 1 | **3** | All 6 calculators functional |
| 3 | File Parsers + Import Preview | 1 | **2** | Drag-and-drop import with preview |
| 4 | Persistence + Car Library | 1, 3 | - | Browsable car database |
| 5 | Setup Tab | 4 | - | Interactive setup viewer with live calcs |
| 6 | Unit System + Polish | 2, 5 | - | Metric/Imperial toggle, mobile, polish |
