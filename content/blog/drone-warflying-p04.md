---
title: "RFC 1149 : Duh, Does The Pigeon Get an Upgrade ?! - part 04" 
date: 2026-11-22 
draft: false 
deck: "The second brain: installing Armbian on the Orange Pi Zero 2W and accessing it over SSH." 
image: "images/thumbs/pigeon-goes-brrr.png" 
tags: ["fpv", "warflying", "crafting", "wifi"] 
playlists: ["Red Teaming Drone ?"] 
chapter_series: "RFC 1149" 
episode: 4
---

{{< callout title="Articles under heavy construction" >}} 
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}

{{< callout title="TL;DR // What you will learn" >}} 
Flash Armbian on an Orange Pi Zero 2W, configure Wi-Fi before the first boot and connect over SSH without a monitor or keyboard. 
{{< /callout >}}

## 00 // The computer I bought

Initially I wanted a Raspberry Pi Zero 2 W. A cheap, tiny Linux board with a familiar ecosystem sounded perfect. Except finding one at a sane price turned into a joke. A board I knew as an inexpensive little computer was showing up at absurd reseller prices. I hate paying speculative prices, especially for a computer that's meant to be bolted under a drone (that's not a PS5...). We can thank Sam Altman, as our RAM belongs to him apparently, and doing homelabs or projects requiring even tiny amounts of RAM has become so painful...

I looked at alternatives. An ESP32 c5 crossed my mind, but I need a Linux environment for the software I intend to run. I also considered the Orange Pi Zero 3, Radxa Zero 3W and Banana Pi BPI-M2/4 Zero. The Orange Pi Zero 2W ended up being the best fit for my budget.

I bought an **Orange Pi Zero 2W with 1 GB RAM**. It uses a microSD card for the operating system.

![My Orange Pi Zero 2W and its native antenna](../../images/blog/orange.webp)

## 01 // Installing Armbian headless

I received a SanDisk 64 GB microSD card for my Orange Pi. I don't have a micro-HDMI cable, so I'm going headless.

![SanDisk 64 GB microSD card for the companion computer](../../images/blog/sd_card.webp)

### 01.1 // Choosing an operating system

The Orange Pi Zero 2W uses an Allwinner H618 SoC with four ARM Cortex-A53 cores (ARM64). Installing Linux on this board also involves its bootloader and hardware configuration. The boot ROM inside the SoC loads the first stage of U-Boot, which initialises the DRAM. U-Boot then loads the Linux kernel and its Device Tree Blob (DTB) from the boot medium.

The Device Tree describes hardware that the kernel cannot discover automatically, such as the UART controllers, GPIO pin multiplexing and regulators. Linux uses this description to initialise the corresponding drivers. The Debian or Ubuntu userspace runs on top of that kernel and provides the packages we install with APT.

| OS / image | Advantages | Limitations |
|---|---|---|
| Orange Pi Debian Server | Debian userspace, manufacturer-provided board support | The manufacturer's manual documents Linux 5.4 and 6.1 images |
| Orange Pi Ubuntu Server | Ubuntu userspace, manufacturer-provided board support | Kernel and board integration depend on the manufacturer's releases |
| Armbian Debian Minimal | Debian userspace, board-specific image and first-boot provisioning | Community support for the Zero 2W |
| Armbian Ubuntu | Ubuntu userspace with Armbian's hardware integration | The available image variants depend on the board |
| Generic Debian ARM64 | Standard Debian packages and kernel | May require manual integration of the bootloader, DTB and drivers |
| Buildroot / Yocto | Control over the composition of an embedded Linux image | Requires building and maintaining a custom system |

