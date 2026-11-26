# MRSE (`-- .-. ... .`) — Hardware Architecture & Pinout

## System Block Diagram

```mermaid
flowchart LR
    USBC["USB-C (5V / Data)"] --> U1["U1: ESP32-C6 SuperMini"]
    USBC --> TP["U2: TP4054 Charger (213mA) + D42 CHG LED"]
    TP <--> BATT["502030 LiPo (3.7V)"]
    BATT --> SW4["SW4: Power Slide Switch"]
    SW4 --> OR["D40: SS14 Power-ORing"]
    OR --> U1
    SW4 --> DIV["R15/R16 (100k/100k) -> GPIO6 BAT_ADC"]

    U1 -- "GPIO 1-5, 7, 17 (7x 100R)" --> TREE["39x 0603 Charlieplex Butterfly LEDs"]
    U1 -- "GPIO 16 (100R)" --> D41["D41: Center White Key LED"]
    U1 -- "GPIO 20/19 (I2C)" --> OLED["J1: 0.91in 128x32 OLED"]
    U1 -- "GPIO 0 (ADC Ladder)" --> KEYS["SW1-SW3: 3x Kailh Choc V1 Keys"]
    U1 -- "GPIO 18 / 14 (Push-Pull)" --> RV1["RV1: B103 Wheel -> BZ1 Piezo"]
    U1 -. "GPIO 15 / 9 (Optional)" .-> J3["J3: 4-Pin Expansion Pads (DNP)"]
```

---

## ESP32-C6 SuperMini Pinout (`Rev 5.0`)

Core functionality avoids all boot-strapping pins (`GPIO 8` unused; `GPIO 9` and `GPIO 15` are only broken out to the optional unpopulated `J3` expansion pads — keep `GPIO 9` HIGH/open at power-on boot).

| ESP32-C6 Pin | Net Name | Function | Notes |
| :--- | :--- | :--- | :--- |
| **`GPIO 0`** (`ADC1_CH0`) | `BTN_LADDER` | **3-Key ADC Ladder (`SW1–SW3`)** | Pull-up `R8 (100 Ω)` to `+3V3` — see exact voltage table below. |
| **`GPIO 1`** | `GPIO1_R4` → `BUS_R4` | **Charlieplex Bus `r4`** | Via `R4 (100 Ω)`. |
| **`GPIO 2`** | `GPIO2_R5` → `BUS_R5` | **Charlieplex Bus `r5`** | Via `R5 (100 Ω)`. |
| **`GPIO 3`** | `GPIO3_R6` → `BUS_R6` | **Charlieplex Bus `r6`** | Via `R6 (100 Ω)`. |
| **`GPIO 4`** | `GPIO4_R7` → `BUS_R7` | **Charlieplex Bus `r7`** | Via `R7 (100 Ω)`. |
| **`GPIO 5`** | `GPIO5_R1` → `BUS_R1` | **Charlieplex Bus `r1`** | Via `R1 (100 Ω)`. |
| **`GPIO 6`** (`ADC1_CH6`) | `BAT_ADC` | **LiPo Battery Voltage Sense** | `VBAT_SW ÷ 2` via `R15/R16 (100 kΩ)` + `C1 (100 nF)` (`21 µA` active, `0 µA` switched OFF). |
| **`GPIO 7`** | `GPIO7_R3` → `BUS_R3` | **Charlieplex Bus `r3`** | Via `R3 (100 Ω)`. |
| **`GPIO 14`** | `PIEZO_N` | **Piezo Push-Pull `-`** | Inverted `3.5 kHz` PWM → `RV1` Pin 3 + `BZ1` Pin 2 (`6.6 Vpp`, true mute at 0%). |
| **`GPIO 16`** (`TX`) | `GPIO16_LED` | **Center Butterfly Key LED (`D41`)** | Active-HIGH via `R14 (100 Ω)` → `D41` → `GND` (non-strapping; USB-C uses native USB-Serial-JTAG). |
| **`GPIO 17`** (`RX`) | `GPIO17_R2` → `BUS_R2` | **Charlieplex Bus `r2`** | Via `R2 (100 Ω)`. |
| **`GPIO 18`** | `PIEZO_P` | **Piezo Push-Pull `+`** | Complementary `3.5 kHz` PWM → `RV1` Pin 1 (`B103` wheel). |
| **`GPIO 19`** | `I2C_SCL` | **OLED `SCL`** | `100 kHz` I2C to `J1` (`0x3C`). |
| **`GPIO 20`** | `I2C_SDA` | **OLED `SDA`** | `100 kHz` I2C to `J1` (`0x3C`). |
| **`GPIO 15`** | `EXT_IO15` | **Expansion Pad 3 (`J3`)** | Optional `DNP`: TRS Tip (Straight Key / Dit Paddle), UART TX (LoRa / Wired Link), or Haptic/RGB mod. |
| **`GPIO 9`** | `EXT_IO9` | **Expansion Pad 4 (`J3`)** | Optional `DNP`: TRS Ring (Dah Paddle) or UART RX (keep HIGH/open at boot). |

---

## Single-Value `100 Ω` Button ADC Ladder (`GPIO 0`, 12-Bit ADC)

Using only `100 Ω` resistors (`R8` pull-up to `+3V3`; `SW2 = R9 || R10 = 50 Ω`; `SW1 = R11 = 100 Ω`; `SW3 = R12 + R13 = 200 Ω`), every key and the `SW1 + SW3` menu combo achieve wide, noise-immune ADC separation:

| Key State | Equivalent Pull-Down | Expected Voltage | 12-Bit ADC (`0–4095`) |
| :--- | :---: | :---: | :---: |
| **Idle (none pressed)** | Open (`∞`) | `3.30 V` | `~4095` |
| **`SW3` (RIGHT / DOWN)** | `200 Ω` (`R12 + R13`) | `2.20 V` | `~2730` |
| **`SW1` (LEFT / UP)** | `100 Ω` (`R11`) | `1.65 V` | `~2048` |
| **`SW1 + SW3` (COMBO)** | `66.7 Ω` (`100 || 200`) | `1.32 V` | `~1638` |
| **`SW2` (MAIN KEY / OK)** | `50 Ω` (`R9 || R10`) | `1.10 V` | `~1365` |

---

## Mechanical Envelope & Stackup

- **PCB Outline**: `66.0 × 60.0 × 1.6 mm` (2-layer FR4, 2-layer RF keepout under `U1`'s 2.4 GHz ceramic antenna).
- **Acrylic Sandwich**: `70.0 × 64.0 mm` (`2.0 mm` clear cast acrylic front & back, `60.4 × 54.4 mm` M2 corner bolt pattern).
- **Assembled Dimensions**: **`72.0 × 64.0 × 22.8 mm`** (including `1.8 mm` `B103` wheel protrusion, `2.4 mm` `FC-030` feet, `8.0 mm` rear standoffs, `4.5 mm` front spacers, and Choc keycap tops).
- **Compact 3.0 mm MDF Storage Box**: **`94.7 × 86.7 × 39.0 mm`** closed (`88.0 × 80.0 × 31.0 mm` inner tray, `0.35 mm`/side telescoping cup-lid clearance, `6.0 mm` lower base reveal, uniform `5 mm` black foam on all 6 sides).
