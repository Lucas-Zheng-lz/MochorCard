# Mochor Card

<img width="977" height="725" alt="PCB Display" src="https://github.com/user-attachments/assets/4e932055-132e-4d16-aa8c-4b8952801b1a" />

An NFC business card PCB made by following the Hack Club Advent Day 3 Guide. The Mochor Card has NFC capabilities, allowing for wireless transmission of information, along with an LED on the PCB to notify you when it is used. Additionally, the card comes with really awesome art made by yours truly.

## Features

* **NFC Transmission:** Wirelessly shares links, contact details, or other information when tapped against a phone.
* **Indicator LED:** Lights up automatically using harvested RF power whenever the card is scanned.
* **Custom Artwork:** Hand-drawn graphics by me/Anolyies, which were converted to silkscreen layers.

## The Design Process
<p align="center">
  <img width="48%" alt="Front of PCB" src="https://github.com/user-attachments/assets/6e365824-46f8-453c-b239-82b481188d7d" />

  <img width="48%" alt="Back of PCB" src="https://github.com/user-attachments/assets/897db726-4385-4abc-af50-f2f6f5a83fe9" />
</p>


While designing the card, I drew inspiration from other projects shared in the Hack Club Advent Slack and online.

* **Sizing:** I chose slightly larger dimensions than a standard business card so there would be lots of canvas space for the artwork I wanted to create.
* **Routing:** Wiring up the NFC chip, antenna coil, and LED was straightforward once the board outline was set.
* **Custom Art:** This was the most time-consuming part. I hand-drew the illustrations in Clip Studio Paint on a separate device, transferred them over, and converted them into SVGs for KiCad. There were some scaling issues, grouping issues, and other problems along the way.

## Schematic
<img width="457" height="316" alt="PCB Schematic" src="https://github.com/user-attachments/assets/a5b39886-a088-48c7-b4cb-451e5fb6a0f5" />


## Bill of Materials (BOM) & Cost

| Item | Cost |
| :--- | :--- |
| **PCB Fabrication** | $3.30 |
| **Economic PCBA** | $14.94 |
| **Total** | **$18.24** |

## Acknowledgments

* Built using the **Hack Club Advent** Day 3 Guide.
