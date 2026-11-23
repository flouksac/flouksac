---
title: "03 // ArduPilot on the FC"
date: 2026-11-22
draft: true
deck: "..."
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
---


{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}


> **Editorial objective:** Introduce ArduPilot and validate the FC on the bench early before soldering (do not precize "before soldering").
>
> **Reader outcome:** The FC boots a known firmware target; its connections and configuration requirements are documented for assembly.

l'objectif numéro 1 de l'article est de faire un tutoriel de comment installer un firmware quand on y comprend rien ou on part de zero, ce qu'il faut installer sur une bécane linux (reference ubuntu) et guider pas a pas, branchement usb... etc je prendrai des screenshots car on va faire ca ajd !!!! tout ce qu'on fait la on le fait pour le moment avec la FC soudé a rien du tout !!!

---

## 01 // Why ArduPilot?

Quand j'étais encore en décovuerte je pensais plutot allé sur betaflight car ca avait l'air d'etre la voie de default pour tout les gens
qui font du fpv, c'est ce qui est standard pour le long range et surtout l'acrobatic, ce serait bien de couvrir l'histoire / chornologie des firmaware de drone (de la manette de wii, aux autres versions...) puis en cherchant autour des companions computer je voyais que c'était plus courant la partie ardupilot donc je me suis orienté vers là car ca fit plus avec mes besoins

- Compare ArduPilot, INAV and Betaflight against the requirements established in Part 00.
- Focus on navigation, telemetry, scripting possibilities, mission planning and failsafes; discuss firmware support trade-offs.

## 02 // The exact Skystars board

faire reference a mes galeres de model recu vs model commandé mais qui semble etre quasi similaire... 

Je confirme que la soc est un stm32h743 soit donc le stm32h743 et pas forcemement le H7HD2 que je pensais en v2/V3 et partirait donc sur ceci https://docs.ardupilot.org/copter/docs/common-skystarsH7.html

- Identify the exact H743 variant and compatible firmware target from official documentation.
- Record MCU, sensors, internal flash, UARTs, power rails, boot mode, wiring diagrams.
- Distinguish board revisions from similarly named products.

## 03 // Installation of dependencies and firmware selection.

preparation de la machine linux pour flasher ..., dl les elements important etc

- Record release version, download source and support status.
- Keep recovery firmware / board defaults available in case flashing fails.

## 04 // First USB connection and flash

dans mon cas je commence ça sans que ma FC soit souder pour un premier test !!!!, preparer egalement les second usb connection de modification....

- Prepare a safe bench setup with no motors or propellers attached.
- Record upload method, bootloader/DFU handling, firmware verification and first connection to the GCS.

## 05 // Understanding the parameters

- Show where configurations live and how backups are exported/imported.
- Identify board orientation, serial port protocols, power monitoring, receiver mapping and navigation requirements, without claiming these are calibrated yet.

## 06 // Plan the FC interfaces

- Allocate tentative UARTs for GNSS, RC, VTX peripherals and future MAVLink companion link.
- Document voltage levels and connector needs for the power/wiring article.
- Reserve ports with honest notes on uncertainty.

## 07 // First non-flight verification

- Check MCU/firmware identity and internal sensors visible in the GCS.
- Record version and baseline parameters.
- Do not perform final compass/RC/accelerometer/motor calibration before mechanical installation.

## 08 // What is deferred to Parts 06–07?

- Explain what requires the finished aircraft:motor order, GPS/compass interference testing, receiver calibration, battery failsafes and first controlled flights.
- Hand off a verified FC and documented pinout to the companion/electrical articles.

