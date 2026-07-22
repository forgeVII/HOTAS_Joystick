# Firmware Notes — DIY HOTAS Sidestick V1

## Build Environment

- **IDE:** STM32CubeIDE
- **HAL Version:** STM32Cube FW_F1 V1.8.7
- **CubeMX Version:** 6.17.0
- **Toolchain:** GCC ARM
- **Target:** STM32F103C8Tx (Blue Pill)

---

## USB HID Configuration

### Device Descriptor

| Field | Value |
|---|---|
| VID | 0x0483 (STMicroelectronics) |
| PID | 0x5723 |
| USB Version | 2.0 |
| Max Packet Size | 64 bytes |
| Manufacturer | "STMicroelectronics" |
| Product | "STM32 Human interface" |

### HID Report Descriptor

Custom 380-byte descriptor in `usbd_hid.c`:

- **Report Size:** 10 bytes
- **Endpoints:** EP1 IN (interrupt, 10ms interval)
- **Axes:** 6 analog (Hat X/Y, X, Y, Z, Rx) — 16-bit each
- **Buttons:** 10 digital — 1-bit each + 6-bit padding

### HID Report Byte Layout

| Offset | Size | Field | Range | Notes |
|---|---|---|---|---|
| 0-1 | 2 bytes | Analog Hat X | 0-4095 | Center ~1500, unused |
| 2-3 | 2 bytes | X Axis | 0-4095 | Calibrated gimbal |
| 4-5 | 2 bytes | Y Axis | 0-4095 | Calibrated gimbal |
| 6-7 | 2 bytes | Z Axis | 0-4095 | Raw PS2 ministick |
| 8-9 | 2 bytes | Rx Axis | 0-4095 | Raw PS2 ministick |
| 10 | 1 byte | Buttons [0:7] | 0-255 | 8 buttons |
| 11 | 1 byte | Buttons [8:9] + padding | 0-63 | 2 buttons + 6 bits padding |

---

## ADC Configuration

- **Peripheral:** ADC1
- **Mode:** Single conversion, software-triggered
- **Resolution:** 12-bit (0-4095)
- **Clock:** 12 MHz (APB2 / 6)
- **Sampling Time:** 41.5 cycles (runtime override)
- **Method:** Manual channel switching (no DMA, no scan)

### Channel Read Order

1. Channel 0 (PA0) → x_raw
2. Channel 1 (PA1) → y_raw
3. Channel 6 (PA6) → ps2x_raw
4. Channel 7 (PA7) → ps2y_raw

---

## Calibration Algorithm

```c
// PA0 gimbal X
y_cal = (x_raw - y_min) * 4095 / (y_max - y_min)
y_cal = CLAMP(y_cal, 0, 4095)

// PA1 gimbal Y (inverted)
x_cal = 4095 - ((y_raw - x_min) * 4095 / (x_max - x_min))
x_cal = CLAMP(x_cal, 0, 4095)
```

### Current Calibration Values

| Axis | Min | Max | Inverted |
|---|---|---|---|
| PA0 (Gimbal X) | 1450 | 2995 | No |
| PA1 (Gimbal Y) | 770 | 1950 | Yes |

---

## Button Configuration

- **Type:** GPIO input with internal pull-up
- **Active Level:** Low (pressed = LOW)
- **Debouncing:** None (raw reads)
- **Read Method:** Direct GPIO read in main loop

---

## Main Loop Flow

```
1. Read ADC Channel 0 (PA0) → x_raw
2. Read ADC Channel 1 (PA1) → y_raw
3. Read ADC Channel 6 (PA6) → ps2x_raw
4. Read ADC Channel 7 (PA7) → ps2y_raw
5. Apply calibration to PA0 → y_cal
6. Apply calibration to PA1 → x_cal
7. Read 10 buttons → button_state
8. Pack 10-byte HID report
9. Send via USBD_HID_SendReport()
10. HAL_Delay(10) → 100 Hz update rate
```

---

## Clock Configuration

| Clock | Frequency | Source |
|---|---|---|
| HSE | 8 MHz | External crystal |
| SYSCLK | 72 MHz | HSE × 9 PLL |
| AHB / HCLK | 72 MHz | SYSCLK |
| APB1 | 36 MHz | AHB / 2 |
| APB2 | 72 MHz | AHB |
| ADC | 12 MHz | APB2 / 6 |
| USB | 48 MHz | PLL / 1.5 |

---

## Programming

### ST-Link V2 Connection

| ST-Link | STM32 Pin |
|---|---|
| SWDIO | PA13 |
| SWCLK | PA14 |
| 3.3V | 3.3V (optional) |
| GND | GND |

### Upload Method

1. Connect ST-Link V2 via SWD
2. No BOOT0 jumper changes needed
3. Build in STM32CubeIDE
4. Upload via Debug or Run

---

## Known Limitations

1. **No debouncing** — buttons may register spurious presses at 100 Hz
2. **Polling ADC** — blocking reads, CPU idle during conversion
3. **Generic USB name** — shows as "STM32 Human interface" not custom name
4. **PS2 axes uncalibrated** — raw ADC values, may need centering
5. **Axis naming confusion** — code comments vs actual axis mapping are swapped

---

## Future Improvements

- Add software debouncing (10-20ms timer)
- Switch to DMA-based ADC for non-blocking reads
- Customize USB product string
- Add PS2 stick calibration
- Implement axis curve response (non-linear mapping)
