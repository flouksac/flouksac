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

I'd never done much serious CAD or 3D printing. In theory, drawing a foot or an antenna holder sounds like a small job. I went through **fourteen versions** of the TPU parts in FreeCAD. It was hell. Every iteration solved one problem and revealed another... 

I started with the feet, then the GNSS mast and the radio supports. The Orange Pi tray had to fit to the millimetre. Getting the antenna supports to merge smoothly with the frame was probably the most irritating part of the modelling. I wanted parts that could be printed reliably, survive ordinary handling and come back off the drone when I needed to repair something.

Seeing the assembly gradually take shape was still fucking satisfying. Here is a showcase of my 3D design as it deserves its own set of screenshots, with the earlier versions side by side so you can see why I changed them.

At first, I had to extrude the 7" arms as the 3D model of the frame came with 5" arms.

The model originally looked like this:

![5arm](../../images/init_3D_with_5_arm.webp)

After adding 8 mm of material to the extrusion of the 7-inch arms:

![7arm](../../images/arms_3D.webp)

Then I added some custom motors I had made, but they were ugly and inaccurate. At this point, the drone was starting to take shape.

![3dinit](../../images/3D_init.webp)

I then modelled the first TPU part, an RP4TD holder, but the holes weren't the right size.

![rp4td](../../images/rp4td_support_init_3D.webp)

Then, as my 3D file kept growing and the file tree was becoming an ugly mess,

I reached an intermediate version, but the antenna holder was still fragile and I wanted to make it stronger.

![interm](../../images/3D_interm.webp)

And then, I got it! I got my first final version I could print! It isn't perfect, but it's still good enough and totally usable!

![final](../../images/final_3D.webp)

![final2](../../images/final_3D_below.png)

It took me soooooo long. Between the time I started the project and when I finished my design, it took weeks, as I'm not proficient with FreeCAD and ended up with a lot of corrupted files...

Shout-out to this piece that gave me nightmares

![antenna](../../images/nightmare.png)

Luckily, I found many of my components on various 3D websites (my RP4TD, my camera, my VTX, and much more).

I've put the 3D files on GitHub here: https://github.com/flouksac/tpu_drone_7

I can't put the FreeCAD file on GitHub as it's too fat, but I'll find a way with Proton Drive or whatever...

EDIT, it is now on proton drive : https://drive.proton.me/urls/PDTEYKD1KR#58fHkQJKMsUU

Once the 3D design was done, I asked my colleague to print it. Happily, he agreed, and he already had some TPU filament he'd never used, so it was a good test for both of us. I know he has a Bambu Lab printer, but I'm not sure which model. It took two or three iterations to get everything looking correct.

![printing](../../images/printing.png)

I removed the last supports, and it looks like this!

![tpu](../../images/blog/tpu.jpg)

You can see how well they fit!

![tpu](../../images/blog/tpu_fit.png)

Thanks again to him!

## 01 // Tools, components and fasteners

To build my drone, I already had some tools (screwdriver/multimeter/borrowed soldering iron), as well as all the stuff I received.

From the 3D design stage, I wanted everything to be built using the same screw kit, with only M2, M2.5 and M3 screws + some nylon nuts of the same diameters. I also used the Source One screws and my custom TPU prints.

Here are the tools I'll be using to build the drone:

The soldering iron kit + flux, braid, solder...

![iron](../../images/blog/iron.png)

My old precision screwdriver kit, which I got when I was around 12 years old and following iFixit videos to repair my parents' phones.

![screwdriver](../../images/blog/screwdrivers.png)

The 8 mm Gemfan socket ratchet wrench for propeller nuts: 

![wrench](../../images/blog/wrench.png)

A pair of cutting pliers to strip the silicone insulation off wires and cut things: 

![cut](../../images/blog/cut.png)

And my multimeter, which someone gave me many years ago and which I've barely ever touched because I've rarely had the occasion to use it.

![multimeter](../../images/blog/multimeter.png)

For the fasteners, here are the two kits: 

