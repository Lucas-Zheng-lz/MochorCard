# Mochor Card

An NFC business card PCB built by following the Hack Club Advent Day 3 Guide. The Mochor Card wirelessly transmits information via NFC, features an onboard LED that lights up when scanned, and showcases custom hand-drawn artwork.


## Features

* **NFC Transmission:** Wirelessly shares links or contact details when tapped against a phone.
* **Scan Indicator LED:** Lights up automatically using harvested RF power whenever the card is scanned.
* **Custom Artwork:** Hand-drawn graphics converted to vector silkscreen/copper layers.

## The Design Process

While designing the card, I drew inspiration from other projects shared in the Hack Club Advent Slack and online.

* **Sizing:** I chose slightly larger dimensions than a standard business card so there would be plenty of canvas space for the artwork.
* **Routing:** Wiring up the NFC chip, antenna coil, and LED was straightforward once the board outline was set.
* **Custom Art:** This was the most time-consuming part. I hand-drew the illustrations in Clip Studio Paint on a separate device, transferred them over, and converted them into SVGs for KiCad—working through scaling and grouping quirks along the way.

## Schematic


## Bill of Materials (BOM) & Cost

| Item | Cost |
| :--- | :--- |
| **PCB Fabrication** | $3.30 |
| **Economic PCBA** | $14.94 |
| **Total** | **$18.24** |

## Acknowledgments

* Built using the **Hack Club Advent** Day 3 Guide.