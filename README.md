# 3.3 V Low-Noise LDO Board (TPS79333)

A small 3.3 V regulator board built around TI's TPS79333 low-noise LDO, with input and output power indicators. Designed in KiCad.

![3D render](docs/render-3d.png)

## Specs

| | |
|---|---|
| Input | ~3.5 V to 5.5 V |
| Output | 3.3 V fixed |
| Max current | 200 mA (minus ~8 mA for the two LEDs) |
| Board size | 29 × 9 mm, 2 layers |
| Connectors | 2.54 mm headers: J1 = VIN/GND, J2 = 3V3/GND |

## Design notes

- **C3 (0.01 µF on BP)** filters the LDO's internal voltage reference. This is what makes it a low-noise LDO. Leave it off and output noise goes up a lot. A bigger cap gives slightly less noise but a slower start-up.
- **C2 (2.2 µF on OUT)** is the datasheet's minimum for loop stability. Don't go below it.
- **C1 (0.1 µF on IN)** is local decoupling close to the input pin.
- **EN tied to IN**, so the regulator is always on.
- **Red LED on VIN, green LED on 3V3.** If red is on and green is off, the problem is the regulator, not your supply.
- **Dropout:** the output needs the input a little above 3.3 V. Don't expect regulation from a nearly flat 1S Li-ion cell.
- **Layout:** C2 and C3 sit right at the OUT and BP pins with short traces, and there's a ground pour on both layers stitched with vias.

## Schematic

![Schematic](docs/schematic.png)

## Layout (top copper)

![Layout](docs/layout-top.png)

## Files

- `hardware/` — KiCad 10 project (schematic, PCB, project file)
- `BOM.csv` — bill of materials
- `docs/` — render, schematic and layout images

To order boards, open the project in KiCad and export Gerbers (File → Fabrication Outputs → Gerbers).

## Licence

Hardware released under [CERN-OHL-P v2](LICENSE).

---

Designed by [Saheem Ahamed](https://www.linkedin.com/in/saheem-ahamed-77a66b1b0/) · [saheem424.github.io](https://saheem424.github.io)
