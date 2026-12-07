---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 06 bonus"
date: 2026-11-22
lastmod: 2026-12-06
draft: false
deck: "Everything is finally soldered! From the first multimeter checks to debugging ArduPilot and ExpressLRS, let's get this thing ready to fly."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 7
---

{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}}
How I check my solder joints with a very basic multimeter, charge a 6S Li-ion battery, power up the drone without releasing the magical smoke, investigate a twitching motor, configure ArduPilot, update and bind my ExpressLRS radio, and prepare the analogue FPV setup. 
{{< /callout >}}

## 00 // From a pile of components to an actual drone

After so many revisions of my FreeCAD design, a ridiculous amount of time spent soldering and waiting for my orders, I finally have something that looks like a drone. But does it actually work? That's the whole point of this bonus part.

I've already covered the [firmware installation](../rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-03/), the [Orange Pi setup](../rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-04/), the [wiring diagram](../rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-05/) and the [assembly and soldering](../rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-06/). I refer back to those articles because I don't want to explain everything twice.

What I underestimate when planning this build is the amount of work between soldering the last wire and actually flying. Even when all the hardware is connected, each component has its own firmware, power requirements and way of communicating with the others. So I go through them one by one.

A little reminder of my hardware:

| Component       | My setup                                            |
| -----------------| -----------------------------------------------------|
| Frame           | TBS Source One V4 7-inch deadcat                    |
| Motors          | 4 × EMAX ECO II 2807 1300 KV                        |
| FC              | Skystars H743 HD V2 with ArduCopter 4.7.3               |
| ESC             | Skystars AM60 4-in-1 II, AM32                          |
| GNSS / compass  | HGLRC M100-5883                                     |
| Radio           | RadioMaster Pocket / RP4TD True Diversity, 2.4 GHz  |
| FPV             | Caddx Ratel 2, SpeedyBee TX800, HGLRC VR001 goggles |
| Battery         | Kaëlion Énergie 6S Li-ion INR, 5,000 mAh            |
| Bench equipment | Voltcraft VC-11, ISDT 608AC, VIFLY ShortSaver 2     |


**The propellers stay off throughout the bench tests.** I've already spent enough money on this thing ! I don't want to lose a finger on top of that; burning my finger will soldering was still enough. The companion computer and additional hardware stay out of these tests so I can work on the basic aircraft independently (this goes on part 07).

## 01 // One last look at the build

Before using the multimeter, I check the assembly again against my wiring diagram from part 05:

- [x] Frame, motors, standoffs and TPU supports are attached; I check that motor screws do not reach the windings.
- [x] Motor wires are secured to the arms, away from the propeller area.
- [x] The PCBs are insulated from the conductive carbon frame and metal hardware.
- [x] Battery leads and capacitor/filter board appear correctly polarised and insulated.
- [x] No obvious loose strands, stray solder, pinched wires or damaged connectors. I keep the camera's OSD joystick/cable for now.
- [x] GNSS, receiver antennas and camera are fitted, and the VTX antenna is connected.
- [x] The corrected VTX voltage-selection bridge looks right.
- [x] Independently verify the FC-to-ESC harness pinout and VTX supply voltage.

A visual inspection is useful, but a beautiful solder joint can still be connected to the wrong pad. I don't consider these checks a substitute for measurements.

## 02 // Learning how to use my multimeter

Remember the multimeter I mention in part 06? The one I've barely used in years ? Well, it's finally going to be useful.

Mine is a small Voltcraft VC-11 CAT III 250 V with two permanently attached probes. Nothing fancy, but enough to look for obvious electrical problems.

### 02.1 // Which mode should I use ?

Mine doesn't have auto-ranging or an audible continuity mode. I mainly use resistance and DC voltage measurements.

| Function   | Selector position | What I use it for                          |
| ------------| -------------------| --------------------------------------------|
| Resistance | Ω 200             | Direct wire connections and obvious shorts |
| Resistance | Ω 2000 / 20k      | Higher resistance readings                 |
| DC voltage | V⎓ 200            | My 6S battery                              |
| DC voltage | V⎓ 20             | Accessible low-voltage regulated supplies  |
| Diode test | Diode symbol      | Additional checks if needed                |

![multimeter](../../images/blog/multimeter.jpg)

Before measuring anything, I touch both probes together on the 200 Ω range, then separate them.

