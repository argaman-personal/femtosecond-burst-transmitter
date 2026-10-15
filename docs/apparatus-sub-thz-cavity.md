# Apparatus — Sub-THz Cavity Track (left branch)

## Core mechanism

Photoconductive Q-switch: LT-GaAs slab across cavity mode. Dark = insulator (high Q, stores energy). Femtosecond optical trigger → conductive in ps → shorts mode → dumps everything. Every burst synchronized to a laser pulse (clean timing/steering for array).

Passive alternative (saturable absorber) thin at THz frequencies.

## Liquid-metal reflector

- Mercury: skin depth 0.7 um @ 500 GHz → 7 um deep pool acts as perfect RF mirror. Self-healing, infinitely renewable.
- Toroidal magnet: REJECTED. Field strongest at inner radius, weakest on bore axis → pool sags into divot (concave-down, defocuses). Magnetic pressure min where needed most.
- Corrected layout: solenoid or shaped pole pieces putting peak field on axis (concave-up). Or mercury above magnet, field pushing up through RF-transparent window.
- 10 T → ~400 atm magnetic pressure, overrides gravity sag on few-mm pool.
- Frequency agility: adjustable magnet current reshapes pool → retunes resonance. No moving parts. (Retained as side-proposal concept for filter bank.)
- Inflection points (2nd derivative = 0): curvature flips sign, Laplace pressure vanishes, scatters mode. Leading surface-quality risk.
- Capillary relaxation ~3 us at 7 um depth; dump is 1 ps → surface frozen during burst. Between shots, vibration/thermal flicker reshapes pool → active feedback needed (sense height, not slope).
- Toroid section retained as what-not-to-do footnote.

## Reflector stack (ALMA-derived)

- ALMA 12 m dishes: 25 um RMS → 33% efficiency @ 1 THz. 50% efficiency needs ~20 um RMS; 3 THz needs <7 um.
- Carbon-fiber panels, CTE ~0.5 um/m/K → 1° gradient across 6.5 m costs >3 um figure. → Active thermal control or space deployment (Webb-class).
- Panel geometry and metrology methods published; cite directly.

## Contamination / atmosphere (from float-glass screening)

Pilkington screened 7 liquid metals (Bi, Ga, In, Li, Pb, Tl, Sn) for float glass. Li too light; Bi/Pb evaporated @ 1050°C; In fate vague; Sn won on cost; Ga rejected on cost (lab curiosity in 1950s). Gallium = our pick, rejected for the wrong reason.
- Tin-glass: dissolved O/S → SnO/SnS vapors → top speck defects; O drove Sn dissolution into glass. Fix: N2-H2 reducing atmosphere over bath.
- Gallium oxidizes more aggressively than tin at temperature → sealed reducing envelope is a design requirement, not afterthought.
- Nanometer oxide skin: invisible at visible light, quarter-wave @ 1 THz → kills reflectivity. Need surface-state control.

## Ultrasound subsection (side proposal)

- Ultrasound strips oxide skins (acoustic streaming) — foundry degassing analogy. Does NOT raise activation energy; cavitation micro-hotspots can nucleate reactions faster. 30–50% transducer efficiency → bulk heat → accelerates oxidation → cooling loop required (~1 kW cooling per 100 W acoustic drive to break even).
- Bessel beam 1–5 MHz in mercury: central lobe <2 mm, non-diffracting — uniform agitation column, no hotspots at transducer face, no dead zones at far wall. Better than piston for shallow pool.
- Bessel pinning: standing vibration pattern to stabilize pool shape (mechanical, not chemical).
- Role: surface-maintenance, not reaction quencher.

## Side proposal: toroidal mercury-pool filter bank (submillimeter spectroscopy)

- Bank of toroidal pools, each at different equilibrium curvature via magnet current → retunable resonant frequencies, no mechanics.
- 100 GHz–1 THz span: 0.04–0.12 T (fridge-magnet territory).
- Gallium better than mercury: 3.5x conductivity, skin depth 0.37 um, melts @ 30°C.
- Cap: 0.5 T (above that curvature radius <0.01 mm → pinch into bead). Get frequency range from pool radius, not field.
- Toroid stored energy @ 5 T: ~74 kJ (MRI-class).
- Fabry-Perot comparison: 1 cm gap FP → 15 GHz FSR, finesse 300 → 25 MHz resolution. Sub-THz FP = metal-mirror only (dielectric stacks dead; quarter-wave layers 75 um @ 1 THz). Metal-wall losses cap Q ~ where mercury does. Q ~ 1700 for mercury channel — same ballpark.
- Differentiator: tuning (us–ms via magnet current, no backlash/vibration) + self-healing surface. Trade: surface-figure noise (capillary/thermal jitter) vs rigid polished FP flat.
- Framing for spectroscopy groups: drop-in replacement for tuning mechanism, not the cavity. (Aaron's FP spectroscopy background noted.)
