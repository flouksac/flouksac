---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 04"
date: 2026-11-22
draft: true
deck: "The second brain: picking an Orange Pi, planning its interfaces and preparing a headless Linux payload."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 4
---

{{< callout title="Articles under heavy construction" >}}
The Orange Pi has not been powered up yet. Hardware comparisons and interface choices are being researched; installation screenshots and successful commands will be added after the first headless boot.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
Why I'm putting an Orange Pi Zero 2W alongside ArduPilot, how I want to power it, manage it remotely and connect Wi-Fi/Bluetooth/LTE equipment, and which interfaces still need a proper bench test. I'll also document a minimal headless Linux setup, including what I can and can't do without a micro-HDMI cable.
{{< /callout >}}

## 00 // Why give the drone a second brain?

The whole reason I started this project was the idea of having a Linux computer physically present somewhere that I couldn't easily reach myself. For authorised red-team work, that opens up a fairly absurd collection of possibilities. I can run my own software, store RF measurements, manage wireless interfaces and send results back to infrastructure I control, all from a machine that happens to fly.

The Skystars H743 is responsible for keeping the quad in the air. ArduPilot already knows about flight sensors, navigation, motor outputs and failsafes. I want the companion to handle everything else: Linux networking, USB devices, data collection, storage and remote administration. Its processes can crash without becoming the flight controller's problem.

```mermaid
flowchart LR
    Pilot["RadioMaster Pocket"] -->|"ExpressLRS 2.4 GHz"| RX["RP4TD receiver"]
    RX -->|"CRSF / UART"| FC["Skystars H743 / ArduPilot"]
    FC <-->|"MAVLink / UART (planned)"| PI["Orange Pi Zero 2W"]
    PI --> SD["microSD / local logs"]
    PI --> USB["USB hub (planned)"]
    USB --> WIFI["Wi-Fi / BLE / optional SDR"]
    PI -.->|"LTE or local maintenance (planned)"| SERVER["My management server"]
    FLIGHT["Kaëlion 6S"] --> FC
    POWER["10.100QC powerbank"] --> PI
```

Those lines are the *intended* architecture. The FC/companion UART, USB expansion and management backhaul are still to be wired and validated.

## 01 // The computer I wanted and the one I bought

Initially I wanted a Raspberry Pi Zero 2 W. A cheap, tiny Linux board with a familiar ecosystem sounded perfect. Except finding one at a sane price turned into a joke. A board I remembered as an inexpensive little computer was showing up at completely absurd reseller prices. I'm not paying speculative prices for a computer that's meant to be bolted under a drone.

I looked at alternatives with the same kind of footprint. An ESP32 crossed my mind, but its microcontroller environment is too restrictive for the Linux networking tools and USB peripherals I want. The Orange Pi Zero 3W was tempting too; the Zero 2W ended up being the smaller financial commitment for this first iteration.

I bought an **Orange Pi Zero 2W with 1 GB RAM**. I still need to boot it for the first time.

![My Orange Pi Zero 2W and its included antenna](../../images/blog/orange.webp)

| Board / approach | Why I considered it | My decision or remaining question |
|---|---|---|
| Raspberry Pi Zero 2 W | Small, well-known Linux platform | Availability and reseller pricing pushed me away |
| Orange Pi Zero 2W, **1 GB** | Tiny Linux SBC, GPIO and USB expansion possibilities | **Purchased**; verify the exact ports and current draw |
| Orange Pi Zero 3W | Another compact Linux candidate | More expensive for my first attempt |
| ESP32-based hardware | Cheap and small | Too limited for the software environment I want |

<!-- TODO: fill in a *verified* specs box from the exact Zero 2W 1 GB manual: SoC, RAM, storage, usable USB ports, wireless chipset, UART GPIO pins, 5 V input rating, board dimensions and measured mass. Do not substitute another Orange Pi model's pinout. -->

## 02 // Bare board first, USB expansion later

At the moment the Orange Pi is completely bare. The first tests only need its built-in wireless interface, the included antenna, a microSD card and power. I don't want to turn a simple first boot into a debugging session involving three adapters and a hub.

Eventually, I expect to hang a USB hub off it for external Wi-Fi and Bluetooth hardware, and perhaps an SDR. That makes USB *power delivery* and *bandwidth* part of my payload design. A hub doesn't create additional upstream bandwidth, and an underpowered adapter can disconnect right when the Linux machine is doing something interesting.

<!-- TODO IMAGE: top-down photo annotating actual Orange Pi ports, the USB host/OTG path, microSD slot and cable direction inside the FreeCAD mount. -->
<!-- TODO: verify that the chosen hub can operate from the Orange Pi's available USB host interface, including connector direction and any required external power. -->

## 03 // Wi-Fi: the hardware rabbit hole

For the RF side, I'd like to cover **2.4 GHz, 5 GHz and 6 GHz** with as few adapters as practical. That points toward Wi-Fi 6E equipment, but I keep finding the same irritating compromise: the compact tri-band adapters I like rarely make their antennas easy to replace. On a flying computer, antenna placement is half the fun.