| Test             | What I expect                                     | My notes |
| ------------------| ---------------------------------------------------| ----------|
| Probes touching  | Close to zero, including probe/contact resistance | `0.13`   |
| Probes separated | Over-range indication                             | `1.`     |

These are the display readings as I write them down. I don't have a clear record of the decimal position and resolution, so I use them for relative comparisons rather than claiming laboratory-grade sub-ohm measurements... Also a reading of `1.` here is an over-range indication, not necessarily one ohm!

### 02.2 // Is there a short circuit?

Before plugging in my expensive battery and potentially releasing the magical smoke from my electronics, I check the main power path.

**All resistance and diode measurements are performed with the flight battery, USB cable and any separate power supply disconnected.** I check for residual DC voltage before switching to resistance mode. 

I measure across the positive and negative terminals of the drone-side XT60, starting on the 200 Ω range. There is a capacitor on the ESC power supply, so the small test current from the meter can charge it and change the reading.

| Reading                              | Interpretation                                       |
| --------------------------------------| ------------------------------------------------------|
| Stays near the shorted-probe reading | Possible short; investigate before powering up       |
| Starts low and gradually increases   | The capacitor may be charging                        |
| `1.`                                 | Above the selected range                             |
| Stable finite resistance             | A path exists; interpretation depends on the circuit |

In my case the 200 Ω range shows `1`. I move to higher ranges and the value increases over time, including on 20k. That's reassuring, although it doesn't prove the absence of every fault.

### 02.3 // Checking solder joints and wiring

I use my wiring diagram as a reference and compare direct wire connections with the shorted-probe reading. 

| Check                                | My result                                        |
| --------------------------------------| --------------------------------------------------|
| XT60 positive to negative            | No obvious persistent low-resistance short       |
| Main power leads                     | Seem good                                        |
| Capacitor/filter board               | Difficult to access for a complete check         |
| Adjacent solder pads                 | No unintended bridge found                       |
| Positive connections to carbon frame | No unintended connection found on checked points |

Motor phase wires are a special case: the windings connect them internally, so low phase-to-phase resistance is normal. I come back to this in a moment (spoiler: one of my motors gives me a little heart attack).

### 02.4 // Measuring DC voltage

For DC voltage I use `V⎓`, not `V~`. The black probe goes on negative/ground and the red probe on the point I want to measure. I keep the probes from bridging adjacent contacts.

With six cells charged to 4.10 V, I expect a pack voltage of `6 × 4.10 = 24.60 V`. The 20 V range is too low, so I use 200 V DC and get 24.5–24.6 V. Great!

| Measurement         | Range                | Result                    |
| ---------------------| ----------------------| ---------------------------|
| Flight battery      | 200 V DC             | 24.5–24.6 V               |
| 3.3 V rail          | 20 V DC              | Not measured !   |
| 5 V rail            | 20 V DC              | I've been lazyyyy |

I initially get a bit lazy with the regulated supplies, as the electronics appear to work. I leave them on the checklist for you if needed !

## 03 // Charging my first 6S battery

My battery is a Kaëlion Énergie INR Li-ion pack and I use an ISDT 608AC to charge it. I have quite a lot of energy in my hands now, so I take the time to understand the numbers.

| Specification                        | Value                      |
| --------------------------------------| ----------------------------|
| Configuration                        | 6S                         |
| Chemistry                            | Li-ion INR                 |
| Capacity                             | 5,000 mAh / 5 Ah           |
| Nominal voltage                      | 21.6 V                     |
| Nominal energy                       | 108 Wh                     |
| Rated continuous discharge           | 45 A                       |
| Charge target in my selected profile | 4.10 V/cell, 24.60 V total |

45 A is the discharge rating, not the charging current! A 0.5C charge for a 5 Ah pack corresponds to 2.5 A.

### 03.1 // My charging profile

I connect the XT60 to the charger **output**, then connect the seven-pin balance plug to the balancing port. The XT60 carries the charging current, while the balance plug lets the charger monitor each individual cell. 

| ISDT setting            | My profile                  |
| -------------------------| -----------------------------|
| Task                    | Charge                      |
| Battery type            | LiIon                       |
| Cell count              | 6S                          |
| End voltage             | 4.10 V/cell                 |
| Suggested current on AC | 2 A                         |
| Storage target          | 3.70 V/cell (22.20 V total) |

