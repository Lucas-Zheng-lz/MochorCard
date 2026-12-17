# Mochor Card

<img width="977" height="725" alt="Screenshot 2026-12-17 094502" src="https://github.com/user-attachments/assets/4e932055-132e-4d16-aa8c-4b8952801b1a" />

An NFC business card PCB built by following the Hack Club Advent Day 3 Guide. The Mochor Card wirelessly transmits information via NFC, features an onboard LED that lights up when scanned, and showcases custom hand-drawn artwork.

## Features

* **NFC Transmission:** Wirelessly shares links or contact details when tapped against a phone.
* **Scan Indicator LED:** Lights up automatically using harvested RF power whenever the card is scanned.
* **Custom Artwork:** Hand-drawn graphics converted to vector silkscreen/copper layers.

## The Design Process
<p align="center">
  <img width="45%" height="742" alt="Screenshot 2026-12-17 090823" src="https://github.com/user-attachments/assets/6e365824-46f8-453c-b239-82b481188d7d" alt="Front of PCB/>

  <img width="45%" height="743" alt="Screenshot 2026-12-17 090833" src="https://github.com/user-attachments/assets/897db726-4385-4abc-af50-f2f6f5a83fe9" alt="Back of PCB" />
</p>


While designing the card, I drew inspiration from other projects shared in the Hack Club Advent Slack and online.

* **Sizing:** I chose slightly larger dimensions than a standard business card so there would be plenty of canvas space for the artwork.
* **Routing:** Wiring up the NFC chip, antenna coil, and LED was straightforward once the board outline was set.
* **Custom Art:** This was the most time-consuming part. I hand-drew the illustrations in Clip Studio Paint on a separate device, transferred them over, and converted them into SVGs for KiCad—working through scaling and grouping quirks along the way.

## Schematic
<img width="457" height="316" alt="Screenshot 2026-12-17 093237" src="https://github.com/user-attachments/assets/a5b39886-a088-48c7-b4cb-451e5fb6a0f5" />


## Bill of Materials (BOM) & Cost

| Item | Cost |
| :--- | :--- |
| **PCB Fabrication** | $3.30 |
| **Economic PCBA** | $14.94 |
| **Total** | **$18.24** |

## Acknowledgments

* Built using the **Hack Club Advent** Day 3 Guide.
