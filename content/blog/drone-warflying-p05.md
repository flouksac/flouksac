---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 05"
date: 2026-11-22
draft: false
deck: "Voltage, current, regulators, UARTs and the wiring plan plus some soldering iron practice before the final build."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 5
---

{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
You'll see how I design the electronics, how electricity works, how to read a wiring diagram, how to solder and how to test your work on a practice PCB before building the real thing.
{{< /callout >}}

## 00 // Learning electronics the expensive way

Hardware was part of the attraction of this project. I've spent more than half of my life around computers. I'm familiar with computer hardware and I've built a bunch of PCs, servers, NAS devices, etc... but I had barely touched embedded electronics or done any serious soldering on a project I could really mess up.

I want this part to be understandable to someone with the same starting point, because all the acronyms become a lot less mysterious once you trace a real wire from one component to another. 

The actual soldering of the drone and physical assembly will happen in Part 06. I know, it's coming late. I've kept you in suspense until now, but after this article, it's the real build !!! But first, we need to understand how electricity works and try to remember my physics classes...

## 01 // Four equations and a battery

Voltage is the electrical potential difference between two points (the energy transferred per unit of charge). Current is the amount of electric charge flowing per second. Resistance describes how strongly a conductor or component opposes that flow. Power is the rate at which energy is transferred or consumed. And energy is how long a battery can sustain a load if I know its power consumption.

| Quantity   | Symbol | Unit                    | What it tells me here                                      |
| ------------| --------| -------------------------| ------------------------------------------------------------|
| Voltage    | V      | volts (V)               | Whether a component can tolerate its supply rail           |
| Current    | I      | amperes (A)             | What the wire, connector, regulator and battery must carry |
| Resistance | R      | ohms (Ω <- like Kratos) | Cable losses, heating and voltage drop                     |
| Power      | P      | watts (W)               | Instantaneous electrical demand                            |
| Energy     | E      | watt-hours (Wh)         | Battery runtime at a given average load                    |

A more illustrative image, since a picture speaks a thousand words:

![elec](../../images/blog/elec.png)

Two of the electrical laws you need at first are `V = I × R` and `P = V × I`. The first is Ohm's law for an ohmic conductor. The second gives electrical power. Combine them and you get `P = I² × R`, which is particularly useful when looking at the heat dissipated by resistive parts of a circuit.

One last equation for battery planning that we've already seen: `E (Wh) ≈ nominal voltage (V) × capacity (Ah)`.

My **Kaëlion 6S 5000 mAh** is rated at **21.6 V nominal**, **108 Wh** and **45 A maximum discharge**. The first figure describes its nominal voltage, the second its stored energy and the third the current the pack is rated to deliver. Its nominal voltage isn't the fully charged voltage because six lithium-ion cells at around 4.2 V reach **25.2 V** in series. \
Anything connected straight to the battery needs to tolerate that voltage and the transients produced by the motors and ESC.

## 02 // How to think about an electrical circuit

### 02.1 // From the battery to the load

Let's forget the drone for a moment and take a 5 V DC source and a 100 Ω resistor. Connect the resistor across the two terminals and you have a complete circuit (wow, that's magic). Using Ohm's law, the current is `5 / 100 = 0.05 A`, or 50 mA. The resistor dissipates `5 × 0.05 = 0.25 W` as heat (there's always a loss and heat), so I would use a resistor rated above that value, for example 0.5 W.

```text
          I = 50 mA
     +------------------+
     |                  |
  +  |                [100 Ω] <- resistance
    5 V                 |
  -  |                  |
     +------------------+
```

A circuit needs a closed path. Open a switch anywhere in this loop and the current stops. \
Short the resistor with a wire and the current is now limited primarily by the resistance of the source and wiring, potentially enough to destroy them. It's called a short circuit.

The voltage written on a power supply describes the potential difference it provides. \
Its current rating describes how much it can supply under specified conditions. A regulated 5 V / 3 A supply powering a 5 V device that draws 200 mA will normally deliver those 200 mA. The load determines its demand at that voltage. This is why a supply with a larger current rating can be perfectly suitable for a small device, provided the voltage and other electrical characteristics match.