One candidate is the **BrosTrend AXE3000 Linux tri-band USB adapter**, which I found around **€40**: [the listing I saved](https://www.amazon.fr/gp/product/B0F6MY7H62?smid=A3BNDJYVD3XCBW&psc=1). I'm **not treating the product name as proof of monitor mode, injection support, removable antennas or Linux 6 GHz operation**. I need its real chipset, driver and firmware details before buying it.

| Requirement | My acceptance test |
|---|---|
| Kernel and driver | Identify chipset; verify the driver on the Linux image I actually boot |
| 2.4 / 5 / 6 GHz | Check reported bands and regulatory-domain support, not packaging claims |
| Monitor mode | Verify advertised interface modes with the installed driver |
| Injection capability | Determine whether the specific chipset/driver combination supports the operations I need in an authorised lab |
| Antenna connectors | Check for actual external connectors and the antenna system's supported bands |
| USB stability | Run sustained traffic while logging resets and power use |
| Total installed mass | Count the adapter, connector, cable, strain relief and mounting hardware |

6 GHz has its own regulatory and driver constraints. I won't promise tri-band RF capability until the OS, hardware and local rules agree.

## 04 // Antennas, gain and the carbon sandwich

I keep looking at omnidirectional antennas, cloverleaf/mushroom designs, quads and little patch arrays. The idea of putting a ridiculous antenna system on the drone is admittedly appealing. The annoying bit is finding something that actually covers the intended bands, fits the available connectors and survives the installation.

Gain, radiation pattern and polarisation are different decisions. An omni gives useful coverage in many directions, while a patch concentrates energy into a preferred region. Feedline loss and connector quality can undo an impressive gain number very quickly. Then there's the carbon frame, the 5.8 GHz FPV transmitter, the 2.4 GHz ELRS receiver and the antenna geometry I already fought over in FreeCAD.

I'm keeping the initial antenna setup simple. Later I'll compare actual received signal and link quality with the motors/FC/VTX running, instead of arranging the antennas according to how cool they look.

<!-- TODO IMAGE: annotated FreeCAD top/rear views showing ELRS x2, 5.8 GHz VTX, GNSS mast and planned Wi-Fi antenna keep-out volumes. -->
<!-- TODO: document antenna connector types, cable lengths, 2.4/5/6 GHz coverage and polarisation before choosing replacement antennas. -->

## 05 // Bluetooth and future SDR

I don't want to lock myself into a board that rules out whole classes of authorised RF experiments. Bluetooth Classic and BLE support depend on the adapter, the radio controller and the host software, and I may need a separate USB dongle if the built-in solution can't do what I want. I've also been looking at hardware from Makerdiary, but I haven't selected anything yet.

An exposed HackRF-style board could be a later payload. I haven't worked through its physical or electrical integration, so it's staying in the **optional** column for now. USB bandwidth, supply current, heat, antennas, additional weight and RF interference all need their own numbers before it joins the actual aircraft.

## 06 // The management link: C2 or nothing

I want the Orange Pi controllable from my own server. When a mobile link exists, it should be able to reconnect, report its health and transfer the data it collects. The Linux payload also needs an offline mode: losing the management connection shouldn't wipe the logs or make it impossible to land the quad.

I'm considering a **USB LTE modem or cellular expansion board with a SIM**. I don't want another GNSS system by default; I already have one connected to the FC. I need to compare actual modem power draw, Linux support, interfaces, antenna connectors, coverage and whether its GNSS function is optional. A specific modem is still to be chosen.

For maintenance at home, the Orange Pi could expose a local Wi-Fi access point once that's configured, or be administered over a supported USB network path. I'll document the actual recovery method I can use if the normal network is gone. Remote connections will use authentication and encryption rather than a permanently open administrative port.

<!-- TODO IMAGE: data-flow diagram with local collection, microSD queue, mobile uplink, remote server and loss-of-connectivity behaviour. -->

## 07 // The microSD card is the first database

For now, everything will live on microSD, with copies of important data sent back to my server when connectivity permits. My first card is a **SanDisk 64 GB**. I haven't chosen an elaborate storage design and I don't need one to boot Linux.

![SanDisk 64 GB microSD card for the companion computer](../../images/blog/sd_card.webp)

I do need to think about sudden power loss, write amplification from constant logging and how I separate OS files from collected data. That's worth a small test: write logs continuously, cut the payload power on the bench, then see what survived. I'd also like the flight telemetry and companion records to share a useful time reference so I can correlate events after a run.

## 08 // Power: my existing 10.100QC battery

The companion is getting its own powerbank: **10,000 mAh, 38.5 Wh**, with a **6,500 mAh rated capacity** printed on the label. Assuming that rated capacity describes the 5 V USB output, that works out to **32.5 Wh**. With the same 20% planning reserve as the flight battery, I get **26 Wh** for runtime calculations. Part 02 has the full table.

At an estimated **4–6 W** for the Orange Pi and a modest USB workload, that's **roughly 4 h 20 min to 6 h 30 min** on paper. I need to check that the powerbank's output can supply the Orange Pi's startup and USB peaks, then measure the running system. Those figures are not a benchmark of my 1 GB board.

## 09 // No micro-HDMI cable. Now what?

I have an unused microSD, the Orange Pi and my laptop. I do **not** have a micro-HDMI cable. My Thunderbolt dock has an HDMI monitor plugged into it, but the dock normally routes video coming *from* a host computer; it doesn't magically turn the Orange Pi's USB port into an HDMI video output. So I plan to go **headless**.

The [official Orange Pi Zero 2W page](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-2W.html) is the starting point for firmware images and the board-specific user manual. I'll choose a lightweight **Debian-compatible CLI image** that supports this exact board. Before flashing it, I need to check how **that image** configures first-boot networking and SSH. Different images use different mechanisms, and inventing a universal `/boot/wifi.conf` is a good way to spend an evening with a board I can't reach.

My first-boot checklist:

1. Download the board-specific image and record its exact release, kernel and checksum.
2. Flash the **SanDisk 64 GB** card after verifying the target disk on the laptop; boot the Orange Pi from that card.
3. Use the image's documented Wi-Fi/SSH provisioning mechanism to reach it headlessly. If the chosen image offers no reliable provisioning method, arrange a compatible serial console or micro-HDMI access before proceeding.
4. Log in, change any initial credentials, set up SSH keys, update packages and check the architecture and kernel.
5. Record `uname -a`, `cat /etc/os-release`, `ip -br addr`, `lsusb` and the board's temperature and memory usage.
6. Shut it down cleanly, power it from the 10.100QC, and measure idle draw before adding a hub.

<!-- TODO IMAGE: first SSH login, `uname -a` and `lsusb`, with secret values redacted. -->
<!-- TODO: record the actual official image URL, checksum, first-boot provisioning steps and final username; never publish credentials. -->

## 10 // UART to ArduPilot

I'm leaning toward a free UART on the Skystars, possibly UART2, for a MAVLink connection. The Orange Pi has GPIO pins for serial interfaces, but I **must verify the Zero 2W's physical header numbering** and make sure those pins aren't claimed by the Linux serial console. I shouldn't infer its TX/RX pinout from some other Orange Pi tutorial.

The actual connection will need **TX crossed to RX, RX crossed to TX and a shared GND**. Both endpoints must have compatible logic levels; the 5 V power pin is not a UART signal. I'll verify the FC revision's pinout before wiring it to the Orange Pi.

<!-- TODO IMAGE: exact Zero 2W physical-pin diagram beside the verified Skystars UART pad map. -->
<!-- TODO: perform an isolated UART loopback on the Pi and record /dev/tty* mapping before connecting the FC. -->

## 11 // What happens when the Linux payload dies?

A Linux process will crash eventually. A USB adapter can reset. The powerbank can switch off. I want to know what the aircraft will do in every one of those cases *before* trusting the system in the air.

| Failure | Expected companion behaviour | Aircraft behaviour to verify |
|---|---|---|
| Wi-Fi adapter crashes | Restart adapter/service; record the gap | Manual RC and FC navigation remain available |
| LTE/C2 link disappears | Buffer records locally, retry connection | Flight control remains independent |
| USB hub resets | Devices re-enumerate, service recovers | No effect on RC/FC links |
| microSD fills up | Stop or rotate logs; keep OS recoverable | No flight-control dependency on storage |
| Orange Pi reboots or browns out | Automatic service restart; record downtime | ArduPilot remains in control |
| FC-to-Pi MAVLink drops | Detect timeout and stop trusting old telemetry | FC follows its own configured failsafes |

I want to validate this on a bench first. Network-side tests can be done with all propulsion hardware disconnected.

## 12 // Packaging this mess under a drone

My FreeCAD mount puts the Orange Pi underneath the frame with its connectors facing down. I want access to the microSD from the back, usable USB clearance, ventilation and some way to prevent a connector from vibrating loose. The 3D modelling already took enough revisions without cable strain becoming the next surprise.

The actual TPU design and assembly belong in Part 06. For this chapter, I'll record the installed mass, physical dimensions and required port clearances, then hand those numbers to the electrical and mechanical budgets.

<!-- TODO IMAGE: close-up or FreeCAD section showing the rear SD-slot access and underside USB clearance. -->

## 13 // The bench exit criteria

| Check | Status |
|---|---|
| Debian-compatible CLI system boots from microSD | TODO |
| Headless Wi-Fi + SSH access works | TODO |
| Idle and loaded power measured on the 10.100QC | TODO |
| Actual UART pins and kernel device identified | TODO |
| USB hub enumerates the first adapter | TODO |
| Storage survives a controlled power-loss test | TODO |
| Management access has a documented recovery path | TODO |

I don't need to buy every RF dongle to finish this chapter. I need one Orange Pi that boots reliably and a clean path from it to the flight controller. Then I can start making the payload interesting.