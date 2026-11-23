---
title: "06 // Building the Aircraft for real"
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


> **Editorial objective:** Provide the reproducible assembly guide only after the design decisions have been justified.
>
> **Reader outcome:** The reader can follow build order, mounting logic, physical constraints and verification steps.

---

!!! notation pas conforme des parties, moi c'est tjrs ## 01, 02, 03... pas de "."

## 06.1 // Workspace and tools

(image before build) ou j'ai tout c'est sexy asfuck 

- Inventory all parts, mounts, wires and fasteners.
- List soldering station, multimeter, hex drivers, tweezers, smoke stopper, scale, calipers and threadlocker.

## 06.3 // Assemble the frame
- Document orientation, deadcat geometry, arms, stack standoffs, camera cage and fastener lengths.
- Check access and frame alignment.

## 06.4 // Install motors
- Motor orientation, screw length, winding-clearance risk, threadlocker and wire routing.

## 06.5 // Dry-fit the internal layout
- Place ESC, FC, RX, VTX, filter/capacitor, regulator, Orange Pi, GPS and antennas before final wiring.
- Check CoG, airflow, USB/SD access and RF separation.

## 06.6 // Install ESC and FC
- Soft mounting, orientation, USB access and harness routing.
- Photograph annotated stack.

## 06.7 // High-current wiring
- Battery lead, capacitor/filter, ESC and motor wires.
- Continuity and smoke-stopper checks.

## 06.8 // Receiver installation
- RP4TD mounting, true-diversity antenna separation/orientation and coax protection.

## 06.9 // GPS / compass installation
- Mount away from current wires and VTX; document orientation, support and cable route.

## 06.10 // Camera + VTX
- Camera tilt/protection; VTX airflow/mounting; antenna connector retention and polarization.

## 06.11 // Companion-computer tray
- Define rigidity, mass, ventilation, removability, SD/USB access and strain relief.
- If printed: document CAD, material, infill, print orientation and mass.

## 06.12 // Companion power installation
- Mount regulator, keep wiring appropriate, retain test access, verify output before SBC connection.

## 06.13 // Wi-Fi adapter and antennas
- Avoid carbon shadowing, prop strike, VTX/RC coupling and poor serviceability.
- Photograph exact layout.

## 06.14 // Cable management
- Strain relief, heat-shrink, abrasion points, prop clearance, connector retention.
- Rule: every cable needs electrical purpose + mechanical retention + safe route.

## 06.15 // Center of gravity
- Measure with battery, payload and antennas installed.
- Record longitudinal/lateral balance and battery adjustment range.

## 06.16 // Final mass
- Compare predicted vs actual dry mass, battery, payload and AUW.
- Explain deltas.

## 06.17 // Mechanical inspection
- Checklist motor screws, arms, stack, cable clearance, GPS, antennas, battery straps, USB retention and carbon-edge protection.

## 06.18 // First integrated electrical checks — no propellers
- Verify FC, receiver, GPS, camera/VTX, regulator, Orange Pi, Wi-Fi enumeration, temperatures and current. Configure sensor/motor orientations only after final mechanical integration.
- Record subsystem test table.

## 06.19 // Final documentation
- Take top/bottom/front/rear/left/right photos plus stack, GPS, companion and antenna close-ups.
- Add exploded FreeCAD render if possible.


Ajuste ce sommaire car ca s'est passé de la manière suivante : 



avant toute ces etapes on parlera de toute la CAD sur freecad, l'impression 3D des pieces en détail, les tpu et le design en 3D a pris un temps monstrueux car je voulais etre sur de l'encombrement etc... c'était très novueau pour moi, j'ai eu 14 version differente dans la 3D bien que ce soit quelque chose de simple en théorie mais n'étant pas très famillié avec ca a était un moment sportif, mais a chaque version j'avancé de plus en plus et c'était grisant de voir le tout prendre forme, (d'abord, les pieds, puis le mas, plus le support radio qui mérite un point de colle ou deux apres soudre, puis le support de orange pi qui rentre au mm et enfin le support de mas qui était vraiment difficile a faire proprement a cause de forme courbe car j'essaye de faire des pieces facilement imprimable et durable)

Etape 1 bas du chassis
- 4 bras drone
- 2 chassis du bas
- X du chassis pour les bras
- 4 vis m3 x 30 mm (externe ccentre)
- 4 vis m3 x 12 mm (interne centre)
on vis les 8 visses + images TODO 