### 02.2 // Series, parallel and Kirchhoff's laws

Two components in series share the same current. Their voltage drops add up to the source voltage (Kirchhoff's voltage law, for a lumped circuit). Two components in parallel share the same voltage, and the currents in their branches add together at the junction (Kirchhoff's current law).

Some cool ASCII art for ya:

```text
Series                         |  Parallel
                               |
 +5V ----[R1]----[R2]---- GND  |  +5V ----+--------+
                               |          |        |
                               |         [R1]     [R2]
                               |          |        |
                               |  GND ----+--------+
```

Take two 100 Ω resistors and the same 5 V source:

| Connection | Equivalent resistance | Current from source | Voltage across each resistor |
| ------------| ----------------------:| --------------------:| -----------------------------:|
| Series     | 200 Ω                 | 25 mA               | 2.5 V                        |
| Parallel   | 50 Ω                  | 100 mA              | 5 V                          |

Most electronic devices that require the same supply voltage are connected in parallel across a pair of supply rails. A rail is simply a common electrical connection distributing a given supply voltage or reference to several parts of a circuit. The current rating of the regulator supplying that rail has to cover the sum of those devices' demands.

### 02.3 // Ground, voltage drop and wires

In a small DC circuit, GND usually denotes the reference node from which we measure other voltages. It also often acts as the return path for supply current. A battery-powered circuit can have a ground without any connection to the Earth (it sounds groundbreaking, I know ;)).

Real wires have resistance. For example, take a complete supply and return path with a total resistance of 0.1 Ω. At 2 A, it loses `2 × 0.1 = 0.2 V` and dissipates `2² × 0.1 = 0.4 W`. At 4 A, the voltage drop doubles but the heat quadruples to 1.6 W. The same 5 V regulator can therefore give a device substantially less than 5 V once a cable and its connectors are involved.

Wire sizes are often expressed in AWG (American Wire Gauge). A smaller AWG number means a larger conductor cross-section. Here are the two sizes I bought, compared using nominal copper conductor dimensions :

| Wire size | Copper cross-section | Approximate DC resistance at 20°C |
| -----------| ---------------------:| ----------------------------------:|
| 18 AWG    | 0.82 mm²             | 21 mΩ/m                           |
| 26 AWG    | 0.129 mm²            | 134 mΩ/m                          |

The first one is the thicker one; it will be used for the capacitor connected in parallel across the battery.

![The thicker silicone power cable I bought](../../images/blog/big_cables.webp)

The second one, which is thinner, allows for more precise work and might be easier to solder onto UART pads...

![26 AWG wiring I bought for serial signals](../../images/blog/uart_cables.webp)

Be aware that some vendors don't really stick to their advertised AWG values. It's a kind of scam because copper is the expensive part.

### 02.4 // A few components you'll encounter on a PCB

A PCB (printed circuit board) contains copper tracks connecting components. The coloured solder mask covers most of those tracks. The exposed metal areas where components and wires attach are called pads. Vias are plated holes that connect different copper layers. On a multimeter, two distant pads can therefore have continuity even when there is no visible track between them on the surface.

| Component | Principle                                                        | Typical use                                                |
| -----------| ------------------------------------------------------------------| ------------------------------------------------------------|
| Resistor  | Opposes current; dissipates energy                               | Current limiting, voltage dividers, pull-ups               |
| Capacitor | Stores charge in an electric field                               | Supply decoupling, filtering, local energy storage         |
| Inductor  | Stores energy in a magnetic field and opposes changes in current | Switching regulators, filters                              |
| Diode     | Conducts preferentially in one direction                         | Rectification, polarity protection                         |
| TVS diode | Conducts strongly during an overvoltage transient                | Limiting voltage spikes                                    |
| MOSFET    | Voltage-controlled semiconductor switch                          | Switching power to loads, regulators and motor controllers |

A capacitor is especially interesting here. Its capacitance is measured in farads and its stored charge follows `Q = C × V`. When a load suddenly demands current, a charged capacitor can briefly supply some of it. Its voltage then falls according to `I = C × dV/dt`. For a given disturbance, a larger capacitance usually means less voltage change, although the capacitor's equivalent series resistance (ESR), inductance and placement also matter.

