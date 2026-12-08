# PrintNC-600 Build Plan

## Project purpose

Build a PrintNC V4 MetalCutter using the upstream design as the mechanical baseline. Reduce total cost through careful sourcing, surplus/used components where compatible, and reuse of existing equipment without compromising rigidity or safety.

## Source of truth

- Upstream project: https://github.com/PrintNC-V4/Design
- This repository is a public fork. Preserve upstream attribution, license terms, and original design files.
- Current CAD found in this fork: `V4_MC-WC_CAD/PrintNC V4 Metalcutter V4.0.38.f3d`
- Current parameter preset found in this fork: `V4_MC-WC_CAD/V4 Metalcutter 625x625.csv`
- Preset cutting-area parameters: X = 625 mm, Y = 625 mm.
- BOM generator referenced by upstream: https://github.com/interias/PrintNC-BOM-Generator

## Build rules

1. Use the upstream V4 MetalCutter CAD and its matching parameter preset as the baseline.
2. Do not change mechanical dimensions or substitute critical motion components until compatibility is checked against the CAD, BOM, and project documentation.
3. Keep upstream files intact. Put project-specific notes, sourcing records, and any modifications in clearly named project folders.
4. Record each proposed substitution with the exact manufacturer/model, dimensions, ratings, evidence, and reason.
5. Do not purchase a component solely because a listing says "HGR20", "SFU1610", or "NEMA 23". Verify rail/block profile, lengths, screw end machining, support bearings, motor torque/current/inductance, and mounting dimensions.
6. Electrical and spindle work must include appropriate grounding, shielding, overcurrent protection, enclosure, interlocks, and hardwired emergency-stop design.

## Existing equipment to evaluate for reuse

- Desktop PC: AMD Ryzen 9 9950X3D system. Use for CAD/CAM and project work; evaluate a separate real-time controller host for LinuxCNC.
- Voron printer: use to print drilling guides, cable-chain parts, sensor brackets, covers, and other non-structural accessories.
- Voron Manta M8P / CB2: retain for the Voron; only consider for non-critical auxiliary experiments unless a validated CNC control design supports them.
- Voron NEMA17 motors and TMC2209 drivers: do not assume they are suitable for the primary MetalCutter axes.
- Existing power supplies, wiring, connectors, switches, and sensors: inspect ratings and condition before reuse. Do not assume printer-rated parts are suitable for spindle/VFD or safety circuits.

## Controller decision

Evaluate LinuxCNC with a Mesa motion interface as the primary precision-control option. Evaluate grblHAL as a lower-cost alternative. Klipper is not the default recommendation for this metal-capable milling machine.

No controller, motor, driver, or spindle purchase is final until the selected control architecture and electrical requirements are documented.

## Current status

- [x] Public fork created: https://github.com/Jax1er/PrintNC-600
- [x] Confirmed V4 MetalCutter CAD is present in the fork.
- [x] Confirmed 625 x 625 mm parameter preset is present.
- [ ] Open the V4.0.38 Fusion design and verify the intended preset/configuration.
- [ ] Generate the matching BOM from the CAD model.
- [ ] Reconcile BOM against upstream documentation.
- [ ] Inventory existing hardware for possible reuse.
- [ ] Build sourcing tracker with new, used/surplus, and fabricated options.
- [ ] Finalize controller and electrical architecture.
- [ ] Purchase components in staged groups.

## Decision log

Record design decisions here with date, decision, rationale, and any affected parts. Do not silently modify upstream CAD or BOM files.
