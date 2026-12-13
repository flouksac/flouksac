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

![multimeter](../../images/blog/multimeter.png)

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


## 08 // Let's see what the quad sees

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

### 08.5 // Ricing my OSD

The default ArduPilot OSD is functional but not particularly sexy... So I spend some time designing my own layout, playing with the position of each element and trying to find a good balance between useful telemetry and visibility.

It takes me quite a few iterations before I finally settle on something I like.

Since I use an analogue MAX7456-compatible OSD, I work with a 30 × 13 character grid to keep it compatible with both NTSC and PAL. Each panel has three parameters:

- `OSD1_<PANEL>_EN`: enables or disables the panel.
- `OSD1_<PANEL>_X`: horizontal position.
- `OSD1_<PANEL>_Y`: vertical position.

I manually work out the coordinates, taking into account the width of the symbols, the units and the space between each group of information.

I organise my OSD as follows:

| Position          | Information                                     |
| -------------------| -------------------------------------------------|
| Top left          | Flight mode and arming status                   |
| Top centre        | Compass                                         |
| Top right         | Flight timer                                    |
| Upper left        | Throttle, roll and pitch                        |
| Upper right       | Battery voltage, current and consumed mAh       |
| Centre            | Artificial horizon                              |
| Above the horizon | ArduPilot messages and warnings                 |
| Bottom left       | Ground speed, vertical speed, altitude and Home |
| Bottom right      | Link quality, RSSI, GPS satellites and HDOP     |
| Bottom centre     | Maximum ESC temperature                         |

I also discover that ArduPilot provides several native fonts. I choose Digital (`OSD_FONT = 4`), which gives the whole thing a nice retro look.

<!-- TODO: insert my final SVG and a picture of the actual OSD through the goggles. -->

I save my configuration as a new parameter file and load it into QGroundControl and reboot the FC.