Etape 2 pause des moteurs et pieds tpu
- chassis du bas de l'étape 1
- 4 pieds TPU
- Vis x 16 m3x14m ou ( mon cas 15m3 x16 + 16 écrou m3 nylon, + 32 rondelle m3 de 0.5 mm d'péaisseur
- 4 moteurs eco max 
visser les vis, si longue alors avec 2 rondelle et 1 écrou

Etape 3 ajotu des entretoises avant !
- drone (chassis bas + moteur)
- 4 petits entreotises m3 x 22 mm 
- coque du haut orange pi tpu
- 4 vis m3x3O mm
- 4 vis m3x10mm *
attacher le tout comme sur les photos

Etape 3' / 4 préparation orange pi
- 4 vis m3x12 , 4 éccrou nylon m2.5
- chassis tpu orange pi du haut 
inserer les écrou dans le tpu, visser les vis dans le tpu 


Etape 5 fixer chassis orange pi avec entreotise arriere
- 4 enteetoises petite (22mm en m3)
- 4 vis m3 d'au dessus 12mm
- chassis orange pi avec les écrou de l'étape avant
mettre le chassis entre vis et entretoise

Etape 6 ajout vis vtx et radio
- 4 vis m3 x24 min
- 4 rondelle m3, 4 écrous m3 nylon
- positionner les vises qui seront prises en sandwitch par le orange pi et qui travers le cahassis du haut du orange pi

Etape 7 fixer le orange pi au chassis
- orange pi
- drone avec chassis du haut accrocher du orange pi
- 4 vis m2.5 x 16 mm
- 8 ecrou m2.5
accrocher le orange pi a son chassis

Etape oublié : installer camera 
- 2 vis de camera + 2 rondelle camera
- camera
- calbe camera
- 2 plaque de coté en carbonne du chassis
viser les plaques a la camera symétriquement puis poser dans le chassis 

Etape 8 monter le vtx
- 4 écrou m3
- cable foruni avec le vtx,
- antenen vtx deja clipsé au vtx
- vtx
faire glissé les écrou m3 jusqu'en bas des vis pour surelever le vtx du chassis et laissé la place a l'antenen 

Etape 9 monter la stack
- stack (fc + ecw)
- 4 m3 écrou nylon
- cable de stack déja branché 
faire coulissé et fermer avec écrou en haut en pincement

Etape 10 monter radio rp4TD dans chassis tpu
- tpu rp4td
- 8 écrou m3
- radio avec antenne
sandwithcer la radio au dessus du vtx avec les écrous et son chassis

Etape 11 positionner tush fpv
- pcb rushfpv + condo
- termo rectangle transparent
- cable rouge et cable noir en parralele

Etape 12 placer plaque du haut
- 2 vis m3x10 + plaque carbonne frame
visseur seulement 2 vis aux dessu de la frame sur les entretroises millei arriere


Etape 13 montage du gps et de son mas
- mas tpu + fermoir
- 2 vis m2 x12mm
- 2 écrou m2
- cables GPS
- 4 vis m3 x12 mm
positionner le mas a l'avant par dessus le frame du drone, bien mettre le cable du gps avant et faire glisser pour que ce soit plus simple

Etape 14 mas pour antenne 
- 4 vis m2 x 8 mm
- 4 rondelle m2
- 4 écrou m2
- tpu x3 (antenen, et deux fermmoir)
- 6 rondelle m3
- 2 vis m3x12mm
un peu tricky mais on prend en étaux les antennes radio et on fait glisser l'antenne vidéo quitte a legerement la plié a cause de l'angle, j'ai du ajouter des rondelle car la frame était un peu tordu a cause des vis de support du vtx/radio, elles auraient mérité d'etre limé de quelques mm

Etape 15

une fois le montage validé on va retirer quelques composants pour pouvoir anticiper les soudures...
- zone pas encore prise en compte, rush fpv flotant, payload du drone flotant ou nul, hélice a placer qu'après le calibrage
- scratch a mettre sur le chassis, faire passer le cable de batterie d'une manière ou d'une autre... batterie... 
- désouder mauvais bridge vtx de la fc avant soudure
- netoyage alcool isopropilique
- tous les autres trucs que j'ai oublié !!! (gaine termo, scotch des fils des moteurs ... )

etc... 

une fois le build monter il y a toute la partie secondaire ardu pilot a faire avec config des uarts etc... 
toutes les etapes suivante de batterie, manette, casque fpv bref la total,
 n'oublie rien 