---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 07"
date: 2026-11-22
draft: false
deck: "Getting ArduPilot telemetry on my Orange Pi using MAVLink."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
chapter_series: "RFC 1149"
episode: 8
---

{{< callout title="TL;DR // What you will learn" >}}
How to enable a UART interface on an Orange Pi Zero 2W running Armbian, establish communication with ArduPilot using MAVLink and retrieve telemetry directly from Python.
{{< /callout >}}

## 00 // Time to wake up the Orange Pi

After spending almost an entire day calibrating a bloody compass in the [previous article](https://flouksac.github.io/flouksac/blog/rfc-1149-duh-does-the-pigeon-get-an-upgrade-part-06-bonus/), I can finally work on the companion computer!

As you may remember from part 04, my Orange Pi Zero 2W runs Armbian and has its own external battery. I had already soldered the serial connection between the Orange Pi and the flight controller during the assembly of the drone, so it's finally time to see if it actually works.

Both devices are powered independently, the FC through the 6S Li-ion battery and the Orange Pi through its USB powerbank.

## 01 // UART and MAVLink

Before getting into the configuration and to be used as a quick recap, let's quickly explain the difference between UART and MAVLink.

UART (Universal Asynchronous Receiver-Transmitter) provides the serial communication interface between my flight controller and my Orange Pi. MAVLink (Micro Air Vehicle Link) is the protocol used to structure the messages exchanged over this interface.

Through MAVLink, I can retrieve all sorts of information from ArduPilot:

- Battery voltage and current.
- GPS coordinates and altitude.
- Roll, pitch and yaw.
- Ground speed and heading.
- Flight mode and arming status.
- Sensor measurements and system warnings.

MAVLink is basically what QGroundControl already uses to communicate with my flight controller over USB. I now want to access this information directly from my little Orange Pi running Linux, without depending on QGroundControl or an external computer.

## 02 // Configuring ArduPilot

As planned in my wiring diagram, I use UART2 on my Skystars H743 flight controller for the companion computer.

Looking at my latest parameter export (V20), I already have the following configuration:

```ini
SERIAL2_PROTOCOL = 2
SERIAL2_BAUD     = 57
SERIAL2_OPTIONS  = 0
```

`SERIAL2_PROTOCOL` defines which protocol ArduPilot uses on this serial interface. In this case, the value `2` corresponds to MAVLink2.

`SERIAL2_BAUD` defines the baud rate. ArduPilot represents 57,600 baud with the value `57`.

Both devices obviously need to agree on the same communication speed to understand each other.

Nothing else to configure on the FC for now, let's move to Linux!

## 03 // Configuring the Orange Pi

### 03.1 // Connecting through SSH

I connect to my Orange Pi using the SSH key I generated in part 04.

```bash
ssh -i ~/.ssh/id_ed25519_orangepi \
    -o IdentitiesOnly=yes \
    -o PreferredAuthentications=publickey \
    flouksac@192.168.1.154
```

I'm currently running Armbian v26.5.1 with the following kernel:

```bash
uname -r
```

```text
6.18.44-current-sunxi64
```

First, I list the serial devices available on Linux:

```bash
ls -l /dev/ttyS*
```

```text
/dev/ttyS0
/dev/ttyS1
/dev/ttyS2
/dev/ttyS3
/dev/ttyS4
/dev/ttyS5
/dev/ttyS6
/dev/ttyS7
```

Interestingly, all eight serial device entries are already present, even though their corresponding hardware interfaces are not necessarily enabled.

I then check my Armbian boot configuration:

```bash
cat /boot/armbianEnv.txt
```

The interesting part here is the following line:

```ini
overlay_prefix=sun50i-h616
```

There is no `overlays` entry yet, so I still need to enable the UART interface corresponding to the pins I used on the Orange Pi.

### 03.2 // Understanding Device Tree overlays

The Device Tree describes the hardware available on an ARM board to the Linux kernel.

Device Tree overlays allow us to modify this description at boot time, for example to enable additional UART, SPI or I²C interfaces and configure the corresponding GPIO pins.

I initially tried using the graphical configuration menu provided by Armbian:

```bash
sudo armbian-config
```

However, there were several UART2 overlays available in the menu, using different GPIO banks. I found it much easier to inspect the available overlays directly from the terminal.

```bash
find /boot -iname '*uart2*'
```

Among the results, I found these overlays:

```text
sun50i-h616-uart2-pg.dtbo
sun50i-h616-uart2-pg-rts-cts.dtbo
sun50i-h616-uart2-ph.dtbo
sun50i-h616-uart2-ph-rts-cts.dtbo
sun50i-h616-uart2-pi.dtbo
sun50i-h616-uart2-pi-rts-cts.dtbo
```

These overlays correspond to different pin configurations of the same UART peripheral.

In my case, the serial connection uses the PI GPIO bank. I don't use RTS/CTS hardware flow control either, so the overlay I need is simply `uart2-pi`.

### 03.3 // Enabling UART2

I switch to root:

```bash
sudo su
```

Before modifying the boot configuration, I make a backup:

```bash
cp /boot/armbianEnv.txt /boot/armbianEnv.txt.bak
```

Since my configuration doesn't already contain an `overlays` entry, I append the following line:

```bash
echo 'overlays=uart2-pi' >> /boot/armbianEnv.txt
```

That's it!

```bash
reboot
```

### 03.4 // Checking the UART after reboot

After reconnecting through SSH, I check the kernel messages related to the serial interfaces:

```bash
sudo dmesg | grep -E 'ttyS|serial'
```

Among the output, I get these two interesting lines:

```text
5000000.serial: ttyS0 at MMIO 0x5000000 (irq = 308, base_baud = 1500000) is a 16550A
5000800.serial: ttyS2 at MMIO 0x5000800 (irq = 309, base_baud = 1500000) is a 16550A
```

UART0 is used by the Linux serial console, while UART2 is now registered as `/dev/ttyS2`.

There were also a few pin configuration warnings during boot, but as we'll see in the next section, they didn't prevent me from receiving MAVLink messages.

I now know which serial device I need to open from Python.

Reference: [Armbian documentation](https://docs.armbian.com/).

## 04 // Playing with MAVLink in Python

For this part I use [pymavlink](https://github.com/ArduPilot/pymavlink), a Python implementation of the MAVLink protocol.

I install the necessary Python packages and create a virtual environment:

```bash
sudo apt install -y python3-venv python3-pip

python3 -m venv ~/mavlink-venv

source ~/mavlink-venv/bin/activate

pip install pymavlink pyserial
```

The versions installed during my experiment are:

```text
pymavlink 2.4.50
pyserial  3.5
```

Pymavlink takes care of decoding the MAVLink frames, their message identifiers and their respective fields, while PySerial provides access to the serial device.

### 04.1 // My first heartbeat

The `HEARTBEAT` message is probably the first MAVLink message you want to look at. It is periodically transmitted by the flight controller and provides some basic information about the vehicle and its current state.

For this first experiment, I don't even bother creating a Python file. I just run a few lines directly from my terminal:

```bash
python - <<'PY'
from pymavlink import mavutil

link = mavutil.mavlink_connection(
    "/dev/ttyS2",
    baud=57600
)

print("Waiting for MAVLink heartbeat...")

msg = link.wait_heartbeat(timeout=15)

print(msg if msg else "No heartbeat received")

link.close()
PY
```

And here is what I actually got:

```text
Waiting for MAVLink heartbeat...
HEARTBEAT {type : 2, autopilot : 3, base_mode : 81, custom_mode : 0, system_status : 3, mavlink_version : 3}
```

NICE IT WORKS!

It's only a heartbeat for now, but this little line in my terminal is particularly satisfying. My two boards are finally communicating.

### 04.2 // Understanding my first MAVLink message

Let's have a closer look at the content of this message.

**`type : 2`**

This corresponds to `MAV_TYPE_QUADROTOR`. ArduPilot identifies my aircraft as a quadcopter.

**`autopilot : 3`**

This corresponds to `MAV_AUTOPILOT_ARDUPILOTMEGA`. Pretty straightforward, I'm running ArduPilot.

**`base_mode : 81`**

This field is a bitmask describing the current operating mode of the vehicle.

The decimal value 81 corresponds to the following binary representation:

```text
81 = 0b01010001

64 + 16 + 1 = 81
```

The enabled flags are:

```text
64  MAV_MODE_FLAG_MANUAL_INPUT_ENABLED
16  MAV_MODE_FLAG_STABILIZE_ENABLED
1   MAV_MODE_FLAG_CUSTOM_MODE_ENABLED
```

The arming flag, which has a value of 128, is not set. My drone is therefore disarmed.

**`custom_mode : 0`**

This is the flight mode defined by ArduPilot. For ArduCopter, mode 0 corresponds to Stabilize, which is exactly the mode selected on my RadioMaster Pocket during this experiment.

**`system_status : 3`**

This corresponds to `MAV_STATE_STANDBY`.

**`mavlink_version : 3`**

A slightly confusing field! Despite its value, this doesn't mean that I'm running MAVLink3. This is the protocol-defined value included in the heartbeat message by the MAVLink library.

You can find all these enumerations in the [MAVLink message definitions](https://mavlink.io/en/messages/common.html).

### 04.3 // My first geolocated Wi-Fi measurement

Now that MAVLink works, let's do something a bit more interesting than printing raw telemetry !

For this first experiment, I want to explore two different sources of information:

- Wi-Fi observations from the Orange Pi antenna (SSID and RSSI).
- GPS information from the flight controller through MAVLink.

#### Enabling the MAVLink streams


Back to QGroundControl! I modified the following parameters:

```ini
MAV2_EXT_STAT = 2
MAV2_POSITION = 2
```

Both values are expressed in Hz. In my case, I'm requesting two updates per second for these groups of MAVLink messages.

#### Discovering Wi-Fi networks from Linux

The Orange Pi already has its own Wi-Fi interface, so I don't need any additional hardware for this first experiment.

I can discover surrounding access points directly using `iw`:

```bash
iw dev wlan0 scan
```

Among the information returned by this command, I'm particularly interested in the SSID and RSSI correlated to location.

I wrote a small Python script to extract these fields and export the observations into a CSV file:

```python
import re
import csv
import time
import subprocess
from datetime import datetime, timezone
from pymavlink import mavutil

best = {}

try:
    while True:
        print("[*] Scanning Wi-Fi...")

        raw = subprocess.check_output(
            ["iw", "dev", "wlan0", "scan"],
            text=True,
            timeout=30
        )

        link = mavutil.mavlink_connection(
            "/dev/ttyS2", baud=57600
        )

        gps = link.recv_match(
            type="GPS_RAW_INT",
            blocking=True,
            timeout=5
        )

        link.close()

        if gps is None or gps.fix_type < 3:
            print("[!] No GPS fix")
            time.sleep(5)
            continue

        lat = gps.lat / 1e7
        lon = gps.lon / 1e7
        timestamp = datetime.now(timezone.utc).isoformat()

        for block in re.split(r"(?m)^BSS ", raw):
            ssid = re.search(
                r"(?m)^[ \t]+SSID:[ \t]*(.*)$", block
            )
            rssi = re.search(
                r"signal:[ \t]*(-?[\d.]+)", block
            )

            if not ssid or not rssi:
                continue

            name = ssid[1].strip()
            signal = float(rssi[1])

            if name not in best or signal > best[name][2]:
                best[name] = [
                    timestamp, name, signal, lat, lon
                ]

                print(f"[+] {name}: {signal} dBm | {lat}, {lon}")

        with open("best_measurements.csv", "w") as f:
            writer = csv.writer(f)
            writer.writerow([
                "timestamp", "ssid", "rssi_dbm",
                "latitude", "longitude"
            ])
            writer.writerows(best.values())

        print(f"[*] {len(best)} unique SSIDs saved")
        time.sleep(5)

except KeyboardInterrupt:
    print("\n[+] Recording stopped.")
```

After updating the MAVLink stream rates, I finally fill a small csv with ssid and position !

NICE, it works now!


## 05 // What's next ?

Well, it's already past midnight and I have my presentation in a few hours, so I guess that's enough for today ahah.

The drone is assembled, ArduPilot is configured, the Orange Pi runs Linux independently, and I've finally managed to establish a working MAVLink connection between the two boards.

I'm quite happy with how far this project has come. A few months ago, all of this was nothing more than a collection of wiring diagrams, FreeCAD models and notes about the components I wanted to buy.

Now I can literally SSH into my drone, receive information from its flight controller and perform my first RF experiments using its companion computer.

I'll spend some more time experimenting with the different MAVLink messages and figuring out how I want to process, store and display all this information.

And obviously... I'll need to spend a hell of a lot of time learning how to fly this beast!

The fun part is finally beginning! ;)