# 🌡️ Quiet Plinth Heater for Heat Pumps: ESPHome + Home Assistant

Convert a noisy hydronic plinth heater made for gas or oil boilers into a **quiet, speed controlled heater for low temperature systems** such as heat pumps. An ESPHome controller runs the fans and the thermostat on its own, and Home Assistant gives you control, monitoring and automations.

## 🎯 Why

Stock hydronic plinth heaters are designed for boiler flow temperatures:

- **Noisy fan**: a mains AC fan with fixed speeds (High / Low)
- **Fixed water temperature switch**: the fan only starts when the water is hot (about 45 °C on this unit). A heat pump often runs below that, so the fan does not start, or it cycles on and off
- **No remote control** and no feedback

This project replaces all of that:

| Stock | Converted |
|-------|-----------|
| AC fan, fixed speeds | 3 x 80 mm 12 V DC PWM PC fans, speed 1 to 100 % |
| Fixed water temperature switch | Adjustable set temperature, 20 to 50 °C, with adjustable hysteresis, 0.5 to 10 °C (v1 config) |
| One sensor inside the unit | DS18B20 on the pipework (v1: one sensor. v2: feed and return, Delta T) |
| No feedback | Fan RPM, fan running state, status text |
| Local switch only | Home Assistant control and automations: mode, speed, set temperature, child lock. Still works with no Home Assistant |

The heater is a **heavily modified Thermix KPH 2400 Classic** hydronic plinth heater (rated 2350 W / 8020 BTU/h on High in the Thermix manual). The stock fan, shroud and control board are removed. A **3D printed shroud** holds the 3 fans behind the heat exchanger. Print files are in [`3d-print/`](3d-print/).

![Finished build: 3 x 80 mm fans on the printed shroud, controller wired](3d-print/photos/shroud-fans-fitted.jpg)

> [!WARNING]
> **The custom PCB (v2) is untested and still in design.** No board has been ordered, built or powered up yet. Do not order it expecting a working board.
>
> **For now, build the controller on a dev board.** The tested config is **v1: a Wemos D1 Mini on perfboard**, in daily use: [`legacy/kitchen-plinth-heater-d1mini.yaml`](legacy/kitchen-plinth-heater-d1mini.yaml).
>
> The v2 config ([`kitchen-plinth-heater.yaml`](kitchen-plinth-heater.yaml), ESP32-S3) is also untested, and it does not have the Mode select or hysteresis yet.

## ✨ Features (v1, tested)

- **Mode select** in Home Assistant:
  - **Switch**: the physical O / I / II switch decides (Off / Auto / Boost). Normal use
  - **Auto**: thermostat, switch ignored
  - **Boost**: 100 %, switch ignored. Goes back to Auto after a reboot
  - **Manual**: fixed Set Speed, switch ignored
  - **Disabled**: always off, nothing turns the fan on
- **Thermostat with hysteresis**: fan on at Set Temp, off at Set Temp minus Hysteresis. Stops short on/off cycles when the flow temperature sits near the set point, which is common with heat pumps
- **Child lock**: the physical switch is ignored. In Switch mode the heater runs as Auto
- **Status** text sensor (for example `Auto: heating (switch)`, `Off: child lock`) and a **Fan Running** sensor
- **Fan RPM** from the tach, reads 0 within 5 s if the fan stops
- 25 kHz PWM and a separate fan power switch, so the fans get no power when off
- No temperature reading in Auto: fan off, and a warning in the log
- All logic runs on the ESP, so it works with Home Assistant down. Mode, set points and child lock are kept after a power cut

### v1 wiring (Wemos D1 Mini)

| Pin | Use |
|-----|-----|
| D2 | Fan power switch (MOSFET) |
| D3 | Fan PWM, 25 kHz (direct, not inverted) |
| D4 | Switch position II (Boost), to GND. Must be HIGH at boot: do not power on with the switch at Boost |
| D5 | Switch position I (Auto), to GND |
| D6 | DS18B20 1-Wire |
| D7 | Fan tach (2 pulses per rev) |

