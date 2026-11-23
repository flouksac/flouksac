---
title: "05 // Power, Wiring and Soldering"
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

> **Editorial objective:** Make the electrical design understandable enough that every wire has a reason to exist.
>
> **Reader outcome:** The reader understands power domains, interfaces, filtering, grounding, soldering workflow and validation with a multi meter.

On refait un recap au debut que l'envie de ce projet c'était l'envie de monter en compétence sur la soudure et le hardware ! c'était enorement d'exploration et d'apprentissage que juste la partie "drone" je n'avais jamais vu d'embarqué ou vraiment d'iot avant !

je suis une bille en electronique donc ce guide doit etre le meilleur guide d'electronique et expliqué tout les concepts de a a z pour etre utile et interessant, dans la globalité mon blog doit permettre a quiconque de réalisé se projet, les seuls prérequis sont le hardware + un laptop... 

---
## 05.1 // Electrical fundamentals
- Explain voltage, current, resistance, power and energy only as needed for this build.
- Use V=IR, P=VI, Wh=V×Ah with concrete drone examples.

## 05.2 // Power domains
- Draw main battery → ESC/motors, avionics, FPV, companion regulator → Orange Pi/USB.
- Explain raw battery vs regulated rails.

## 05.3 // Why the companion needs clean power
- Explain motor/ESC switching noise, spikes, sag, connector resistance and regulator transients.
- List symptoms: SBC reboot, USB disconnect, Wi-Fi instability, storage corruption, video/sensor noise.

## 05.4 // Regulators
- Explain buck, boost, buck-boost and BEC.
- Selection: Vin, Vout, continuous/peak current, efficiency, heat, size, ripple.
- Create regulator candidate table.

## 05.5 // Capacitors and filtering
- Explain bulk capacitance, polarity, voltage rating and placement.
- Relate to the chosen RushFPV board/capacitor.
- Be explicit about what it cannot fix.

## 05.6 // Ground and reference
- Explain common ground, return paths and signal reference.
- Discuss noisy high-current paths and ground-loop concerns carefully.

## 05.7 // Logic levels
- Verify 3.3V/5V behavior for FC, Orange Pi UART, GPS and receiver.
- Never assume a pin is 5V-tolerant.

## 05.8 // UART
- Explain TX, RX, GND, baud rate and full duplex.
- Show crossed TX↔RX wiring and common ground.
- Connect later to MAVLink.

## 05.9 // Wire gauge and connectors
- Create table per path: voltage, max current, wire gauge, connector.
- Distinguish battery/motor paths from low-current signal wiring.
- Cover strain relief and connector retention.

## 05.10 // Soldering workflow

refer to the fantastic video of : https://youtu.be/GoPT69y98pY et https://youtu.be/jz67KgHzXVw et https://youtu.be/nTarXDkjVgg pour le design des fils et des placement je me suis grandement insprié de cette série (trouver l'ép 1 pas le 3... https://youtu.be/3lZ8EN_rviM)

- Iron/tip, temperature, tinning, flux, pre-tinning, pad heating, clean joints, avoiding excessive dwell time.
- Photograph good/cold/overloaded joints and strain relief.

## 05.11 // Electrical assembly sequence
- Inspect → plan → pre-tin → high-current wiring → continuity → avionics → test → regulator → verify output → companion → load test.
- Keep props removed.

## 05.12 // Pre-power validation
- Checklist polarity, bridges, continuity, loose strands, XT60 orientation, regulator output and smoke stopper.

## 05.13 // First power-up 

- Measure battery input, FC rail, VTX rail, companion output, SBC boot/idle current and temperatures.
- Create expected/measured/pass table.

## 05.14 // Final wiring diagrams
- Produce one logical diagram and one exact physical/pin-level diagram. (il s'agit du diagramme de soc)
- Include battery, ESC, FC, motors, GPS, RX, camera, VTX, companion regulator, Orange Pi and FC↔Orange Pi interface.


Ajustement ! tout cette partie c'est le théorique et la préparation avant montage du drone !!!! la soudure effective en mode tutoriel se fait dans la partie 06 ! 