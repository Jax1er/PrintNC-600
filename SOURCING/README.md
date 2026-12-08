# Sourcing Tracker

Use this tracker only after generating and checking the BOM for the selected V4 MetalCutter configuration. Do not treat this template as a complete parts list.

## Status values

- To verify
- Searching
- Candidate found
- Compatibility checked
- Purchased
- Fabricate
- Reuse candidate
- Rejected

## Required checks for candidates

For every candidate record:
- Exact manufacturer and part number (not just generic description).
- Dimensions and interfaces.
- Electrical/mechanical ratings where applicable.
- Quantity and required length.
- Seller, URL, price, shipping, and date checked.
- Condition and return policy for used parts.
- Evidence that it matches the official PrintNC requirement.
- Final decision and reason.

## Reuse candidates to inventory

| Item | Known details | Initial disposition | Verification needed |
|---|---|---|---|
| Ryzen 9 9950X3D desktop | Existing workstation | Reuse for CAD/CAM | Decide separate CNC control host |
| Voron Manta M8P | Existing printer controller | Do not assume primary CNC suitability | Only evaluate for validated auxiliary use |
| Voron CB2 | Existing host module | Keep with Voron unless a clear use is established | Interface and real-time control suitability |
| Voron NEMA17 motors | Existing printer motors | Not assumed suitable for primary axes | Torque, current, inductance, mounting |
| Voron TMC2209 drivers | Existing printer drivers | Not assumed suitable for primary axes | CNC drive voltage/current and performance |
| Existing 24 V supplies | Exact models not yet inventoried | Possible control-power reuse | Model, output rating, condition, isolation |
| Existing wiring/connectors | Mixed inventory | Possible low-voltage reuse | Gauge, insulation, shielding, condition |
| Voron 3D printer | Existing printer | Reuse for non-structural printed parts | Material suitability for heat/coolant/chips |

## BOM import

Add the generated, configuration-matched BOM as a separate file under this folder. Preserve the original upstream BOM and parameter files unchanged.
