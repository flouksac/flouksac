---
title: "04 // The Second Brain"
date: 2026-11-22
draft: true
deck: "Choosing, booting and integrating the Orange Pi hardware"
image: "images/thumbs/pigeon-goes-brrr.png"
tags: ["fpv", "warflying", "crafting", "wifi"]
playlists: ["Red Teaming Drone ?"]
---


{{< callout title="Articles under heavy construction" >}}
This project is still in its early stages, so this article will probably be updated frequently.
{{< /callout >}}


> **Reader outcome:** The reader understands the payload hardware and can boot an Orange Pi without gui independently before integration.

pour l'instant je n'ai pas encore soudé ou branché une seule fois le orange pi, j'ai une carte SD viege et voudrait avoir le setup minimal ! N'oublie pas que je n'ai pas de micro hdmi (cependant j'ai un doc station usb tunderbolt surlequel j'ai un écran hdmi, je sais pas si ca peut le faire, sinon en usb ?)

---

## 01 // Flight controller ≠ companion computer
- explain rapidly why i wanted a linux computer on my drone for my red team project, (c'est comme dans la partie 1, l'idée d'avoir un ordi depuis lequel on peut faire nos operations sans avoir a s'introduire physiquement est super pratique)
- Compare real-time flight control/navigation/failsafe with Linux networking/storage/applications.

## 02 // Why not run everything on the FC?

it's not possibe !

- Explain RAM/storage/USB/networking/application limitations and real-time priorities.
- Explain architectural separation and fault containment.

## 03 // Companion computer selection

au début je voulais un rasberry pi zero 2w headless, pas cher, mais c'est en rupture c'est un truc de singe, du coup j'ai regardé pas mal d'alternavite avec le meme form factor miniature car je veux un pc linux le plus petit possible, pas un esp32 car ca aurait été trop limitant selon moi et pas suffisament flexible... en sachant que le 3w aurait pu etre encore mieux, mais il est plus cher, c'est abérant le prix des pc comme ca, normalement un rpi c'est 17€, la les mec le vendent tous en spéculatif a 100 € .... breffff

- Document the exact Orange Pi Zero model actually used.
- Verify SoC, CPU arch, RAM, storage, USB, Wi-Fi/Bluetooth, GPIO/UART, input power, dimensions, mass, consumption and thermals.
- Compare with 2–3 SBC alternatives.

## 04 // Companion hardware architecture

mon orange pi est tout nu pour le moment, je lui mettrai un hub usb c vers usb a surlequel branché different truc (wifi, bluettout etc...) pour les tout premier test je vais utiliser l'antenne fournis avec sans m'encombrer vu que c'est pas encore le sujet complet et que les capabilites sont dev plutot dans la partie 7 bien que tout ca puisse etre anticipé

- Draw Orange Pi → storage, FC/MAVLink, USB hub, external Wi-Fi, optional SDR, Bluetooth and dedicated power.
- Mark shared interfaces vs independent subsystems.

## 05 // Wi-Fi interface requirements

j'aimerai vraiment pouvoir faire du tri band, si je devais acheter un adapter ce serait celui ci malgré le fait qu'aucun triband ne puisse avoir des antennes removable facillement ce qui me rend dingue  BrosTrend AXE3000 Clé WiFi Linux Plug & Play, Tri-Band WiFi 6E 6GHz/5G/2.4G https://www.amazon.fr/gp/product/B0F6MY7H62?smid=A3BNDJYVD3XCBW&psc=1 pour 40 €

- Driver support, stable Linux operation, monitor mode where applicable, bands, external antenna connectors, USB stability, mass and power.
- Research 2.4/5 GHz and 6 GHz only where actual chipset/driver/regulatory support exists.
- Create adapter comparison table.

## 06 // Antenna system

je voudrais bien partir sur des antenens type omni 4 quad / omni leaf ou trèfle / mushroom mais c'est un peu la galere a trouver et qui matcherai ce dont j'ai besoin pour le moment, notamment sur du multi band je sais pas si tu vois, avec plusieurs losanges ou en patch, bref des antennes de batard sur le drone... sauf que comme evoqué si je pars sur un adapteur tri band bien sympa pour du long range ou warflying etc, j'ai pas l'impression que je puisse modifier moi meme les antenens et ca me casse les pieds !

