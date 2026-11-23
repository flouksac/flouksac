---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 05"
date: 2026-11-22
draft: true
deck: "Voltage, current, regulators, UARTs and the wiring plan before I touch the soldering iron."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 5
---

{{< callout title="Articles under heavy construction" >}}
This is the electrical theory and wiring plan. The actual soldering and physical assembly happen in Part 06. Final pin assignments and measurements still need checking against my board.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
How the two batteries feed the propulsion, avionics and Linux payload; why voltage rails, current limits, grounds and UART logic levels matter; and how I plan to check every connection before applying power. The soldering workflow and the real test results belong to the next chapter.
{{< /callout >}}

## 00 // Learning electronics the expensive way

Hardware was part of the attraction of this project. I've spent years around computers, but I had barely touched embedded electronics or serious soldering. I started with a multimeter, a precision screwdriver kit and a laptop. The shopping list grew into a miniature workshop surprisingly fast.

I want this part to be understandable to someone with the same starting point, because all the acronyms become a lot less mysterious once you trace a real wire from one component to another. The actual soldering and physical assembly will happen in Part 06. First, I need to know what every connection does.

## 01 // Four equations and a battery

Voltage is the electrical potential difference between two points. Current is the amount of charge flowing. Resistance describes how strongly a conductor or component resists that flow. Power is the rate at which energy is consumed; energy tells me how long a battery can sustain a load.

| Quantity | Symbol | Unit | What it tells me here |
|---|---|---|---|
| Voltage | V | volts (V) | Whether a component can tolerate its supply rail |
| Current | I | amperes (A) | What the wire, connector, regulator and battery must carry |
| Resistance | R | ohms (Ω) | Cable losses, heating and voltage drop |
| Power | P | watts (W) | Instantaneous electrical demand |
| Energy | E | watt-hours (Wh) | Battery runtime at a given average load |

`V = I × R` and `P = V × I`. For battery planning, `E (Wh) ≈ nominal voltage (V) × capacity (Ah)`.

My **Kaëlion 6S 5000 mAh** is rated at **21.6 V nominal**, **108 Wh** and **45 A maximum discharge**. Its nominal voltage isn't the fully charged voltage: six lithium-ion cells at around 4.2 V reach **25.2 V** in series. Anything connected straight to the battery needs to tolerate that voltage and the transients produced by the motors and ESC.

The **60 A** marking on each ESC channel doesn't turn a **45 A** battery into a 240 A supply. The combined aircraft demand still comes from the same battery. With four 2807 motors, the real propeller/current curve matters much more than a maximum number printed on the ESC carton.

## 02 // Two energy sources, several voltages

I chose a separate phone powerbank for the Linux payload. The Kaëlion runs the motor/ESC system and, through the flight stack's appropriate power paths, the FC, GNSS, receiver and FPV equipment. The **10.100QC** supplies the Orange Pi through 5 V USB.

```mermaid
flowchart TB
    B["Kaëlion 6S / 21.6 V nominal"] --> ESC["Skystars AM60 ESC"]
    ESC --> M["Four EMAX motors"]
    ESC --> FC["Skystars H743 FC / regulated rails"]
    FC --> GNSS["GNSS + compass"]
    FC --> RX["RP4TD / CRSF"]
    FC --> FPV["Caddx camera + TX800 VTX (verified rail required)"]
    PB["10.100QC powerbank / 5 V USB"] --> PI["Orange Pi Zero 2W"]
    PI --> HUB["Optional USB hub and RF interfaces"]
    FC <-->|"MAVLink UART + shared signal ground"| PI
```

This is the **logical** diagram; it doesn't describe the FC's exact pad names or the ESC's specific regulated outputs. Those will come from the verified Skystars revision and the pin-by-pin diagram at the end of this chapter.

<!-- TODO IMAGE: draw an actual voltage-domain diagram with exact input ranges, regulator output capacities and the powerbank's measured USB rail. -->

## 03 // Regulators, BECs and the temptation to wire everything to 5 V

A **buck** regulator steps voltage down, a **boost** steps it up, and a **buck-boost** can do either. A **BEC** is a regulator used to provide suitable power to onboard electronics. The key specifications are input-voltage range, output voltage, continuous and peak current, efficiency, ripple, heat and physical size.

I don't need to add a new 5 V buck for the Orange Pi in the present design, because the companion has its own powerbank. The VTX, camera, GNSS and receiver still need their correct supply outputs and a check of how much current those outputs can actually provide.

| Consumer | Planned supply | Check before connecting |
|---|---|---|
| Four motors | 6S battery through ESC | Propeller-specific current demand and 45 A battery limit |
| H743 FC | Skystars stack power path | Actual board revision, FC input and onboard regulated rails |
| HGLRC M100-5883 | Compatible regulated supply | Rated voltage, pinout and I²C/UART levels |
| RP4TD | Regulated 5 V | Current budget, TX/RX pin mapping |
| Caddx Ratel 2 | Camera-compatible regulated rail | Camera input range; whether using the VTX's camera output |
| SpeedyBee TX800 | **3.7–5 V input** | Available rail current and airflow at higher RF powers |
| Orange Pi Zero 2W | **5 V USB powerbank** | Startup peak, powerbank output rating and cable drop |
| USB hub + RF adapters | From Orange Pi/USB power path | Total peak load and whether a powered hub is required |

A regulator rated for a given current may still have thermal limits in a cramped enclosure. I'll measure the 5 V rails *under load* rather than trust a no-load multimeter reading.

## 04 // Capacitors, TVS diodes and my little RUSH board

