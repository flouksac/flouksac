---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 02"
date: 2026-09-18
draft: false
deck: "Engineering the Build: how I chose the hardware for a 7-inch drone, and what it cost me."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 2
---

{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.

{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
The actual hardware I ordered for the seven-inch build, the compromises behind the frame, electronics and two-battery architecture, and what the shopping list cost me. Two reusable planning tools are available for you too: a mass budget and a power budget. The article ends with my own BOM.

{{< /callout >}}

## 00 // An expensive collection of small decisions

As described in the previous articles, my goal is to build a 7-inch quadcopter with a companion computer capable of performing different RF assessments against IT and, eventually, OT environments. \
I'm starting in my comfort zone with Wi-Fi pentesting, rogue AP / Evil Twin experiments and Bluetooth. That means carrying antennas, wireless adapters, possibly a USB hub or custom PCB, a separate power subsystem and a fair amount of TPU, screws, straps and zip ties.

For this first attempt, I wanted a large enough quad to have some freedom with weight and component placement. \
I haven't reached the stage of miniaturization, where I want to fight over every cubic millimetre to fit something else inside the frame. \
The 7-inch format also made sense for the kind of flying I have in mind (stable, relatively slow cruising).

My requirements were fairly straightforward:
- Easy to build, repair, reproduce and modify.
- Long-range-oriented geometry, good GNSS, a good radio link and stable flight since I'm not planning to spend my afternoons doing loopings.
- Motors powerful enough to lift the additional electronics without wasting power too much.
- A flight controller compatible with ArduPilot, with enough interfaces to send telemetry to my Orange Pi.
- Preferably open-source or properly documented hardware, ideally with CAD files already available somewhere online.

As mentioned before, I sometimes write/adjust these articles long after making the decisions they describe. \
I'd already selected and ordered the components and finished modelling the custom parts in FreeCAD by the time I started cleaning up these notes. \
Some purchases were made months earlier, so I remember certain choices very clearly. For the others, I'm digging through shopping history and old notes to recover my choices. \
After enough separate orders, I lost track of the cost. I had to reconstruct the bill from receipts and old shopping carts.

The mass and power spreadsheets did an important job in my shaping of the build. Before I get into the individual parts, here's a small spoiler of my haul:

![Components and packages collected for the seven-inch build](../../images/blog/haul.webp)

## 01 // Mass budget

In the previous article, I introduced the concept of **thrust-to-weight** ratio. \
The mass budget is closely related to it. It's the list of everything your drone has to carry, with an estimated weight for each item.
Add everything together and you get your estimated all-up weight (AUW). You can then compare that number with the thrust available from your motor and propeller combination.

Mass wasn't my first concern when selecting the components. I chose a 7-inch, long-range-oriented frame precisely because I wanted room to experiment with payloads. On a smaller aircraft, I'd have been much stricter about every gram from the beginning. Maybe on a future build, who knows ? ;).

I still recommend making a spreadsheet before placing orders. \
Put the mass quoted by the manufacturer next to the average mass of similar components if you're comparing options.
When you look at a single GNSS module or antenna, a few grams seem insignificant. Add the mounts, wires, four motors, the companion computer, the frame and the battery, and the total starts looking very different.

Here's the template I used for thinking through the complete build. I kept the optional payload items in it because the whole point of this drone is being able to change the equipment it carries.

| Component | Selected or planned reference | Quantity | Weight | Comparison 7-inch build (g) |
| ---------------------- | ------------------------------- | ---------- | ---------------------- | ------------------------------------------------------- |
| Frame |  | 1 |  | 207.16 g |
| Motors |  | 4 |  | 195.52 g |
| Propellers |  | 4 |  | 31.08 g |
| Backup propellers |  | 0 or 4 |  | 31.08 g (4 standard props; spare set excluded) |
| ESC |  | 1 |  | 14.63 g |
| FC |  | 1 |  | 8.25 g |
| GNSS with compass |  | 1 |  | 7.95 g |
| RC receiver |  | 1 |  | 1 g |
| RC antennas |  | 2 |  | — |
| VTX |  | 1 |  | 6.04 g |
| FPV Camera |  | 1 |  | 7.95 g |
| Video antenna |  | 1 |  | 8.00 g |
| Main battery |  | 1 |  | 451.04 g |
| Companion computer |  | 1 |  | 17.40 g |
| TPU parts | Your own 3D models for feet, mast, antenna, radio support, feet and payload mounts... | — |  | ≈ 80 g |
| Wi-Fi pentesting hardware |  | 0-1 |  | ≈ 50 g |
| Bluetooth pentesting hardware |  | 0-1 |  | ≈ 2 g |
| SDR / HackRF-type board |  | 0-1 |  | ≈ 100 g |
| Companion battery |  | 1 |  | ≈ 220 g |
| Power filter |  | 1 |  | ≈ 2 g |
| Wiring |  | — |  | ≈ 35 g |
| Screws/Nuts/standoffs |  | — |  | ≈ 25 g |
| Tapes/Straps/Zip ties |  | — |  | ≈ 18 g |
| TOTAL WEIGHT | Flight-ready with the companion and its powerbank; excluding optional RF modules and spare props | — |  | Reference build estimate: 1,339.54 g |
| Safety margin (15% of final planned mass) | Reserve for uncounted mass | — |  | 1,575.93 g including margin |

For the main hardware categories, I calculated the averages from ten different product references per category. The TPU, powerbank, cable and hardware allowances are estimations, shown with ≈.

There's also the question of margin. For a simple example, imagine a 1 kg quad with a total maximum thrust of 2 kgf (same example as the 2:1 thrust-to-weight ratio). \
Add 200 g of payload and the same motors now give roughly 1.67:1. \
For my build, I've kept a **15% mass allowance** in the spreadsheet for the inevitable extras. \
A planned 1 kg final mass means 850 g of identified parts and 150 g reserved for whatever I forgot. \
For the current mass estimate, that gives **1,305.12 / 0.85 = 1,535.44 g** with the allowance included. \
The actual thrust-to-weight ratio will come from the final weight and the motor/propeller test data.

At the end of the article, I'll present my own mass budget in the same template.

<!-- TODO IMAGE (part 02): two-rail power-domain diagram: Kaëlion 6S -> ESC/FC/FPV; existing 10.100QC powerbank -> Orange Pi -> USB hub. Reserve the exact pin-level wiring for Part 05. -->

## 02 // Power budget

The other spreadsheet I recommend to make is the power budget because this one directly influenced the electrical architecture. \
There are several voltages on this drone, an ESC driving four motors, FPV equipment, a flight controller and an Orange Pi with USB peripherals. \
I need to know where each one gets its power and how much current it draws.

A power budget lists the consumption of each component, normally in watts, and the energy available from the batteries in watt-hours.
It's also how I can start estimating flight endurance from the propulsion load and the additional computer hardware.

I divided the aircraft power into three groups:
- **Propulsion**: the 6S battery, 4-in-1 ESC and the motors. This is where most of the energy goes during flight.
- **Avionics and FPV**: the H743, receiver, GNSS, camera and video transmitter, powered through regulated supply outputs (usually UARTs).
- **Companion computer**: the Orange Pi and its wireless peripherals, with their own regulated supply so the Linux payload has an independent power path.

For autonomy, the calculation is straightforward:

`Runtime (hours) = usable battery energy (Wh) / average power draw (W)`

For flight time in minutes, multiply the result by 60.

The Kaëlion pack is presented on the website of "la caméra embarquée" at **108 Wh**. I wanted to use **80% of that energy (86.4 Wh)** in my first planning calculations to leave a 20% reserve. My mass estimate is around 1.5 kg with a margin of safety of 15% included.

| Assumed average flight power | Calculation using 86.4 Wh | Flight-time scenario |
| --- | ---: | ---: |
| 200 W | 60 × 86.4 / 200 | 25.9 min |
| 300 W | 60 × 86.4 / 300 | 17.3 min |
| 400 W | 60 × 86.4 / 400 | 13.0 min |

At **300 W**, that gives me **about 17 minutes on paper**. I'll measure the actual draw with the finished aircraft. At the moment I don't have a motor/propeller thrust table for my exact 6S combination under load, so these power figures are "scenarios". 

### What about the Orange Pi?

I already had a 10,000 mAh phone powerbank, with 38.5 Wh and a rated capacity of 6,500 mAh. It gives the Orange Pi a separate power supply from the flight battery.

The 10,000 mAh describes the powerbank's internal cells. \
For my runtime calculation, I'm using its rated output capacity, assuming the 6,500 mAh rating applies at 5 V USB :

`6.5 Ah × 5 V = 32.5 Wh`

With the same 20% reserve:

`32.5 Wh × 0.8 = 26 Wh usable`

| Assumed Orange Pi + USB consumption | Calculation using 26 Wh | Companion runtime |
| --- | ---: | ---: |
| 2 W | 26 / 2 | 13 h |
| 4 W | 26 / 4 | 6 h 30 min |
| 6 W | 26 / 6 | 4 h 20 min |
| 8 W | 26 / 8 | 3 h 15 min |
| 10 W | 26 / 10 | 2 h 36 min |

I'm budgeting **4–6 W** for a first Linux + Wi-Fi payload: **4 h 20 min to 6 h 30 min**, assuming the 6,500 mAh rating is specified at 5 V. I'll check the powerbank's output rating and measure the Orange Pi with its actual USB hardware. More runtime would mean another powerbank, and you'll see how cursed my battery orders have been...

Here is the blank template for doing the same exercise with another build if you need it ;) :

