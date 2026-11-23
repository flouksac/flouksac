---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 03"
date: 2026-11-22
draft: true
deck: "ArduPilot on an unassembled Skystars H743: identifying the bloody hardware and preparing the first flash."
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
I start with a bare Skystars H743 and an Ubuntu laptop. We identify the firmware already on the board, find the sensors and pin assignments through Betaflight, sort out Linux serial permissions and check STM32's DFU mode. The ArduPilot is being flashed and we discover QGroundControl. 
{{< /callout >}}

## 00 // ArduPilot instead of Betaflight?

When I first started looking into FPV, I assumed I'd use Betaflight. Most builds I found used it, especially for freestyle and racing. For this flying Linux computer, though, I need the flight controller to handle navigation, telemetry and autonomous flight while the Orange Pi does its own thing.

ArduPilot makes more sense for that setup. MAVLink gives me an established way to exchange telemetry and commands with the companion computer, and the navigation side is already well developed.

There's also a fair bit of history behind these projects, from the MultiWii days (*Wii* as in Nintendo) to today's flight controllers.

![FPV firmware timeline](../../images/blog/chronology_fpv.png)

A small anecdote: around 2010, Alexandre Dubus ("Alexinparis") helped make multirotor stabilization much more accessible with MultiWii, using sensors salvaged from Nintendo Wii accessories. A ridiculous amount of firmware history follows from those early projects, although ArduPilot has its own separate lineage. It's been around for ages; I hope it sticks around. ;)

## 01 // What did I actually receive?

As mentioned in the previous article, I ordered a **Skystars H743 HD Dual Gyro + AM60 AM32** stack. The FC I received looks much closer to the old **Skystars H7 HD** pinout than the V2/V3 pinout shown in the [ArduPilot documentation](https://docs.ardupilot.org/copter/docs/common-skystarsh7hdv2.html). Meanwhile, the photos on [Rotorama](https://www.rotorama.com/product/skystars-h7-dual-gyro-am60-am32-2) resemble my board, especially the red vibration-damping grommets and the absence of a sticker on the main chip. Great. Two shops, several names and no obvious revision number.

The stack I ordered:

![Skystars stack shown in the listing](../../images/blog/skystars-i-ordered.webp)

The stack I received:

![My actual Skystars stack](../../images/blog/stack_received.png)

At first, I even wonder whether the first shop's product photo is AI-generated. Apparently not, which doesn't make the identification much easier and still get me confused.

The product specifications are confusing too. Depending on the language of the n-Factory listing, I see a **BMI270** or an **ICM42688P**. One listing doesn't clearly mention the barometer. ArduPilot itself has separate documentation for the [H7 HD](https://docs.ardupilot.org/copter/docs/common-skystarsH7.html) and [H7 HD V2/V3](https://docs.ardupilot.org/copter/docs/common-skystarsh7hdv2.html).

I can read the `STM32H743` marking on the MCU. That identifies the processor family, but I still need the actual peripheral wiring before I pick an ArduPilot firmware target. Fortunately, Betaflight is already installed, so I can ask the board what hardware it's running.

## 02 // The Ubuntu bench

I'm starting with the bare flight controller, a USB data cable and my laptop. The FC isn't connected to the ESC, GNSS, receiver or battery yet. If you're following this with another board, leave the flight battery disconnected and remove any propellers before doing USB bench tests.

### 02.1 // Install the basic tools

I start by installing tools to inspect USB devices and recognise the STM32 DFU bootloader:

```bash
sudo apt update
```

![Updating the Ubuntu package list](../../images/blog/start_by_update.png)

```bash
sudo apt install usbutils dfu-util
```

![Installing the USB tools](../../images/blog/install_packages.png)

### 02.2 // Find the FC in the USB device list

First I list the USB devices with the FC disconnected:

```bash
lsusb
```

![USB devices before I connect the FC](../../images/blog/no_usb.png)

Then I plug in the FC and run:

```bash
lsusb
ls -l /dev/serial/by-id/ 2>/dev/null || true
```

![USB enumeration after I connect the FC](../../images/blog/usb_plugged.png)

I got this : 

```text
ID 0483:5740 STMicroelectronics Virtual COM Port
usb-Betaflight_Betaflight_STM32H743_...-if00 -> ../../ttyACM0
```

So the STM32 boots, Ubuntu recognises the device and Betaflight exposes a USB serial port. On my laptop it is `/dev/ttyACM0`; yours may have another number. This is the normal Betaflight USB interface, not STM32 DFU mode yet.

### 02.3 // Give my Linux user access to the port

The browser initially shows no serial port, even though `lsusb` sees the FC. I check the device permissions and my user groups:

```bash
stat -c '%A %U %G %n' /dev/ttyACM0
id -nG
```

The port is owned by `root:dialout`. My user isn't in `dialout` yet, so I add it:

```bash
sudo usermod -aG dialout "$USER"
```

I then refresh my login session and **fully restart Firefox**. A browser process started before the group change doesn't automatically receive the new group membership. Back in the terminal, the checks now show:

```text
flouksac adm dialout cdrom sudo dip video plugdev users lpadmin docker
crw-rw---- root dialout /dev/ttyACM0
```

I also try temporarily stopping ModemManager while troubleshooting, although I can't attribute the issue to that service:

```bash
sudo systemctl stop ModemManager.service
```

Once the group permissions are in place, Betaflight App connects properly. :)

