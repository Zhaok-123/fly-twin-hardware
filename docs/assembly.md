# Assembly reference — Airframe #1

**FlyTwin / FlyAgent · TBS Source One V5.1 · 28 November 2026**

Use the [as-built status](as-built-status.md) for the current configuration and open checks. Follow the [36-step offline viewer](../viewer/index.html) alongside this reference.

![Photographed assembly](../build-log/2026-11-21_airframe1_rebuild/photos/01_airframe_overview.jpg)

*Figure P1 — Airframe #1 with CM5 carrier and front adjustable camera, shown in an inspection configuration.*

## 1. Scope and components

Use the [BOM](../bom/bom.md) for the parts list and [mounts](../mounts/README.md) for printed-part files. This sequence covers the Source One V5.1 frame, MicoAir 50A ESC and NxtPX4v2 FC, printed FC/ESC adapter and V3 carrier, companion computer and IO board, GPS, camera, battery tray and V7 landing legs. The [as-built record](as-built-status.md) identifies the installed revisions and current fit.

## 2. Center-stack geometry and mounting datums

![Center stack illustration](images/fig01_center_stack.svg)

*Figure 1 — As-built vertical order and four user-measured clearances. Printed plates have their native dimensions; other components and fasteners are schematic.*

The builder-reported H1–H4 clearances and face definitions are in
[as-built status](as-built-status.md). The FC lies within H3, above the adapter.

![Adapter hole plan](images/fig02_fc_adapter_holes.svg)

*Figure 2 — FC/ESC adapter dimensions and hole patterns.*

The drawing is illustrative, not a drilling template; verify fit against the actual hardware.

The four outer fasteners continue from the frame through the ESC and adapter to the V3
carrier.

See [fasteners by joint](fasteners.md) for the screw, washer, nut and standoff sizes.

## 3. Assembly sequence

**Safety prerequisite:** Disconnect all batteries. **Remove the four propellers before assembly, soldering, firmware changes, wiring checks or motor tests.** Photograph each step before covering it with the next layer if further reconstruction will be needed.

### Step 1 — Carbon frame, arms and motors

1. Assemble the four carbon arms and lower central plate as supplied for the Source One V5.1. Leave off the carbon top plate; the V3 carrier takes its place.
2. Install the four XING2 motors with correctly sized screws; verify that no screw touches motor windings.
3. Route three motor leads from each motor to the central ESC; keep wires outside propeller arcs and away from sharp carbon edges.
4. Identify the aircraft **nose** as the end carrying the adjustable camera. Use the same forward reference across photos, viewer and PX4 orientation checks.

![Frame with motor placement](../build-log/2026-11-21_airframe1_rebuild/photos/02_frame_and_motors.jpg)

*Figure P2 — Carbon-frame / motor arrangement with upper carrier temporarily removed.*

### Step 2 — Lower ESC and continuous outer fasteners

1. Insert the four outer mounting screws through the carbon frame at the **30.5 × 30.5 mm** pattern.
2. Build the outer fastener stack using the joint details in [fasteners by joint](fasteners.md).
3. Place the 50A ESC as the **lower PCB**, with clearance for components and solder joints.
4. Connect or inspect motor leads and battery power wiring. Check polarity and clearance of electrical joints and components.
5. Confirm the fastener stack does not bend the ESC PCB or press on components.

See [wiring.md](wiring.md) for connector pinouts, the ESC-to-FC harness and polarity checks.

### Step 3 — Printed 8-hole adapter and NxtPX4v2 FC

1. Fit four grommets into the outer holes on the **30.5 × 30.5 mm pattern** of the **40 × 40 × 1.5 mm adapter** (`05_esc_plate_40x40x1p5_outer4p1_R1.stl`).
2. Secure the NxtPX4v2 FC at the adapter's **20 mm inner pitch** with four **M3×12 screws inserted downward**, a silicone washer under each screw head, and nuts below the adapter. This rigidly joins the FC and adapter.
3. Lower the combined assembly onto the four upward M3×40 rods through the outer grommets. See [fasteners by joint](fasteners.md) for their specification.
4. Keep the FC USB-C socket and microSD access clear. Install the matching ESC-to-FC cable and verify connector orientation against the hardware, not cable colour.
5. Check clearance around the complete FC and adapter assembly, including FC solder joints, outer rod hardware and upper carrier supports. Outer hardware must not contact the FC or adapter directly, and metal hardware must not touch live pads.

Current top and side views of the stack are included below. See the [FC connector reference](fc-connectors.md) for visible connector positions.

![Current FC stack top view](../build-log/2026-11-28_center_stack/photos/fc-connectors-top.jpg)

*Figure P3 — FC top view (28 November 2026): three sockets are below the board, with the ribbon cable at right.*

![Current FC stack side view](../build-log/2026-11-28_center_stack/photos/fc-stack-side.jpg)

*Figure P4 — FC stack side view (28 November 2026): FC, printed adapter, lower ESC and outer mounting hardware.*

![FC mount close-up](../build-log/2026-12-06_fc_mount/photos/fc-mount-closeup.jpg)

*Figure P5 — Annotated FC-to-adapter mounting close-up (5 December 2026).*

Earlier stack photos are available in the [build log](../build-log/README.md).

![ESC lower mount detail](../build-log/2026-11-21_airframe1_rebuild/photos/05_esc_spacing_detail.jpg)