| Component | Power source / voltage | Idle current (A) | Typical current (A) | Peak current (A) | Power (W) / energy (Wh) |
| --- | --- | ---: | ---: | ---: | ---: |
| Main flight battery |  |  |  |  |  |
| Motors + ESC (flight) |  |  |  |  |  |
| Flight controller |  |  |  |  |  |
| GNSS + compass |  |  |  |  |  |
| RC receiver |  |  |  |  |  |
| FPV camera |  |  |  |  |  |
| VTX |  |  |  |  |  |
| Companion computer |  |  |  |  |  |
| Wireless / USB payload |  |  |  |  |  |
| Companion battery |  |  |  |  |  |
| **Total** |  |  |  |  |  |

I'll show my own power budget at the end, alongside the mass budget. No spoilers. :)

## 03 // Frame selection

I chose the TBS Source One V5.1 Deadcat 7-inch. It cost me about 35€ from n-Factory, which made it one of the cheapest parts of the whole project considering its size and importance. \
The main reason I liked it was its ridiculously simple design, made from plates and standoffs. I could understand how the frame went together just by opening its CAD files or looking at a photograph.

TBS publishes the Source One designs, so I was able to work directly from the existing geometry in FreeCAD. That saved a lot of time when creating the custom supports. The bottom structure uses overlapping plates around the four arms, two side plates hold the front camera, and standoffs separate the lower assembly from the upper plate. The arms are 6 mm thick, replaceable, and there are spare parts (arms) available for this family of frames.

