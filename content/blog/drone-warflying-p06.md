---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 06"
date: 2026-11-22
draft: true
deck: "Fourteen FreeCAD revisions, a pile of TPU and the mechanical assembly that finally gives the components somewhere to live."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 6
---

{{< callout title="Articles under heavy construction" >}}
This is my mechanical build log, with the dry-fit order and fastener notes recorded while designing the parts. I still need to check several screw quantities/lengths, add the assembly photographs and complete the soldering and powered checks.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
How I designed the TPU feet, GNSS and antenna mounts, and the inverted Orange Pi tray in FreeCAD, then worked out an assembly order for the Source One. The chapter follows my dry-fit notes, including the awkward fasteners, with soldering, cable routing and electrical tests still ahead.
{{< /callout >}}

## 00 // Fourteen versions of a few bits of plastic

I'd never done much serious CAD or 3D printing. In theory, drawing a foot or an antenna holder sounds like a small job. I ended up with **fourteen versions** of the TPU parts in FreeCAD. Every iteration solved one problem and revealed another: a screw head colliding with a support, a cable route that looked fine in one view but exited through the frame, a curved surface that was horrible to print, or a part that was technically attached but looked like someone had melted it onto the drone.

I started with the feet, then the GNSS mast and the radio supports. The Orange Pi tray had to fit to the millimetre. Getting the antenna supports to merge smoothly with the frame was probably the most irritating part of the modelling. I wanted parts that could be printed reliably, survive ordinary handling and come back off the drone when I needed to repair something.

Seeing the assembly gradually take shape was still fucking satisfying. The final FreeCAD geometry deserves its own set of screenshots, with the earlier versions side by side so you can see why I changed them.

<!-- TODO IMAGE: FreeCAD R01 → R07 → R14 comparison showing the feet, GNSS mast, RP4TD cradle, antenna bridge and Orange Pi tray. -->
<!-- TODO IMAGE: annotated CAD exploded view with actual screw axes, access to the rear microSD slot, downward-facing USB and propeller clearance. -->
<!-- TODO: export STL links and record TPU material, nozzle, layer height, walls, infill, print orientation, support strategy, slicer and printed mass. -->

## 01 // Tools, components and fasteners

I used a borrowed soldering iron, my multimeter, a precision screwdriver kit and an expanding pile of small hardware. The main assembly uses **M2, M2.5 and M3** screws, nylon locknuts, washers, 22 mm spacers, the Source One carbon plates and the custom TPU prints.

![Some of the M-series fasteners from my orders](../../images/blog/ecrou.webp)

The fastener counts below came from my dry-fit notes. There are a few places where I wrote down two alternative screw lengths, so I'll confirm each one before presenting the final list as an exact shopping recipe. One non-negotiable check is the motor screw length: a screw that reaches the stator windings can kill a motor.

## 02 // Assemble the lower frame

Starting pieces: **four arms**, the **two lower chassis plates**, the central arm-retaining piece and the relevant standoffs.

My notes specify **four M3 × 30 mm outer/central screws** and **four M3 × 12 mm inner/central screws** for the eight main attachment points. Their final lengths depend on the exact plate stack-up.

<!-- TODO IMAGE: bottom plate and arm stack, screws labelled before tightening; second photo after all eight are installed. -->

## 03 // Motors and TPU feet

The four **EMAX ECO II 2807** motors go on with the printed feet. I initially wrote **16 × M3 × 14 mm** screws as the candidate; the hardware I actually had included **M3 × 16 mm**, **16 nylon M3 nuts** and **32 M3 washers, 0.5 mm thick**. I'll record the exact number of screws used after checking the threaded depth on every motor.

If a screw is too long, I need to change the screw or verify the washer/spacer arrangement rather than assume stacking washers will always prevent winding damage. All four motors must be checked individually.

<!-- TODO IMAGE: close-up showing motor mount, TPU foot, screw stack and thread clearance. -->

## 04 // Front spacers and the Orange Pi upper support

From the lower frame with motors installed, I add the **four M3 × 22 mm spacers** at the front and bring the upper Orange Pi TPU support into place. My dry-fit list also includes **four M3 × 30 mm** and **four M3 × 10 mm** screws at this stage; I need to match each length to the correct hole in the finished CAD file.

