# Wiring Guide — DIY HOTAS Sidestick V1

## Overview

All wiring connects through berg strip connectors on a zero board in the base. The handle wires plug into female berg strips, allowing the STM32 to be removed and reused.

---

## Analog Axes (ADC)

| Wire Color | STM32 Pin | ADC Channel | Component | Notes |
|---|---|---|---|---|
| Red | PA0 | IN0 | 10k potentiometer (Gimbal X) | 3.3V supply from Blue Pill |
| Orange | PA1 | IN1 | 10k potentiometer (Gimbal Y) | 3.3V supply from Blue Pill |
| Yellow | PA6 | IN6 | PS2 joystick module X | Module powered separately |
| Green | PA7 | IN7 | PS2 joystick module Y | Module powered separately |

### Potentiometer Wiring

```
         +3.3V
           |
          [10k]
           |
    PA0 ---+--- GND
```

- Pin 1: 3.3V (from Blue Pill)
- Pin 2 (wiper): STM32 ADC pin
- Pin 3: GND

### PS2 Joystick Module

| Module Pin | STM32 Pin | Notes |
|---|---|---|
| VCC | 5V or 3.3V | Check module rating |
| GND | GND | Common ground |
| VRx | PA6 | Analog X output |
| VRy | PA7 | Analog Y output |
| SW | PB0 | Digital click (active-low) |

---

## Digital Buttons

| STM32 Pin | Button | Wiring | Notes |
|---|---|---|---|
| PB0 | PS2 click | To PS2 module SW pin | Active-low, internal pull-up |
| PB3 | Trigger | Switch to GND | Index finger, single stage |
| PB4 | Pinky button | Switch to GND | Side of grip |
| PB5 | Red thumb button | Switch to GND | Top of grip |
| PB6 | Hat up | Switch to GND | Cross pattern, M-seal housing |
| PB7 | Hat down | Switch to GND | Cross pattern, M-seal housing |
| PB8 | Hat left | Switch to GND | Cross pattern, M-seal housing |
| PB9 | Hat right | Switch to GND | Cross pattern, M-seal housing |
| PB11 | Up button | Switch to GND | Thumb platform |
| PB12 | Down button | Switch to GND | Thumb platform |

### Button Wiring Pattern

All buttons use the same pattern:

```
STM32 Pin ---[Button]--- GND
            (internal pull-up enabled)
```

- Button pressed = pin reads LOW
- Button released = pin reads HIGH

---

## USB Connection

| STM32 Pin | Type-C Breakout | Notes |
|---|---|---|
| PA11 | D- | Direct connection |
| PA12 | D+ | Direct connection |
| 5V | VBUS | From USB cable |
| GND | GND | Common ground |

**Note:** Onboard micro USB on Blue Pill clone is faulty. Type-C breakout module is wired directly to PA11/PA12.

---

## Debug (SWD)

| STM32 Pin | ST-Link V2 | Notes |
|---|---|---|
| PA13 | SWDIO | Data line |
| PA14 | SWCLK | Clock line |
| 3.3V | 3.3V | Power (optional, from USB) |
| GND | GND | Common ground |

---

## Power Distribution

| Source | Voltage | Used By |
|---|---|---|
| USB VBUS | 5V | Blue Pill input, PS2 module |
| Blue Pill 3.3V | 3.3V | Potentiometers, pull-ups |
| Blue Pill 5V | 5V | Regulated from USB |

---

## Berg Connector Pinout (Zero Board)

The zero board in the base provides berg strip connectors for handle wiring:

| Berg Pin | STM32 Pin | Function |
|---|---|---|
| 1 | PA0 | Gimbal X |
| 2 | PA1 | Gimbal Y |
| 3 | PA6 | PS2 X |
| 4 | PA7 | PS2 Y |
| 5 | PB0 | PS2 click |
| 6 | PB3 | Trigger |
| 7 | PB4 | Pinky |
| 8 | PB5 | Red thumb |
| 9 | PB6 | Hat up |
| 10 | PB7 | Hat down |
| 11 | PB8 | Hat left |
| 12 | PB9 | Hat right |
| 13 | PB11 | Up button |
| 14 | PB12 | Down button |
| 15 | 5V | Power |
| 16 | GND | Ground |

---

## Tips

- Use multimeter to verify potentiometer readings before soldering
- Test each button with continuity mode before final assembly
- Keep SWD wires short (< 10cm) for reliable programming
- Use heat shrink on all solder joints inside the wooden enclosure