Reference: [ArduPilot OSD documentation](https://ardupilot.org/copter/docs/common-osd-overview.html).

### 08.6 // FPV checklist

- [x] Power up the goggles.
- [x] Receive the camera image using Auto Scan.
- [x] VTX recognised by ArduPilot.
- [x] No more unexpected motor twitching during power-up.
- [x] Check the OSD and customise its layout.
- [x] Confirm the actual VTX frequency and transmission power.
- [ ] Record and play back my first DVR footage (i need a microsd card first).

References: [HGLRC VR001 manual](https://manuals.plus/m/9113bfc14a8b5f5f890879f65bb1f4026ab3773d914d5c9bab303dc4ee0f107b), [ArduPilot VTX support](https://ardupilot.org/copter/docs/common-vtx.html).

<!-- TODO: goggles photo, labelled controls and first DVR clip. -->

## 09 // ESC and motor checks

The twitching has finally disappeared, the FC communicates with the ESC and I now feel confident enough to connect the battery directly, without my smoke stopper... 😮‍💨

Time to make those motors spin ! 

### 09.1 // Configuring the ESC

In QGroundControl, I go to `Vehicle Configuration → ESC` and configure DShot300 as my output protocol.

One nice thing about DShot is that, unlike traditional PWM, it doesn't require ESC throttle range calibration.

Here is my final ESC configuration :

| Parameter            | Value                  |
| ----------------------| ------------------------|
| Output protocol      | DShot300               |
| Output PWM min / max | 1000 / 2000            |
| DShot ESC type       | BLHeli32 / Kiss / AM32 |
| DShot output rate    | 1 kHz                  |
| Spin when armed      | 0.10                   |
| Spin minimum         | 0.15                   |
| Spin maximum         | 0.95                   |

The last three values are my starting configuration and may evolve during the tuning phase.

After rebooting the FC, I get the following message :

```text
Info: RCOut: DS300:1-4 PWM:5-8 NeoP:9
```

This confirms that ArduPilot uses DShot300 on the first four outputs.

### 09.2 // Figuring out the motor mapping

With all four propellers removed, I go to `Vehicle Configuration → Motors`. QGroundControl allows me to test each motor individually using the A, B, C and D buttons.

Something worth mentioning here is that the motor test letters, the logical motor numbers in ArduPilot and the physical outputs of the FC are three different things.

I identify each motor by running the individual tests and comparing its physical position with the Quad X diagram provided in the ArduPilot documentation.

Interestingly, the `All` button only makes my last motor spin, while all four motors respond perfectly to individual commands. This appears to be related to how QGroundControl sends successive motor test commands to ArduPilot.

Instead of touching my wiring or soldering anything again (I've had enough of that ahah), I simply remap the motor functions through `Vehicle Configuration → Servo Outputs`.

Here is the configuration I end up with :

| FC output | Function | Parameter value |
|---|---|---:|
| OUT1 | Motor4 | 36 |
| OUT2 | Motor1 | 33 |
| OUT3 | Motor2 | 34 |
| OUT4 | Motor3 | 35 |

### 09.3 // Motor rotation

My four motors initially spin clockwise. For the standard Quad X mixer, I need two motors spinning clockwise (CW) and two spinning counterclockwise (CCW).

Here is my final motor layout, viewed from above :

```text
                FRONT _ CAMERA
                     / \
                      |
       D / Motor3            A / Motor1
       OUT4 — CW             OUT2 — CCW
            ↻                     ↺
             ╲                   ╱
              ╲                 ╱
               ┌───────────────┐
               │   My drone    │
               └───────────────┘
              ╱                 ╲
             ╱                   ╲
            ↺                     ↻
       C / Motor2            B / Motor4
       OUT3 — CCW            OUT1 — CW
```

AM32 supports changing motor direction electronically through DShot commands. ArduPilot exposes the `SERVO_BLH_RVMASK` parameter for this purpose.

The subtlety here is that this bitmask refers to the **physical FC outputs**, not the logical motor numbers.

In my configuration, the two outputs that require reversing are OUT2 and OUT3, which gives me a bitmask of `2 + 4 = 6`.

I keep 3D mode disabled and reboot both the FC and the ESC before checking the motor directions again.

### 09.4 // ESC telemetry

Another nice surprise comes from my custom OSD as I can already see an ESC temperature of 46°C while the drone is sitting on my table.

This confirms that at least some ESC telemetry is reaching ArduPilot. I still need to verify the individual ESC readings, RPM telemetry and current measurement before using them for further tuning.

### 09.5 // Final thoughts on motors

The four motors now respond individually, their physical mapping matches the Quad X configuration and their rotation directions appear correct.

I can finally control all four motors of my quad !

I now just need to validate the mixer against my Deadcat geometry, check the remaining failsafes and complete the sensor calibration before installing the propellers for the first flight.

We're getting ridiculously close now ;)

**References (again):**

- [ArduPilot : Connect ESCs and Motors](https://ardupilot.org/copter/docs/connect-escs-and-motors.html)
- [ArduPilot : DShot ESCs](https://ardupilot.org/copter/docs/common-dshot-escs.html)
- [ArduPilot : ESC Calibration](https://ardupilot.org/copter/docs/esc-calibration.html)

## 10 // Me Sunday before my deadline : "Surely this won't take all day !"

Well... It does.

At this point the drone boots, receives radio commands, recognises its GNSS and I can control each of the four motors. I have around five hours of practice on WebFPV, which is not much at all, but I am hoping to finish the configuration today. My project presentation is tomorrow and I still have the Orange Pi to deal with.

I end up spending most of the day trying to calibrate a bloody compass.

### 10.1 // Giving ArduDeck a try

While using QGroundControl I get quite a few warnings or bad calibration. I discover [ArduDeck](https://ardudeck.com/) via their articles and decide to give it a try on Linux. I download the AppImage, make it executable and launch it...

```bash
chmod +x ArduDeck-*.AppImage
./ArduDeck-*.AppImage
```

I connect to the FC using `/dev/ttyACM0` at 115200 baud. I'm actually quite surprised by the quality of this software even if it feels vibe coded ! The interface looks really nice, the OSD editor is much more pleasant to use than editing coordinates manually and I particularly like the way it visualises every settings.

Unfortunately, I run into a few issues with the beta (0.1.2). I get some warnings about DTR/RTS, calibration results that the application says haven't persisted after reboot, and eventually the renderer crashes:

What gives me the biggest scare is the vehicle profile system. I tought I've lost my original configuration, the motors no longer reacted as expected and my beautiful OSD looks completely unalign... I also realise that at one point I'm connected to the local SITL simulator, rather than the physical FC on USB. Oops.

I find the distinction between profiles, the simulator and the actual vehicle configuration a bit confusing at the ending stage. When i wanted to look at my profile export it contains only seven parameters, whereas the complete QGroundControl export contains 1,228. Quite a difference!

I really like what the developers are doing with ArduDeck, and I'll probably try it again when it has matured a bit (and support orange pi as companion computer). For now I prefer to go back to QGroundControl to finish the configuration. 

### 10.2 // Recovering my configuration (and my OSD!)

Luckily I have been saving successive versions of my ArduPilot parameters. I close ArduDeck, reconnect the real FC in QGroundControl and export its parameters using `Parameters → Tools → Save to file` to test the diff.

Comparing the two files, I find 64 modified parameters but no missing ones. My ESC configuration, motor mapping, serial interfaces and compass coefficients where still fine. Some accelerometer values, MAVLink stream rates, flight modes and OSD positions had changed.

I recovered the OSD by comparing the coordinates in V10 and V11 and restoring only my modified OSD position parameters.

## 11 // The bloody compass

I seriously underestimated how much time this tiny component would cost me.

My "gps" is combines a u-blox M10 GNSS receiver and a QMC5883P magnetometer (compass). The GPS can report a perfectly plausible position while the compass reports a completely wrong heading. They are two different sensors even though they're in the same little enclosure.

My recurring error is:

```text
PreArm: Check mag field (xy diff:329>100)
```

At one point the difference even reaches 404 mG. This is a magnetic-field consistency check. I try calibrating indoors, outside, with and without the battery, after removing the screws of the TPU GPS support... And it feels like every new calibration is worse than the previous one.

### 11.1 // Is QGroundControl lying to me ?

The compass calibration can finish successfully in QGroundControl even when the quality indicator is completely red. This confuses me quite a lot because ArduDeck sometimes rejects similar calibrations.

My first numerical fitness was 12 (which isn't that bad) then got arround 43... and worst or better but never less than 25... (Lower is better). My `COMPASS_CAL_FIT` setting has been left as default at 16 because i didn't want to increase the threshold or disable the compass checks to get rid of the warnings.

I also get:

```text
MagCal: No location, fix_radius skipped
Mag(0) good orientation: 2 2.2
```

The first message concerns the geographic field-strength correction, which needs a location. 
The second refers to orientation (2 is Yaw 90°). 

### 11.2 // My Li-ion battery is apparently a compass accessory now

I try to open `Analyze Tools → MAVLink Inspector → RAW_IMU` and watch `xmag`, `ymag` and `zmag`. I keep the drone and sensor as still as possible while moving the battery.

Here are some of my readings in mG :

```text
Battery around 10 cm away : (390, 20, 35)
Battery brought closer   : (-77, 42, -430)
Battery moved away again : (392, 15, 35)
```

For the magnitude of the field I use:

```text
B = sqrt(xmag² + ymag² + zmag²)
```

The magnitude alone is misleading. The change between the first and second vectors is around 660 mG, larger than the local terrestrial magnetic field (roughly 480–490 mG around where i am). The direction changes dramatically and the measurements return to almost their original values when I move the battery away.

I also observe changes with the battery disconnected, which suggests there is a static magnetic component rather than just interference from the current flowing through the XT60. The metal casings and other ferromagnetic parts of a cylindrical Li-ion pack are my main suspects.

My laptop doesn't help either. Moving it closer to the module changes the readings too. Its speakers and magnets can also be sources. Removing the TPU support screws, however, makes no difference in my test.


### 11.4 // Finally, a useful experiment

I remove the battery entirely and power the FC from USB only. I do AGAIN another calibration and the quality indicator ends up right around the green/yellow boundary!

My results throughout the day look like this :

```text
First calibration with battery                        ~43.5
Outdoor calibration with battery                      ~22.5
USB only, battery far away                             ~8.4
Battery installed and powered                         ~18.5
Battery installed, disconnected                         ~25
Best calibration with battery installed after 30 try  ~13.5
```

This is reassuring. It doesn't prove that my compass is perfect, but it does show that the same hardware is capable of producing a much better calibration when the battery is removed. Of course I can't just keep the USB-only calibration and reinstall the battery because that changes the magnetic environment again.

### 11.5 // What finally helps on my build

I can't print another GPS quickly, so I work with the existing chassis. I move the battery as far back as the mounting arrangement permits, with the XT60 cable toward the rear, and keep it strapped.

Here are my recommendations for a "better" calibration of the compass

1. Save a complete parameter export before making changes.
2. Keep the GPS module fixed and the battery attached as far as possible and powered for the final calibration.
3. Move the laptop as far away as the USB cable allow, phones and nearby metal. An open outdoor area is preferable, although my first attempt outside wasn't the miracle cure I hoped for :(
4. In QGroundControl you have to keep the compass enabled and leave Fast Calibration unchecked (unless your drone is huge).
5. Rotate the aircraft smoothly through all orientations, covering the different axes. In my experience, doing this reasonably quickly works much better than painfully slow rotations and produce better results.
6. Check the resulting quality gauge, reboot, then read the new pre-arm messages and save another parameter export.

And eventually... OMG, yellow ! With the battery connected !

I've seen then on the export that my compass matrix is now populated, and after reboot both EKF instances complete their initial yaw alignment. 
Most importantly, my `Check mag field` warning stops appearing. My `COMPASS_CAL_FIT` remains 16 and `ARMING_MAGTHRESH` remains 100 so i'm all good with my failsafes.

I wouldn't claim that yellow is ideal or that I have measured the magnetic interference under motor load. Nevertheless, compared with what I've been seeing all day, this feels like a small miracle. I'm not touching these coefficients again without a good reason !

References: [ArduPilot compass calibration](https://ardupilot.org/copter/docs/common-compass-calibration-in-mission-planner.html), [magnetic interference](https://ardupilot.org/copter/docs/common-magnetic-interference.html), [advanced compass setup](https://ardupilot.org/copter/docs/common-compass-setup-advanced.html).

### 11.6 // And now the GPS thinks I'm in the stratosphere

Just when I think I'm finished, I get:

```text
PreArm: Baro: GPS alt error 33123m (see BARO_ALTERR_MAX)
```

Apparently my quad wants to go to space before I've even flown it.

I inspected again `GPS_RAW_INT` in the MAVLink Inspector. After another restart it was good and I get a 3D fix with seven satellites, an altitude of about 74 m and an HDOP of 4.26. The altitude is plausible again, but the reception inside my apartment isn't great. Later the EKF establishes its origin and reports using GPS on both IMUs.

## 12 // Final configuration and failsafes

Once the sensors stop giving me new surprises, I save another full parameter export. I check the battery settings, flight modes and arming controls against what I actually see in QGroundControl.

### 12.1 // Battery monitoring

I compare the battery voltage with my multimeter and keep a voltage multiplier of 11.145. I use 17 A/V as the starting current-sensor coefficient from the board documentation. 

My V20 export contains these settings:

```ini
BATT_MONITOR     = 4
BATT_CAPACITY    = 5000
BATT_VOLT_MULT   = 11.145
BATT_AMP_PERVLT  = 17
BATT_ARM_VOLT    = 22.2
BATT_LOW_VOLT    = 21.0
BATT_CRT_VOLT    = 19.8
BATT_LOW_TIMER   = 10
BATT_FS_LOW_ACT  = 1
BATT_FS_CRT_ACT  = 1
```

These are my provisional settings for this particular 6S Li-ion pack. The low and critical actions are Land for now until i fly oudoor. 

### 12.2 // Failsafes and flight modes

In the Failsafes page I choose Land for the radio and dead-reckoning failsafes rather than an automatic return for my intended local tests. I retain the existing EKF checks.

```ini
FS_THR_ENABLE   = 3
FS_DR_ENABLE    = 1
FS_EKF_ACTION   = 1
FS_EKF_THRESH   = 0.8
ARMING_SKIPCHK  = 0
```

I also restore the modes that ArduDeck had changed. SB is CH6, and the three positions I observe in QGroundControl are slots 1, 4 and 6, corresponding to Stabilize, AltHold and Loiter. 

I repeat the individual motor checks from section 09 without propellers again. The final physical order and direction match my earlier diagram, viewed from above. No more ESC remapping!

References: [battery failsafe](https://ardupilot.org/copter/docs/failsafe-battery.html), [radio failsafe](https://ardupilot.org/copter/docs/radio-failsafe.html), [flight modes](https://ardupilot.org/copter/docs/flight-modes.html).

### 12.3 // An actual arm/disarm switch on my Pocket

I first verify that the FC can arm and disarm without the USB connection. I then use the top-left two-position control on my Pocket (SA / CH5). As I observed in section 07, ExpressLRS also reproduces this state on CH14 in my Wide configuration.

In QGroundControl I select the `ArmDisarm (4.2 and later)` auxiliary option for CH14.

I test this on the bench without propellers first. The arm/disarm control is particularly impressive as you feel the drone has power. 

## 13 // I finally put the propellers on... OH MY GOD

After all these hours spent looking at parameters, logs and tiny coloured bars, I finally get to hear the screams of my quad with its four 7-inch propellers mounted. I do a brief ground-level motor run and increase the throttle a little. I didn't wanted to take off but you can feel if it want to take off it will do (and it will do well).

And wow. The amount of air this thing moves is absolutely ridiculous. I was literally trembling ! The sound of the propellers is terrifying and got an adrenalin shot. It suddenly feels very different from watching four tiny motor bells spin on my desk. It's a proper aircraft now.

My rough propulsion estimate is around 6.5–8 kgf of combined maximum static thrust. That's an estimate, not something I've measured with a thrust stand, and the actual output will depend on the propellers, voltage and current limits of my battery. It's the potential thrust-to-weight ratio that makes this build so impressive to me. 

And doing this indoors really puts the size and power of the thing into perspective. A 7-inch quad isn't a little toy. I stop the test without attempting a take-off. The actual first flight will be another milestone.


## 14 // Where am I now ?

After twenty iterations of parameter files, I'm quite happy to finally have something that feels ready for the first outdoor flight checks.

- [x] FC, ESC and four individual motor outputs working.
- [x] Physical motor mapping and directions checked.
- [x] ExpressLRS binding, reconnection and loss/recovery detection checked.
- [x] Analogue FPV image and custom OSD working again.
- [x] Best compass calibration saved with the battery installed, with no recurring magnetic pre-arm error in the later logs.
- [x] GNSS 3D fix obtained and EKF initialisation observed.
- [x] Battery protection settings and flight modes configured.
- [x] CH14 arming control configured; initial motor run with propellers completed without taking off.
- [ ] Actual take-off mass, balance and independent current-sensor calibration recorded.
- [ ] Compass behaviour under motor load and final outdoor navigation checks validated.
- [ ] First flight and subsequent tuning.

There's a difference between finishing the software configuration and proving that the aircraft flies properly. I'm at the former milestone of having the drone ready to fly. After today's compass adventures, that alone makes me VERY happy.

In [part 07](../rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-07/) I'll show how I receive and decode the aircraft's local telemetry from Linux. The goal is to get a real MAVLink heartbeat and read the data for warflying.

## 15 // Flight safety, simulator and the last checks

Well... Building a drone is one thing, knowing how to fly it is another story entirely ahah.

I've spent hundreds of hours designing, assembling, soldering and configuring this thing, but only around five hours practising on WebFPV. And considering the power of this beast, I'm going to need a hell of a lot more practice!

I'll need to spend quite a few hours flying, both in the simulator and outdoors, to get comfortable with the controls without loiter on stabilized mode, the different flight modes, hovering, orientation and smooth landings. I also need to get used to flying both line of sight and with my FPV goggles.

I really don't want to destroy months of work within the first thirty seconds of flight...

I guess it's time to learn how to be a pilot now. ;)