- Explain omni/directional, gain, polarization, efficiency, coax/connector loss and placement.

## 07 // Bluetooth / BLE

c'est important pour moi de pas me bloquer des voies ou des features en choissiant un equipement qui me fermerrait des attaques, je veux etre compatible au plus de possibilité possible !!! 
j'avais vu des trucs coté makerdiary 

- Decide onboard vs external adapter.
- Discuss 2.4 GHz coexistence and simultaneous-use requirements.

## 08 // Optional SDR / future RF payloads

je mettrai bien un hackrf board tout nu branché d'une maniere ou d'une autre a mon orange pi mais j'ai pas creusé, 

- Treat as v2 unless justified.
- Account for power, heat, USB bandwidth, antenna count, mass and self-interference.

## 09 // Storage architecture

tout ira sur la micro sd et a la limite vers mon C2 !!! je dois encore définir quel chip je prend pour donner au orange pi la possibilité de se connecter a un réseau 4G/5G via une carte sim sans rajouter a nouveau toute la stack gnss... j'ai pas encore choisis de hardware donc va falloir creuser les possibilités ! il faudrait soit une board 4G/LTE en plus soit ca sous la forme usb...  mais comme ca j'envoie a mes serveurs tout ce qui est important (donné de wardriving, boite noire, reverse shell via c2... )

L'diée est que le orange pi soit controlable depuis mon serveur c2... 

- Compare microSD/eMMC/USB storage if available.
- Define capacity, write robustness, post-flight extraction and abrupt-power-loss concerns.
- Estimate data volume once logging format is defined.

## 10 // Management channel

prend le point du haut ca te servira de base !, repartir bien les infos je suis encore sur du draft
pour moi c'est C2 ou rien + le orange pi peut faire office de hotspot pendant les configurations car il fonctionne comme un iot ou via usb

- Define remote administration, optional VPN/tunnel, telemetry path and offline mode.
- Requirements: encryption, authentication, reconnect, no default credentials, minimal exposed services.

## 11 // Failure model 
- Create matrix for companion reboot, Wi-Fi crash, USB reset, management-link loss, storage full, brownout and FC serial loss.
- Specify desired degradation behavior.

## 12 // Mechanical integration 

la partie 3D est evoqué dans ma P6 comme je fais un support custom 3D en tpu, mais grosso modo je laisse l'accès a la sd card a l'arriere du drone (donc faudra du luks) et les ports usb accessible, grosso modo les composants du orange pi pointe la tete vers le bas

- Define tray/mount, ventilation, vibration, SD/USB access, strain relief, CoG and environmental exposure.

## 13 // Standalone Linux setup

important de guider tout ca, le choix de l'image est importante, je veux rester compatible avec la plus part des OS embarqué typé débian
http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-2W.html

je me suis pas encore arreté sur le choix de l'os mais je partirai bien sur un debian ou autre le plus light possible mais utile !!!
je veux pas de GUI !


- Verify the chosen Linux image for the actual Orange Pi model, flash storage and first boot.
- Record kernel, OS version, CPU/temperature baseline and USB enumeration.
- Establish basic remote access using keys and document the management network.
- Separate an OS that boots on the bench from software ready for flight.

## 14 // UART and interfaces before final installation

j'aurais tendance a branché PI6, PI5 et GND du orange pi vers des uart dispo du fc au niveau des ports uart 2 de la skysars!


- Identify the correct physical connector, voltage levels, UART numbering and serial console conflicts.
- Perform a low-risk UART loopback test on the SBC; do not connect the flight controller until wiring has been verified.
- Record planned FC↔companion wiring for Article 05 and MAVLink setup for Article 07.

## 15 // Handoff to power design
- Freeze input voltage, idle/peak current, regulator headroom, startup transient and USB budget.
- This becomes the power specification for Article 05.