I supervise the charge on a non-combustible surface with suitable battery protection. You should use the Storage function when the pack isn't needed for a while

<!-- TODO: photo of my ISDT charging screen and the six final cell voltages. -->

## 04 // The moment of truth: first power-up

This is the part I've been waiting for (and slightly dreading) since my first ESC soldering disaster.

### 04.1 // What is a smoke stopper ?

I use a VIFLY ShortSaver 2 between the battery and the drone. It's an electronic current-limiting protection device that disconnects the load when it detects excessive current. The two selectable thresholds are 1 A and 2 A. I start at 1 A for electronics-only checks.

Its specified input range is 7–25 V. A 6S pack at 4.20 V/cell would be 25.2 V and exceed the limit. My pack measures 24.5–24.6 V, which is within the rating but leaves very little margin. For a repeatable bench test I'd rather use a pack at its storage voltage, around 22.2 V, instead of working close to the maximum.

I follow the device's instructions, keep the output disabled while connecting the XT60s, and only enable it after checking the connections. A green indicator means the protection hasn't tripped but it doesn't certify the wiring or prove that everything is safe. \
A red trip indication, unexpected movement, heating, smell or smoke means you have to stop and disconnect the power. 

Reference: [VIFLY ShortSaver 2 specifications](https://viflydrone.com/products/vifly-shortsaver-v2-smart-smoke-stopper).

<!-- TODO: photo of the ShortSaver 2 connected between the battery and the drone. -->

### 04.2 // One of my motors starts dancing. Great.

The ShortSaver stays green at 1 A and the electronics light up. But the front-left motor starts twitching, and I hear a sequence of sounds from the build. The other three motors stay still.

I switch the power off. When I rotate the suspect motor by hand, it makes a small metallic noise that the others don't make. My first intuition is a small particle of solder, wire or dust between the rotor and stator. I remove the motor, carefully disassemble and clean it, then reassemble it. The metallic sound was gone.

Unfortunately, the twitching comes back when I power the drone again. And it keeps going. So much for the easy explanation ahah.

A brushless motor can also produce sounds during normal ESC startup, but persistent movement on a single motor is a different symptom. 

<!-- TODO: insert short clip of the original symptom (VID20261206193635.mp4) -->

### 04.3 // Comparing the motor windings

With everything disconnected and discharged, I compare the three phase pairs of the suspect motor with another motor that turns freely. I call the three pad A, B and C.

| Phase pair                     | Suspect motor | Comparison motor    |
| --------------------------------| ---------------| ---------------------|
| A–B                            | `0.14`        | `0.14`              |
| B–C                            | `0.13`        | `0.13`              |
| A–C                            | `0.15`        | `0.19`              |
| Each phase to bare motor metal | `1.`          | No anomaly reported |

The readings are close to my probe reference. I don't see an obvious connection to the motor body on the suspect motor. However, the motors are still soldered to the ESC, and this meter can't properly resolve small winding-resistance differences. 

An isolated winding test, harness inspection and ESC diagnosis are still options if the symptom returns. For now, I have another thing to investigate: the flight controller's output configuration.

## 05 // Back to ArduPilot

I plug the drone into my laptop using USB only, leaving the battery disconnected, and open QGroundControl. I run into a rather annoying AppImage problem, but a fresh download gets me back on track. The important part is that the FC enumerates correctly and I can read its parameters. I don't run the GCS as root.

### 05.1 // Read the messages before changing anything

```text
ArduCopter V4.7.3 (d9c5097c)
SkystarsH7HDv2
RCOut: PWM:1-8 NeoP:9
Frame: QUAD/V
PreArm: RC not found
PreArm: Compass not calibrated
PreArm: Battery 1 low voltage failsafe
```

The pre-arm messages look scary at first like last time, but they are actually useful. With USB only, the flight battery voltage is absent; the radio isn't bound yet, and the installed compass needs calibration. 

### 05.2 // PWM, DShot and the twitching motor

PWM is the initial output protocol reported by the FC. My AM60 ESC uses AM32 firmware and supports DShot, which encodes motor commands digitally instead of using the width of a conventional PWM pulse. DShot doesn't require the usual analogue throttle endpoint calibration.

The parameters I change during this session are listed here as a record of my bench configuration, not a parameter file to blindly import into another aircraft:

| Parameter         | Before  | After                           |
| -------------------| --------:| --------------------------------:|
| `MOT_PWM_TYPE`    | 0 (PWM) | 5 (DShot300)                    |
| `SERVO_DSHOT_ESC` | 0       | 1 (BLHeli32/Kiss/AM32 category) |
| `FRAME_CLASS`     | 1       | 1 (Quad)                        |
| `FRAME_TYPE`      | 2 (V)   | 1 (X, provisional)              |

My frame is a deadcat, with asymmetric geometry. A generic X mixer is a starting point for the bench configuration. I still need to configure the geometry, board orientation and physical output mapping later. 

After rebooting, I get:

```text
Frame: QUAD/X
RCOut: DS300:1-4 PWM:5-8 NeoP:9
ArduPilot Ready
```

That's much better. The four motor outputs now report DShot300 and the other outputs have not all been switched to DShot. On the next electronics-only power test through the 1 A ShortSaver, the persistent twitching is gone!

I am quite relieved, but I change more than one variable during this investigation. I can't conclusively prove that PWM causes the symptom but it seems to...

### 05.3 // Serial interfaces and an unexpected OSD warning

UART numbers printed on the board aren't universally interchangeable with ArduPilot's `SERIALx` numbers. The receiver uses CRSF, the GNSS provides position data over a serial interface, and the TX800 uses IRC Tramp for its control connection. The compass uses I²C. 

My configuration originally includes digital DisplayPort support even though I'm using an analogue camera and VTX. I disable the unused DisplayPort serial protocol, but another pre-arm error appears:

```text
PreArm: OSD_TYPE2 not compatible with first OSD
```

There are two OSD type parameters, not just one. I keep `OSD_TYPE = 1` for the analogue MAX7456-compatible OSD and set `OSD_TYPE2 = 0` to disable the unused second OSD. After a reboot, the error disappears.

Here are the relevant entries from my parameter exports and the changes I make. 

| Setting            | Value                       | Result                                                |
| --------------------| --------------------------------------------| -------------------------------------------------------|
| `SERIAL0_PROTOCOL` | 2 (MAVLink2)                               | USB connection works                                  |
| `SERIAL1_PROTOCOL` | 23 (RC input)                              | CRSF works too                                        |
| `SERIAL3_PROTOCOL` | 16 (ESC telemetry)                         | Configured                                            |
| `SERIAL4_PROTOCOL` | 5 (GPS)                                    | Got 230400 baud                                       |
| `SERIAL5_PROTOCOL` | 44 (IRC Tramp), previously 37 (SmartAudio) | VTX state reported, video not yet tested              |
| `SERIAL5_OPTIONS`  | 4 (half-duplex)                            | Later bench change; final parameter export pending    |
| `SERIAL6_PROTOCOL` | -1 (disabled)                              | Unused digital DisplayPort removed                    |
| `VTX_ENABLE`       | 1                                          | Enabled                                               |
| `LOG_DISARMED`     | 1                                          | Enabled for bench investigation                       |

I also enable VTX support and select IRC Tramp rather than SmartAudio. The final logged VTX state was `A1 5865MHz, PWR: 0mW` which seems to be a good thing. 

References: [ArduPilot serial options](https://ardupilot.org/copter/docs/common-serial-options.html), [VTX support](https://ardupilot.org/copter/docs/common-vtx.html).


### 05.4 // Battery monitoring: 99% doesn't mean 99%

My original parameters was inappropriate for the 6S pack because i had a capacity of 3,300 mAh and a low-voltage warning at 10.5 V. I correct it as below.

| Parameter                             | Initial | Bench setting / status                            |
| ---------------------------------------| --------:| ---------------------------------------------------|
| `BATT_MONITOR`                        | 4       | 4 (analogue voltage/current)                      |
| `BATT_CAPACITY`                       | 3300    | 5000 mAh                                          |
| `BATT_VOLT_MULT`                      | 11.1    | 10.1 temporarily, then 11.1                       |
| `BATT_AMP_PERVLT`                     | 59.5    | 17                                                |
| `BATT_LOW_VOLT`                       | 10.5    | 19.8 V                                            |
| `BATT_CRT_VOLT`                       | 0       | Still to configure                                |
| `BATT_FS_LOW_ACT` / `BATT_FS_CRT_ACT` | 0 / 0   | No automatic battery action yet; not flight-ready |


With the coefficient at 10.1, QGroundControl shows 22.17 V, 99% remaining and 6 mAh consumed. Earlier, my meter reads 24.5–24.6 V. Assuming the pack voltage hasn't materially changed, the indicated voltage is about 9.5% low. I return to 11.1, which gave me approximately 24.36 V under the same conditions which is much closer.

For a proper calibration, yiu should compare a reference meter reading and the FC reading at the same time and under comparable conditions. 

`new multiplier = old multiplier × reference voltage / reported voltage`

<!-- TODO: screenshot of QGC showing 22.17 V (image from 20:07), followed by final calibrated reading. -->

References: [Battery monitor setup](https://ardupilot.org/copter/docs/common-power-module-configuration-in-mission-planner.html), [battery failsafe](https://ardupilot.org/copter/docs/failsafe-battery.html).

## 06 // Sensors: recognised is not the same as calibrated

I already perform an accelerometer calibration with the bare FC in part 03. With the board now mounted, I check the installation again. 

```text
Barometer 1 calibration complete
EKF3 IMU0 initialised
EKF3 IMU1 initialised
AHRS: EKF3 active
EKF3 IMU0 MAG0 initial yaw alignment complete
GPS 1: detected u-blox
u-blox 1 HW: 000A0000 SW: ROM SPG 5.10 (7b202e)
```

The HGLRC module communicates with the FC, both IMUs initialise and EKF3 uses the compass for heading alignment. The external compass is identified as a QMC5883P. I make an initial calibration attempt, but I don't get a satisfactory result. The position display still reports no GPS lock indoors.

Before flight I still need to verify the horizon follows the real airframe, repeat the sensor calibration, check the installed compass heading away from magnetic objects, and assess GNSS and sensor health outdoors.

<!-- TODO: sensor screens and outdoor GNSS/compass validation. -->

## 07 // Setting up the RadioMaster Pocket

My Pocket runs EdgeTX, with an internal ExpressLRS 2.4 GHz module. The RP4TD on the drone is the receiver. ExpressLRS handles the wireless link and CRSF is the serial protocol between the receiver and the FC.

### 07.1 // My first bind attempt

When I first turn on the Pocket, I find myself in the Channel Monitor. That screen only shows the channels generated by the radio. I return to the home screen with `RTN`, open `SYS → ExpressLRS` and find the Lua tool that controls the internal radio module.

The original screen reports `RMPOCKET`, `0/150`, 150 Hz, Wide mode, a standard 1:32 telemetry ratio and Model Match off. The word `ARMED` also appears, which is the ExpressLRS arming state. I move SA to its safe position and it disappears. The `0/150` counter concerns the connection between the handset and its module, not successful binding to the receiver.

With the aircraft powered from USB only, the RP4TD LED double-blinks. I try `Bind` on the Pocket, but the LED doesn't change. So I need to check more than the firmware version.

| LED behaviour (normal single-colour status) | Meaning                                                                 |
| ---------------------------------------------| -------------------------------------------------------------------------|
| Slow blink                                  | Waiting for the transmitter                                             |
| Double blink, then pause                    | Bind mode                                                               |
| Very fast blink                             | Wi-Fi mode                                                              |
| Solid                                       | Usually connected |

[ExpressLRS LED status documentation](https://www.expresslrs.org/quick-start/led-status/).

### 07.2 // The FCC vs LBT problem

I turn off the transmitter and let the receiver enter its Wi-Fi mode after its configured 60-second timeout. I connect to its own `ExpressLRS RX` access point using the default password `expresslrs` and open `http://10.0.0.1`. 

And here is the explanation:

| Device             | Original version | Regulatory domain |
| --------------------| ------------------| -------------------|
| RadioMaster Pocket | 3.3.1            | CE/LBT            |
| RadioMaster RP4TD  | 3.3.1            | ISM2G4            |

I bought the FCC receiver while the Pocket is configured for Europe. Both use the same major version, but the regulatory domains don't match. LBT means Listen Before Talk. I live in France and choose the European configuration for both devices, subject to the applicable radio power and equipment requirements.

The receiver also shows CRSF on its serial interface, a UART baud rate of 420000, no configured binding phrase, Model Match off and telemetry enabled. I leave the unrelated options alone, especially the AirPort serial-device mode, which isn't what I need for an RC receiver.

I briefly look at PrivacyLRS out of curiosity, but I stick to the official firmware for now. I may change for it later if the maintainer fix it.

### 07.3 // Updating to ExpressLRS 4.1.0

My first plan is to keep 3.3.1 and change only the receiver's domain. Since I'm still building the drone, I decide to update both ends to the 4.1.0 release available in my ExpressLRS Configurator v1.8.5 instead. The major versions must match, so I can't update just the RX to 4.x and leave the TX at 3.x.

I use the [official ExpressLRS Configurator releases](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases) and the manufacturer's targets. The two devices have separate firmware images... both may be named `firmware.bin`, which makes it very easy to pick the wrong one.

| Configurator field | Receiver                       | Transmitter                  |
| --------------------| --------------------------------| ------------------------------|
| Category           | RadioMaster 2.4 GHz            | RadioMaster 2.4 GHz          |
| Device             | RP4TD True Diversity 2.4GHz RX | Pocket Internal 2.4GHz TX    |
| Release            | 4.1.0                          | 4.1.0                        |
| Domain             | 2.4 GHz LBT                    | 2.4 GHz LBT                  |
| Method             | Wi-Fi                          | Wi-Fi                        |
| Binding phrase     | Same personal phrase if used   | Same personal phrase if used |

I keep Force Update disabled and don't configure my home Wi-Fi in the device options. I can prepare the firmware while the devices are disconnected and still have Internet access. For the actual update, I follow the official Wi-Fi procedure and keep each device powered until it has fully restarted.

I run into a small inconvenience: the configurator doesn't clearly open the exported directory on my Linux installation (i'm sure that's my dying laptop the issue). A search turns up many generic firmware files. The cache and the prepared, hardware-specific image etc... I check the build result and target rather than trusting a filename or timestamp. For example, on my machine the working directory is under `~/.config/ExpressLRS\ Configurator/firmwares/binary-targets/`. The directory can be overwritten when changing the target, so I preserve each verified output separately. 

After updating the receiver, its web UI actually reports:

```text
Product: RadioMaster RP4TD True Diversity 2.4GHz RX
Version: 4.1.0
Git Hash: a9d4a9
Device Type: RX
Firmware: UNIFIED_ESP32_2400_RX
Radio: SX128X
Domain: CE_LBT
```

I then prepare and update the Pocket's internal module separately. I use `SYS → ExpressLRS → WiFi Connectivity → Enable WiFi`, connect to `ExpressLRS TX` and use the same web interface address. I leave EdgeTX itself unchanged. When checking the prepared TX image, I find the expected strings `UNIFIED_ESP32_2400_TX`, `CE_LBT` and `RadioMaster Pocket Internal 2.4GHz TX`. 

<!-- TODO: insert configurator and firmware-update screenshots; redact personal binding UID from the public screenshot. -->

References: [Receiver update procedure](https://www.expresslrs.org/quick-start/receivers/updating/), [RadioMaster internal module](https://www.expresslrs.org/quick-start/transmitters/rm-internal/), [4.1.0 release](https://github.com/ExpressLRS/ExpressLRS/releases/tag/4.1.0).

### 07.4 // Installing the Lua script

Updating the radio module isn't the same thing as updating the Lua tool on the SD card. I download the corresponding `elrs.lua` from the official release. With the radio on, I connect the upper USB data port and choose `USB Storage (SD)`.

On Ubuntu I identify the actual mounted partition using:

```bash
lsusb
lsblk -o NAME,SIZE,FSTYPE,LABEL,TRAN,MOUNTPOINTS,MODEL
```

My Pocket appears as `RMPOCKETRadio`, with a FAT partition `/dev/sda1` mounted under `/media/$USER/B2AB-B066`. 

I locate the new script in my French downloads directory (`~/Téléchargements/elrs.lua`). I use the `SCRIPTS/TOOLS` directory on the mounted radio to install the new version, with a backup of the original scripts as a precaution. The destination is:

```text
/SCRIPTS/TOOLS/elrs.lua
```

Here is the workflow for the paths I identify on my system. I check the mount and directory before copying. 

```bash
SD="/media/$USER/B2AB-B066"
LUA="$HOME/Téléchargements/elrs.lua"

findmnt --mountpoint "$SD"
ls -lah "$SD/SCRIPTS/TOOLS"

# Only after checking the mount, script and destination:
cp -r "$SD/SCRIPTS/TOOLS" \
  "$HOME/Pocket-TOOLS-backup-$(date +%F-%H%M%S)"

cp -v "$LUA" "$SD/SCRIPTS/TOOLS/elrs.lua"

sha256sum "$LUA" "$SD/SCRIPTS/TOOLS/elrs.lua"
```

The hashes should match. If an older ExpressLRS tool has a different filename, I keep a backup outside the SD card and remove the duplicate from the tools directory. Then I flush pending writes and unmount the verified partition:

```bash
cd "$HOME"
sync
udisksctl unmount -b /dev/sda1
```

I restart the Pocket and open `SYS → ExpressLRS` again. The new version is displayed correctly. Nice!

[Official Lua installation instructions](https://www.expresslrs.org/quick-start/transmitters/lua-howto/).

### 07.5 // Finally, a working radio link

I initially forget to synchronise the Binding UID manually on the Pocket. The UID represents the binding identity, and a shared binding phrase is one way of generating a matching identity. 

After the updates I use the Bind function. The Pocket vibrates twice, which is a useful acknowledgement.
What convinces me is the RP4TD's solid LED, the disappearance of `RC not found`, and the channels moving in QGroundControl.

```text
RCInput: decoding CRSF (Bytes)
ELRS: bootstrap complete, fw 1.00
ELRS: RSSI now displays normally
```

Now I know the FC receives the RC stream, independently of whatever the Pocket's own screen is displaying.

### 07.6 // Why do I suddenly have 65 kHz of telemetry?!

I get a rather strange series of messages:

```text
ELRS: Link rate 50Hz, Telemetry rate 65397Hz
ELRS: Link rate 50Hz, Telemetry rate 65460Hz
Radio Failsafe - Disarming
Radio Failsafe Cleared
```

65 kHz of radio telemetry sounds a little too good to be true. I find [ArduPilot issue #32981](https://github.com/ArduPilot/ardupilot/issues/32981), opened on May 4th, 2026. It describes outdated RF-mode interpretation and an arithmetic underflow in the reported telemetry rate, including differences between ELRS 3.5 and 4.0. It fits my suspicious values rather well. 

I still need to figure this out !

### 07.7 // Radio calibration in QGroundControl

I open `Vehicle Configuration → Radio` with the Pocket connected and the aircraft powered from USB only. I follow the calibration prompts. The full-travel and direction checks are part of this procedure, and I keep an independent direction check on my final list. After calibration, roll, pitch and yaw sit around the middle, while throttle sits at its minimum.

I use Mode 2. The left throttle stick on my Pocket isn't spring-centred, so I leave `Centered Throttle` unchecked. 

<!-- TODO: insert QGC Radio screenshot showing resting axes and channel monitor (image from 21:26:54). -->

### 07.8 // Understanding the switches

Instead of assuming what the labels mean, I operate each control individually in the Raw Channel Monitor, then compare the results with `MDL → MIXES` in EdgeTX.

| Control                     | Observed channel | Type            |
| -----------------------------| ------------------| -----------------|
| SA                          | CH5 and CH14     | Two positions   |
| SB                          | CH6              | Three positions |
| SC                          | CH7              | Three positions |
| SD                          | CH8              | Two positions   |
| SE                          | CH9              | Momentary       |
| SF in MIXES / S1 physically | CH10             | Progressive     |

I have no mixes assigned from CH11 onwards, yet several of those channels show values. ExpressLRS 4.x can reproduce the arming state on CH14 in Wide, Hybrid and certain Full Resolution modes. Some modes also use channels for link statistics. 

This explains why toggling SA changes CH5 and CH14 even though there is only one explicit mix.

[ExpressLRS radio preparation](https://www.expresslrs.org/quick-start/transmitters/tx-prep/) and [switch modes](https://www.expresslrs.org/software/switch-config/).

### 07.9 // Flight modes: three positions, six slots

The default ArduCopter flight-mode selector is CH5. I move that selector to CH6 (SB), and leave the channel's auxiliary option at `Do Nothing` to avoid giving it a second action. In QGC's Flight Modes page I confirm that moving SB selects slots 1, 4 and 6. I put Stabilize, AltHold and Loiter in those respective slots.

| Observed SB position | QGC slot | Configured mode |
| ----------------------| ---------:| -----------------|
| Low                  | 1        | Stabilize       |
| Middle               | 4        | AltHold         |
| High                 | 6        | Loiter          |

<!-- TODO: insert Flight Modes screenshot (image from 21:57:15). -->


## 08 // Let's see what the pigeon sees

I finally take my HGLRC VR001 goggles out of their box after all the delivery drama of part 02! On the drone, I use a Caddx Ratel 2 analogue camera and a SpeedyBee TX800 VTX.

### 08.1 // Understanding the video chain

Unlike the ExpressLRS radio, there is no binding procedure for analogue FPV. The goggles simply need to receive the same frequency as the VTX.

The video signal follows this path:

- **Caddx Ratel 2:** captures the analogue video.
- **Skystars H743:** adds the ArduPilot OSD to the video signal.
- **SpeedyBee TX800:** transmits the video over 5.8 GHz.
- **HGLRC VR001:** receives, displays and can record the video.

### 08.2 // Getting my first FPV image

I charge the goggles and turn them on. Here is a quick overview of the buttons:

| Button    | Short press                             | Long press   |
| -----------| -----------------------------------------| --------------|
| Auto Scan | Automatically search for a video signal | System menu  |
| Band      | Change frequency band                   | DVR playback |
| Channel   | Change channel                          |              |
| REC       | Start / stop recording                  |              |

I first connect the drone to my laptop via USB-C and press the Auto Scan button on the goggles, but nothing happens.

Looking at the TX800, none of its LEDs are on. It turns out that the USB connection powers my FC and radio receiver, but not the VTX!

With the VTX antenna connected and the propellers still off, I connect my 6S battery through the ShortSaver at 1 A while keeping QGroundControl open.

The following messages appear:

```text
VTX: A1 5865MHz, PWR: 0mW
GPS 1: detected u-blox
u-blox 1 HW: 000A0000 SW: ROM SPG 5.10
```

I press Auto Scan again and... IT WORKS! I finally see through the eyes of my pigeon!

Even better, my front-left motor no longer does its little dance when I power up the drone.

<!-- TODO: photo of my first FPV image through the VR001 -->

### 08.3 // Checking the VTX configuration

Here is what ArduPilot params for my TX800:

| Parameter        | Value        |
| ------------------| --------------|
| Video system     | Analogue     |
| Control protocol | IRC Tramp    |
| Band             | A            |
| Channel          | 1            |
| Frequency        | 5865 MHz     |
| Reported power   | 0 mW         |
| OSD_TYPE         | 1 (MAX7456)  |
| OSD_TYPE2        | 0 (Disabled) |

The reported 0 mW is quite strange considering that I receive an image. It could be related to Pit Mode, which allows very short-range video transmission. I'll investigate the actual transmission power later.

Also, the VTX can get quite hot without the airflow it normally receives during flight. I keep my bench sessions short or use a small fan.

### 08.4 // Recording my FPV footage

The VR001 comes with an integrated DVR (Digital Video Recorder), meaning that I can record exactly what the goggles receive, including the OSD and any analogue video interference.

The procedure is quite straightforward:

1. Insert a compatible microSD card with the goggles turned off (which i don't have yet).
2. Turn on the goggles and find the video signal.
3. Press the REC button to start recording.
4. Check the recording indicator on the screen.
5. Press REC again to stop recording before turning off the goggles.
6. Transfer the footage from the microSD card to the computer.

This will be particularly useful for reviewing my flights afterwards.

<!-- TODO: test the DVR, document my microSD card and add my first recorded FPV footage. -->

### 08.5 // FPV checklist

- [x] Power up the goggles.
- [x] Receive the camera image using Auto Scan.
- [x] VTX recognised by ArduPilot.
- [x] No more unexpected motor twitching during power-up.
- [ ] Check the OSD and customise its layout.
- [x] Confirm the actual VTX frequency and transmission power.
- [ ] Record and play back my first DVR footage.

References: [HGLRC VR001 manual](https://manuals.plus/m/9113bfc14a8b5f5f890879f65bb1f4026ab3773d914d5c9bab303dc4ee0f107b), [ArduPilot VTX support](https://ardupilot.org/copter/docs/common-vtx.html).

<!-- TODO: goggles photo, labelled controls and first DVR clip. -->

