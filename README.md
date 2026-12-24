# Transistor_Radio_Spring_Summer_2026

A hand-soldered AM (medium wave) transistor radio. A coil wound on a ferrite rod serves as both the antenna and the inductor of the tuning circuit, a variable capacitor selects the frequency, and a variable resistor (potentiometer) sets the volume.

Project to plan physical layout and solder a transistor radio from a given schematic.

## Background

Near the end of the spring semester of 2026, I wanted to apply what I had learned in my Intro to Circuit Design class by soldering a working transistor radio onto a protoboard. I found a schematic and bill of materials (BOM) by InventorKR and spent the rest of the semester collecting the necessary components and implementing the schematic. The finished product did not produce any sound, so I dismantled the radio and started again during the summer of 2026.

My initial spring build was very disorganized, and I found many problems with my layout which I had assembled on the spot before I took it apart. For the second attempt, I planned the layout in a spreadsheet first, then resoldered the radio and adjusted the schematic where I found it to be faulty. The final result only produced static, but I went from having no knowledge about hands-on circuit design to learning the fundamentals about soldering, physical layout, and sourcing parts by the end of the project.

## How It Works

![AM/MW radio receiver schematic by InventorKR](Radio_Schematic.png)

| Stage | Main parts | Purpose |
|---|---|---|
| LC tuning | Ferrite rod coil, C1 | Selects one station's frequency |
| RF amplifier | Q1 (2N2222A), Q2 (BC547) | Amplifies the weak radio signal |
| Detector | D1 (1N4148), C5, R6 | Recovers the audio from the AM signal |
| Audio preamplifier | Q3 (BC547) | Boosts the recovered audio |
| Audio amplifier | U1 (LM386), potentiometer | Sets the volume and drives the speaker |

## Repository Contents

- `Radio_Schematic.png`: original schematic by InventorKR
- `Radio_BOM.csv`: bill of materials
- `Layout_Sheet.xlsx`: physical layout plan

## What I Learned

- Planning the physical layout before soldering
- Soldering components onto a protoboard
- Sourcing parts from a bill of materials

## Credits

Original schematic by InventorKR.
