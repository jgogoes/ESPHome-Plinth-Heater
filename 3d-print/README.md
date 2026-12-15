# 🖨️ 3D printed fan shroud

This shroud replaces the stock fan and sheet metal shroud in a **Thermix KPH 2400 Classic** hydronic plinth heater. It holds **3 x 80 mm PWM PC fans** behind the heat exchanger, so the heater is much quieter.

![Shroud in the heater chassis](photos/shroud-in-chassis-rear.jpg)

## Base heater

- Thermix KPH 2400 Classic (KPH-2400C), hydronic (wet, on the central heating circuit)
- Rated output in the Thermix manual: 2350 W (8020 BTU/h) on High, at the highest flow temperature in their table. Output is lower at heat pump flow temperatures. See the output table in the [Thermix KPH 2400C manual](https://manualshive.com/en/manual/thermix/kph-2400c/1104183?page=4)
- This unit is **heavily modified**: stock fan, stock shroud and stock control board removed. The heat exchanger, pipework and steel chassis are kept

## Files

| File | What it is |
|------|------------|
| `3x80-mm-fan-shroud-halves.3mf` | Orca Slicer project, both halves on one plate, with the print settings used |
| `shroud-half-small.stl` | Small half, 122.6 x 188 x 89.6 mm |
| `shroud-half-large.stl` | Large half (holds the fans), 216.6 x 188 x 89.6 mm |

The two halves join without screws: dovetails in the roof and sliding T-keys in the double divider. Glue is optional.

## Fit

- Heat exchanger: 306 W x 88 H x 77 D mm, at the front. The shroud roof clamps it down. Inner size of the shroud is 306 x 88 mm
- Shroud depth: 188 mm (same as the original sheet metal shroud)
- 3 equal air channels with 2 full-height dividers, so each fan pulls through its own third of the exchanger
- Fans mount on the outside of the back panel. Fan hole 77 mm, screw hole pattern 71.5 mm, holes 4.3 mm (from the ARCTIC 80 mm drawing)
- Base tabs use the original screw holes in the chassis. Drill the holes out if your screws do not fit

**Measure your own heater before you print.** These sizes are from one unit. Other KPH models have different widths.

## Fans

- Built with **Arctic P8 PWM PST CO** (80 mm, 4-pin PWM). [Spec sheet](https://www.arctic.de/media/ea/16/36/1697784959/Spec_Sheet_P8_PWM_PST_CO_EN.pdf)
- Any 80 mm 4-pin PWM fan with the standard 71.5 mm hole pattern will fit. Noctua 80 mm PWM fans are a good, quieter option if you are buying new
- Fans are controlled by the ESPHome controller in this repo (see the main [README](../README.md))

## Print settings (as saved in the 3MF)

| Setting | Value |
|---------|-------|
| Printer | Elegoo Centauri Carbon, 0.4 mm nozzle. The shroud is split in two to fit a 250 x 250 mm bed |
| Slicer | Orca Slicer 2.4.2 |
| Material | PETG (Elegoo Rapid PETG) |
| Nozzle / bed | 255 °C / 70 °C |
| Layer height | 0.2 mm (0.28 mm also works and is faster) |
| Walls | 3 loops, Arachne |
| Top / bottom shells | 5 / 5 |
| Infill | 15 % |
| Supports | None |
| Orientation | Upside down, roof on the bed |

- Use PETG or better. The heat exchanger gets warm, and PLA can soften and sag over time
- The first PLA test print had a wobbly front leg and a bowed roof. The front legs are now 2.4 mm thick
- Use low part cooling for PETG

## Photos

| | |
|---|---|
| ![Front, heat exchanger in the shroud](photos/shroud-front-heat-exchanger.jpg) | ![Side, pipework end](photos/shroud-side-pipework.jpg) |
| ![3 fans fitted, controller wired](photos/shroud-fans-fitted.jpg) | |

## Known open point

- The rear side walls start behind the exchanger pipe area. Some air may bypass the exchanger through that gap. If your pipework allows it, close the gap with tape or foam