The voltage rating and polarity of a capacitor matter just as much as its capacitance. A polarised capacitor connected backwards or operated beyond its specifications can fail violently. It can also retain charge after disconnecting a supply, so check its voltage before working on the circuit.

### 02.5 // DC, AC and voltage regulation

You have seen DC everywhere so far. DC means direct current. The current normally flows in one direction, as with a battery supplying a load. AC means alternating current, where its direction periodically changes. Electronic circuits can also switch a DC supply very rapidly to control how energy is delivered. A MOSFET is particularly useful for that because it can change between conducting and blocking states under electronic control.

A battery's voltage changes as it discharges, whereas digital electronics generally expect a fairly stable supply. A regulator converts or controls that voltage. A linear regulator dissipates approximately `(Vin - Vout) × Iout` as heat. A switching regulator uses energy-storage components and semiconductor switches to transfer energy more efficiently. You'll encounter these converter topologies:

| Regulator  | Function                                       |
| ------------| ------------------------------------------------|
| Buck       | Produces a lower DC voltage                    |
| Boost      | Produces a higher DC voltage                   |
| Buck-boost | Can produce an output above or below the input |

For example, supplying a 5 V, 0.2 A circuit requires 1 W at the output. With a 12 V input and an assumed 90% efficient converter, input power is around 1.11 W and input current around 93 mA. That's why currents on different voltage rails can't simply be added together. Power provides the common basis for the budget.

In RC hardware you'll often see BEC (Battery Eliminator Circuit). This is the name used for a supply intended to power electronics from an existing battery rather than requiring an additional receiver battery. When reading a BEC specification, look at its supported input range, output voltage, current rating and thermal conditions.

## 03 // How electronic components talk to each other

A board can be powered at 5 V while its data pins operate at 3.3 V. The first voltage provides energy to the electronics and the second describes the electrical signal expected by its logic inputs. The datasheet specifies the accepted input levels. Two devices also need a compatible reference for interpreting those levels.

Digital interfaces encode information through voltage levels and timing. Analogue interfaces represent information through a continuously varying electrical quantity. \
The distinction matters when reading a wiring diagram because two wires that look identical can carry completely different kinds of signals.

### 03.1 // UART

We are getting to the interesting stuff here...

UART stands for Universal Asynchronous Receiver/Transmitter. A UART sends bits sequentially, normally using a transmit line (TX) and a receive line (RX). The receiver identifies the start of a character and samples bits using an agreed timing, because the link doesn't carry a separate clock. Both ends need compatible baud rate, data bits, parity and stop bits.

```text
Device A                  Device B
   TX ---------------------- RX
   RX ---------------------- TX
  GND --------------------- GND
```

This is the usual full-duplex arrangement for two compatible logic-level UARTs.

### 03.2 // I²C and SPI

I²C uses two shared lines: SDA for data and SCL for the clock. \
Devices have addresses, so multiple sensors can share one bus. The lines normally use pull-up resistors and open-drain signalling, meaning devices pull the lines low and the resistors bring them high again. \
The pull-up voltage therefore matters for electrical compatibility.

SPI also uses a clock, but typically uses separate data lines and chip-select signals to identify the peripheral. \
It is often used for faster communication with chips on the same board. \
In Part 03, we saw this while examining the SPI connections of my FC's IMUs.

