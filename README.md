# SCARAB V2

**A 300 × 300 × 270 mm CoreXY mechanical printer design with a printable base and optional expansion hardware.** This is a separate printer in the SCARAB family. Use the parts, drawings and dimensions here as one set. The [earlier SCARAB](https://github.com/danyalwg/Scarab) has its own parts list.

## Start with the base

1. Choose **Code → Download ZIP** and extract the full repository. Keep the folder structure so each guide stays with its parts.
2. Open the [base manual](Base%20Printer/docs/SCARAB_V2_Base_Assembly.pdf). Compare the BOM with your stock before ordering. The CSV files open in a spreadsheet. A line for a purchased assembly may already include fasteners.
3. For CAD, unzip the STEP archive inside the relevant `cad` folder. Open the extracted STEP in a CAD viewer to inspect fit. Use STL files for slicing. The root 3MF files contain saved slicer settings. Check the machine, material, nozzle and start G-code before using them.
4. Build and dry-fit the base before ordering additions. The assembled STEP shows both sets together. For the complete machine, add the extras BOM once. Do not double-count base parts.
5. Compare printed part IDs to the manual and check travel by hand before adding power. A difference in component counts between the STEP and the print list is expected because purchased parts appear in CAD too.

> **Scope** · Mechanical design only. Controller selection, power, heater protection, wiring and commissioning require separate engineering. No physical build validation is claimed here.

[Base guide](Base%20Printer/README.md) · [Extras guide](Addon%20Extras/README.md) · [Design credits](CREDITS.md)

## What to print and buy

**Build the [Base Printer](Base%20Printer/README.md) first.** The [Addon Extras](Addon%20Extras/README.md) fit onto that printer. Print each STL once. To build the whole machine, combine the two lists and keep the base hardware installed.

| | Base Printer | Addon Extras only | Assembled |
|---|---:|---:|---:|
| STL files | 55 | 67 | 122 |
| Physical pieces | 55 | 72 | 127 |
| ABS including brims | 1,060.75 g | 221.06 g | 1,281.81 g |
| PLA skirts | 0 g | 373.35 g | 373.35 g |
| Loose fasteners and inserts | 465 | 132 | 597 |
| 2020 cuts | 16 | 0 | 16 |
| STEP components | 749 | 510 | 1,259 |

| Open | Base Printer | Addon Extras |
|---|---|---|
| Assembly | [145-page manual](Base%20Printer/docs/SCARAB_V2_Base_Assembly.pdf) | [64-page installation guide](Addon%20Extras/docs/SCARAB_V2_Extras_Assembly.pdf) |
| Shopping | [Base BOM](Base%20Printer/data/bom/SCARAB_V2_Base_BOM.csv) | [Additional BOM](Addon%20Extras/data/bom/SCARAB_V2_Extras_BOM.csv) |
| Models | [Base STEP](Base%20Printer/cad/SCARAB_V2_Base.step.zip) | [Assembled STEP](Addon%20Extras/cad/SCARAB_V2_Assembled.step.zip) · [Cut files](Addon%20Extras/cad/panels) |
| Printing | [Base STLs](Base%20Printer/stl) | [Extra STLs](Addon%20Extras/stl) |

![SCARAB V2 with the base and extras installed](Addon%20Extras/renders/Perspective.png)

## OrcaSlicer projects

Open each 3MF as a **project** in OrcaSlicer. Choose the plate by name, confirm the fitted nozzle and loaded material, then slice. Keep the object settings. Importing geometry alone loses those settings. Skip every Extras plate for a base-only build.

| Project | STL files | Base plates | Extras plates | Estimate |
|---|---:|---|---|---:|
| [ABS 0.6 mm](SCARAB_V2_ABS_0.6mm.3mf) | 53 | 1 to 5 | 6 to 8 | 1,088.13 g |
| [ABS 0.4 mm](SCARAB_V2_ABS_0.4mm.3mf) | 61 | 1 and 2 | 3 and 4 | 193.68 g |
| [PLA 0.6 mm](SCARAB_V2_PLA_0.6mm.3mf) | 8 | None | 1 to 4 | 373.35 g |

The 0.6 mm files use the saved Voron 2.4 300 0.6 nozzle - Copy printer. Load **sky fila karachi abs black** for large ABS parts and **Generic PLA @System** for the eight ventilated skirts. The 0.4 mm file uses **Voron 2.4 300 0.4 nozzle** with **Generic ABS @System**. The local Karachi ABS preset is specific to the 0.6 mm machine. If the bay will run hot, reslice the skirts with ABS.

**Print without supports.** Use the supplied faces and keep the 4 mm outer brim. The five DIN carrier files each print two independent clips. Before repeating parts, test P0595 for bridge sag, both axes for smooth bearing fit and P0397 for flange screw grip.

The two print indexes map each part to a project and plate. The reference slices used zero support extrusion. The layer check searched for disconnected starts of 0.5 mm² or larger. It cannot predict sag, shrinkage or strength. First-layer areas are toolpath estimates. Part masses divide each plate total by extrusion length. Figures include brims at 1.04 g/cm³ for ABS and 1.24 g/cm³ for PLA. Allow extra for purge, tuning and retries.

The recessed beetle appears on four [feet](Base%20Printer/renders/Pedestal.png), the two front idler brackets and the [blower housing](Base%20Printer/renders/Afterburner.png). It requires no additional hardware.

## Set out one step at a time

Use the linked contents on page two of either guide. Select the SCARAB heading to return to the contents.

Match the **Kit page** in each parts list to its own manual. Put the prints and hardware for that page together. Some items are test-fitted and reused later. Count them once.

| Build | Printed parts by page | Hardware by page |
|---|---|---|
| Base | [55 prints](Base%20Printer/data/SCARAB_V2_Base_Placement.csv) | [465 pieces](Base%20Printer/data/SCARAB_V2_Base_Hardware_Map.csv) |
| Extras | [67 print files](Addon%20Extras/data/SCARAB_V2_Extras_Placement.csv) | [132 more pieces](Addon%20Extras/data/SCARAB_V2_Extras_Hardware_Map.csv) |

Read pages 93–98 together before attaching the hotend. The two carriage screws must go into the rear print before the duct closes. Keep the glass off for the gantry lift on page 121.

### X carriage

Both builds use the same [P0595 carriage](Base%20Printer/renders/Carriage.png). Print it once on **plate 5 of the 0.6 mm ABS project**. The two flat mounting faces go on the bed. Leave the centre window open and keep the rib under the probe. See [the fit check](Base%20Printer/README.md#x-carriage-fit-check) before fitting the inserts.

## What stays on the printer

The same reinforced feet, four rubber pads, 40 mm extruder motor, 310 × 310 × 4 glass, six side brackets, four glass locators and 400 mm shafts remain in use. The add-on guide calls for lifting the loose glass out for handling and putting it back. The split deck goes around installed Z hardware. Four hangers support the perforated base cover and perimeter independently of the feet.

Both models use P0397 and P0398 with the brass Tr8x8 flanges bolted directly to tapped ABS. These are the only replacement prints if you already printed the earlier sandwich design. Use the new saddles from the outset and the upgrade needs **zero base reprints**. Check the [exploded views](Base%20Printer/renders/DirectFlange.png) and dry-fit one set before printing the second. Pages 40–45 cover tapping and bench assembly. Page 58 shows when to refit the springs and followers.

## Buying and checking

The two BOMs draw on the same R1 stock including spares. The stock column is a reference, never a quantity to order twice. The combined build leaves one M3 × 12 button, one M5 × 10 button, two M5 × 12 buttons and three M5 slot nuts. Four M3 × 20 socket screws and four M3 locknuts also remain. The two T8 flanges use eight M3 × 12 buttons in total. Have an M3 × 0.5 tap and guide ready. Every listed loose fastener fits the recorded count. Blank stock cells need checking. Hardware supplied with bought assemblies stays with its kit.

Two 1 kg ABS spools and at least 374 g of PLA cover the reference slice before calibration, purge and retries. Use the print index in each folder for its own process settings. Keep the assembly orientation in the STEP separate from the print orientation in the STLs.

The nominal travel target is 300 × 300 × 270 mm. CAD and slice checks do not establish real-world load capacity, temperature limits, electrical protection or cable durability. The controller, supply and optional underside heater are packaging references. Keep the glass unheated unless the actual stack has been qualified.

## Reuse

[Source-available terms](LICENSE.md) permit reuse with attribution and restrict AI training on the original material. Third-party terms remain in effect.