Armbian maintains the kernel, U-Boot and board-specific configuration separately from the Debian or Ubuntu userspace. Armbian also provides [first-boot provisioning](https://docs.armbian.com/user-guide/autoconfig/), which allows me to configure Wi-Fi and user accounts on the microSD before powering the board.

I initially chose [Armbian Debian 13 (Trixie) Minimal](https://armbian.com/boards/orangepizero2w) with Linux 6.18. With 1 GB of RAM and SSH as my administration interface, a CLI image avoids allocating memory to a graphical desktop. Armbian also has its own [open-source build framework](https://github.com/armbian/build), so its board configuration and kernel patches are available for inspection.

The Orange Pi Zero 2W uses a [community-supported board configuration (.csc)](https://github.com/armbian/build/blob/main/config/boards/orangepizero2w.csc). Debian's stable release status applies to the userspace, while Armbian's [board support level](https://docs.armbian.com/contribute/board-support-rules/) describes the maintenance and testing of the board-specific image. The images for this board are community builds, outside Armbian's Standard Support tier.

More about the differences between the distributions and their kernels: [Armbian vs Debian & Ubuntu](https://docs.armbian.com/getting-started/armbian-vs-debian-and-ubuntu/).

### 01.2 // Flash the microSD

Download the Linux x86_64 version of [Armbian Imager](https://imager.armbian.com/) for the laptop. 

Launch the imager from the download directory:

```bash
chmod +x ./Armbian.Imager_2.5.1_amd64.AppImage
./Armbian.Imager_2.5.1_amd64.AppImage
```

![Install Armbian](../../images/blog/armbian_install.png)

Insert the microSD and identify it on the laptop:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,TYPE,MOUNTPOINTS
```

![lsblk](../../images/blog/lsblk.png)

Mine is `/dev/mmcblk0`.

In Armbian Imager, select Orange Pi as the manufacturer, the Orange Pi Zero 2W as the board, Debian 13 Minimal as the OS and the 64 GB microSD as the destination. Flashing erases the selected drive.

![armbian_setup](../../images/blog/armbian_setup.png)

Before flashing, create a headless profile with your Wi-Fi SSID, password, country code, DHCP configuration and user credentials.

![armbian_profile](../../images/blog/armbian_profile.png)

Save the profile.

![armbian_profile2](../../images/blog/armbian_setup2.png)

Then you can flash the image.

## 02 // First boot and SSH

Insert the microSD into the Orange Pi, connect its supplied Wi-Fi antenna and plug in with a USB-C cable.

### 02.1 // Well, that didn't boot...

I couldn't find the Orange Pi in my router's DHCP lease list after powering it on. The red LED stayed on and I never saw the green LED light up. I put the microSD back into my laptop to inspect its contents.

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
cd /media/$USER/armbi_root
sudo ls -la ./root/
sudo cat ./etc/armbian-release
```

The partition was still 1.6 GB on the 64 GB card, and the first-boot configuration file (`/root/.not_logged_in_yet`) was empty. The image I had flashed contained the following release information:

```text
BOARD=orangepizero2w
ARCH=arm64
IMAGE_TYPE=nightly
BOARD_TYPE=csc
VERSION=26.11.0-trunk.137
```

The kernel version was `6.18.64-current-sunxi64`. I had selected a nightly build through the imager.

According to [Armbian's documentation](https://docs.armbian.com/user-guide/autoconfig/), the first-boot parameters can be supplied directly through `/root/.not_logged_in_yet` on the microSD. I tried filling it in manually:

```bash
sudo nano ./root/.not_logged_in_yet
```

```ini
PRESET_NET_CHANGE_DEFAULTS="1"
PRESET_NET_WIFI_ENABLED="1"
PRESET_NET_WIFI_SSID="your ssid"
PRESET_NET_WIFI_KEY="your wifi password"
PRESET_NET_WIFI_COUNTRYCODE="FR"
PRESET_NET_USE_STATIC="0"
PRESET_ROOT_PASSWORD="root password you want"
PRESET_USER_NAME="username"
PRESET_USER_PASSWORD="normal user password"
PRESET_DEFAULT_REALNAME="username"
```

The file contains plaintext credentials, so I restricted its permissions. I also checked whether U-Boot's root filesystem configuration matched the actual partition UUID and whether there were any persistent systemd journals.

```bash
sudo chmod 600 ./root/.not_logged_in_yet
sudo cat ./boot/armbianEnv.txt
sudo blkid /dev/mmcblk0p1
sudo journalctl --root="$PWD" --list-boots
```

Both UUIDs matched (`d991d2d5-bbdb-4743-8eee-a8ff50db1bce`), and `journalctl` returned `No journal files were found.`

```bash
cd ~
sync
sudo umount /dev/mmcblk0p1
```

I tried booting again with the edited file. Same red LED, still no Orange Pi on my network. The unchanged partition size suggests the system never reached the filesystem expansion stage. I couldn't establish how far U-Boot or Linux got without a boot console.

### 02.2 // Trying an older Armbian release

I switched to Armbian 25.5.1, with Debian 12 Bookworm Minimal and Linux 6.12.23 (LTS). I wanted to eliminate the nightly build as a possible source of the boot problem while keeping the Debian environment. The image is available in the [Armbian archive mirror](https://mirror.yandex.ru/mirrors/armbian/archive/orangepizero2w/archive/).

I downloaded [Armbian_25.5.1_Orangepizero2w_bookworm_current_6.12.23_minimal.img.xz](https://mirror.yandex.ru/mirrors/armbian/archive/orangepizero2w/archive/Armbian_25.5.1_Orangepizero2w_bookworm_current_6.12.23_minimal.img.xz), selected it as a local image in Armbian Imager 2.5.1 and reused my headless profile. This time I also had the Imager's terminal output:

```text
Preset written to /root/.not_logged_in_yet (MBR scheme, 404 bytes, validated: true)
Verify complete: 1292.0 MB in 45.7 s (avg 28.3 MB/s)
Flash completed successfully
```

Back on my laptop, I checked the release and the size of the provisioning file:

```bash
cd /media/$USER/armbi_root
sudo cat ./etc/armbian-release
sudo stat -c '%n : %s bytes' ./root/.not_logged_in_yet
```

```text
BOARD=orangepizero2w
IMAGE_TYPE=stable
BOARD_TYPE=csc
VERSION=25.5.1
```

The release was correct, but `stat` failed and I eventually couldn't even list the contents of the root directory. `ls` returned `Bad message (os error 74)`.

### 02.3 // Diagnosing the ext4 corruption

Since I was getting errors directly on Ubuntu, I started looking at the kernel logs instead of the Orange Pi's network configuration:

```bash
sudo dmesg -T | grep -Ei 'mmc|ext4|checksum|I/O error|corrupt' | tail -n 80
```

```text
EXT4-fs error (device mmcblk0p1): __ext4_find_entry:1626: inode #2: comm gitstatusd-linu: checksumming directory block 0
Aborting journal on device mmcblk0p1-8.
EXT4-fs (mmcblk0p1): Remounting filesystem read-only
```

In ext4, inode 2 is the root directory. The kernel detected an invalid directory block checksum and remounted the filesystem read-only to protect it. The Imager's successful verification meant that it had verified the written image; the filesystem inside that image could still contain inconsistent metadata.

I tried unmounting the partition to run `e2fsck`, but a shell process still had its working directory on the microSD.

```bash
cd ~
sudo fuser -vm /media/$USER/armbi_root
```

```text
flouksac  440416 ..c.. sh
```

The `c` indicates a current working directory. Then i kill it and got my shell close in front of my eyes -_- :

```bash
ps -p 440416 -o pid,ppid,stat,tty,args
sudo readlink /proc/440416/cwd
kill -TERM 440416
```

With the partition unmounted, I ran a read-only filesystem check:

```bash
sudo e2fsck -fn /dev/mmcblk0p1
```

The group descriptors, free block and inode counters, and block and inode bitmap checksums were inconsistent. Group descriptors locate the metadata for each block group; the bitmaps track which blocks and inodes are allocated. With those structures damaged, I preferred to start again from the downloaded image.

At this point I suspected the Imager's profile injection, although I also noticed that Ubuntu had reported a 1.6 GiB partition for an image whose total size was only about 1.3 GiB. The partition table may not have been refreshed correctly. 

### 02.4 // Flashing and checking the original image

I checked that the destination is the microSD and that its partitions are unmounted. On my laptop, the card is `/dev/mmcblk0` (59.5 GiB) and my system disk is `/dev/nvme0n1`. Replace the device name if yours differs and have the same issue than me. `dd` will overwrite the selected disk.

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
```

```bash
sudo dd if="$IMG" of=/dev/mmcblk0 bs=4M status=progress conv=fsync
sync
```

`dd` copies the whole disk image, including the partition table, bootloader and filesystem. It leaves the image's first-boot configuration untouched. `conv=fsync` flushes the output before returning. On my laptop, the 1,354,760,192-byte image took around 62 seconds to write.

Remove and reinsert the microSD to reload the partition table. Ubuntu now reported a 1.3 GiB ext4 partition. Unmount it if the desktop mounts it automatically, then check it again:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS /dev/mmcblk0
sudo umount /dev/mmcblk0p1
sudo e2fsck -fn /dev/mmcblk0p1
```

This time there was only one error: inode 13529 passed the structural checks, but its checksum was incorrect. I was curious whether this had happened during the write or whether the error was already present in the original image.

A loop device allows Linux to access a disk image as a block device. I attached the decompressed image in read-only mode and asked the kernel to scan its partition table:

```bash
LOOP=$(sudo losetup --find --show --read-only --partscan "$IMG")
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS "$LOOP"
sudo e2fsck -fn "${LOOP}p1"
sudo losetup -d "$LOOP"
```

I got exactly the same checksum error on inode 13529. The file and block counts matched those from the microSD: 29,276 files and 290,187 allocated blocks. So this particular error was already in the archived image. A matching SHA-256 confirms the integrity of the downloaded archive against its published checksum; it says nothing about the consistency of the ext4 filesystem inside it.

### 02.5 // Repairing ext4 and configuring the first boot

The remaining error was isolated to one inode checksum. I repaired the copy on the microSD, leaving the downloaded image untouched. The partition was still unmounted.

```bash
sudo e2fsck -fy /dev/mmcblk0p1
sudo e2fsck -fn /dev/mmcblk0p1
echo $?
```

`-f` forces a full check, `-y` accepts the repairs and `-n` performs the subsequent check without modifying the filesystem. The repair completed and the second check returned `0`, with no filesystem errors.

I then mounted the card at a dedicated mount point and edited the empty provisioning file with the same parameters as in section 02.1:

```bash
sudo mkdir -p /mnt/armbian
sudo mount /dev/mmcblk0p1 /mnt/armbian
sudo ls -la /mnt/armbian/root/
sudo nano /mnt/armbian/root/.not_logged_in_yet
```

Save the file, restrict access to the credentials and unmount the partition:

```bash
sudo chmod 600 /mnt/armbian/root/.not_logged_in_yet
sync
sudo umount /mnt/armbian
sudo e2fsck -fn /dev/mmcblk0p1
echo $?
```

My final check returned:

```text
armbi_root: 29276/82544 fichiers (0.1% non contigus), 290188/329728 blocs
0
```

Finally, a clean filesystem! I now have Armbian 25.5.1 on the microSD with the Wi-Fi and user settings configured manually. The next step is to see whether it actually boots on the Orange Pi.

### 02.6 // Connecting over SSH

Insert the repaired microSD into the Orange Pi, connect the antenna and power it on. Once the board joins the network, I find its IP with nmap. 

```bash
nmap -sV -p 22 192.168.1.0/24
```

and got : 

![nmap](../../images/blog/nmap.png)

Connect from Ubuntu, using the username you configured and the IP assigned by your router:

```bash
ssh username@ip
```

It didn't work... 

So i read the doc and try root@ip + password "1234" and got the default configuration ssh menu.

After that i can log in with the credentials i put on the .not_logged_in_yet file

## 03 // Setting up Debian

Run the following commands over SSH to update Debian and install the some basic tools :

```bash
sudo apt update
sudo apt upgrade
sudo apt install usbutils iproute2 iw python3 python3-venv
sudo reboot
```

Just a random fact, i did a free -h to check i got the right number of ram as i command the 1Go version, and i discover that i receive a 2Gio version, which is cool as it double my ram amount ! 

## 04 // Some small hardening

Now that we have a blank orange pi booting linux i would like to harden a bit as this board will be used for red team engagement.

### 04.1 // Hardening of SSH

I generate a ssh key and add it on the orange pi with theses two commands : 

```bash
ssh-keygen -t ed25519 \
  -f ~/.ssh/id_ed25519_orangepi \
  -C "orangepi-admin"

ssh-copy-id \
  -i ~/.ssh/id_ed25519_orangepi.pub \
  flouksac@192.168.1.154
```

I still can access to the orange pi with ssh but with its key now 

```bash
ssh -i ~/.ssh/id_ed25519_orangepi \
  -o IdentitiesOnly=yes \
  -o PreferredAuthentications=publickey \
  flouksac@192.168.1.154
```

![ssh](../../images/blog/ssh.png)
 
I then add a sshd override config file as below : 

```bash
sudo install -d -m 755 /etc/ssh/sshd_config.d
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf

# edit /etc/ssh/sshd_config.d/00-hardening.conf
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
AllowUsers flouksac
X11Forwarding no
MaxAuthTries 3
```

## 05 // The first telemetry test

For this chapter, the initial milestone is a working Linux installation with SSH access. Once the boards are assembled, this section will record the Linux serial device, the matching serial configuration and the reception of MAVLink telemetry on the bench. 
The first result to capture is a `HEARTBEAT` message from the flight controller, followed by attitude messages while moving the board by hand. I will show this after soldering ! 