<!-- TODO IMAGE: front spacer placement and Orange Pi TPU support before closing the upper frame. -->

## 05 // Prepare the Orange Pi tray

The tray uses **four M3 × 12 mm screws** in my notes, along with **four M2.5 nylon nuts** captured in the TPU. The thread-size mismatch needs checking: an M3 screw does not fit an M2.5 nut. I will use the actual FreeCAD holes and a physical fit test to document the correct combination.

The nuts are inserted into the printed recesses before the tray becomes inaccessible. This is also the time to check that the microSD slot can be reached from the rear and that the ports still point downward as planned.

<!-- TODO IMAGE: underside of the TPU tray showing captive nuts, Orange Pi mounting holes and rear SD access. -->

## 06 // Rear spacers and tray position

Next come another **four M3 × 22 mm spacers**, the prepared tray and the upper fixing screws (the draft list says **four M3 × 12 mm**). The TPU sits between the screw heads and the standoffs.

The tray is a deliberately tight fit. I don't want to find out after wiring everything that a USB plug has nowhere to go.

<!-- TODO IMAGE: side view proving Orange Pi clearance under the frame, with a connector temporarily inserted. -->

## 07 // Reserve the VTX and receiver mounting screws

For the VTX/receiver sandwich, I planned **four M3 screws of at least 24 mm**, **four M3 washers** and **four M3 nylon nuts**. These screws pass through the upper Orange Pi/frame arrangement and become attachment points for the radio hardware above. The final length needs checking against the TPU support and the actual standoff stack-up.

<!-- TODO IMAGE: four long screws installed before the VTX and RP4TD mounts obscure access. -->

## 08 // Mount the Orange Pi

The Orange Pi fastens to its printed tray with **four M2.5 × 16 mm screws** and **eight M2.5 nuts** according to the current assembly list. I'll check which nuts are captive and which form the final retention before publishing the exact procedure.

The board hangs upside down underneath the chassis, with enough clearance for the planned USB setup and an accessible rear SD card. That orientation is the result of far too much FreeCAD time.

<!-- TODO IMAGE: mounted Orange Pi, photographed from the rear and below to prove SD/USB access. -->

## 09 // Fit the camera before closing the front

This was the step I nearly forgot while writing the order down. The **Caddx Ratel 2** uses its two side plates and camera screws/washers. I attach the carbon side plates symmetrically to the camera, route its cable and position the assembly in the front cage before closing anything that would block access.

<!-- TODO IMAGE: camera cage from the side, with cable direction and intended tilt. -->

## 10 // Raise the VTX off the frame

The **SpeedyBee TX800** comes with its harness. I planned to slide **four M3 nuts** down the long mounting screws so the VTX is raised above the plate, leaving space for the antenna connection. The **TrueRC antenna** should be connected before the geometry makes the connector impossible to reach.

<!-- TODO IMAGE: VTX height, MMCX connector and clearance under the next radio mount. -->

## 11 // Add the flight stack

The **Skystars FC + ESC** stack sits on its mounting hardware with the supplied harness already connected for the dry fit. My list has **four M3 nylon nuts** for final retention, but I'll check the soft-mount arrangement against the actual FC and ESC boards. I need access to USB and the UART pads for the wiring stage.

<!-- TODO IMAGE: annotated top view of the stack before the RP4TD support is installed. -->

## 12 // The RP4TD above the VTX

The **RadioMaster RP4TD** goes into its printed TPU cradle, above the VTX, with **eight M3 nuts** listed in the assembly notes. The arrangement is a sandwich around the long screws. The RF antennas have their own route and keep-out space, so neither coax can rub against a sharp carbon edge or enter the propeller arcs.

I may add a small dot of adhesive to the radio support after the electrical work, but only once I'm sure it can still be serviced.

<!-- TODO IMAGE: RP4TD support with the two antenna feeds shown separately from VTX cabling. -->

## 13 // Position the RUSHFPV board

The **RUSHFPV PFB Lite** has its capacitor, a transparent protective sleeve and red/black leads in my parts list. Its final placement is at the front of the stack, behind the camera. It was still effectively floating in my dry-fit notes, so its mechanical restraint and actual electrical connections remain to be finalised.

