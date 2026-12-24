# Version 1 — hand-wired build (reference)

Firmware, pinouts and schematics of the original hub and gates, kept as they were
when the PCB build (`../KiCAD/`, `../esphome/`) replaced them. Use these files to
maintain or reflash boards that are still running this hardware. The control logic,
calibration and Wi-Fi notes in the [main README](../README.md) apply here too, except
for the manual open button, which this build does not have.

| Path | Role |
|---|---|
| `esphome/esp32-dust-hub.yaml` | Hub (ESP32-C6 devkit) |
| `esphome/dust-gate-common.yaml` | Shared gate package: all gate logic, C5 board/pin defaults |
| `esphome/esp32-dust-gate1.yaml` .. `gate4.yaml` | Per-gate names, line, servo trim (gate 2: C6 board and pins) |
| `media/` | Schematics |

ESPHome reads `secrets.yaml` from the config's own folder. Put this build's one in
`ver-1/esphome/` (git-ignored), with `dust_hub_mac` set to the hub these gates should
follow; the template is `../esphome/secrets.yaml-sample.txt`.

```bash
esphome run ver-1/esphome/esp32-dust-gate1.yaml
```

## Hub pinout (ESP32-C6 devkit)

| Pin | Function |
|---|---|
| GPIO0..GPIO3 | ACS712 line 1..4, via 10k/10k dividers |
| GPIO10 | Dust collector relay |
| GPIO11 | Latching external switch (to GND, `INPUT_PULLUP`, inverted) |
| GPIO18 | "Collector on" indicator LED |
| GPIO19 | Latching manual switch (to GND, `INPUT_PULLUP`, inverted) |

![Version 1 hub schematic](media/hub-schematic.svg)

## Gate pinout

| Function | XIAO ESP32-C5 (gates 1, 3, 4) | ESP32-C6 devkit (gate 2) |
|---|---|---|
| Servo PWM | GPIO10 | GPIO3 |
| "Opened" LED | GPIO9 | GPIO10 |
| "Closed" LED | GPIO8 | GPIO1 |

![Version 1 gate schematic](media/gate-schematic.svg)

## Per-gate settings

| Gate | `level_min` | `level_max` | `boot_close_delay` |
|---|---|---|---|
| 1 | `5.1%` | `10.6%` | `0s` |
| 2 | `5.4%` | `10.3%` | `1.5s` (shares a supply with gate 1) |
| 3 | `5.1%` | `10.0%` | `0s` |
| 4 | `5.4%` | `10.7%` | `1.5s` (shares a supply with gate 3) |