For a really good, more detailed introduction to circuit analysis, see [SparkFun's Ohm's law tutorial](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law) and [series and parallel circuits](https://learn.sparkfun.com/tutorials/series-and-parallel-circuits).

## 04 // Reading my wiring diagram

Now we can go back to my component pile. I drew this schematic in draw.io to keep track of the different boards, their connections and the functions of the individual pads.

It is a wiring diagram, meaning it represents the connections between modules rather than every transistor and resistor inside them.

![My drone wiring diagram, including the ESC, flight controller and external modules](../../images/schema_soc.png)

The FC appears twice in this drawing because I've represented its top and bottom faces. 

They are the same PCB seen from opposite sides, which is why the front/back arrows are reversed.

### 04.1 // Following the supply

At the top right of the diagram, the battery and XT60 form the main DC supply. \
The two large conductors go to the ESC's positive and negative power pads. 

Notice that the small RUSHFPV PFB Lite and its capacitor are drawn on a separate branch across these rails.

![pwr](../../images/blog/close_up_pwr.png)

The main battery current has a direct path to the ESC and the filter branch handles disturbances on the supply. That's the parallel circuit from section 02.2 in a much more expensive form.

My [RUSHFPV PFB Lite](https://rushfpv.net/products/pfb-lite) uses TVS diodes to suppress voltage transients. \
The 35 V / 470 µF capacitor in my parts provides additional capacitance across the supply. 

Its voltage rating is above the pack's 25.2 V full-charge voltage, although transient behaviour and the filter's actual ratings also matter.

The larger capacitor supplied with my stack is another part I have available.

There are four groups of three motor pads on the ESC. The three lines per motor are switched phase connections, rather than three separate DC supply rails.

The two motors pictured are shorthand for the four motor channels, whose positions are indicated in the small sketch at the top left.

### 04.2 // The stack and its smaller connections

The eight-pin harness on the left links the ESC and FC. The diagram shows power, ground, motor-control connections and the telemetry/current-sensing lines together in the same connector. These lines have different electrical purposes even though their wires are bundled together.

![gps](../../images/blog/close_up_stack.png)

The small 5 V, 3.3 V and selectable 5/10 V markings on the FC belong to the power distribution side of the board. The `R` and `T` markings describe receive and transmit signals. Other pads such as `SDA`, `SCL`, `C1` and `VTX` have their own functions. The [Skystars board documentation](https://docs.ardupilot.org/copter/docs/common-skystarsH7.html) is still relevant even after the PCB identification problem I covered in Part 03.

### 04.3 // Receiver, GNSS and compass

On the right is my RP4TD. It has a supply pair and a UART pair, so the four wires represent two different circuits (powering the module and exchanging serial information).

![receiver](../../images/blog/close_up_receiver.png)

The HGLRC M100-5883 at the bottom left has six wires. Two are for power, two belong to the GNSS UART and the other two belong to the compass's I²C bus. Although the GNSS and magnetometer sit on one module, they remain separate devices from the controller's perspective. The labels in the diagram correspond to UART4 and the external SDA/SCL interface.

![gps](../../images/blog/close_up_gps.png)

### 04.4 // The video circuit 

The yellow video line from my Caddx Ratel 2 enters the FC at the camera input marked `C1`.

![cam](../../images/blog/close_up_cam.png)

The line leaving the FC at `VTX` carries the resulting analogue video toward the SpeedyBee transmitter. 

The separate little joystick drawn above the camera is its camera-menu controller...

this [video](https://youtu.be/IVQNwyLsHhA) show how to configure it.

Wiring the VTX to the FC requires some attention so it doesn't burn:

![vtx](../../images/blog/close_up_vtx.png)

The `5/10V` marking on the FC's VTX supply is reallllllly important here !

The board drawing shows the voltage-selection jumper, and the [TX800 manual](https://manuals.plus/m/b0ac5b5f17090dadab7f165bec256e25f8c322246e8de276347aae70379cc4fe) specifies a 3.7–5 V input. A 10 V supply would exceed that range. On my board, I have a solder bridge to remove and move to the position shown in the schematic (the correct one is in the red part of my diagram).

### 04.5 // The Orange Pi

The three lines drawn between the Orange Pi and the FC correspond to a UART connection and its ground reference.

The FC pads are labelled R2, T2 and G. The neighbouring 5 V pad is left unconnected in the drawing because I want to use a USB-C powerbank for power delivery.

![orange](../../images/blog/close_up_orange.png)

The purpose of this interface is to exchange telemetry between the two systems. I've repeated this across the blog a bit too much, but it's the point of the project, and I think it will be useful to people looking for this specifically...

## 05 // Learn how to use a multimeter before a soldering iron

Before I start soldering, I want to be able to answer a few simple questions with my multimeter: is there voltage here? Is this wire connected properly? Have I accidentally connected two pads together? How much current is a component drawing?

### 05.1 // Which mode and where do the probes go?

A multimeter has two probes, one black and one red, and a dial for selecting what you want to measure. On most meters (not mine), the black probe goes into the socket marked `COM`. The red probe goes into the socket marked `VΩ` (or a similar label) for voltage, resistance and continuity.

| Mode                      | What it tells you                                   | Circuit powered?                          |
| ---------------------------| -----------------------------------------------------| -------------------------------------------|
| DC voltage (`V⎓`)         | The voltage between two points                      | Yes, for a supply measurement             |
| Continuity (sound symbol) | Whether two points have a low-resistance connection | No                                        |
| Resistance (`Ω`)          | How much resistance there is between two points     | No                                        |
| DC current (`A⎓`)         | How much current flows through a branch             | Yes, after connecting the meter in series |

The symbols and socket labels may differ slightly on your multimeter. If yours has manual range selection, start with a range above the expected value.

### 05.2 // Is there voltage here?

Select DC voltage. Imagine a small circuit powered by a 5 V DC supply. Put the black probe on its negative terminal (GND) and the red probe on its positive terminal. You should read approximately 5 V. Swap the probes and the reading becomes negative because you have reversed the reference.

The meter measures the difference in voltage between the two points you touch. This is what measuring voltage *in parallel* means: the probes touch either side of the part of the circuit you want to measure, without breaking the existing connection.

On an ordinary PCB, this is how you can check whether a 5 V supply pad really provides 5 V relative to GND. Be careful not to touch two adjacent pads at once with a probe.

### 05.3 // Is this wire connected? Did I create a bridge?

Disconnect all power sources, including USB, and make sure any capacitors are safely discharged before using continuity or resistance mode.

Select continuity mode and touch the two probes together. The multimeter should beep. Separate them and the beep should stop; many meters display `OL` (an open circuit) when nothing connects the probes.

Take a piece of wire and touch one probe to each exposed end. If the wire is intact, you should hear the beep.

That's the mode I'll use most during my soldering check. It helps tp spot a broken connection or an accidental solder bridge. The beep means the resistance is below the meter's continuity threshold. 

### 05.4 // How much resistance is there?

Select the `Ω` mode with the probes in the same sockets. Take an isolated 100 Ω resistor and touch one probe to each leg. The reading should be close to 100 Ω, depending on the resistor's tolerance. A short piece of wire will give a reading close to zero (including the resistance of the probes themselves).

The difference with continuity mode is that you now get a resistance value instead of relying on the beep. If the resistor is already soldered onto a PCB, other paths through the circuit can affect the reading. That's why an isolated resistor is easier to measure.

### 05.5 // How much current is flowing?

Current is the one measurement where I have to connect the multimeter differently. Remember the 5 V supply and 100 Ω resistor from section 02.1? The expected current through the resistor is 50 mA. To measure it, the meter must become part of the loop, so the current passes through it.

```text
Voltage measurement (parallel)     |  Current measurement (series)
                                   |
+5V ----+----[100 Ω]----+---- GND  |  +5V ----( A )----[100 Ω]---- GND
        |               |          |
        +-----( V )-----+          |
```

Never put the probes directly across a battery or power supply while the meter is in current mode: the meter presents a very low resistance in this mode and can create a short circuit. 

## 06 // Time to learn how to solder !

Remember the parcel from La Caméra Embarquée that had apparently decided to take a whole month of holiday at Marignane in Part 02? I've finally received everything from my last order in a second shipment. I now have my two Diatone Mamba FPV soldering practice boards, a flux syringe, desoldering braid, tip cleaner, etc... I've probably been borrowing my team's soldering iron for too long, but they're cool, so it's okay. I also have my silicone mat, wires from earlier and some solder.

![cam order](../../images/blog/cam_embarquee_order.png)

I wanted to practise with something costing 2.90€ before putting the iron anywhere near the FC. I used [this tutorial](https://youtu.be/GoPT69y98pY), [this one](https://youtu.be/jz67KgHzXVw) and [this one](https://youtu.be/nTarXDkjVgg) as references, along with [this build-video series](https://youtu.be/3lZ8EN_rviM) which was cool because we have the same frame. SparkFun also has an excellent [soldering guide](https://learn.sparkfun.com/tutorials/how-to-solder-through-hole-soldering) if you prefer written explanations.

### 06.1 // Understand the tools (well) before touching the board

Solder is a metal alloy with a relatively low melting temperature. When it melts and wets the copper pad and conductor, it creates an electrical and mechanical connection as it solidifies. Wetting describes the way molten solder spreads and adheres to a surface. Oxide layers make that process harder, which is where flux comes in. Someone I won't name here likes to say that flux is like lube: the more you use, the more fun you have... More seriously, flux helps remove oxides and prevents further oxidation during heating.

| Tool                                    | What I use it for                                          |
| -----------------------------------------| ------------------------------------------------------------|
| Temperature-controlled iron             | Transfer heat into the joint                               |
| Solder wire                             | Provide the metal for the joint                            |
| Flux syringe                            | Improve wetting, especially during rework                  |
| Tip cleaner                             | Remove residue from the iron tip                           |
| Desoldering braid (wick)                | Absorb molten solder through capillary action              |
| Isopropyl alcohol                       | Clean compatible flux residue from a cool, unpowered board |
| Multimeter                              | Check the electrical result                                |
| Silicone mat, tweezers and wire cutters | Hold, prepare and inspect the work                         |

The iron's set temperature is not the temperature of the joint. Tip size, contact area and the amount of copper connected to a pad affect heat transfer. \
A small chisel tip is often more useful than a needle-shaped tip because it makes better contact. 

The alloy matters too ! A typical leaded solder melts around 180°C, while common lead-free SAC alloys melt around 220°C.

Typical starting setpoints for a small practice joint are around 320–350°C for leaded solder and 350–370°C for lead-free solder, adjusted to the alloy, tip and board.

If solder won't flow, check the tip, flux and contact area instead of immediately turning up the temperature.

A few safety tips worth knowing !

I'll work on an unpowered practice board with good lighting, but I have no dedicated fume extractor, so I'll be holding my breath, opening my windows and using my ventilation. If you have a fan, it might be a good idea to use it to avoid inhaling fumes...

Also note that isopropyl alcohol is flammable, so it stays away from the hot iron and the board until the work has cooled.

If the solder contains lead, wash your hands after handling it and keep food away from the bench.

### 06.2 // Exercise 1: tin a pad and a stranded wire

<!-- TODO PHOTO: before + element -->

Tinning means coating a surface with a small amount of solder before making the final joint. \
With stranded wire, molten solder flows between the strands by capillary action. The strands become held together, which makes the end easier to solder onto a small pad.

1. Clean the iron tip and apply a thin film of fresh solder to it.
2. Strip a short length of my 26 AWG wire, roughly matching the length of the practice pad. Keep the copper strands intact.
3. Apply a little flux to the exposed copper, then heat the wire with the iron and feed solder into the heated strands.
4. Stop once the exposed strands are wetted. Avoid letting solder travel far underneath the insulation, because that creates a rigid section prone to breaking when repeatedly bent.
5. Put a small amount of flux on a practice pad. Heat the pad and feed solder into it until it is evenly coated.

The result I'm looking for is a uniformly wetted wire end with no stray strands, no melted insulation and a pad covered by a thin, controlled layer of solder.

<!-- TODO PHOTO: untinned wire, tinned wire and tinned pad side by side. -->

### 06.3 // Exercise 2: join a wire to a pad

<!-- TODO PHOTO: before + element -->

Once the wire and pad are tinned, the idea is to melt their solder together. I want to start with the larger pads on the practice PCB, then move toward smaller ones.

1. Place the tinned end flat against the tinned pad and hold it steady with tweezers.
2. Apply a little fresh flux. Touch both surfaces with the iron so the solder reflows together.
3. Add a small amount of solder only if necessary, then remove the iron while keeping the wire still.
4. Let the joint solidify. Inspect it under good light and apply a gentle tug once it has cooled.
5. Check continuity between the other end of the wire and a separate point on the same copper net. Check that the neighbouring isolated pads remain electrically separate.

A good joint should wet both surfaces and have a smooth transition between the copper and solder, without loose strands or movement. Lead-free joints can look more matte than leaded ones, so shininess alone is a poor criterion. A joint where solder forms a ball around the wire without wetting the pad needs rework.

<!-- TODO PHOTO: first wire-to-pad joints and multimeter result. -->

### 06.4 // Exercise 3: splice two wires and insulate the joint

<!-- TODO PHOTO: before + element -->

For this exercise I use two scraps of wire and heat-shrink tubing. Before joining them, slide the tubing onto one of the wires and move it far enough away from the iron that it doesn't shrink prematurely. Strip and lightly tin both ends. Overlap the exposed ends, hold them still and heat them until the solder joins the two conductors. Let the splice cool, inspect it and check continuity. Then cover the entire exposed section with the tubing and shrink it with a suitable heat source.

This is also an opportunity to see how a soldered wire becomes rigid near its joint. On actual hardware, insulation and strain relief are separate requirements: the heat-shrink covers exposed metal, while cable support prevents repeated mechanical stress at the solder joint.

<!-- TODO PHOTO: wire splice before and after heat-shrink. -->

### 06.5 // Exercise 4: create a solder bridge and remove it

<!-- TODO PHOTO: before + element -->

A solder bridge is an (sometimes unintended) connection between two pads. I want to create one deliberately on two independent pads of the unpowered practice PCB, so I know how to recognise and remove it later. Before starting, I'll check with the multimeter that the selected pads are actually isolated from each other.

1. Tin both pads and intentionally connect them with excess solder.
2. Use continuity mode to confirm that the bridge has created a connection.
3. Add a little flux to the bridge and place a fresh section of desoldering braid over it.
4. Put the iron tip on the braid, allowing heat to pass through it and melt the solder underneath. The copper braid absorbs the molten alloy.
5. Lift the iron and braid together while the solder is still molten. If the braid sticks, reheat it instead of pulling against the pad. Cut off the used section before repeating.
6. Let the PCB cool, inspect the gap and check that continuity between the independent pads is gone. Retin the pads lightly if they need it.

<!-- TODO PHOTO: bridge before removal, the used braid and isolated pads after rework. -->

### 06.6 // Exercise 5: desolder a wire without destroying the pad

<!-- TODO PHOTO: before + element -->

This time I take one of the joints from exercise 2 and remove its wire. Apply fresh flux, reheat the joint, lift the wire only when the solder is molten and remove excess solder with the braid. Allow the board to cool between attempts. Pads can detach from a PCB when overheated or pulled, and I would much rather discover that limit on the practice board than on my H743.

Inspect the exposed pad for damage, then tin it again and attach a new wire. The exercise is successful if the pad remains attached and the replacement joint passes the same electrical and mechanical checks as before.

### 06.7 // Exercise 6: small pads versus large pads

<!-- TODO PHOTO: before + element -->

For the last exercise I will work with both my wire sizes on the corresponding practice-pad sizes. Larger copper areas absorb heat faster, and thick wire also conducts heat away from the joint. I'll compare how the tip's contact area and the amount of solder affect wetting. If a joint takes too long to heat, stop and let it cool, then reconsider the tip and technique. For the smallest pads, I want to practise controlling the amount of solder and positioning the wire precisely.

<!-- TODO PHOTO: comparison of my larger and smaller solder joints. -->

### 06.8 // Check the results !

I'll keep the failed joints on the board, since they're probably more useful to photograph than the ones I eventually get right. They will be good examples of what not to do !

<!-- TODO PHOTO: both practice PCBs after the exercises, including mistakes and repaired joints. -->

I still have to complete these exercises before soldering the actual electronics. I didn't talk much about my smoke stopper/ShortSaver, but it will be used for the final powered checks.

Next : Part 06 is where the soldering, physical assembly and staged bench checks of the real aircraft will take place (finally !!!).