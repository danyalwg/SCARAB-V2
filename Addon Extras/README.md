# SCARAB V2 Addon Extras

[Project overview](../README.md) · [Installation guide](docs/SCARAB_V2_Extras_Assembly.pdf) · [Additional BOM](data/bom/SCARAB_V2_Extras_BOM.csv) · [Assembled STEP](cad/SCARAB_V2_Assembled.step.zip) · [Panel DXFs](cad/panels)

Start with the [Base Printer](../Base%20Printer/README.md) fully assembled and disconnected from power. Leave all 55 base prints installed, including [both T8 saddles](../Base%20Printer/renders/DirectFlange.png). The four M3 locknuts in the additional BOM are for the bay fans. Keep the eight M3 × 12 screws in the brass flanges. The STEP includes the whole machine so you can see where everything fits. Hide the groups beginning with **Base** to isolate the extras. All other lists here cover additions only.

Keep the [base X carriage](../Base%20Printer/renders/Carriage.png) and its probe slide in place. When fitting the external loom, check that the probe lead stays clear of the adjuster and the belts through the full travel.

![SCARAB V2 with the add-ons installed](renders/Perspective.png)

## Add these prints

Open the [OrcaSlicer projects](../README.md#orcaslicer-projects) and print only the Extras plates. The [STLs](stl) are alternatives for manual import. Use the [print index](data/SCARAB_V2_Extras_Print_Index.csv) to set the walls and infill. The [placement table](data/SCARAB_V2_Extras_Placement.csv) and [hardware map](data/SCARAB_V2_Extras_Hardware_Map.csv) give STEP bounding-box centres. Use X + 265 from the outside left, Y + 250 from the outside front and Z − 45 above the post bottoms. Head side points toward the screw head.

| Assembly | STL files | Material |
|---|---:|---:|
| [Skirts](stl/01%20Skirts) | 8 | 373.35 g PLA |
| [Deck and DIN](stl/02%20Deck%20and%20DIN) | 17 | 101.42 g ABS |
| [Chain and harness](stl/03%20Chain%20and%20harness) | 32 | 89.64 g ABS |
| [Panel supports](stl/04%20Panel%20supports) | 10 | 30.01 g ABS |
| **Total additions** | **67** | **221.06 g ABS + 373.35 g PLA** |

Print the eight ventilated skirts only in PLA for a cool, ventilated bay. Use ABS and reslice if the printer will be enclosed or the bay gets hot. The skirts use three walls, 18% cubic infill and five top and bottom layers. Keep the feet, panel hooks, deck supports and cable management in ABS.

Keep supports off. P0928, P0950, P0966, P0975 and P0987 each produce a matched pair on the same plate. Each set uses both detached clips. Snap one onto each end of its board, with the thin stop lips facing out. Use the board centre marks on pages 24 and 25. Fit both fixed edges to the DIN rail before pressing the latches into place. Check retention with power disconnected. Test one hook and skirt before repeating.

## Installation order

Use **Kit page** in the [print placement list](data/SCARAB_V2_Extras_Placement.csv) and [hardware map](data/SCARAB_V2_Extras_Hardware_Map.csv). Both refer to this 64-page guide. Set aside the six hatch bolts and washers with the keepers on page 52 and reuse them on page 61.

Fit the horizontal rail-foot screws before seating the DIN rails. At each vertical station put one washer above the acrylic and the other below the steel web. The supply strap goes below the lower washer at the four front stations. Prepare both rear skirts on the bench on page 43 before closing the underside.

1. **Pages 4–29.** Support the raised bed. Fit eight ledges, both DIN rails and the [three-piece deck](renders/Deck.png). Insert the [side wings](renders/SideWing.png) around the shafts, then lower the centre. Use the correct left and right profiles. [Seal detail](renders/Seals.png) · [Ledges](renders/Ledges.png)
2. **Pages 31–45.** Keep the original glass and four locators. Trial the [bed shoe](renders/Shoe.png), [chain](renders/Chain.png) and [rear anchor](renders/Anchor.png). The 560 mm free loom section begins at the existing 40 mm motor bridge. The lower fixed leg, terminations and service loops need additional length.
3. **Pages 46–61.** Dress the [underside](renders/Under.png), fit the [four hangers](renders/HookLoose.png) and raise the [metal perimeter](renders/HookSeat.png) around the installed feet. Close the [skirts](renders/Skirts.png) and [hatch](renders/BasePanel.png). Check the [foot clearance](renders/Hook.png) and confirm the hatch comes off separately.
4. **Pages 62–64.** Refit the same glass, release the supports and check motion by hand before connecting anything. [Front](renders/Front.png) · [Rear](renders/Rear.png) · [Top](renders/Top.png)

## Fit and limitations

The modeled electronics space uses two parallel 35 × 7.5 × 440 mm DIN rails, Mega 2560, RAMPS 1.4 and a 12 V supply envelope. The [optional heater](renders/Heater.png) represents a 280 × 280 × 1.5 mm underside pad and a specific tail location. Its coverage is smaller than the build area. Confirm the actual glass, thermal gradients, heater ratings, retention, sensor, cutoff, wiring, grounding and enclosure cooling separately. Keep the bed cold if these are unverified. No powered commissioning is covered.

The arch geometry was sampled at 1 mm XY spacing. The 14-link carrier was checked at 0.5 mm Z spacing. Calculated chain-to-deck clearance was 5.94 mm and the moving guide clearance over a seal was about 1.55 mm. The lowest hatch screw sits only 2.25 mm above the nominal support plane before rubber compression. Verify every clearance under real load. Cable flexibility, heat, printed-thread endurance, load retention and the installation sequence have not been tested on a physical printer.