<!-- TODO IMAGE: RUSHFPV filter position and the path to the supply rails. -->

## 14 // Upper carbon plate

The upper plate can be placed over the frame; my current list uses **two M3 × 10 mm screws** on the rear-middle spacers at this stage. I'm leaving some fasteners accessible until the wiring route is settled.

<!-- TODO IMAGE: upper plate fitted with the two temporary/final screws highlighted. -->

## 15 // GNSS mast

The GNSS mast uses the TPU mast and its retainer, **two M2 × 12 mm screws**, **two M2 nuts** and **four M3 × 12 mm frame screws** according to my notes. I need to pass the **HGLRC M100-5883 cable through the mast first**, then slide the printed part into place. Doing it in the opposite order is unnecessarily painful.

The GNSS/compass should end up away from the main power cables and the VTX, subject to the interference check later.

<!-- TODO IMAGE: close-up of GNSS cable passing through the mast *before* closing the retainer. -->

## 16 // The antenna bridge, at last

My antenna bridge comprises **three TPU pieces** (the bridge and two retainers), **four M2 × 8 mm screws**, **four M2 washers**, **four M2 nuts**, **six M3 washers** and **two M3 × 12 mm screws** in the current list.

It's a fiddly fit. The radio antennas get clamped into their supports and the video antenna slides through its own opening. I had to add washers because the frame was pulling slightly out of shape around the VTX/receiver mounting screws. Those screws probably deserved a few millimetres less length or a better spacer stack in the CAD design.

<!-- TODO IMAGE: two orthogonal views of the antenna bridge showing the RF coax, video antenna bend radius and propeller clearance. -->

## 17 // Disassemble just enough to solder

Once the mechanical dry fit is convincing, a few components have to come off again to expose the pads and make room for the soldering iron. The important outstanding jobs in my notes are the RUSHFPV board's proper support, the actual payload mounts, motor-wire insulation, heat-shrink, the battery lead, the battery strap route and cleaning the soldered joints with isopropyl alcohol where appropriate.

I also noted a possibly wrong VTX bridge on the FC that I need to inspect and correct **only after confirming the exact board schematic**. I'm not going to desolder a board link on the strength of an unlabeled photograph.

![Insulation tape and wire-wrap supplies](../../images/blog/scotch.webp)

<!-- TODO IMAGE: annotated photo of the actual solder joints with wire labels. No shots of a soldering stage I have not completed yet. -->

## 18 // Power and radio checks before propellers

The wiring plan from Part 05 becomes a validation list here: supply polarity, 5 V rails, VTX power, FC/ESC connection, GNSS, RP4TD, MAVLink to the Orange Pi, USB enumeration, motor mapping and temperatures.

| Subsystem | Test | Result |
|---|---|---|
| Main 6S power path | Continuity, polarity, smoke stopper | TODO |
| FC + ESC | Correct voltages, board communication | TODO |
| GNSS / compass | Recognised, mast cable routing and interference | TODO |
| RP4TD | EU-LBT firmware, ELRS link and UART mapping | TODO |
| FPV camera + TX800 | Video, regulated supply, VTX antenna connected | TODO |
| Orange Pi | Headless boot, USB peripherals and MAVLink | TODO |
| Motors | Correct output assignment and direction, **no propellers fitted** | TODO |

The propellers stay off during these electrical tests. Battery, radio, compass and ArduPilot failsafe configuration all need to be documented before the first flight.

## 19 // CoG, real mass and the final photos

I'll measure the centre of gravity with the battery, Orange Pi powerbank and the hardware actually fitted. The current spreadsheet predicts **1,305.12 g before the allowance**, **1,535.44 g including 15% reserved final mass**, but none of that replaces weighing the assembled drone.

The final article should have the photographed build from **top, bottom, front, rear and sides**, close-ups of the stack, GPS and antennas, and a FreeCAD exploded view matching the real fasteners. I also want to compare the printed CAD mass with the actual TPU pieces and see where my fourteen revisions ended up.

<!-- TODO IMAGE: complete aircraft views, a kitchen-scale reading and a final annotated FreeCAD-to-reality comparison. -->