> [!NOTE]
> **If I built it again, I would not use D4 for the Boost switch.** D4 is GPIO2, a boot strapping pin: the ESP8266 does not boot if GPIO2 is LOW at power on or reset. So if the switch is at Boost (II) during a power cut, the controller does not start again until you move the switch.
>
> Use **D1 (GPIO5)** instead. It has no boot function and is free in this config. Change `pin: D4` to `pin: D1` under `sw_boost` and move the wire. See the [ESPHome ESP8266 pin table](https://esphome.io/components/esp8266/) and the [Random Nerd Tutorials ESP8266 pinout](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/).

## v2 (custom PCB, untested)

- ESP32-S3-MINI-1, feed and return sensors, RPM for all 3 fans, fan fault alarm, one 12 V input, USB-C
- Design files in [`pcb/`](pcb/), details in [hardware.md](hardware.md)

## 🏠 Home Assistant

Home Assistant finds the controller through the ESPHome integration. Enter the API key from your `secrets.yaml` when you add it. The controller still works with no Home Assistant.

Entities from the v1 config (entity IDs as created with the default names):

| Entity | Type | Use |
|--------|------|-----|
| `select.kitchen_plinth_heater_plinth_heater_mode` | Select | Switch / Auto / Boost / Manual / Disabled |
| `number.kitchen_plinth_heater_plinth_heater_set_temp` | Number | Fan on at this temperature, 20 to 50 °C |
| `number.kitchen_plinth_heater_plinth_heater_hysteresis` | Number | Fan off at Set Temp minus this, 0.5 to 10 °C |
| `number.kitchen_plinth_heater_plinth_heater_set_speed` | Number | Fan speed in Auto and Manual, 1 to 100 % |
| `switch.kitchen_plinth_heater_plinth_heater_child_mode` | Switch | Child lock: ignore the physical switch |
| `sensor.kitchen_plinth_heater_plinth_heater_temperature` | Sensor | Pipe temperature (DS18B20) |
| `sensor.kitchen_plinth_heater_plinth_heater_fan_rpm` | Sensor | Fan speed from the tach |
| `sensor.kitchen_plinth_heater_plinth_heater_status` | Text sensor | For example `Auto: heating (switch)` |
| `binary_sensor.kitchen_plinth_heater_plinth_heater_fan_running` | Binary sensor | Fan on or off |
| `binary_sensor.kitchen_plinth_heater_plinth_heater_switch_auto` | Binary sensor | Physical switch at I |
| `binary_sensor.kitchen_plinth_heater_plinth_heater_switch_boost` | Binary sensor | Physical switch at II |

The fan itself is internal, so Home Assistant cannot go around the mode logic. Change the fan with Mode and Set Speed.

### Example automation: night fan boost

[`home-assistant/night-fan-boost.yaml`](home-assistant/night-fan-boost.yaml) runs the fans faster overnight (from 00:30), when the noise does not matter, and goes back to the day speed at 06:30. If you change the speed by hand overnight, it leaves your change alone in the morning. It needs two Number helpers: `input_number.plinth_heater_day_speed` and `input_number.plinth_heater_night_speed`.

## 📁 Repository structure

```
/
├── README.md
├── kitchen-plinth-heater.yaml   # ESPHome config, v2 PCB (ESP32-S3), UNTESTED
├── secrets.example.yaml         # copy to secrets.yaml
├── hardware.md                  # connectors, BOM, design notes, pre-order checks
├── pins.md                      # GPIO map
├── esphome-config.md            # YAML walkthrough
├── pcb/                         # KiCad project, BOM, CPL, generator scripts (UNTESTED)
├── 3d-print/                    # Fan shroud: Orca 3MF, STLs, photos, print settings
├── home-assistant/              # Example automations
└── legacy/
    └── kitchen-plinth-heater-d1mini.yaml   # v1 config (D1 Mini), TESTED, in daily use
```

## 🚀 Quick start

1. Print the shroud (see [`3d-print/`](3d-print/)) and fit 3 x 80 mm PWM fans
2. Build the v1 controller on a Wemos D1 Mini (wiring above). The custom PCB in [`pcb/`](pcb/) is untested
3. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in
4. Flash [`legacy/kitchen-plinth-heater-d1mini.yaml`](legacy/kitchen-plinth-heater-d1mini.yaml) over USB
5. Add the device in Home Assistant (ESPHome integration), then set Mode, Set Temp, Hysteresis and Set Speed. See [Home Assistant](#-home-assistant)

## 🔗 Credits

v1 hardware was based on [3ative's PWM Fan Controller](https://github.com/3ative/PWM-Fan-controller).

## References

- [Thermix KPH 2400C installation and user manual](https://manualshive.com/en/manual/thermix/kph-2400c/1104183)
- [Intel 4-Wire PWM Controlled Fans Specification rev 1.2](https://www.mikrocontroller.net/attachment/670442/4-Wire_PWM_Controlled_Fans.pdf)
- [ESP32-S3-MINI-1 datasheet](https://documentation.espressif.com/esp32-s3-mini-1_mini-1u_datasheet_en.pdf)
- [TPS62933 datasheet](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [Arctic P8 PWM PST CO spec sheet](https://www.arctic.de/media/ea/16/36/1697784959/Spec_Sheet_P8_PWM_PST_CO_EN.pdf)
- [DS18B20 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf)
- [ESPHome integration in Home Assistant](https://www.home-assistant.io/integrations/esphome/)
- [ESPHome dallas_temp](https://esphome.io/components/sensor/dallas_temp.html), [pulse_meter](https://esphome.io/components/sensor/pulse_meter.html), [template select](https://esphome.io/components/select/template.html), [pulse_counter](https://esphome.io/components/sensor/pulse_counter.html), [OTA](https://esphome.io/components/ota/esphome/)