The screws and washers I use (I didn't touch the metal nuts that came with them because I prefer nylon ones, as they're insulated and I guess they'll handle vibrations better):

![screw](../../images/blog/screw.png)

My nylon nuts:

![Some of the M-series fasteners from my orders](../../images/blog/ecrou.webp)

I also prepared every piece I had available (this was before receiving my last order).

![preparation](../../images/blog/preparation.jpg)

## 02 // Assembly

Here's my recipe for assembling the Source One with my custom TPU parts. I've split it into fifteen steps, with the parts and screws you need at the beginning of each one. I'm starting with a mechanical dry fit, with the batteries disconnected and the propellers off. Some of these parts will come off again when I get to the soldering.

### 02.1 // Assemble the lower frame

**What you need:**

- 4 × 7-inch carbon arms of the Source One frame
- 2 × lower chassis carbon plates
- 1 × central arm-retaining X piece
- 4 × M3 × 30 mm screws (outer/central positions) (these ones come with the stack)
- 4 × M3 × 12 mm screws (inner/central positions)

**Assembly:**

1. Lay out the lower plates, arms and central retaining piece.

    ![assemble_1](../../images/blog/assemble_1.jpg)
2. Position the four arms between the corresponding plates, paying attention to the front and rear of the plate in contact with the stack (the one with silver inserts).
3. Align the eight main attachment holes.
    ![assemble_2](../../images/blog/assemble_2.jpg)
4. Insert the four longer and four shorter screws in their positions, checking the lengths against the actual thickness of the assembled plates.
5. Tighten the assembly evenly once everything is aligned.

It should look like this from the front and below: 

![assemble_3](../../images/blog/assemble_3.jpg)

![assemble_4](../../images/blog/assemble_4.jpg)

### 02.2 // Mount the motors and TPU feet

**What you need:**

- 4 × EMAX ECO II 2807 motors
- 4 × printed TPU feet
- 16 × M3 screws (14 mm initially planned; I had 16 mm screws available, so I used a sandwich of washers and a nut)
- 16 × M3 nylon nuts
- 32 × M3 washers, 0.5 mm thick

![assemble_5](../../images/blog/assemble_5.jpg)

**Assembly:**

1. Prepare the screws with nuts and washers if they are too long (warning! The screws should never touch the copper windings of the motors!!!)
    ![assemble_6](../../images/blog/assemble_6.png)
2. Install the fasteners and washers.
3. Check every motor individually.

![assemble_7](../../images/blog/assemble_7.jpg)

### 02.3 // Install the front standoffs

**What you need:**

- 4 × M3 × 30 mm spacers
- 4 × M3 × 10 mm screws
- The previously assembled frame

![assemble_8](../../images/blog/assemble_8.jpg)

Take only the longest standoffs for now (the ones on the left of the picture, and do not use the ones on the right yet).

**Assembly:**

1. Position the four spacers at the front of the lower frame (where there is a gap for the carbon plate holding the camera).
2. Attach the support and spacers with screws.

It should look like this 

![assemble_9](../../images/blog/assemble_9.jpg)

### 02.4 // Prepare the Orange Pi upper TPU support 

**What you need:**

- The upper Orange Pi TPU support
- 4 × M3 × 12 mm screws
- 4 × M2.5 nylon nuts

![assemble_10](../../images/blog/assemble_10.jpg)

**Assembly:**

1. Insert the captive nuts into the TPU holes while they are accessible.
2. Insert the screw like this: 

![assemble_11](../../images/blog/assemble_11.jpg)

### 02.5 // Install the rear spacers and Orange Pi TPU support

**What you need:**

- 4 × M3 × 30 mm screws
- The tray prepared in the previous step
- 4 × M3 × 12 mm screws (they are the same nuts as before, sorry for the difference in the screenshot)

![assemble_12](../../images/blog/assemble_12.jpg)

**Assembly:**

1. Put the four rear screws back into the Orange Pi upper TPU support as before if they have fallen out.
2. Align the prepared tray with its mounting points.
3. Insert the screws with the TPU between the screw heads and standoffs, sandwiching the frame.

Make sure you inserted the nuts into the TPU in the previous step (02.4), because two of these four nuts are no longer accessible and will be used to attach the lower Orange Pi TPU support.

![assemble_13](../../images/blog/assemble_13.jpg)

### 02.6 // Prepare the VTX and receiver mounting points

**What you need:**

- 4 × long M3 screws (24 mm at most, because mine came with the stack but are a millimetre too long, so if you have 22 mm screws, even better)
- 4 × M3 washers
- 4 × M3 nylon nuts

![assemble_14](../../images/blog/assemble_14.jpg)

**Assembly:**

1. Identify the four mounting points shared by the upper Orange Pi/frame arrangement and the future VTX/receiver support.
2. Insert the long screws and fit their washers, then the TPU, then the frame and nuts.

![assemble_15](../../images/blog/assemble_15.jpg)

### 02.7 // Mount the Orange Pi

**What you need:**

- 1 × Orange Pi Zero 2W
- The lower TPU plates
- 4 × M2.5 × 16 mm screws
- 8 × M2.5 nuts (replace the washers in the photo with nuts, my bad)

![assemble_16](../../images/blog/assemble_16.jpg)

**Assembly:**

1. Position the Orange Pi inside the box. With the holes, it's easy.
2. Insert the screws into the holes. 
3. Tighten the nuts on the screws to sandwich the Orange Pi. In this photo, there is only one nut per screw, but I ended up using two on each screw (replace the washers with nuts).

![assemble_17](../../images/blog/assemble_17.jpg)

4. Put the Orange Pi on its upper TPU support, with the screws going into the M2.5 nuts in the upper TPU support from step 02.4.

![assemble_18](../../images/blog/assemble_18.jpg)

Note that the SD card slot is accessible if needed!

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
3. Check that the camera can be tilted but stays firmly in position.

    ![assemble_20](../../images/blog/assemble_20.jpg)

### 02.9 // Mount the VTX above the frame

**What you need:**

- 1 × SpeedyBee TX800 and its harness
- 1 × TrueRC video antenna
- 8 × M3 nuts
- Use the long rear mounting screws installed in step 02.6

**Assembly:**

1. Connect the antenna to the VTX antenna connector.
    ![assemble_21](../../images/blog/assemble_21.jpg)
2. Fit the four nuts onto the long screws to form a raised mounting position.
3. Position the VTX on its mounting points without letting the PCB contact bare conductive hardware.
    ![assemble_22](../../images/blog/assemble_22.jpg)
4. Add the nuts on top of it.
    ![assemble_23](../../images/blog/assemble_23.jpg)

### 02.10 // Add the flight stack

**What you need:**

- 1 × Skystars FC + ESC stack
- 4 × M3 nylon nuts

![assemble_24](../../images/blog/assemble_24.jpg)

**Assembly:**

1. Position the ESC on the long screws first.
    ![assemble_25](../../images/blog/assemble_25.jpg)
2. Position the FC on the corresponding stack mounting points.
3. Fit the nylon nuts without crushing the soft mounts too much.
![assemble_26](../../images/blog/assemble_26.jpg)

### 02.11 // Fit the RP4TD above the VTX

**What you need:**

- 1 × RadioMaster RP4TD
- 1 × printed TPU receiver cradle + the TPU retainer
- The two receiver antennas connected to the receiver
- 4 × M3 nuts

![assemble_27](../../images/blog/assemble_27.jpg)

**Assembly:**

1. Fit the cradle above the VTX using the long mounting screws.
2. Fit the nuts to sandwich it. It's not that easy, so I used a pair of tweezers.
3. Put the receiver in its cradle and close it with the TPU retainer (do not glue it yet, as it still needs to be soldered).

![assemble_28](../../images/blog/assemble_28.jpg)

### 02.12 // Position the RUSHFPV board

**What you need:**

- 1 × RUSHFPV PFB Lite
- the stack capacitor
- The transparent protective sleeve (will be used later after soldering)
- Red and black leads (will be used later after soldering)

![assemble_29](../../images/blog/assemble_29.jpg)

**Assembly:**

1. Test-fit the filter board at the front of the stack, behind the camera.
2. Leave the electrical connections and final restraint for the soldering stage. The filter was still effectively floating during my dry fit, but we'll use tape to hold it in place.

![assemble_30](../../images/blog/assemble_30.jpg)

### 02.13 // Fit the upper carbon plate

**What you need:**

- 2 scratch ! (post edit)
- 1 × upper carbon plate
- 2 × M3 × 10 mm screws

![assemble_31](../../images/blog/assemble_31.jpg)

**Assembly:**

1. (post edit) Remove the brand layer of the scratch if it doesn't fit the gap of the frame
    ![remove_scratch](../../images/blog/remove_scratch.jpg)
2. (post edit) position the scratches inside the gaps, pull them with a plier if it's too difficult
    ![position_scratch](../../images/blog/position_scratch.jpg)
3. (post edit) it should looks like that : 
    ![position_scratch2](../../images/blog/position_scratch2.jpg)

4. Place the upper plate over the frame and align it with the spacers.
5. Fit the two screws at the rear-middle spacers for this dry-fit stage.
 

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
3. Turn the printed part over and fit the retainer using the two M2 screws and nuts.
    ![assemble_34](../../images/blog/assemble_34.jpg)
4. Attach the mast to its frame mounting points with the four M3 screws and washers.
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
3. Slide the video antenna through its own opening without forcing it too much, though I had to bend it a little.
4. Fit the M3 screws and the washers.
5. Check that the frame remains straight, the antenna cables are not pinched and nothing can enter the propeller arcs.

It's a fiddly fit. I had to add washers because the frame was pulling slightly out of shape around the VTX/receiver mounting screws. Those screws probably deserved a few millimetres less length as said before.

![assemble_37](../../images/blog/assemble_37.jpg)

### 02.16 // GG, you got it!

You've done your first build! The final fit without soldering looks like this:

![assemble_38](../../images/blog/assemble_38.jpg)

![drone_done_no_solder](../../images/blog/drone_done_no_solder.png)

Now that you're comfortable building it, feel free to use this guide again for reassembly, repairs or whatever.

### 02.17 // Edit: Motor cable holders

I ordered eight 4 cm cable holders with 3M adhesive backing.

![assemble_39](../../images/blog/adhesives.jpg)

You just need to take two of them for each arm and slide the motor wires through them. Don't stick them to the arms yet, though. Do it after soldering so you can still move the wires around.

![assemble_40](../../images/blog/installation_of_adhesive.jpg)


## 03 // Disassemble just enough to solder

Once the mechanical dry fit is convincing, a few components have to come off again to expose the pads and make room for the soldering iron. 

### 03.1 // First real solder joint, and the biggest one!

I'm starting with the ESC. I remove it completely from the drone, which means removing the GPS and the drone's plate first, detaching the antenna TPU support and also removing the FC. 

I put a bigger tip on the soldering iron because we're targeting the two biggest pads! 

This time, I want to be as quick as possible. The faster I am, the less I risk messing up the ESC... 

I started by cleaning the ESC with some isopropyl alcohol spray and a cotton swab. 

Then I re-tinned the XT60 cable with solder, as I didn't know if the existing solder would stick well to mine.

![wire solder](../../images/blog/solder_on_wire.jpg)

I then applied solder to the big pads with the soldering iron to create a decent blob!

And then... Everything went to shit... 

![miss](../../images/blog/mistake_1.png)

I'm still not sure what happened... I'd practised for hours, my solder joints looked nice and I was ready for the big test.

I had the same solder, the same temperature, the same tip, but it didn't wet well. 

I check that everything was still find with my params on the practice board and did two pads well directly and tin was easy to work with

![practice_starting_looking_nice](../../images/blog/practice_starting_looking_nice.jpg)

The solder crystallised super duper fast, and my iron wasn't melting the solder at all after that big poop on the pad... but my iron was hot! 370°C, which should be enough. 

I even raised it to 400°C, but nothing worked, it wouldn't melt!!! I have two hypotheses. As the pads are enormous, they may have acted like a heatsink, transferring the heat from my iron through the copper and cooling the tip faster than it could heat back up... 

The second hypothesis is linked to that because i borrowed a cheap 60 W soldering iron, which isn't that great, and I think it can't stay hot long enough or heat back up fast enough either. 

The more I tried to remelt this shitty blob of solder, the less it wanted to melt. I added a lot of flux again and again, but it didn't melt. 

I managed to remove it as if it hadn't adhered to the pad at all, so I thought there might have been oxidation, but realistically, with a new ESC, a new tip and proper cleaning, it makes no sense! 

While i'm editing it now, if only i had stopped right now... i wouldn't have spend hours of struggle

![result mistake](../../images/blog/mistake_1_result.jpg)

After removing the shitty blob of solder and changing the tip, I made another one! \
I thought it was because I hadn't wetted the tip of my soldering iron enough, but it was even worse. 

![mistake 2](../../images/blog/mistake_2.jpg)

I tried to remove some of the solder with the copper braid, but it didn't soak it up, it just stuck to it. 

![mistake 2.5](../../images/blog/mistake_2_5_result.jpg)


Removing it was quite hard, but after a while, I managed to melt it and remove two-thirds of the solder. 

![mistake 2.5](../../images/blog/mistake_2_result.jpg)

Their is still tin i can't remove with my iron, between each try i let the board to cool but the very end i didn't sucess to remove that painfull tin...

For the first mistake i use an already big soldering head, and an even bigger for the second one but it changes nothing at all...

![mistake tip](../../images/blog/tip_i_use_mistake_1to2.jpg)

I was really depressed, feeling the gap between training and doing it for real was hard. I asked to cryptolok for some help and recommendations, and he genuinely helped, as did the colleague who helped me with the 3D printing. I'm going to his house tomorrow to finish soldering the drone, as he has a 90 W soldering iron + solder containing lead, which should help me make better solder joints... 

I really hope I didn't burn the ESC's components, as the temperature was high for a long time while I was trying to remove the bad solder...  

I'll update this part tomorrow. 

------

Here's tomorrow's update...

Well...

I packed everything in a cardboard box, carefully put the drone in my backpack and took a Bolt to spend several hours at my colleague's place and (🥁🥁🥁🥁🥁🥁)... \
It didn't solve the issue... We practised soldering for a few hours, but just like my team's soldering iron, his was cheap too (both cost around €25, I guess), and we didn't manage to melt the solder correctly on the ESC (even with the 2 soldering iron on a single pad). I really hope the ESC didn't get too hot, but this thing seems to be a "brave bête"...

After struggling for 4 hours and trying everything, I packed my cardboard box again, rebuilt my drone and went back home...

Nearly the same progress as yesterday, but now we know for sure what the issue is. Even with his tin/lead solder, it didn't work, so we're sure it's a question of bad soldering irons. The good thing about this day was that we managed to change the position of the bridge on the FC without heating it too much!

I'll add a picture of it soon...

So what can we do next after these two failures?

I placed some last orders on Amazon and La Caméra Embarquée (PLEASE, THIS TIME, DO NOT TAKE 4 WEEKS FOR A SINGLE NATIONAL DELIVERY OR I'LL COME AT YOUR SHOP DIRECTLY BY TGV).

I ordered a 200 W mega-giga soldering iron station on Amazon that heats up to 450°C in 1 or 2 seconds for €107 (it's actually my Christmas gift from my parents)... I'll be able to melt any solder now, for sure (with a smile this time).

It comes with C245 tips, which are way, way, way better than the ones my colleague and I had.

I also ordered some tin/lead solder from Team BlackSheep on La Caméra Embarquée, along with some goodies (three-blade and two-blade propellers, a fire-resistant bag to sleep well with my new artisanal Kaëlion Énergie battery, some zip ties and 8 adhesive motor cable holders to reach the €49.99€ free shipping threshold).

I also bought a third hand on Amazon for 17€ to help me with wire management, etc...

Big shoutout to my parents for the soldering iron and to my colleague and his girlfriend, who welcomed me, totally lost, on a Sunday!

Once I get everything, I'll update the soldering process!

------

Again, new updates ! i receive my orders !

Initialy i wanted to follow theses steps for soldering, so if you feel you're skilled enough to do it blindfolded with my schematic from Part 05 in mind. Here it is :

- XT60 positive and negative cables onto the ESC
- Capacitor with the 18 AWG cables onto the same pads as the XT60 cables
- The four motors, with their three cables each, onto the ESC
- VTX bridge on the bare FC (which is done!!!)
- VTX onto the FC
- Camera onto the FC
- Radio receiver
- Orange Pi
- GPS

If I'm right, there are about ~45 things to solder in total (if we count each extremity of the wires), plus the two bridges!

Now, let me show you my setup and the latest items I ordered.

From La Caméra Embarquée:

- Two sets of propellers (4 × black Gemfan three-blade 7x3.7x3 at 4.50€ and 4 × white Gemfan two-blade 7x3.5x2 at 2.90€).
- Some 60% tin / 40% lead solder from Team BlackSheep at 9.90€ (leaded solder is so much easier to melt and work with, it's a game changer!).
- A bag of 100 black nylon zip ties at 2.25€.
- Two kits of four adhesive motor cable holders at 4.80€ each, instead of using electrical tape for holding the motor cables.
- A fire-resistant bag to store my battery at 21€.

And from Amazon:

- The WEP 982D-SE 200 W precision soldering station at 103€ during Black Friday (122€ normally), which comes with seven C245 soldering tips (which are so much better than the shitty ones I had before). This soldering iron heats up so fast!!! In just one or two seconds, it goes from room temperature to 410°C. I can finally melt solder even on components that dissipate a lot of heat, like the ESC. With the combination of a good soldering iron, good no-clean flux and good solder, it was a pleasure to work with ! I spent hours soldering, and my solder joints got cleaner and cleaner, from the biggest ones to the smallest ones.
- I also bought a helping hands tool with a magnifying glass and four flexible arms for 17€.
- I ordered a small USB-C fan to use it as a fume extractor to suck away the fumes while soldering: [Amazon link](https://www.amazon.fr/dp/B0GY4BN4YX?ref=ppx_yo2ov_dt_b_fed_asin_title) at 25€.

In exchange for three beers and one of my soldering practice PCBs, my colleague gave me a 3D-printed vice. It turned out to be really handy when soldering the capacitor, as it's cylindrical and my helping hands tool wasn't particularly good at holding it.

So, these last orders cost me around 195€. I'll add them to part 02 to update the total cost of the build, but I'm not motivated enough to edit it right now ahah.

A quick photo of my setup before I show you how I soldered all this shit :

![solder setup](../../images/blog/setup_solder.jpg)

Also i put the recap of the wiring schema 

![schema](../../images/schema_soc.png)

### 03.2 // Preparation of the ESC

For the ESC, the capacitor and the motors, I used a C245-3C tip, which is one of the largest tips I have. It makes it easier to melt larger amounts of solder, especially since we don't need much precision for this part.

Here's the ESC with the shitty solder joints from my previous attempts:

![shitty esc](../../images/blog/shitty_ecs.jpg)

I finally managed to tin the pads properly with my new soldering iron!

![not shitty esc](../../images/blog/not_shitty_ecs.jpg)

Then I soldered the wires like this after tinning them:

![esc soldered](../../images/blog/esc_soldered.jpg)

I did another dry fit to check the wire positioning. I actually made a small mistake on my first attempt: the red positive wire was too far off-centre, so I had to reheat the joint and move it closer to the centre.

![esc fit after soldering cables](../../images/blog/esc_fit.jpg)

### 03.3 // Installation of the capacitor on the ESC

For this part, I used the 3D-printed vice I mentioned earlier, which my colleague gave me.

![etaux_capacitor](../../images/blog/etaux_capacitor.jpg)

The first two solder joints secure the PCB with the diodes to the capacitor. I also tinned the wires.

![prep_capacitor](../../images/blog/prep_capacitor.jpg)

Then I soldered the wires to each lead of the capacitor, connecting them to the PCB as neatly as possible. I should have kept everything a bit more compact and the exposed leads shorter. It's not too bad, though, as long as everything is properly insulated and nothing comes into contact with the frame.

![prep_capacitor2](../../images/blog/prep_capacitor2.jpg)

I had two pieces of heat-shrink tubing to insulate the assembly from the frame. The first one was quite small, so I only used it to cover the PCB.

![prep_capacitor3](../../images/blog/prep_capacitor3.jpg)

Then I used the second one to hold the wires alongside the capacitor and wrap the whole assembly together.

![prep_capacitor4](../../images/blog/prep_capacitor4.jpg)

Once the capacitor was in place, I fitted the ESC above it to check that nothing was interfering with it and to work out where to cut the wires.

![fit_under](../../images/blog/fit_under.jpg)

I tinned the wires after cutting them to length.

![prep_capacitor5](../../images/blog/prep_capacitor5.jpg)

I held everything in place with my helping hands tool.

![prep_capacitor6](../../images/blog/prep_capacitor6.jpg)

Then I tinned the pads...

![prep_capacitor7](../../images/blog/prep_capacitor7.jpg)

And soldered everything together as shown below.

![prep_capacitor8](../../images/blog/prep_capacitor8.jpg)

Once everything was soldered, I did another dry fit.

![fit_under2](../../images/blog/fit_under2.jpg)

### 03.4 // Soldering the motors

As mentioned in my earlier edit, I now have adhesive motor cable holders. I didn't stick them to the arms yet, as it's much easier to work when I can still move the wires around.

![motor_adhesiv](../../images/blog/motor_adhesiv.jpg)

Then I cut the wires of the first motor to length and tinned them.

![motor_cut_prep](../../images/blog/motor_cut_prep.jpg)

I soldered the first motor...

![motor_soldered1](../../images/blog/motor_soldered1.jpg)

And followed the same pattern for the remaining three.

![motor_soldered_all](../../images/blog/motor_soldered_all.jpg)

### 03.5 // Cleaning up the VTX solder bridge on the FC

For the remaining solder joints, I used a C245-S1 tip, which is similar to a C245-1 but with an angled shape that makes tinning wires and precision soldering much more comfortable.

I'd already done this part with my colleague, but I cleaned up the solder bridge even further with my new soldering iron, and it went perfectly ;)!

![clean bridge](../../images/blog/clean_bridge.jpg)

### 03.6 // Soldering the VTX

Soldering the VTX was also pretty straightforward. I just followed my wiring diagram, paying attention to the UART connections.

As with all the following components, I cut the wires to length and tinned both the wires and the pads beforehand. It makes everything much easier to work with!

![solder](../../images/blog/solder_vtx.jpg)

### 03.7 // Soldering the camera onto the FC

As usual, I cut the wires to length and tinned both the wires and the pads.

![prep_cam](../../images/blog/prep_cam.jpg)

Then I soldered everything according to my wiring diagram from part 05.

![prep_cam2](../../images/blog/prep_cam2.jpg)

### 03.8 // Installing the radio receiver

The radio receiver was pretty much the same as the camera, except that I had to solder the wires at both ends.

![prep_radio](../../images/blog/prep_radio.jpg)

![prep_radio2](../../images/blog/prep_radio2.jpg)

![solder](../../images/blog/solder_radio.jpg)

I ended up using a zip tie because my 3D-printed TPU closer was too flexible and didn't hold the radio receiver firmly enough.

![install](../../images/blog/install_radio.jpg)

### 03.9 // Connecting the Orange Pi to the FC

I had a lot of trouble with the M2.5 screws... I had to use a pair of pliers to remove them because their heads were already stripped after just one installation... So I replaced them with brand-new ones but they are still shitty.

I also made a small mistake and put solder to the wrong pin. I didn't caused any harm i guess. I really had to pay attention here because I was soldering from the opposite side of the board compared to my wiring diagram, so everything was mirrored.

Tinning the 2 UART pins and ground. No 5 V needed ! I tin the pins : PI5/PI6 and ground 

![orange_solder_prep](../../images/blog/orange_solder_prep.jpg)

Installing the wires.

![orange_solder_prep2](../../images/blog/orange_solder_prep2.jpg)

Mounting the Orange Pi back onto the frame and adjusting the wire lengths.

![orange_solder_prep3](../../images/blog/orange_solder_prep3.jpg)

Soldering the Orange Pi wires to UART2 on the FC.

![orange_solder_prep4](../../images/blog/orange_solder_prep4.jpg)

### 03.10 // The last component: soldering the GNSS

First, I cut off one end of the GNSS adapter cable.

![gps_prep](../../images/blog/gps_prep.jpg)

Tinning the wires.

![gps_prep2](../../images/blog/gps_prep2.jpg)

Soldering them.

![gps_prep3](../../images/blog/gps_prep3.jpg)

Finally, I routed the cable through the frame so I could plug it into the GNSS module.

![gps_prep4](../../images/blog/gps_prep4.jpg)

### 03.11 // Soldering is Done !

Now that soldering is done i will create a bonus part for p06 checking up everything and preparing the drone to flight !


<!-- 

---------------------------------------------

## 04 // Power and radio checks before propellers

TODO multimeter check ...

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

## 05 //

TODO battery charging tutorial

I noticed a VTX bridge on the FC that I need to remove... 

TODO refer to the new edit of Part 03 for ArduPilot settings

TODO tutorial on linking the drone to the radio and FPV headset

TODO show how to record fpv

TODO how to assign actions on the RadioMaster

TODO add simulator

TODO buy a scale to measure the weight

## 06 // CoG, real mass and the final photos

I'll measure the centre of gravity with the battery, Orange Pi powerbank and the hardware actually fitted. The current spreadsheet predicts **1,305.12 g before the allowance**, **1,535.44 g including 15% reserved final mass**, but none of that replaces weighing the assembled drone.

The final article should have the photographed build from **top, bottom, front, rear and sides**, close-ups of the stack, GPS and antennas, and a FreeCAD exploded view matching the real fasteners. I also want to compare the printed CAD mass with the actual TPU pieces and see where my fourteen revisions ended up.

TODO IMAGE: complete aircraft views, a kitchen-scale reading and a final annotated FreeCAD-to-reality comparison. -->