The **RUSHFPV PFB Lite** has TVS diodes and a **35 V / 470 µF capacitor**. The capacitor provides local energy storage across the input rails, helping absorb fast supply disturbances. A TVS diode limits some voltage spikes by conducting when the voltage rises above its clamping region.

The Skystars stack also came with its own larger capacitor. I need to review where those parts belong in the battery/ESC circuit, how the grounds and positive rails connect, and whether the 35 V ratings leave enough room for the transients of a fully charged 6S system.

The RUSH board is **not** a 5 V regulator, and it isn't a substitute for a fuse or correct polarity. I won't assume that two capacitors thrown somewhere on the frame solve all the motor noise either.

<!-- TODO IMAGE: close-up of capacitor polarity and the two intended battery/ESC attachment points; photograph actual markings before soldering. -->

## 05 // Grounds and logic levels

A DC circuit needs a return path. On the main supply, that return carries motor and avionics currents. For the data connection between the FC and Orange Pi, the two devices also need a common electrical signal reference, even though their power comes from separate batteries.

A UART is a digital interface. Its logic-level voltage is **not** the 5 V supply voltage just because the same module runs on 5 V. I must verify the Skystars UART levels and the Orange Pi's **3.3 V GPIO UART** compatibility before joining any signal pins. Never put a battery or 5 V power rail on a 3.3 V data pin.

<!-- TODO IMAGE: simple three-wire FC-to-Orange Pi UART schematic with TX/RX crossing and shared GND, using verified board pins. -->

## 06 // UART: two wires and a lot of ways to get it wrong

An ordinary UART link is full duplex: one side's **TX** goes to the other side's **RX**, and vice versa. Both sides need the same baud rate and compatible logic voltages. Ground gives those voltages a shared reference.

The FC will eventually send MAVLink telemetry to the Orange Pi over a reserved UART. The RP4TD uses its own serial connection for CRSF/ExpressLRS. The GNSS receiver and compass have their own interfaces, and VTX control may take another port. I'll map **actual pads to ArduPilot's logical `SERIALx` parameters** rather than assume printed `TX2` automatically means `SERIAL2`.

![26 AWG wiring I bought for serial signals](../../images/blog/uart_cables.webp)

Useful reference: [ArduPilot's serial-port configuration](https://docs.ardupilot.org/copter/docs/common-serial-options.html).

## 07 // Wire gauge, connectors and strain relief

I bought thicker silicone wire for power, thinner wire for signals, and enough heat-shrink to make a small craft store jealous. Each path has different electrical and mechanical demands.

| Path | Cable / connector plan | What I'll validate |
|---|---|---|
| Battery to ESC | XT60 and appropriately sized silicone power wire | Polarity, current rating, mechanical retention |
| ESC to four motors | Motor leads and suitable phase-wire splices | Routing, insulation, distance from propellers |
| FC to RP4TD / GNSS | Thin flexible signal and regulated-supply wires | Actual pins, strain relief, electrical clearance |
| FC to TX800/camera | Correct video and control harness | 5 V supply capacity, video ground and connector orientation |
| Orange Pi power | USB cable from the existing powerbank | Cable loss, connector fit, actual load |
| FC ↔ Orange Pi | Three-wire TX/RX/GND link | Logic voltage, pinout and UART device mapping |

The carbon frame is electrically conductive and has sharp edges. A cable that clears the propeller in FreeCAD can still vibrate against an arm in flight. The routing needs insulation and some mechanical slack where parts move.

![The thicker silicone power cable bought for the ESC and battery connections](../../images/blog/big_cables.webp)

## 08 // My soldering references

I borrowed my team's soldering iron and have been learning the difference between a clean joint and a blob of solder that merely looks attached. The videos I kept coming back to were [this soldering tutorial](https://youtu.be/GoPT69y98pY), [this one](https://youtu.be/jz67KgHzXVw), and [this one](https://youtu.be/nTarXDkjVgg). For cable placement and clean assembly I also took inspiration from [this build-video series](https://youtu.be/3lZ8EN_rviM).

In Part 06 I'll photograph the actual joints and cable routes. The order I want to follow is: plan the route, cut and strip, tin the pads and wire ends where appropriate, solder, inspect under good light, clean the flux residue if required, then test electrically before hiding the joint under heat-shrink.

<!-- TODO IMAGE: macro comparison of a good joint, poor wetting and excessive solder, photographed on my practice boards. -->

## 09 // The checks before the first battery connection

I'll use the multimeter and the Vifly ShortSaver 2 rather than treat the first plug-in as a test of luck.

| Check | Expected result | Actual result |
|---|---|---|
| XT60 positive/negative orientation | Correct polarity | TODO |
| Supply rails against GND | No unintended short | TODO |
| Soldered pads and adjacent tracks | No solder bridges | TODO |
| FC power input and voltage regulator rating | Matches the verified PCB | TODO |
| VTX supply | Within 3.7–5 V under load | TODO |
| FC/Orange Pi UART | Correct pinout and logic levels | TODO |
| Companion USB supply | Stable 5 V under the expected load | TODO |
| Motor/prop clearance | No wire can contact rotating parts | TODO |

## 10 // What I can draw now, and what I still need to measure

The logical diagram above fixes the architecture. The physical diagram will be a different drawing: **the actual Skystars pads, wire colours, connector pin 1 and power destinations**, revised after I confirm which H743 PCB arrived. I'll add it once those details are checked.

<!-- TODO IMAGE: final exact physical wiring diagram, sourced from the actual board photographs, not the unrelated schema_soc.png graphic. -->

The next article is the FreeCAD and assembly work, including the soldering. I'll use this chapter's tables to check the finished wiring and replace the estimates with measured voltages and current draws.