# 🌡️ Kitchen Plinth Heater: ESPHome Controller

An ESPHome controller for a kitchen plinth heater. It pushes warm air through the plinth heat exchanger with three quiet PWM fans when the heat pump or UFH flow reaches a set temperature.

Works standalone. Home Assistant adds remote control and monitoring.

The heater is a **heavily modified Thermix KPH 2400 Classic** hydronic plinth heater (rated 2350 W / 8020 BTU/h on High in the Thermix manual). The stock fan, shroud and control board are removed. A **3D printed shroud** holds 3 x 80 mm PWM PC fans (Arctic P8). Print files are in [`3d-print/`](3d-print/).

![Shroud in the heater chassis](3d-print/photos/shroud-in-chassis-rear.jpg)

> [!WARNING]
> **The custom PCB (v2) is untested and still in design.** No board has been ordered, built or powered up yet. Do not order it expecting a working board.
>
> **For now, build the controller on an ESP32 board** (for example an ESP32-S3-DevKitC-1 on perfboard, the same way as v1). The YAML already targets `esp32-s3-devkitc-1`, so the same config runs on a DevKitC-1 with the GPIOs in [pins.md](pins.md). You need the same external parts as the PCB: open drain MOSFET for PWM, a fan power switch, tach and 1-Wire pull-ups. See [hardware.md](hardware.md).

**v1** (Wemos D1 Mini on perfboard) is kept in [`legacy/`](legacy/). It works, but it is ESP8266 and only reads one fan tach.

## ✨ Features

- 🌡️ **Feed and return sensors**: two DS18B20s. Pick which one drives the fans. Delta T reported
- 💨 **3 right-angle 4-pin fan headers**, PWM to the Intel 4-wire spec (25 kHz). All plugs go in from one edge
- 📊 **RPM for every fan** plus a **Fan Fault** alarm if any fan stalls
- 🔌 **One 12 V input**, on-board 3.3 V regulator, high side fan power switch
- 🔁 **USB-C** for flashing and logs
- Auto / Boost / Off physical switch, Child Mode, Manual Mode (same as v1)
- All logic runs on the ESP, so it survives HA outages. Settings restored after power cuts

## 📁 Repository structure

```
/
├── README.md
├── kitchen-plinth-heater.yaml   # ESPHome config, v2 PCB (ESP32-S3)
├── secrets.example.yaml         # copy to secrets.yaml
├── hardware.md                  # connectors, BOM, design notes, pre-order checks
├── pins.md                      # GPIO map
├── esphome-config.md            # YAML walkthrough
├── pcb/                         # KiCad project, BOM, CPL, generator scripts (UNTESTED)
├── 3d-print/                    # Fan shroud: Orca 3MF, STLs, photos, print settings
└── legacy/
    └── kitchen-plinth-heater-d1mini.yaml   # v1 config
```

## 🚀 Quick start

1. Print the shroud (see [`3d-print/`](3d-print/)) and fit 3 x 80 mm PWM fans
2. Build the controller on an ESP32-S3 dev board (recommended for now). The custom PCB in [`pcb/`](pcb/) is untested
3. Copy `secrets.example.yaml` to `secrets.yaml` and fill it in
4. Flash over USB, read the two sensor addresses from the log, put them in the YAML, reflash
5. Wire up per [hardware.md](hardware.md)

## 🔗 Credits

v1 hardware was based on [3ative's PWM Fan Controller](https://github.com/3ative/PWM-Fan-controller).

## References

- [Thermix KPH 2400C installation and user manual](https://manualshive.com/en/manual/thermix/kph-2400c/1104183)
- [Intel 4-Wire PWM Controlled Fans Specification rev 1.2](https://www.mikrocontroller.net/attachment/670442/4-Wire_PWM_Controlled_Fans.pdf)
- [ESP32-S3-MINI-1 datasheet](https://documentation.espressif.com/esp32-s3-mini-1_mini-1u_datasheet_en.pdf)
- [TPS62933 datasheet](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [Arctic P8 PWM PST CO spec sheet](https://www.arctic.de/media/ea/16/36/1697784959/Spec_Sheet_P8_PWM_PST_CO_EN.pdf)
- [DS18B20 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ds18b20.pdf)
- [ESPHome dallas_temp](https://esphome.io/components/sensor/dallas_temp.html), [pulse_counter](https://esphome.io/components/sensor/pulse_counter.html), [OTA](https://esphome.io/components/ota/esphome/)
