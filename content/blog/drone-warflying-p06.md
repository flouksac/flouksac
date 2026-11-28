---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 06"
date: 2026-11-22
draft: false
deck: "Fourteen FreeCAD revisions, a pile of TPU and the mechanical assembly that finally gives the components somewhere to live."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 6
---

{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
How I designed the TPU feet, GNSS and antenna mounts, and the inverted Orange Pi tray in FreeCAD, then worked out an assembly order for the Source One. The chapter follows my dry-fit notes, including the awkward fasteners, with soldering, cable routing and electrical tests still ahead.
{{< /callout >}}

## 00 // Fourteen versions of a few bits of plastic

I'd never done much serious CAD or 3D printing. In theory, drawing a foot or an antenna holder sounds like a small job. I ended up with **fourteen versions** of the TPU parts hell in FreeCAD. Every iteration solved one problem and revealed another... 

I started with the feet, then the GNSS mast and the radio supports. The Orange Pi tray had to fit to the millimetre. Getting the antenna supports to merge smoothly with the frame was probably the most irritating part of the modelling. I wanted parts that could be printed reliably, survive ordinary handling and come back off the drone when I needed to repair something.

Seeing the assembly gradually take shape was still fucking satisfying. Here is a showcase of my 3D design as it deserves its own set of screenshots, with the earlier versions side by side so you can see why I changed them.

At first i had to extrude the 7" arms as the 3D model of the frame came with 5" arms

the model came like that :

![5arm](../../images/init_3D_with_5_arm.webp)

after adding 8mm of material on the extrusion of the 7 inch arms

![7arm](../../images/arms_3D.webp)

then i add some custom motor i made but they where ugly and not exact, at this point it was the start of the drone

![3dinit](../../images/3D_init.webp)

i then modelize the first tpu which is a rp4td holder but it hadn't good dimension on the holls

![rp4td](../../images/rp4td_support_init_3D.webp)

Then as long as my 3D file was growing and becoming a ugly mess in the file tree

i approach an intermediaire version but the antenna holder was still fragile and i wantes it more strong

![interm](../../images/3D_interm.webp)

And then, i got it ! i got my first final version i could print ! it isn't perfect but it's still good enought and totaly usable !

![final](../../images/final_3D.webp)

![final2](../../images/final_3D_below.webp)

It took me soooooo long, between the time i started the project and when i finished my design it tooks weeks as i'm not proficient and got a lot of corrupted file with freecad...

shootout to this piece that gave me nightmares

![antenna](../../images/nightmare.png)

Hopefully i've found many of my componets on diverse 3D website (my rp4td, my camera, my vtx, and much more)

I've put the 3D files on github here : https://github.com/flouksac/tpu_drone_7

I can't put the freecad file on github as it's too fat but i'll find a way with a proton drive or wathever...

Once the 3D was done i ask my colleague to print it, happily he agree and he already as a TPU filament which he never use so it was a good test for both of us, i know he has a bamboolab but i'm not sure which model, it tooks 2 or 3 iteration to have everything looking correct

![printing](../../images/printing.png)

I remove the latest supports and it looks like that !

![tpu](../../images/blog/tpu.jpg)

You can see how well they are fitting !

![tpu](../../images/blog/tpu_fit.png)

Thanks again to him !

## 01 // Tools, components and fasteners

To build my drone i had already some tools (screwdriver/multimeter/borrowed soldering iron) and all the stuff i receive too.

From the 3D design process i wanted everything to be build on the same screw kit using only M2, M2.5 and M3 + some nylon nuts of the same diameters. I also use the Source One scew too and my custom TPU prints.

Here are the tools i'll be using to build the drone :

The iron soldering kit + flux, braid, tin...

![iron](../../images/blog/iron.png)

My old precision screwdriver kit i got when i was around 12 years old when i was following ifixit videos for repairing phones of my parents

![screwdriver](../../images/blog/screwdrivers.png)

The 8mm gemfan nuts socket ratchet wrench for proppeler nuts : 

![wrench](../../images/blog/wrench.png)

A cutting pliers for remove silicon of the wires and cuts things : 

![cut](../../images/blog/cut.png)

And my multimeter i barely never touch because i rarely had the occasion to that someone gave me many years ago

![multimeter](../../images/blog/multimeter.png)

For the fasteners here are the two kits : 

my screws and washer i use (i didn't touch metal nuts given with because i prefer nylon one as their are insulated and i guess they will handlle vibration better) :

![screw](../../images/blog/screw.png)

my nylon nuts :

![Some of the M-series fasteners from my orders](../../images/blog/ecrou.webp)

I also prepare every piece ia have available (it was before receiving my last order)

![preparation](../../images/blog/preparation.jpg)

## 02 // Assembly

Here's my recipe for assembling the Source One with my custom TPU parts. I've split it into fifteen steps, with the parts and screws you need at the beginning of each one. I'm starting with a mechanical dry fit, with the batteries disconnected and the propellers off. Some of these parts will come off again when I get to the soldering.

### 02.1 // Assemble the lower frame

**What you need:**

- 4 × 7 inch carbon arms of the source one frame
- 2 × lower chassis carbon plates
- 1 × central arm-retaining X piece
- 4 × M3 × 30 mm screws (outer/central positions) (theses one come with the stack)
- 4 × M3 × 12 mm screws (inner/central positions)

**Assembly:**

1. Lay out the lower plates, arms and central retaining piece.
    ![assemble_1](../../images/blog/assemble_1.jpg)
2. Position the four arms between the corresponding plates, respecting the front and rear of the plates in contact with stack (the one with silver inserts).
3. Align the eight main attachment holes.
    ![assemble_2](../../images/blog/assemble_2.jpg)
4. Insert the four longer and four shorter screws in their positions, checking the lengths against the actual thickness of the assembled plates.
5. Tighten the assembly evenly once everything is aligned.

Should looks like this in front and below : 

![assemble_3](../../images/blog/assemble_3.jpg)
![assemble_4](../../images/blog/assemble_4.jpg)

### 02.2 // Mount the motors and TPU feet

**What you need:**

- 4 × EMAX ECO II 2807 motors
- 4 × printed TPU feet
- 16 × M3 screws (14 mm initially planned; I have 16 mm screws available so i used sandwich of washers and nut)
- 16 × M3 nylon nuts
- 32 × M3 washers, 0.5 mm thick

![assemble_5](../../images/blog/assemble_5.jpg)

**Assembly:**

1. Prepaperes the screw with nuts and washer if they are too long (warning ! screw should never touch the copper of motors!!!)
    ![assemble_6](../../images/blog/assemble_6.png)
2. Install the fasteners and washers.
3. Check every motor individually.

![assemble_7](../../images/blog/assemble_7.jpg)


### 02.3 // Install the front standoff

**What you need:**

- 4 × M3 × 30 mm spacers
- 4 × M3 × 10 mm screws
- the frame previously build

![assemble_8](../../images/blog/assemble_8.jpg)

Takes only the longuest standoff for now (the one the left of the picture and do not use the right one yet)

**Assembly:**

1. Position the four spacers at the front of the lower frame (where there is gap for the carbon plate holding camera).
2. Attach the support and spacers with screws.

It should look like this 

![assemble_9](../../images/blog/assemble_9.jpg)

### 02.4 // Prepare the Orange Pi Upper TPU support 

**What you need :**

- The upper Orange Pi TPU support
- 4 × M3 × 12 mm screws
- 4 × M2.5 nylon nuts

![assemble_10](../../images/blog/assemble_10.jpg)

**Assembly:**

1. Insert the captive nuts into the TPU holes while they are accessible.
3. Insert the screw like that : 

![assemble_11](../../images/blog/assemble_11.jpg)


### 02.5 // Install the rear spacers and Orange pi TPU support

**What you need:**
- 4 × M3 × 30 mm screws
- The tray prepared in the previous step
- 4 × M3 × 12 mm screws (they are the same nuts as previous sorry for the difference in screenshot)

![assemble_12](../../images/blog/assemble_12.jpg)

**Assembly:**

1. Position the four rear screw into the orange pi upper tpu as previous if they have fall.
2. Align the prepared tray with its mounting points.
3. Insert the screws with the TPU between the screw heads and standoffs by sandwitching the frame.

Be sure that in the previous part (02.4) you have well put nuts inside the tpu because 2 of theses 4 nuts are not accessible anymore and they will be used for fixing the below orange tpu.

![assemble_13](../../images/blog/assemble_13.jpg)


### 02.6 // Prepare the VTX and receiver mounting points

**What you need:**

- 4 × long M3 screws (at must 24 mm because mines came from the stack but they fill too long of a mm, so if you have 22mm it's even better)
- 4 × M3 washers
- 4 × M3 nylon nuts

![assemble_14](../../images/blog/assemble_14.jpg)

**Assembly:**

1. Identify the four mounting points shared by the upper Orange Pi/frame arrangement and the future VTX/receiver support.
2. Insert the long screws and fit their washers, then the tpu, then the frame and nuts.

![assemble_15](../../images/blog/assemble_15.jpg)


### 02.7 // Mount the Orange Pi

**What you need:**

- 1 × Orange Pi Zero 2W
- The TPU below plates
- 4 × M2.5 × 16 mm screws
- 8 × M2.5 nuts (replace the washer of the photo by nuts my bad)

![assemble_16](../../images/blog/assemble_16.jpg)

**Assembly:**

1. Position the orange pi inside the box with the holes it's easy
2. Insert the screw inside the holes 
3. Tight the nuts on the screw to sandwitch the orange pi, in this photo their are only one nuts but i use two on each screw finally (replace the washer by nuts)

![assemble_17](../../images/blog/assemble_17.jpg)

4. Put the orange pi on it's upper tpu with the screw entering the m2.5 nuts of the upper tpu from 02.4

![assemble_18](../../images/blog/assemble_18.jpg)

Note that the sd card slot is accesible if needed !

### 02.8 // Fit the camera before closing the front

**What you need:**

- 1 × Caddx Ratel 2
- 2 × carbon camera side plates
- The camera screws and washers
- The camera cable

**Assembly:**

1. Attach the two side plates symmetrically to the camera with its screws and washers.
    ![assemble_19](../../images/blog/assemble_19.jpg)
2. Position the camera assembly in the front cage while the front is still open.
4. Check that the camera can be tilted but hold well in it's position.

    ![assemble_20](../../images/blog/assemble_20.jpg)


### 02.9 // Mount the VTX above the frame

**What you need:**

- 1 × SpeedyBee TX800 and its harness
- 1 × TrueRC video antenna
- 8 × M3 nuts
- use the long mounting screws of the back installed in step 02.6


**Assembly:**

1. Put the antenna  on the vtx antenna connector
    ![assemble_21](../../images/blog/assemble_21.jpg)
2. Fit the four nuts onto the long screws to form a raised mounting position.
3. Position the VTX on its mounting points without letting the PCB contact bare conductive hardware.
    ![assemble_22](../../images/blog/assemble_22.jpg)
4. Add the nuts on top of it
    ![assemble_23](../../images/blog/assemble_23.jpg)


### 02.10 // Add the flight stack

**What you need:**

- 1 × Skystars FC + ESC stack
- 4 × M3 nylon nuts

![assemble_24](../../images/blog/assemble_24.jpg)

**Assembly:**

1. Position the ESC first on the long screws
    ![assemble_25](../../images/blog/assemble_25.jpg)
2. Position the FC on the corresponding stack mounting points.
3. Fit the nylon nuts without crushing too much the soft mounts.
    ![assemble_26](../../images/blog/assemble_26.jpg)


### 02.11 // Fit the RP4TD above the VTX

**What you need:**

- 1 × RadioMaster RP4TD
- 1 × printed TPU receiver cradle + the tpu retainer
- The two receiver antennas connected to the receiver
- 4 × M3 nuts

![assemble_27](../../images/blog/assemble_27.jpg)

**Assembly:**

1. Fit the cradle above the VTX using the long mounting screws.
2. Fit the nuts to sandwich it, it's not that easy so i used a tweezers
3. Put the receiver in its cradle and close it with the tpu retainer (do not glue it yet as it still need to be soldered)

![assemble_28](../../images/blog/assemble_28.jpg)


### 02.12 // Position the RUSHFPV board

**What you need:**

- 1 × RUSHFPV PFB Lite
- Its capacitor
- The transparent protective sleeve (will be used later after soldering)
- Red and black leads (will be used later after soldering)

![assemble_29](../../images/blog/assemble_29.jpg)

**Assembly:**

1. Test-fit the filter board at the front of the stack, behind the camera.
2. Leave the electrical connections and final restraint for the soldering stage the filter was still effectively floating during my dry fit but well use tapes to block it

![assemble_30](../../images/blog/assemble_30.jpg)


### 02.13 // Fit the upper carbon plate

**What you need:**

- 1 × upper carbon plate
- 2 × M3 × 10 mm screws

![assemble_31](../../images/blog/assemble_30.jpg)

**Assembly:**

1. Place the upper plate over the frame and align it with the spacers.
2. Fit the two screws at the rear-middle spacers for this dry-fit stage.


### 02.14 // Assemble the GNSS mast

**What you need:**

- 1 × HGLRC M100-5883 and its cable
- The printed TPU mast and retainer
- 2 × M2 × 12 mm screws
- 2 × M2 nuts
- 2 × M2 washers
- 4 × M3 × 12 mm frame screws
- 4 × M3 washers

![assemble_32](../../images/blog/assemble_32.jpg)

**Assembly:**

1. Pass the GNSS cable through the mast before closing the assembly.
    ![assemble_33](../../images/blog/assemble_33.jpg)
2. Position the GNSS module in its printed support.
3. Return the printed part and fit the retainer using the two M2 screws and nuts.
    ![assemble_34](../../images/blog/assemble_34.jpg)
4. Attach the mast to its frame mounting points with the four M3 screws and washer.
    ![assemble_35](../../images/blog/assemble_35.jpg)

### 02.15 // Install the antenna bridge, at last

**What you need:**

- 3 × printed TPU pieces (the bridge and two retainers)
- 4 × M2 × 8 mm screws
- 4 × M2 washers
- 4 × M2 nuts
- 6 × M3 washers
- 2 × M3 × 12 mm screws

![assemble_36](../../images/blog/assemble_36.jpg)

**Assembly:**

1. Position the antenna bridge on the frame and check the alignment of the two attachment points.
2. Place the two radio antennas in their respective supports and fit the retainers using the M2 hardware.
3. Slide the video antenna through its own opening without forcing to much, but i had to bend it a little.
4. Fit the M3 screws and the washers.
5. Check that the frame remains straight, the antenna cables are not pinched and nothing can enter the propeller arcs.

It's a fiddly fit. I had to add washers because the frame was pulling slightly out of shape around the VTX/receiver mounting screws. Those screws probably deserved a few millimetres less length as said before.

![assemble_37](../../images/blog/assemble_37.jpg)

### 02.16 // GG you got it !

You've done your first build ! final fit without soldering looks like that :

![assemble_38](../../images/blog/assemble_38.jpg)

Now that you are confortable with building it feel free to use it again after reassemble/reparation or wathever

