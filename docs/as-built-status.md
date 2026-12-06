# Airframe #1 as-built status and change log

This is the authoritative current-state record; the assembly, BOM, wiring and architecture
pages link here for configuration details.

## Current state — builder update 2026-12-06

| Area | Current information |
|---|---|
| Flight stack | MicoAir 50A ESC below NxtPX4v2 FC. The FC is rigidly attached to the adapter; four outer grommets isolate the assembly from the frame rods. [Mount close-up](../build-log/2026-12-06_fc_mount/photos/fc-mount-closeup.jpg). |
| FC/ESC adapter | `05_esc_plate_40x40x1p5_outer4p1_R1.stl`: 40 × 40 × 1.5 mm; 30.5 mm outer pitch with 4.1 mm holes and 20 mm inner pitch with 3.3 mm holes. |
| Upper structure | The V3 printed carrier replaces the carbon top plate. |
| Printed parts | See the [printed-parts inventory](../mounts/README.md). |
| Companion | BPI-CM5 Pro 4+32G WiFi module with ArmSoM CM5-IO board. |
| Other fitted parts | Adjustable IMX219 camera hinge, GPS mast V2, underslung battery tray and four V7 landing legs. |
| Firmware and parameters | PX4 v1.16.2; [parameter export](../params/airframe1_px4-v1.16.2_2026-11-12.params). |
| TEL1 | Serial communication between the companion and flight controller has been tested and works. The committed parameter export uses 57600 baud. |
| ESC capacitor | ~10 mm lead extension; folded alongside and secured with the power cable, clear of propellers. |
| Flight-battery power | The compute BEC is not installed. |
| Flight | No post-update reflight is recorded. |

## Open checks

- Install the planned 4S-to-12 V BEC before powering the companion from the flight battery, then test the loaded 12 V rail.
- Keep subsequent PX4 parameter exports in `params/`.
- Confirm cable strain relief, fastener clearance and printed-part condition on the aircraft.
- Complete and record flight acceptance for PX4 v1.16.2.

## Latest builder-supplied clearances

Face-to-face clearances, in millimetres:

| Datum | Faces | Clearance |
|---|---|---:|
| H1 | Frame mounting surface → ESC underside | 5.0 mm |
| H2 | ESC upper surface → FC adapter underside | 7.5 mm |
| H3 | FC adapter upper surface → V3 carrier underside | 12.5 mm |
| H4 | V3 carrier upper surface → CM5-IO underside | 6.7 mm |

See the [assembly guide](assembly.md) for the nine assembly sections and the
[36-step offline viewer](../viewer/index.html) for the part-by-part tutorial.

## Change log

| Date | Unit | Change | Basis |
|---|---|---|---|
| 2026-09-24 | — | Reference frame changed from iFlight Nazgul5 V3 to TBS Source One V5.1; BPI-CM5 Pro was specified as the compute module. | Project record |
| 2026-11 | #1 | Initial assembly and manual flights using MicoAir vendor firmware, without the companion computer. | Existing build record |
| 2026-11-10 | #1 | Official PX4 v1.16.2 flashed; no post-update flight acceptance recorded. | Builder record |
| 2026-11-21 | #1 | Rebuild photos and notes recorded the FC-over-ESC arrangement, V3 carrier, camera hinge, GPS mast, tray and landing legs. | Dated photos and notes |
| 2026-11-28 | #1 | Updated adapter identity, carrier position, compute-board identification and H1–H4 clearances. | Builder-provided corrections |
| 2026-11-28 | #1 | Translated the 36-step viewer into English and streamlined the assembly and hardware documentation. | Repository update |
| 2026-11-28 | #1 | Added a fastener table and labeled connector photo; updated the board and parameter records. | Builder-provided assembly information |
| 2026-11-29 | #1 | Added current top and side photos of the FC stack. | Builder-supplied photos in the [center-stack build log](../build-log/README.md) |
| 2026-11-29 | #1 | Recorded working TEL1 serial communication with the companion module. | Builder confirmation |
| 2026-12-06 | #1 | Corrected the mount description: FC rigidly attached to the adapter, with isolation at the four outer holes. | Builder correction |