*Figure P6 — Close-up of the center-stack fasteners and spacers.*

### Step 4 — Upper through-couplers and V3 carrier

1. Continue the four **outer** fasteners upward using the installed threaded extension couplers.
2. Position the large **90 × 137 × 3 mm** V3 carrier on the four center-stack supports, in place of the carbon top plate.
3. Fit the upper retaining nuts. Confirm the carrier is level and does not press on the FC, its connectors or the CSI ribbon.
4. The carrier provides mounting points for the CM5-IO board and the GPS mast. Preserve the front cable slot and the board's service access.

![Bare V3 carrier photo](../build-log/2026-11-21_airframe1_rebuild/photos/06_carrier_plate.jpg)

*Figure P7 — V3 carrier shown without the IO board. The internal fastener pattern belongs to the center stack; four outer posts raise the IO board.*

### Step 5 — BPI-CM5 Pro module and ArmSoM CM5-IO board

1. Install the **BPI-CM5 Pro 4+32G WiFi module** on the **ArmSoM CM5-IO** board using compatible fixing hardware; support the module independently of its board-to-board connectors.
2. Mount the IO board on **four separate risers** on the V3 plate.
3. Confirm access to the IO board's USB, Ethernet, DC input and CSI connectors.
4. Leave enough free length for the camera FPC through the carrier slot. Keep cables clear of props and screw ends.

![Upper plan illustration](images/fig03_upper_layout.svg)

*Figure 3 — Upper-carrier layout; electronic boards are schematic.*

![Photograph of CM5 assembly](../build-log/2026-11-21_airframe1_rebuild/photos/07_upper_compute.jpg)

*Figure P8 — Compute assembly above the V3 carrier.*

### Step 6 — Rear GPS mast and GPS module

1. Fix the actual **35 mm tall printed GPS mast V2** to the rear mounting area of the V3 carrier.
2. Attach the Holybro Micro M10 module to the mast platform; preserve the forward arrow direction.
3. Route the GPS cable to the flight-controller GPS connector without tension or contact with motor wires.
4. Use the actual verified cable re-pinning, **not** an assumed connector pin order. The original [wiring guide](wiring.md#gps1) notes a mismatch between GPS and flight-controller cable pin arrangements.

### Step 7 — Adjustable forward camera

1. Fix the **metal tilting hinge bracket** at the front carbon-plate extension using the observed screws/standoffs.
2. Fasten the IMX219 camera board to the bracket using the two white printed spacing sleeves and through-screws.
3. Adjust the pitch angle so the lens has a forward view without the frame or props obstructing it; verify lock-nut tightness.
4. Route the CSI FPC with a smooth bend and strain relief to the CM5-IO camera connector. Do not twist, pinch or sharply crease the ribbon.

![Adjustable camera hinge photo](../build-log/2026-11-21_airframe1_rebuild/photos/08_camera_bracket.jpg)

*Figure P9 — Adjustable metal camera hinge with white spacing sleeves and camera board.*

### Step 8 — Underslung battery tray and four V7 legs

1. Fit the actual printed **45 × 81.5 × 15 mm** battery tray beneath the central frame using the existing mounting hardware and battery strap.
2. Inspect the strap routing and clearance to motor wires, camera bracket and the ground.
3. Attach four V7 landing legs under the motor arms, keeping the supplied motor hole pattern and ensuring that mounting screws cannot reach motor windings.
4. Seat all four feet firmly and check that the aircraft rests without rocking. Inspect printed parts for cracks before use.

![Underside view](../build-log/2026-11-21_airframe1_rebuild/photos/09_battery_tray_underside.jpg)

*Figure P10 — Underside showing the battery tray, strap, four motor-arm feet and central carbon structure.*

![One landing leg](../build-log/2026-11-21_airframe1_rebuild/photos/10_landing_leg.jpg)

*Figure P11 — Installed V7-style landing leg under a motor arm.*

### Step 9 — Propellers: illustration only

The 3D viewer displays Gemfan propellers to resemble the airframe photos. **Do not install propellers for any of the electrical, firmware, calibration or motor-direction tests above.** Before a future flight, verify the actual PX4 motor map, spin directions, propeller orientation and all applicable operating checks independently.

## 4. Mechanical and electrical checks before powered testing

- [ ] Battery disconnected and **all propellers removed**.
- [ ] Four ESC/FC outer through-fasteners are secured; **the ESC PCB is not acting as a bent load-bearing spacer**.
- [ ] The FC is rigidly attached to the adapter with four M3×12 screws; the four outer grommets isolate the assembly at the rods, and outer hardware clears the FC and adapter.
- [ ] Carrier, GPS mast, camera hinge and all four V7 legs are rigidly retained where intended.
- [ ] CM5/IO board is elevated without board flex; connectors, ribbon and antennas have strain relief.
- [ ] No battery/ESC power connector is shorted or reversed; use a multimeter for polarity and continuity checks.
- [ ] Original ESC-to-FC harness and GPS/RC cable pinouts are verified against actual silk-screen markings.
- [ ] PX4 v1.16.2 output mapping, RC, sensors, GPS, battery measurement and failsafes are checked **with props removed** before planning a controlled reflight.

## 5. Recording changes and open checks

After assembly, record changes and measurements in the dated [build log](../build-log/README.md),
and update [as-built status](as-built-status.md) with new measurements and unresolved checks.
