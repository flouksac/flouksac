---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 03"
date: 2026-11-22
draft: true
deck: "ArduPilot on an unassembled Skystars H743: from identifying the board to a first USB connection."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 3
---

{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
Why I chose ArduPilot instead of the usual FPV firmware, how to identify the Skystars PCB revision, and what to prepare on Ubuntu before flashing an FC that isn't wired to anything yet. The end goal for this chapter is a recognised board, a recorded firmware target and a reproducible first connection.
{{< /callout >}}

## 00 // ArduPilot instead of Betaflight?

When I first started looking into FPV, I assumed I'd be using Betaflight. Most of the builds I kept finding used it, especially the freestyle and racing ones. Then I started researching about companion computers and wanted the FC to provide navigation, telemetry and predictable autonomous behaviour.

That's when ArduPilot began making much more sense to me. It already has a mature MAVLink ecosystem, navigation modes, etc... 

There's an interesting history behind these projects, too, from the MultiWii days (*Wii* as in Nintendo) to modern dedicated flight controllers. 

![Some timeline on fpv firmware](../../images/blog/chronology_fpv.png)

For the annectode MultiWii was a major turning point in drone history because it made building and stabilizing multirotor aircraft affordable, open-source, and accessible to hobbyists around 2010. Created by Alexandre Dubus ("Alexinparis"), it showed that you did not need expensive proprietary autopilots to get stable flight.
Then there are been many forks and alternative for differents kind of projects however ardupilot has a longevity that no other firmware have so i hope it will keep up ;)

## 01 // What did I actually receive?

As mentionned in the previous article, I ordered a **Skystars H743 HD Dual Gyro + AM60 AM32** stack. The flight controller I received looks closer to the discontinued **Skystars H7 Dual Gyro + AM60 AM32 / H7HDV2** product photos on rotorama website, especially the red vibration-damping grommets/absence of stickers on the chip. Hopefully i confirmed that the processor belongs to the **STM32H743** family, but that alone doesn't identify the PCB revision or the firmware target so i've compared each pin of the PCB and it seems to match too. 