The Deadcat layout was another reason for the purchase. Its front-arm geometry keeps the propellers out of the camera's view.
![My TBS Source One frame kit, still in its packaging](../../images/blog/source_frame.webp)

The [TBS Source One CAD files are available on GitHub](https://github.com/tbs-trappy/source_one/releases). The V5.1 is no longer the latest version. The Source One family normally comes in five-inch also.

I also looked at other seven-inch designs, including the French JeNo and CULT. The Source One was cheaper and much easier for me to model around.

The Jeno :
![Jeno Frame](../../images/jeno7.png)

The Cult :
![Cult frame](../../images/cult.png)

There are plenty of existing TPU prints for the source one frame, although I ended up designing my own. I needed feet to give the Orange Pi some ground clearance, a proper mast for my GNSS, dedicated antenna holders and a mounting arrangement for the electronics underneath. \
The available mounts didn't match the layout I wanted, especially with three different antenna positions to deal with. The whole custom assembly is already finished in FreeCAD and I'll talk a little more about 3D printing on part 06.

The relatively open sides also mean that the electronics don't have much protection from a lateral impact. At least the frame is easy to dismantle and the individual arms can be replaced. I also did a dry fit of the frame and stack to check their position and get a better idea of the cable routes before the full assembly.

## 04 // Motors and propellers selection

I bought four **EMAX ECO II 2807 1300KV** motors, at around 22€ each. I saw the ECO II range recommended quite often while searching for seven-inch builds, and they sat in a reasonable price bracket without going for the very cheapest motors I could find.

Weight helped settle the choice. Some of the other motors I was comparing cost two or three euros more per motor and the complete set was around 40 g heavier. \
I'd rather keep those grams available for my companion computer and its mounts.

The motors have a 2807 stator, 1300KV winding and 19 × 19 mm mounting pattern, which fits the frame's motor mounts.

![My four EMAX ECO II motors and their accessories](../../images/blog/motor.webp)

Here are their full specs from my product notes:

| EMAX ECO II 2807 1300KV | Value from my product notes |
| -------------------------| -----------------------------|
| KV                      | 1300 KV                     |
| Mass                    | About 48 g per motor        |
| Dimensions              | Ø 33.55 × 39.3 mm           |
| Inter-phase resistance  | 65 mΩ                       |
| Test voltage            | 24 V                        |
| Listed peak current     | 49.23 A                     |
| Listed maximum power    | 1,147.1 W                   |
| Mounting                | 19 × 19 mm, M3              |
| Propeller shaft         | 5 mm                        |
| Cable                   | 260 mm, 18 AWG              |
| Motor configuration     | 12N14P                      |

The EMAX specifications contain the manufacturer test data, including the propeller used.

For the propellers, I ordered 7 × 4.5 bi-blades and a set of 7 × 3.5 × 3 tri-blades. \
I was curious to see the difference, so I ordered both instead of choosing one propeller set before trying anything. The bi-blades should be my main choice for cruising. I'll compare the two sets for current consumption, flight behaviour, noise and vibration once the aircraft is assembled.

![HQProp propellers: bi-blade and tri-blade sets](../../images/blog/bipale.webp)

## 05 // My combo stack

For the flight controller (FC), I chose the **Skystars H743 HD Dual Gyro + AM60 60A AM32 stack**, also ordered from [n-Factory](https://n-factory.de/Skystars-H743-HD-DualGyro-60A-Fly-Stack-OSD-AM60-AM32). The board I received seems to be a **Skystars H7HD2 ?**. I only noticed the difference after looking up photos and silent block colors (red instead of black). [This Rotorama item](https://www.rotorama.com/product/skystars-h7-dual-gyro-am60-am32-2) looks much closer to the hardware I have received.

My original candidate was a **GEPRC Taker F405 60A BLS V2** stack. I eventually preferred the Skystars because I wanted to use ArduPilot, make good use of its serial interfaces and connect the flight controller to a Linux companion computer over MAVLink. It was around ten euros more than the alternative I was considering at that point.

The **STM32H743** is a pretty powerful microcontroller for an FPV flight controller. This board also has two gyroscopes, a barometer, OSD support and several UARTs. The two IMUs were attractive to me because I wanted a navigation-oriented aircraft with good sensor data. ArduPilot gives me stabilized flight modes, Return-to-Launch, logging and telemetry through MAVLink, which is exactly what I want to retrieve on the Orange Pi.

The stack is made of two separate boards: the **H743 flight controller** and the **AM60 four-in-one ESC** running AM32 firmware. The ESC handles all four motors. Its 60 A rating applies to each motor output channel, and the board supports the 6S supply I chose. Both boards fit the frame's 30.5 × 30.5 mm mounting pattern.

![Skystars H743 flight-controller and AM60 ESC stack as received](../../images/blog/stack.webp)

I even saw someone describe it on YouTube as the Rolls-Royce of flight controllers after I'd already selected mine, so I guess I made a good pick. The confusion between what I ordered, the board I received and the right firmware was a less entertaining surprise...

## 06 // GPS with compass

For GNSS, I picked the HGLRC M100-5883, around 18€ from n-Factory. I could have bought a basic GNSS receiver, although the model with a compass was barely more expensive and didn't take up much more room. Might as well have one, so the drone doesn't lose north. :p

It's an M10-based GNSS module with a QMC5883 compass. The GNSS side provides position, speed and time to ArduPilot, and the compass gives it magnetic heading information. The module accepts a 3.3-5 V power supply, with GNSS data over UART and compass data over I²C. Its mass is 7.73 g, and the GNSS update rate is listed at up to 10 Hz.

![HGLRC GNSS and compass module with included wiring](../../images/blog/gnss.webp)

I've already designed a custom mast for it in FreeCAD. That gets the module away from the battery cables and motors and leaves the top center of the frame available for my battery.

There's also an M100-PRO version with more channels and a B101 chip. I saw the improved satellite-tracking figures when comparing the two, but the standard M100-5883 was enough for what I wanted at 18€.

## 07 // RC system

I wanted a good control link with two proper antennas, so I chose the **RadioMaster RP4TD**, a 2.4 GHz ExpressLRS true-diversity receiver. I originally noted a price of around 30€ at n-Factory but it was out of stock, so I bought the FCC variant on AliExpress for 17€. I'll flash the RP4TD with the EU-LBT ExpressLRS regulatory domain to match my RadioMaster Pocket.

I also looked at cheaper, smaller alternatives, including the RP4TD-M and RP3-H. At this point, saving eight euros on the receiver wasn't particularly tempting. I preferred having two independent receive paths and external antennas that I could position properly on the frame. The RP4TD connects to the FC over UART using the ExpressLRS/CRSF protocol.

![RadioMaster RP4TD receiver and two antennas](../../images/blog/radio.webp)

True diversity means that the receiver has two RF receiver chains, each using its own antenna. That gives me two separate receive paths if part of the drone obstructs one antenna. The antenna positions were part of my FreeCAD design, and I spent a fucking ridiculous amount of time (I lost count) making those supports fit around the other antennas and below the propellers.

## 08 // FPV system

I went with analogue FPV. I care about seeing where the quad is going, keeping latency low and paying a reasonable price. DJI and Walksnail digital video systems look nice, although I really don't need cinema-quality footage for this project. I'm not filming Avatar 4.

For the camera, I bought a [Caddx Ratel 2](https://n-factory.de/Caddx-Ratel-2-1200TVL-Cam-FPV-Starlight-Latence-Faible-Black), 1200TVL, for about €38. It's a small 19 mm analogue camera, with decent low-light performance. I liked that it could give me a usable image during the day and in reduced lighting without needing a much larger camera system on the nose.

![Caddx Ratel 2 analogue FPV camera in its packaging](../../images/blog/camera.webp)

Then I needed a VTX to send that image to the goggles. The SpeedyBee TX800 was one of the options available when I was ordering, and I ended up picking it. I bought it on AliExpress for 32.79€.

![SpeedyBee TX800 video transmitter with wiring harness](../../images/blog/vtx.webp)

The VTX's main specifications are:

| SpeedyBee TX800     | Value                         |
| ---------------------| -------------------------------|
| Video frequency     | 5.8 GHz analogue, 48 channels |
| RF output settings  | Pit / 25 / 200 / 400 / 800 mW |
| VTX control         | IRC Tramp                     |
| Input power         | 3.7–5 V                       |
| Camera power output | 5 V, up to 250 mA             |
| Antenna connector   | MMCX                          |
| Weight              | 5.6 g without antenna         |

It's compact, and the MMCX connector suited the antenna I wanted. Its input voltage also means I need a proper regulated supply for the VTX rather than connecting it directly to the 6S battery.

For the video antenna I chose the **TrueRC Singularity RHCP**, regular 90 mm, MMCX 90°, which cost me €22.13. RHCP is the circular polarization I planned for the video system, and the right-angle connector works nicely with the rear of the chassis and my printed support.

![TrueRC Singularity RHCP antenna with MMCX connector](../../images/blog/vtx_antenna.webp)

## 09 // Battery selection

Battery selection was probably the most annoying part of the shopping process. \
I wanted a 6S Li-ion pack, an XT60 connector and if possible a long shape, that would fit on top of the frame. \
My plan has always been smooth, endurance-oriented flying, so I went looking for the highest useful capacity I could carry in that format.

I started with the Flywoo Explorer Molicel P45B 21700 6S1P 4500 mAh pack (which isn't the long format I wanted) for over €50 including shipping. The first order was cancelled. I tried a second time, got nowhere with the tracking, and my emails asking for an update didn't get a useful reply >:-(. 
Two attempts to buy a battery, and still no battery. I can't recommend that buying experience. Flywoo's ordering process was shitty.

After that I ordered a Kaëlion Énergie long 21700 Li-ion 6S1P 5000 mAh 45 A, sold by La Caméra Embarquée, at €134.90. More than twice the price of the Flywoo pack, which already hurt a bit. I picked it because its long format was almost exactly the right size for the battery space I'd designed, and because buying from a French retailer sounded like an easier way to get the part quickly.

And then Chronopost managed to get the parcel stuck for roughly three weeks as of the time I'm writing this. \
Wonderful............... <- dots of disappointment

These were the specifications that interested me:

| Battery                  | Flywoo Explorer P45B         | Kaëlion Énergie long 21700                     |
| --------------------------| ------------------------------| ------------------------------------------------|
| Chemistry                | Li-ion                       | Li-ion INR                                     |
| Configuration            | 6S1P                         | 6S1P                                           |
| Capacity                 | 4,500 mAh                    | 5,000 mAh                                      |
| Nominal energy           | About 97 Wh                  | **108 Wh**                                     |
| Listed maximum discharge | **45 A**   | **45 A**                                       |
| Format                   | 21700 cells, compact cube    | Long pack triangle, about **150 × 50 × 50 mm** |
| Listed mass              | Around 450 g                 | About **500 g**                                |
| Price from my records    | 45.95€ + 8.95€ shipping      | €134.90€                                       |
| Ordering experience :-(  | Cancelled / stalled attempts | Delivery stuck with Chronopost                 |

Kaëlion assembles its packs in France, with reinforced copper connections, and the long layout is exactly what I wanted for this chassis as it fit almost to the millimetre on my frame. The retailer quotes 21.6 V nominal / 108 Wh. The Kaëlion is rated for 45 A (9C for a 5 Ah pack), which gives me a concrete limit to account for when I match the motors, propellers and battery during testing.

The battery situation alone deserved these few lines... including the time wasted on cancelled orders, contacting support and tracking pages frantically every day like a drug addict.

## 10 // Filtering and electrical protection

I also bought a small RUSHFPV PFB Lite board from AliExpress for 4€.

![RUSHFPV PFB Lite filter board and supplied components](../../images/blog/rush_fpv.webp)

It's a board containing three TVS diodes and a 35 V / 470 µF capacitor. The TVS diodes clamp voltage transients and the capacitor helps with the electrical noise coming from the ESC and motors. I was planning to install it in the battery/ESC power system, with the capacitor connected across the supply rails.

The Skystars stack also came with a capacitor, which was physically larger than the one on the little RUSH board. I kept that capacitor in my design and the PFB Lite as an additional option while sorting out the wiring. I've already decided where the board would sit: at the front of the stack, behind the camera.

## 11 // Goggles, Radio Command and battery charger

For the radio transmitter, I went with the RadioMaster Pocket ELRS. It's a popular entry-level radio: compact, running EdgeTX, with plenty of room for me to learn the basics without spending a fortune on the transmitter itself. Mine was 80€ from n-Factory.

![My RadioMaster Pocket ELRS transmitter](../../images/blog/radio_master.webp)

I also ordered two 18650 batteries and an extension kit for the sticks. \
My RadioMaster order was **11.99$** for the cells and **2.99$** for the stick extensions. After spending so much time looking for a flight battery, I hadn't expected to be shopping for batteries for the radio too. At least these arrived faster.

The goggles were another purchasing headache. My first choice was a pair of inexpensive EV800D-style 5.8 GHz analogue goggles with DVR recording, but Amazon cancelled the order.

I then ordered the **Skyzone Cobra SD** from La Caméra Embarquée for **279€**. Quite a spectacular jump from my original budget. Comfort was also part of the decision because with my fairly high bun, I suspected the EV800D would become uncomfortable pretty quickly.

The Cobra SD had a 5.8 GHz diversity receiver, an 800 × 480 screen and DVR recording. \
Everything I needed for my analogue FPV setup, including the ability to record what the drone sees while flying.

Unfortunately, that wasn't the end of the story. \
As said before, my parcel ended up stuck at Marignane airport, and "La Caméra Embarquée" eventually agreed to send me a replacement shipment. \
Except they no longer had the Skyzone Cobra SD in stock...

So I asked them to replace it with the HGLRC VR001 FPV goggles instead. They're cheaper (129,00€) and seem to offer comparable features in several areas, including the same 800 × 480 screen resolution. I'll see how they actually perform once I get my hands on them. Hopefully this time the package makes it out of Marignane. :)

I also needed to charge the 6S flight pack, so I bought an ISDT 608AC for 70€ on amazon. It can balance-charge up to 6S, using its built-in 50 W AC supply or up to 200 W with a suitable external DC power source. I've also been thinking about getting a fire-resistant battery bag, because I'd like to sleep peacefully in my flat.

## 12 // Small parts that kill builds

This section is where my budget really went off the rails. I started the project with my aging laptop, a multimeter and a precision screwdriver kit. That's about it. No soldering station, no proper electronics workspace, no collection of spare screws, connectors or heat-shrink tubing. I was starting hardware from almost zero.

So the orders kept growing. Besides the main components, I needed silicone wire for power, thinner wire for signals, solder and flux, a soldering mat, isopropyl alcohol, desoldering braid, a tip cleaner, practice boards, an XT60 setup, a propeller wrench, screws, nuts, standoffs, straps and some way to test the electronics without instantly making an expensive mistake.

| Equipment                                               | Price       |
| ---------------------------------------------------------| ------------:|
| Vifly ShortSaver 2 smoke stopper                        | 12.90€      |
| Soldering practice boards (2 × 2.90€)                   | 5.80€ total |
| Soldering tip cleaner                                   | 3.60€       |
| Desoldering braid                                       | 4.90€       |
| Soldering flux syringe                                  | 5.90€       |
| Isopropyl alcohol cleaner                               | 9.90€       |
| Propeller wrench                                        | 7.90€       |
| 64 GB SanDisk microSD for Orange Pi                     | 19.00€      |
| M2/M2.5/M3 steel screw assortment                       | 20.44€      |
| M2/M2.5/M3/M4/M5 nylon nut assortment                   | 8.59€       |
| 18 AWG silicone wire                                    | 7.55€       |
| 26 AWG signal wire                                      | 8.39€       |
| Silicone soldering mat (55 × 35 cm)                     | 13.00€      |
| Electrical tape, heat-shrink tubing and misc. (3 items) | 15.00€      |
| Loctite 271 (wrong strength)                            | 4.00€       |
| n-Factory battery straps (pair, 300 × 20 mm)            | 4.29€       |

The Loctite 271 I picked is the high-strength type, which is the wrong one for screws I want to remove during repairs. Hopefully I haven't already used it on any of the screws... I should have gone for removable blue threadlocker. I just picked the cheapest one without knowing the difference.

![Threadlocker grades, including the Loctite 271 I mistakenly bought](../../images/loctite.png)

The n-Factory battery straps (a pack of two at 4.29€) gave me a different problem. They're 300 × 20 mm, and the available slot in the frame is narrower than the strap. I still need a clean solution.

![The battery straps that turned out to be wider than the frame slot](../../images/blog/scratch.webp)

I'm lucky to get along well with my colleagues, too. One of them helped me with the 3D printing and already had TPU filament, and I borrowed my team's soldering iron for a few days...

## 13 // Final BOM

After all these orders, here's the bill I can actually reconstruct. Prices are from my notes and screenshots, mostly in euros. I've kept the supplier next to each entry, because the same components showed up in more than one shopping cart.

| Subsystem                             | Selected reference                     | Qty               | Price from my records   | Where                   |
| ---------------------------------------| ----------------------------------------| ------------------:| ------------------------:| -------------------------|
| Frame                                 | TBS Source One V5.1 DC 7-inch          | 1                 | 31.72€                  | n-Factory               |
| Motors                                | EMAX ECO II 2807 1300KV                | 4                 | 88.54€ (set of 4)       | n-Factory               |
| Propellers                            | HQProp 7 × 4.5 bi-blade                | 4                 | 5.95€ (set of 4)        | n-Factory               |
| Backup propellers                     | 7-inch tri-blade set                   | 0                 | 0€ (not ordered oupsi)        | —                       |
| FC + ESC                              | Skystars H743 / H7HD2 + AM60 AM32      | 1 stack           | 90.75€                  | n-Factory               |
| GNSS + compass                        | HGLRC M100-5883                        | 1                 | 18.05€                  | n-Factory               |
| RC receiver                           | RadioMaster RP4TD FCC                  | 1                 | 16.99€                  | AliExpress              |
| Radio transmitter                     | RadioMaster Pocket ELRS                | 1                 | 80.62€                  | n-Factory               |
| FPV camera                            | Caddx Ratel 2                          | 1                 | 38.22€                  | n-Factory               |
| VTX                                   | SpeedyBee TX800                        | 1                 | 32.79€                  | AliExpress              |
| Video antenna                         | TrueRC Singularity RHCP MMCX 90°       | 1                 | 22.13€                  | n-Factory               |
| Main battery                          | Kaëlion Li-ion 6S1P 5000 mAh           | 1                 | 134.90€                 | La Caméra Embarquée     |
| Companion computer                    | Orange Pi Zero 2W, 1 GB                | 1                 | 56.24€                  | Amazon                  |
| Power filter                          | RUSHFPV PFB Lite                       | 1                 | 4.09€                   | AliExpress              |
| Companion powerbank                   | Existing 10,000 mAh powerbank          | 1                 | 0€ new spend            | Already owned           |
| Goggles                               | HGLRC VR001 FPV                        | 1                 | 129.00€                 | La Caméra Embarquée     |
| Charger                               | ISDT 608AC                             | 1                 | 69.99€                  | Amazon                  |
| microSD                               | SanDisk 64 GB (for Orange Pi)          | 1                 | 19.00€                  | Amazon                  |
| Battery straps                        | n-Factory Kevlar Rubber V2 300 × 20 mm | 2 (one pair)      | 4.29€ / pair            | n-Factory               |
| Radio batteries + sticks              | 18650 cells + extensions               | 1 set             | $14.98 ($11.99 + $2.99) | RadioMaster             |
| Printed TPU parts                     | Custom FreeCAD prints                  | 12 If i'm correct | 0€ thanks to my mate    | Printed by my colleague |
| Smoke stopper                         | Vifly ShortSaver 2                     | 1                 | 12.90€                  | La Caméra Embarquée     |
| Soldering practice boards             | Diatone Mamba                          | 2                 | 5.80€ (2 × 2.90€)       | La Caméra Embarquée     |
| Soldering tip cleaner                 | LemonFPV                               | 1                 | 3.60€                   | La Caméra Embarquée     |
| Desoldering braid                     | Sequre                                 | 1                 | 4.90€                   | La Caméra Embarquée     |
| Soldering flux syringe                | TBS                                    | 1                 | 5.90€                   | La Caméra Embarquée     |
| Isopropyl alcohol cleaner             | Würth IPA                              | 1                 | 9.90€                   | La Caméra Embarquée     |
| Propeller wrench                      | Gemfan                                 | 1                 | 7.90€                   | La Caméra Embarquée     |
| Steel screw assortment                | M2/M2.5/M3                             | 1 kit             | 20.44€                  | Amazon                  |
| Nylon nut assortment                  | M2/M2.5/M3/M4/M5                       | 1 kit             | 8.59€                   | Amazon                  |
| 18 AWG silicone wire                  | we don't care                          | 1 kit             | 7.55€                   | Amazon                  |
| 26 AWG signal wire                    | we don't care                          | 1 kit             | 8.39€                   | Amazon                  |
| Silicone soldering mat                | 55 × 35 cm                             | 1                 | 13.00€                  | Amazon                  |
| Electrical tape / heat-shrink / misc. | we don't care                          | 3 items           | 15.00€                  | Bricorama               |
| Loctite 271 (wrong strength)          | Loctite                                | 1                 | 4.00€                   | Amazon                  |
| Euro-priced items subtotal            |                                        |                   | ~1000€                  |                         |
| Shipping and taxes                    |                                        |                   | ~ 104€ in total         | Various orders          |

**The BOM totals is around 1 100€** (including the small parts and excluding the tri-blades I did not buy).

For the mass side, my **current flight-ready estimate is 1,305.12 g before the 15% allowance**, or **1,535.44 g including it**, with the Orange Pi and companion powerbank. The optional RF modules is out of that total too.

## 14 // Design review

Here's my mass budget with the references I actually ordered. Product masses are published values, while the TPU, wiring and powerbank are still allowances until I weigh the complete build.

| Component                         | Selected or planned reference                                                          | Quantity | Weight             | Comparison 7-inch build (g)                              |
| -----------------------------------| ----------------------------------------------------------------------------------------| ----------| --------------------| ----------------------------------------------------------|
| Frame                             | TBS Source One V5.1 DC 7-inch                                                          | 1        | 143.5 g            | 207.16 g                                                 |
| Motors                            | EMAX ECO II 2807 1300KV                                                                | 4        | 192 g (4 × 48 g)   | 195.52 g                                                 |
| Propellers                        | HQProp 7 × 4.5 bi-blade                                                                | 4        | 26.4 g (4 × 6.6 g) | 31.08 g                                                  |
| Backup propellers                 | HQProp 7 × 3.5 × 3 tri-blade                                                           | 4        | 35.2 g (4 × 8.8 g) | 31.08 g*                                                 |
| ESC                               | Skystars AM60 AM32 4-in-1                                                              | 1        | 14.6 g             | 14.63 g                                                  |
| FC                                | Skystars H7HD2 Dual Gyro                                                               | 1        | 10.1 g             | 8.25 g                                                   |
| GNSS with compass                 | HGLRC M100-5883                                                                        | 1        | 7.73 g             | 7.95 g                                                   |
| RC receiver                       | RadioMaster RP4TD                                                                      | 1        | 1.4 g              | 1 g                                                      |
| RC antennas                       | 2 × supplied 65 mm RP4TD T-antennas                                                    | 2        | 3.52 g             | 3.52 g (same supplied antenna pair; no ten-item average) |
| VTX                               | SpeedyBee TX800                                                                        | 1        | 5.6 g              | 6.04 g                                                   |
| FPV Camera                        | Caddx Ratel 2                                                                          | 1        | 5.9 g              | 7.95 g                                                   |
| Video antenna                     | TrueRC Singularity RHCP 90 mm                                                          | 1        | 1.87 g             | 8.00 g                                                   |
| Main battery                      | Kaëlion 6S 5000 mAh Li-ion                                                             | 1        | 500 g              | 451.04 g                                                 |
| Companion computer                | Orange Pi Zero 2W, 1 GB                                                                | 1        | 12.5 g             | 17.40 g                                                  |
| TPU parts                         | My own FreeCAD models: feet, GNSS mast, antenna and payload mounts                     | —        | Not yet weighed    | ≈ 80 g (allowance)                                       |
| Wi-Fi pentesting hardware         | Optional payload                                                                       | 0-1      | —                  | ≈ 50 g                                                   |
| Bluetooth pentesting hardware     | Optional payload                                                                       | 0-1      | —                  | ≈ 2 g                                                    |
| SDR / HackRF-type board           | Optional payload                                                                       | 0-1      | —                  | ≈ 100 g                                                  |
| Companion battery                 | My existing 10,000 mAh phone powerbank                                                 | 1        | Not yet weighed    | ≈ 220 g (allowance)                                      |
| Power filter                      | RUSH FPV PFB-lite                                                                      | 1        | 2 g                | ≈ 2 g                                                    |
| Wiring                            | UART and power cables                                                                  | —        | Not yet weighed    | ≈ 35 g (allowance)                                       |
| Screws / nuts / standoffs         | M2, M2.5, M3…                                                                          | —        | Not yet weighed    | ≈ 25 g (allowance)                                       |
| Tape / straps / zip ties          | Battery straps and fasteners                                                           | —        | Not yet weighed    | ≈ 18 g (allowance)                                       |
| **TOTAL WEIGHT (before margin)**  | Flight-ready, with companion and powerbank; without optional RF modules or spare props | —        | **≈ 1,305.12 g**   | **≈ 1,339.54 g**                                         |
| **With 15% final-mass allowance** | Base mass ÷ 0.85                                                                       | —        | **≈ 1,535.44 g**   | **≈ 1,575.93 g**                                         | |

The comparison averages use ten references per hardware category where available. The values marked ≈ for custom parts, power and fasteners are allowances for this build rather than averages from ten commercial products.

Here is my current electrical budget, using the components I actually selected. The current figures marked ≈ are planning estimates, not measurements of my assembled drone. The propulsion load and the peak draw of the USB hardware are still to be measured.

| Component                                    | Power source / voltage         | Idle current (A)    | Typical current (A)                        | Peak current (A)               | Power (W) / energy (Wh)                                          |
| ----------------------------------------------| --------------------------------| --------------------:| -------------------------------------------:| -------------------------------:| ------------------------------------------------------------------|
| **Kaëlion 6S 5000 mAh battery**              | 21.6 V nominal                 | —                   | ≈ 13.9 A at 300 W **total aircraft power** | **45 A pack discharge rating** | **108 Wh nominal; 86.4 Wh budgeted**                             |
| **4 × EMAX ECO II 2807 + Skystars AM60 ESC** | Main 6S battery                | Motors stopped: 0 A | To measure                                 | To measure                     | Main part of the 200–400 W whole-aircraft scenarios              |
| Skystars H7HD2 FC                            | Regulated 5 V avionics supply  | ≈ 0.10              | ≈ 0.20                                     | ≈ 0.30                         | ≈ 1.0 W                                                          |
| HGLRC M100-5883 GNSS + compass               | Regulated 5 V                  | ≈ 0.04              | ≈ 0.06                                     | ≈ 0.10                         | ≈ 0.3 W                                                          |
| RadioMaster RP4TD                            | Regulated 5 V                  | ≈ 0.07              | ≈ 0.10                                     | ≈ 0.20                         | ≈ 0.5 W                                                          |
| Caddx Ratel 2                                | Regulated 5 V                  | ≈ 0.15              | ≈ 0.15                                     | ≈ 0.20                         | ≈ 0.75 W                                                         |
| SpeedyBee TX800                              | Regulated 3.7–5 V              | ≈ 0.25              | ≈ 0.50                                     | ≈ 0.75                         | ≈ 1.25-3.75 W, depending on output setting                       |
| RUSHFPV PFB Lite                             | Main 6S supply rails           | —                   | —                                          | —                              | Passive filter; no regulated 5 V output                          |
| Orange Pi Zero 2W, 1 GB                      | **Separate 5 V USB powerbank** | ≈ 0.24              | ≈ 0.44                                     | To measure                     | ≈ 1.2-2.2 W board-only reference*                                |
| External Wi-Fi / USB payload                 | Powerbank, 5 V USB             | 0 if disconnected   | ≈ 0.40 budget                              | To measure                     | ≈ 2 W allowance; more for heavier RF loads                       |
| **Companion powerbank 10.100QC**             | Internal cells → 5 V USB       | —                   | ≈ 0.8-1.6 A for a 4-8 W workload           | Output rating to check         | **38.5 Wh internal; 32.5 Wh assumed USB output; 26 Wh budgeted** |
| **Flight system total**                      | **6S battery**                 | —                   | ≈ 13.9 A at 300 W                          | 45 A battery rating            | **300 W -> ≈ 17.3 min**                                          |
| **Companion system total**                   | **Independent 5 V powerbank**  | —                   | ≈ 0.8-1.2 A for a 4-6 W workload           | To measure                     | **4-6 W -> ≈ 4 h 20 min to 6 h 30 min**                          |

Something I didn't really understood when choosing my battery is that its 45 A discharge limit applies to the entire drone, while the ESC's 60 A rating applies to each motor channel individually.

For example, if all four motors draw 15 A simultaneously, that's already 60 A from a battery rated for only 45 A. And with my 2807 motors, the current can climb quickly depending on the propellers and throttle :/ .

So even though the ESC can handle much more current, the battery (even if its a really good one) becomes a limiting factor. .