### 02.4 // Ask Betaflight what's on the board

I open [Betaflight App](https://app.betaflight.com/) in Firefox, choose the serial port, click **Connect**, then open **Ligne de commande (CLI)** from the left menu.

I enter these commands individually:

```text
version
status
resource
diff all
dump all
```

![Betaflight CLI showing my board identification](../../images/blog/cli_betaflight.png)

`diff all` records the changes relative to Betaflight defaults; `dump all` gives me the full current configuration.

This is what `version` and `status` actually got on my FC:

```text
Betaflight / STM32H743 (SH74) 4.5.0 Jan 1 2025 / 18:17:51
board: manufacturer_id: SKST, board_name: SKYSTARSH7HD

MCU H743 (Rev.V) Clock=480MHz
Gyros detected: gyro 1, gyro 2 locked dma
GYRO=ICM42688P, ACC=ICM42688P, BARO=BMP280
OSD: MAX7456 (30 x 13)
FLASH: JEDEC ID=0x00ef4018 16M
```

wait ? **there is a BMP280 on my board**. Betaflight also recognises two IMUs using ICM42688P sensors. 

`resource` gives me a more useful identification trail than the store photos:

| Function          | STM32 pins reported by my FC                 |
| -------------------| ----------------------------------------------|
| IMU 1             | SPI1, chip select `PC15`, orientation `CW90` |
| IMU 2             | SPI4, chip select `PE11`, orientation `CW0`  |
| Barometer         | BMP280 on I²C; configured on bus 2           |
| UART1             | TX `PA9`, RX `PA10`                          |
| Motor signals 1–4 | `PB0`, `PB1`, `PD12`, `PD13`                 |
| External flash    | 16 MB detected                               |

Those are Betaflight's hardware assignments for the firmware currently running on my FC. 

## 03 // Two firmware targets, one rather confusing FC

I initially download `arducopter_with_bl.hex` from [ArduPilot's `SkystarsH7HD-bdshot` directory](https://firmware.ardupilot.org/Copter/stable/SkystarsH7HD-bdshot/). It seems like the obvious choice because the original H7 HD pinout illustration looks much closer to the FC sitting on my desk than the ugly V2/V3 illustration.

![The firmware directory I first choose](../../images/blog/dl_ardupilot.png)

But the board has a small identity crisis. Betaflight calls it `SKYSTARSH7HD`, reports **two ICM42688P IMUs**, and detects a **BMP280 barometer**. Meanwhile, ArduPilot's [original H7 HD documentation](https://docs.ardupilot.org/copter/docs/common-skystarsH7.html) mentions BMI270 sensors, while the [V2/V3 documentation](https://docs.ardupilot.org/copter/docs/common-skystarsh7hdv2.html) mentions ICM42688. The product photos aren't helping much.

Before I erase Betaflight, I want to understand what these firmware targets actually configure. Fortunately, ArduPilot publishes the hardware definitions, so I can compare the STM32 pins and sensor drivers with the `resource` and `status` outputs I already have.

### 03.1 // Follow the `hwdef.dat` files

On ArduPilot, a `hwdef.dat` file describes the board's pins, buses, devices and various firmware defaults. I download the two candidate definitions to a local directory:

```bash
mkdir -p ~/skystars-hwdef-check
cd ~/skystars-hwdef-check

curl -fL "https://raw.githubusercontent.com/ArduPilot/ardupilot/master/libraries/AP_HAL_ChibiOS/hwdef/SkystarsH7HD-bdshot/hwdef.dat" -o "SkystarsH7HD-bdshot.hwdef.dat"

curl -fL "https://raw.githubusercontent.com/ArduPilot/ardupilot/master/libraries/AP_HAL_ChibiOS/hwdef/SkystarsH7HDv2/hwdef.dat" -o "SkystarsH7HDv2.hwdef.dat"
```

Both downloads succeed so I start with a quick search:

```bash
grep -nEi '(^include|BMI270|ICM42688|^IMU |^SPIDEV |^PC15 |^PE11 |^PB0 |^PB1 |^PD12 |^PD13 )' *.hwdef.dat
```

One detail explains why my initial output was so short:

```text
# SkystarsH7HD-bdshot/hwdef.dat
include ../SkystarsH7HD/hwdef.dat

# SkystarsH7HDv2/hwdef.dat
include ../SkystarsH7HD-bdshot/hwdef.dat
```

The files **inherit each other**. The V2 definition builds on the bidirectional-DShot variant, which itself builds on the original H7 HD definition. My first `grep` misses most of the common pins because they're declared in that third, parent file.

I download it too:

```bash
curl -fL "https://raw.githubusercontent.com/ArduPilot/ardupilot/master/libraries/AP_HAL_ChibiOS/hwdef/SkystarsH7HD/hwdef.dat" -o SkystarsH7HD.hwdef.dat
```

You can now inspect all three files with:

```bash
grep -nE   '^(include|undef|PC15 |PE11 |PB0 |PB1 |PD12 |PD13 |SPIDEV |IMU |BARO )'   *.hwdef.dat
```

Here's what I find when I compare those definitions with the Betaflight CLI output:

| Component         | My Betaflight result         | ArduPilot hardware definitions                                                         |
| -------------------| ------------------------------| ----------------------------------------------------------------------------------------|
| IMU 1             | ICM42688P on SPI1, CS `PC15` | Parent defines `PC15 BMI270_CS1`; V2 uses that same CS for `icm42688_1` on SPI1        |
| IMU 2             | ICM42688P on SPI4, CS `PE11` | Parent defines `PE11 BMI270_CS2`; V2 uses it for `icm42688_2` on SPI4                  |
| Motor outputs 1–4 | `PB0`, `PB1`, `PD12`, `PD13` | These pins appear in the parent / `bdshot` definitions and are inherited by V2         |
| Barometer         | BMP280                       | Parent declares `BARO BMP280 I2C:0:0x76`; V2 inherits it and adds an SPL06 declaration |

The `BMI270_CS1` and `BMI270_CS2` names look misleading at first. They're **labels for the STM32's SPI chip-select signals**, inherited from the original definition. They don't imply that an ICM42688 is being treated as a BMI270. The V2 explicitly defines the new devices:

```text
SPIDEV icm42688_1 SPI1 DEVID1 BMI270_CS1 MODE3 1*MHZ 16*MHZ
SPIDEV icm42688_2 SPI4 DEVID4 BMI270_CS2 MODE3 1*MHZ 16*MHZ

IMU Invensensev3 SPI:icm42688_1 ROTATION_ROLL_180_YAW_90
IMU Invensensev3 SPI:icm42688_2 ROTATION_ROLL_180
```

So the V2 firmware is configured to probe the **ICM42688 family on the same SPI buses and chip-select pins** used by my actual board. That explains why a PCB with V1-looking pads can have V2-type IMUs.

### 03.2 // And what about the barometer?

The barometer initially looks like another contradiction. The base definition contains:

```text
BARO BMP280 I2C:0:0x76
```

And the V2 definition adds:

```text
define AP_BARO_SPL06_ENABLED 1
BARO SPL06 I2C:0:0x76
```

Both drivers appear in the inherited configuration. This accommodates board revisions fitted with **different barometer models** at the same I²C address; it doesn't mean my FC has two barometers. Betaflight reports a **BMP280**, and that model remains present in the V2 firmware through the parent file.

For clarity, there are two separate questions here: *which sensors are soldered to my board?* (Betaflight answers that) versus  *which sensors does the ArduPilot target know how to look for?* (the `hwdef.dat` files answer that). At this point, the two answers seems to be on the side of the `SkystarsH7HDv2` frimware.

### 03.3 // Which firmware am I keeping?

Here's where the comparison leaves me:

| Firmware target       | What matches                                                                             | What doesn't match my FC                                             |
| -----------------------| ------------------------------------------------------------------------------------------| ----------------------------------------------------------------------|
| `SkystarsH7HD-bdshot` | PCB family, motor signals, SPI chip-select pins, BMP280                                  | It declares BMI270 IMUs; my board reports ICM42688P                  |
| `SkystarsH7HDv2`      | Inherited motor/SPI pin assignments, explicit ICM42688 drivers, inherited BMP280 support | Its published pinout illustration doesn't look exactly like my board |

I'm therefore switching my **first-flash candidate to [`SkystarsH7HDv2`](https://firmware.ardupilot.org/Copter/stable/SkystarsH7HDv2/)**. 

**I haven't flashed the FC yet.** The next step is to enter STM32 DFU mode without writing anything, then try the selected firmware and check whether ArduPilot actually detects the two IMUs and the BMP280. 

## 04 // Check STM32 DFU mode, without erasing Betaflight

Betaflight is still installed, and the board is powered only over USB. \
I can test the bootloader without choosing a firmware target at first.

### 04.1 // Enter the bootloader

1. In Betaflight App, I click **Disconnect**.
2. I unplug the FC's USB cable.
3. I hold down the **BOOT** button on the FC.
4. While holding it, I reconnect USB, then release the button.
5. In my shell I run:

```bash
lsusb | grep -i '0483:df11'
sudo dfu-util -l
```

![DFU](../../images/blog/dfu.png)

A successful result contains USB ID **`0483:df11`**, the STM32 system DFU bootloader. In this mode, the normal Betaflight serial interface (`0483:5740`) disappears. If `lsusb` still shows `0483:5740`, I disconnect USB and repeat the BOOT sequence.

### 04.2 // Return to Betaflight

Before writing any firmware, I unplug USB and reconnect normally **without pressing BOOT** this time. Betaflight should reappear as `0483:5740` and `/dev/ttyACM0`. I can open the configurator again and check the attitude display.

```bash
lsusb | grep -i '0483:5740'
ls -l /dev/serial/by-id/ 2>/dev/null || true
```

If this works, you have verify a way back to get into DFU and a way back into the existing firmware, without erasing anything, GG we can do the dangerous stuff now.

### 04.3 // First ArduPilot flash (after hardware-target confirmation, lol it took me hours)

Once the pin and sensor definitions agree with my actual PCB, I use [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) on Ubuntu. This is the documented way for first-installation on stm32h743 boards supplied with Betaflight or whatever

The procedure is the following:

1. Download `arducopter_with_bl.hex` from the **confirmed** ArduPilot target directory and record its version and checksum:
  ```bash
  sha256sum ~/firmware/skystars-h7hdv2/arducopter_with_bl.hex
  ```
2. Enter DFU using the BOOT-button procedure above. Confirm `0483:df11` again.
3. Open STM32CubeProgrammer, choose the **USB** interface and click **Connect**.
  ![stm32cubeprogrammer](../../images/blog/stm32cubeprogrammer.png) 
4. Open the confirmed `.hex` file. Verify its path and target **before** clicking **Download**.
  ![stm32_2](../../images/blog/stm32_2.png)   
5. Program the image and check the success message. Disconnect and reconnect USB without pressing BOOT.
  ![stm32_3](../../images/blog/stm32_3.png)   
6. Install a ground station such as [QGroundControl](https://qgroundcontrol.com/), verify the ArduPilot version and inspect the IMUs and barometer.
  ![QG](../../images/blog/QG.png)   

And then, when i move the drone, the gyroscope change on the screen and i become so proud, for real it was fantastic ! my first firmware flashed on a micro chip with the good version ! 

![gyro works](../../images/blog/gyro-normal.png)   

ArduPilot trough QGroundControl exposes board orientation, frame kind, serial-port assignments, GPS, receiver input, motor outputs, battery monitoring and failsafes. The FC is still bare, so I leave the real calibration and motor checks for the assembled build. I just did a calibration testwith the accelerometer in 6 positions so i was sure it works.


-------

TODO la suite..., les uarts sont sur le schema que j'avais... 

## 06 // Reserve the serial interfaces

I chose the H743 partly because I want enough UARTs to handle the receiver, navigation sensors and Orange Pi without getting creative with software serial ports. Here's the wiring plan I keep beside my FreeCAD model:

| Peripheral | Interface | What I still need to check |
|---|---|---|
| HGLRC M100-5883 | GNSS data on UART; compass on I²C | Actual pads, supply rail, compass orientation and interference |
| RadioMaster RP4TD | ELRS / CRSF on a bidirectional UART | TX/RX mapping and EU-LBT receiver firmware |
| SpeedyBee TX800 | Analogue video and IRC Tramp control | VTX control pad and regulated **3.7–5 V** supply |
| Orange Pi Zero 2W | MAVLink over a free UART | **3.3 V UART logic**, crossed TX/RX and Linux serial-console conflicts |
| AM60 ESC | FC-to-ESC harness | Pin order, motor signals, current sensor and telemetry availability |

`SERIALx` in ArduPilot is a **logical port number**; it doesn't necessarily correspond to the numeral on a `T1` or `R1` pad. I'll check the [ArduPilot serial-port reference](https://docs.ardupilot.org/copter/docs/common-serial-options.html) against the hardware definition before soldering.

SHOW HOW ASSIGNEMENT WORKS...

<!-- TODO IMAGE: annotate the actual UART and I²C pads on a photo of my FC once the target is confirmed. -->

## 07 // Bench-test results

I keep a record of what I actually observe. A screenshot of a terminal or a configured ground station is worth more than a paragraph saying everything works.

| Check | Result |
|---|---|
| USB device appears under Ubuntu | **PASS**: `0483:5740`, `/dev/ttyACM0` |
| Firefox connects to Betaflight | **PASS** |
| Betaflight identity | **PASS**: 4.5.0, `SKYSTARSH7HD` |
| Two IMUs and a barometer reported | **PASS in Betaflight**: ICM42688P × 2, BMP280 |
| Factory configuration saved | **PASS**: `diff all`, `dump all` |
| ArduPilot target matched to actual hardware | Still under investigation: V1-like pinout, ICM42688P sensors |
| STM32 DFU mode detected | Next bench test |
| ArduPilot successfully flashed | Not done |
| Sensors detected under ArduPilot | Not done |
| Baseline ArduPilot parameters exported | Not done |

I leave the wiring for Part 05 and the physical assembly for Part 06. 