ArduPilot has separate documentation for [Skystars H7 HD](https://docs.ardupilot.org/copter/docs/common-skystarsH7.html) and [Skystars H7 HD V2/V3](https://docs.ardupilot.org/copter/docs/common-skystarsh7hdv2.html). The respective firmware folders include `SkystarsH7HD-bdshot` and `SkystarsH7HDV2`. I need to match the **PCB silk-screen, component layout and pinout** before choosing between them.

The stack i ordered :
![what i orderd](../../images/blog/skystars-i-ordered.webp)

The stack i received : 
![what i received](../../images/blog/stack_received.png)

At the first glance i tought that the first picture was made by AI when i deep dive into it but it seems not so i was really confuse. 

The main difference on the specs seems that the one i receive has a barometer (usefull to tell at wich altitude the drone is) and the one i ordered didn't ? the reference of the IMU might not be the same to also it's amplified as if i change the lang on n-factory i got either BMI270 or an ICM42688P while on the received one it should be a ICM42688... I really Hope that it wont be an issue anyway... 
## 02 // The bench

I'm starting with the bare flight controller, a USB cable and my Linux laptop. There is nothing wired o rattached to the FC for this first test. It makes it easier to understand what the board itself is doing.

### 02.1 // Install the basic tools

As me you'd need three things on your laptop : 
- a way to get USB enumeration, 
- a tool to recognise the STM32 DFU bootloader if required, 
- and a ground-control application that can communicate with ArduPilot after flashing.

```bash
sudo apt update
```

![sudo apt update](../../images/blog/start_by_update.png)

```
sudo apt install usbutils dfu-util
```

Then i install some packages

![sudo apt install](../../images/blog/install_packages.png)

### 02.2 // Find the FC in the USB device list

Before plugging the board in, list the USB devices:

![lsusb empty](../../images/blog/no_usb.png)

Connect the FC with a USB **data** cable. Then run:

```bash
lsusb
ls -l /dev/serial/by-id/ 2>/dev/null || true
```

![usb plugged](../../images/blog/usb_plugged.png)

As you may seen on the screenshot their is the entries "Bus 003 Device 009: ID 0483:5740 STMicroelectronics Virtual COM Port" and "lrwxrwxrwx - root 23 nov.  19:52  usb-Betaflight_Betaflight_STM32H743_3763335F3233-if00 -> ../../ttyACM0" they both represent the smt32 microchip

Wich is cool as it tels that the MCU boots, Ubuntu sees it, and the FC currently exposes a Betaflight virtual serial port. The long number in the symlink is a device identifier, not an ArduPilot target. 
My actual serial port is /dev/ttyACM0 (it may be different on another computer).

This is normal operating mode, not DFU. DFU will show a different USB product ID, 0483:df11, and normally no /dev/ttyACM0 port from Betaflight.

### 02.3 // Fix serial permissions if the app cannot connect

I check the ownership of the serial device with `stat -c '%A %U %G %n' /dev/ttyACM0` and i 've seen that i wan't in the group "dialout" for serial device so i added myself in

```bash
sudo usermod -aG dialout "$USER"
```

**Log out and back in or open a new shell** for the new group membership to take effect. you can verify it by running `id -nG` again. 

If the serial device appears and immediately becomes unavailable, check whether `ModemManager` is grabbing it. you can stop the service temporarily with :

```bash
sudo systemctl stop ModemManager.service
```

### 02.4 // Ask Betaflight which board this actually is
Betaflight can provide more useful information before I erase it.

1. Open [Betaflight App](https://app.betaflight.com/) in a Chromium-based browser/firefox, or use a [compatible desktop Configurator release](https://github.com/betaflight/betaflight-configurator/releases) if the installed firmware is too old for the web app.
2. Select the FC's USB serial device (`/dev/ttyACM0`, or its corresponding entry in the port selector) and press **Connect**.
3. Open the **CLI** tab.
4. Enter these commands **one at a time**:

```text
version
status
resource
diff all
dump all
```

![cli betaflight](../../images/blog/cli_betaflight.png)

## 03 // Choosing the firmware without guessing

ArduPilot publishes firmware builds at [firmware.ardupilot.org](https://firmware.ardupilot.org/). As I now know that the two fc are equivalent i can download it... I also keep a local copy of the downloaded binary.

I got mine from this link : https://firmware.ardupilot.org/Copter/stable/SkystarsH7HD-bdshot/ and i donwloaded arducopter_with_bl.hex because it already have betaflight

![dl](../../images/blog/dl_ardupilot.png)

with_bl means it also contain a bootloader for ardupliot 

| Item | My result |
|---|---|
| PCB revision / silkscreen | Seems to be the H7HD with a stm32h743 VIT6 7826Z VQ PHL AA 342              |
| Official board documentation | i will go with the first one [H7 HD](https://docs.ardupilot.org/copter/docs/common-skystarsH7.html) / [H7 HD V2/V3](https://docs.ardupilot.org/copter/docs/common-skystarsh7hdv2.html) |
| ArduPilot Copter version | TODO |
| Firmware target | TODO: verify against the actual PCB |
| Downloaded file and checksum | TODO |
| Upload method | TODO: confirm the method supported by this bootloader |
| Recovery/stock firmware | TODO |
## 04 // First flash and connection

The actual flashing session will go here, step by step, once I have the screenshots and terminal output:

1. Identify the board and select its documented ArduPilot firmware target.
2. Open the compatible flashing tool or ground-control station and confirm that it detects the board.
3. Select the previously recorded firmware file and flash it using the board's supported method.
4. Reconnect over USB, confirm the reported firmware/version and export a parameter backup.
5. Photograph the board's LEDs and record anything unexpected.

<!-- TODO IMAGE: screenshot sequence (firmware selection, flash result, first GCS connection). -->
<!-- TODO: do not publish as a completed tutorial until every step matches a successful run on the exact FC. -->

## 05 // Parameters before calibration

ArduPilot exposes parameters for board orientation, serial ports, GNSS, receiver input, motor outputs, battery monitoring and failsafe behaviour. I'll keep a baseline parameter export before changing anything, then save a new one after each major group of changes. That should make it much easier to undo one of my inevitable mistakes.

I'm deliberately postponing compass, accelerometer and RC calibration until the hardware they depend on is installed. Motor direction, output assignment and battery measurements belong to the completed aircraft as well.

<!-- TODO IMAGE: annotated GCS parameter screen showing the export/backup action. -->

## 06 // Reserve the serial interfaces

I bought the H743 partly for its UARTs. The tentative allocation is:

| Peripheral | Interface | What needs checking |
|---|---|---|
| HGLRC M100-5883 | GNSS over UART, compass over I²C | Exact FC pads, power rail, I²C availability and interference |
| RadioMaster RP4TD | CRSF/ExpressLRS over a bidirectional UART | TX/RX mapping and EU-LBT firmware |
| SpeedyBee TX800 | Video signal + VTX control | Actual Skystars pads, supply voltage and supported control protocol |
| Orange Pi Zero 2W | MAVLink over a free UART | **3.3 V logic compatibility**, physical pinout, serial-console conflicts |
| ESC | FC-to-ESC harness | Confirm the actual pin assignment and telemetry availability |

ArduPilot's `SERIALx` naming is logical and does not necessarily match the printed `TX1` / `RX1` labels on the PCB. I'll use the board documentation to create a proper pin-level map before I solder anything. [ArduPilot serial-port reference](https://docs.ardupilot.org/copter/docs/common-serial-options.html).

<!-- TODO IMAGE: FC photo with each reserved port colour-coded; use my actual board revision. -->

## 07 // What counts as a successful bench test?

A clean USB connection, a confirmed firmware identity, visible internal sensors and an exported parameter file. That's all I want from this phase. I'll save the results in a table instead of writing "it worked" and expecting anyone to reproduce it.

| Check | Result / evidence |
|---|---|
| USB / DFU device detected | TODO |
| Correct firmware flashed | TODO |
| GCS identifies firmware version | TODO |
| IMUs and barometer recognised | TODO |
| Baseline parameter export saved | TODO |
| Candidate UART assignments documented | TODO |

The actual wiring comes in Part 05, assembly in Part 06, and the aircraft's configuration and first integrated tests happen once those parts are physically installed.