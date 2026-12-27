# SCARAB V2 Base Printer

[Project overview](../README.md) · [Assembly manual](docs/SCARAB_V2_Base_Assembly.pdf) · [Bill of materials](data/bom/SCARAB_V2_Base_BOM.csv) · [STEP](cad/SCARAB_V2_Base.step.zip) · [STLs](stl)

This build includes the frame and feet, side lift, unheated glass, CoreXY motion, Afterburner with a 40 mm motor, MK8 hotend, probe, switches and local loom support. The printer needs a separate control, power and wiring design before powered use. The mechanical target is 300 × 300 × 270 mm.

![Base Printer mechanical assembly](renders/Perspective.png)

## X and Y limit switches

Use two bare **D2F-01** switches without levers. Both have 6.5 mm mounting centres. The X button faces left. The Y button faces rearward. Fit the Y switch to [P0660](stl/04%20Gantry/P0660_Y_support_left_front.stl) before installing the Y rod. Check that the two holes run left to right. Earlier P0660 prints with front-to-back holes must be replaced.

Use the four M2 × 8 socket screws already in the BOM. Check that each screw grips the print without distorting the switch. Check COM to NC by hand before homing. See pages 75, 92 and 137 of the assembly guide and the [Omron D2F drawing](https://omronfs.omron.com/en_US/ecb/products/pdf/en-d2f.pdf). The separate Z probe is unchanged.

## Before the first batch

1. Sort the 465 loose metric items using the BOM. Required is the installed quantity. R1 stock includes the recorded buffer. Blank cells mean that stock needs confirmation. Keep hardware included with motors, pulleys, couplers and the BMG kit with those kits. Keep eight of the 32 M3 × 12 buttons for the two brass flanges. One M3 × 12 remains in stock.
2. Check the actual slot nuts, spring nuts, polished shafts, inserts and motor against the manual. Verify the **40 mm** extruder motor, glass and pads separately. The older short motor entry does not establish ownership of the full-size motor. Allow for the motor plug and its cable bend.
3. Use the [print index](data/SCARAB_V2_Base_Print_Index.csv) to find the STLs. Open the [OrcaSlicer projects](../README.md#orcaslicer-projects) as projects. Select only plates labelled Base. Each STL is included once. Start with the fit samples on page 6. Test a glass locator and a foot pocket before repeating those sets.

| STL group | Count | ABS including brims |
|---|---:|---:|
| [01 Frame](stl/01%20Frame) | 4 | 122.24 g |
| [02 Z supports](stl/02%20Z%20supports) | 12 | 224.42 g |
| [03 Moving bed](stl/03%20Moving%20bed) | 10 | 227.93 g |
| [04 Gantry](stl/04%20Gantry) | 12 | 283.54 g |
| [05 Afterburner](stl/05%20Afterburner) | 17 | 202.63 g |
| **Total** | **55** | **1,060.75 g** |

Two 1 kg ABS spools cover the estimated use, including the ABS extras. Keep the same physical nozzle and saved printer selection for a whole project. Print a test foot before repeating the set.

### Reference slice

- Use Arachne, 35% cubic infill and a 4 mm outer brim. Large components use four walls at 0.62 mm outer and 0.65 mm inner width. Small parts use six at 0.42 mm outer and 0.44 mm inner width. These give similar nominal wall widths before overlap.
- Use five solid layers at 0.24 mm and six at 0.20 mm. The large Afterburner parts start at 0.24 mm then use 0.20 mm. The small-parts project uses 0.20 mm throughout.
- Leave supports off on every part. Keep the sloping backs of the front idlers on the bed and the Y supports on their broad web faces. Print P0397 and P0398 on edge so the lift force runs in the layer plane.
- Use automatic bridge direction on P0595. Keep the P0592 duct at a 90° bridge angle so the strands cross the short side of both air channels.

### X carriage fit check

[Carriage close-up](renders/Carriage.png) · [P0595 STL](stl/05%20Afterburner/P0595_Front_carriage.stl) · [0.6 mm ABS project](../SCARAB_V2_ABS_0.6mm.3mf)

1. Select **plate 5, Base - Afterburner**. Keep the supplied orientation with the two broad mounting faces down and the bearing seats up. Pages 6–7 show the part and its first layer. The reference slice uses **54.09 g** including the brim. Estimated part contact is **1,527 mm²** before the brim.
2. Keep the centre window open. The diagonal rib below it stays on the part. Check the bridges over the probe and wire openings for sag. The longest free span in the reference toolpaths is about **15 mm**. Reject a print with lifted corners, cracks, separated layers or a distorted bearing seat.
3. Dry-fit the P0596 slide from the front. Check that the slide moves without binding and that a hex key reaches the adjuster from below. Remove the slide before fitting the inserts. On P0595, fit eight inserts from the rear and two from the lower front. Use the gold rings on page 89 to identify the holes.
4. Follow pages 90–92 to fit the probe. Feed the lead through the open channel. Lock the two **plain M3 hex nuts** against each other on the M3 × 40 adjuster, leaving the screw free to turn. Check that the lead stays clear as the slide moves. Recheck nozzle clearance on page 142.
- Check the fitted nozzle, material and temperatures before printing. First-layer areas come from the sliced plates. Calibration, shrinkage, creep and layer strength need physical checks.

### Recessed SCARAB marks

The [feet](renders/Pedestal.png) P0786 through P0789 and the front idler brackets P0666 and P0692 have a 12.8 mm wide, 0.48 mm deep emblem. The [front blower](renders/Afterburner.png) P0589 has a 10 mm wide, 0.44 mm deep version. All seven are in the large ABS project. Keep the smaller V notches aligned to the frame marks.

## Direct brass flange mounting

![Right and left T8 saddles with the spring, follower and four screws per flange](renders/DirectFlange.png)

[Assembled underside](renders/DirectSeat.png) · [Spring and follower](renders/DirectFollower.png) · [Bed frame](renders/BedFrame.png) · [Manual pages 40–45 and 58](docs/SCARAB_V2_Base_Assembly.pdf)

Print [P0397 right](stl/03%20Moving%20bed/P0397_Direct_T8_saddle_right.stl) and [P0398 left](stl/03%20Moving%20bed/P0398_Direct_T8_saddle_left.stl) once each, flat as supplied. Both together use an estimated 70.61 g of ABS with supports and brims. The 2.6 mm pilot holes open toward the centre. Cut the threads with an M3 × 0.5 tap before fitting hardware. Seat each brass flange directly under the saddle with four M3 × 12 button screws from below. The STEP shows the thread root in the engaged portion. Each screw passes through 4 mm of brass and engages 8 mm of tapped ABS. Leave out flange covers, inserts and locknuts here.

Check a 22 × 4 mm flange with four 3.5 mm holes on a 16 mm bolt circle. The printed pilots are on a 16.2 mm circle to move the screw threads slightly away from the spring. The model leaves only about 0.17 mm radial clearance to the spring and 0.15 mm radial allowance at each flange hole. Check all four screws start freely and the spring and keyed follower move without rubbing. The flange carries the upward load against the flat seat. Check ABS thread retention on your own print before loading the bed. After the bench test, set each spring and follower aside with its matching lead screw. Refit them on page 58 with the bed supported. Stop if the spring rubs, a thread strips or the flange rocks.

## Assembly references

Use **Kit page** in the [print placement list](data/SCARAB_V2_Base_Placement.csv) and [hardware map](data/SCARAB_V2_Base_Hardware_Map.csv) to sort your bench. It marks when to set each part out. Keep the screws with their subassembly if a later step reuses them.

| Pages | Before moving on |
|---|---|
| 11–32 | Mark the loose rails. Brace the posts and fit the feet before the motors. Keep underside access open. |
| 56–83 | Support the bed. Finish the corner angles before the rear Y holders. Tighten the upper idler axles before seating the Y bearings. |
| 85–105 | Install the 27 inserts using the gold rings on page 89. Preload both MK8 carriage screws before closing the duct. Use a slim 2.5 mm ball-end key over the lip. Fit the lower 40 mm screws before the 4010 fan. |
| 116–122 | Leave the glass out. With a helper, feed the X assembly from the front, 120 mm below its installed position. Reuse the four cap screws from page 81. |
| 124–144 | Secure one belt jaw at a time. Check for free travel and switch action by hand. Put the glass back for the final Z check. |

These checks use the nominal CAD geometry. Sampled insertion positions and hex-key clearance cannot establish actual tool fit, printed tolerances, electrical safety or load life.

- Pages 9–32 cover the 6,900 mm extrusion plan, frame, alignment and feet. Keep the 400 mm shafts and lead screws uncut. The shortest stock bar has only 4 mm left with the assumed 3 mm kerf.
- Pages 34–66 cover the bed, four locators and side lift. Measure the 240 mm rails from their front cuts. Remove the glass before lifting or tilting the chassis. The locators only restrain it sideways.
- Pages 68–114 cover the fixed supports and the toolhead. Fit the 27 inserts before closing the carriage. The loom drawing ends at the rear sleeve. External routing and connector slack depend on the control installation.
- Pages 116–134 cover the gantry and two belt routes. Keep both 2,000 mm blanks long until tracking, clamp retention and tension are checked.
- Pages 136–145 cover manual travel checks, probe adjustment and fastener totals. Verify deployment and trigger height on actual hardware before homing. The unpowered probe measurements are approximate.

The [placement table](data/SCARAB_V2_Base_Placement.csv) and [hardware map](data/SCARAB_V2_Base_Hardware_Map.csv) give bounding-box centres in the illustrated pose. Convert to distance from the outside left, outside front and post bottom using X + 265, Y + 250 and Z − 45. Screw directions point to the heads. IDs stay fixed when a STEP viewer changes the order. Draw the illustrated reference lines yourself. Only the V notches are printed.

## Views

[Front](renders/Front.png) · [Rear](renders/Rear.png) · [Top](renders/Top.png) · [Lift](renders/Lift.png) · [Glass](renders/Glass.png) · [Bed support](renders/BedSupport.png) · [Saddle](renders/Saddle.png) · [Bed index](renders/BedIndex.png) · [Rod index](renders/RodIndex.png)

[Upper supports](renders/Upper.png) · [Y support](renders/YSupport.png) · [Notch](renders/Notch.png) · [608 retainer](renders/Retainer.png) · [Motor cradle](renders/MotorMount.png) · [Foot](renders/Pedestal.png) · [Foot section](renders/FootSection.png)

[Afterburner](renders/Afterburner.png) · [Rear motor](renders/Motor.png) · [40 mm side view](renders/MotorSide.png) · [Harness bridge](renders/MotorDetail.png)
