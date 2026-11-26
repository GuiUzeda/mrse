# MRSE (`-- .-. ... .`) — Complete Bill of Materials (BOM)

> **Exact Reference Modules Verified for Rev 5.0** *(manufacturer drawings & datasheets in [`hardware_kicad/datasheets/`](../hardware_kicad/datasheets/))*
> - **`U1` — TENSTAR ROBOT ESP32-C6 SuperMini** (`26 × 18 mm`, 20-pin castellated, direct `5V = VBUS` — [`U1_TENSTAR_ROBOT_ESP32-C6_SuperMini_Pinout_Schematic.png`](../hardware_kicad/datasheets/U1_TENSTAR_ROBOT_ESP32-C6_SuperMini_Pinout_Schematic.png))
> - **`J1` — TENSTAR ROBOT `0.91"` `128 × 32` I2C OLED (`SSD1306`)** (`38 × 12 mm`, **`SDA – SCL – 3V3 – GND`** top-to-bottom with screen UP and pins LEFT, `~4.0 mm` mounted height — [`J1_TENSTAR_ROBOT_OLED_091_128x32_Drawing.png`](../hardware_kicad/datasheets/J1_TENSTAR_ROBOT_OLED_091_128x32_Drawing.png))
> - **`RV1` — `B103` `10 kΩ` `16.0 × 2 mm` 3-Pin Thumbwheel Potentiometer** (`10.8 mm` body, `4.0 mm` pin pitch, 2× side metal tabs — [`RV1_B103_16x2mm_10.8mm_Wheel_Photo.png`](../hardware_kicad/datasheets/RV1_B103_16x2mm_10.8mm_Wheel_Photo.png))

---

## A. PCB & Electronic Components (Per Unit)

| Qty | RefDes | Component | Package / Exact Spec | Sourcing Notes |
| :---: | :--- | :--- | :--- | :--- |
| **1** | — | **MRSE Custom PCB** | `66.0 × 60.0 mm`, 2-layer, `1.6 mm` FR4 | **Matte Black** soldermask, **White** silkscreen, ENIG or Lead-Free HASL. Gerber ZIP: [`mrse_66x60_gerbers.zip`](../hardware_kicad/fab/mrse_66x60_gerbers.zip). |
| **1** | `U1` | **ESP32-C6 SuperMini** | Castellated SMD (`18 × 25.4 mm`, 20-pin) | Mounted flat on **Back (`B.Cu`)**; USB-C flush at left edge. |
| **1** | `J1` | **0.91" I2C OLED Display** | `128 × 32` `SSD1306`, `38 × 12 mm`, **`SDA-SCL-3V3-GND`** | Mounted flush on **Front (`F.Cu`)** with bare pins (remove black header spacer). |
| **20** | `D1, D4, D6, D8, D10, D12, D14, D16, D17, D19, D21, D23, D25, D27, D29, D34, D36–D39` | **Blue SMD LEDs** (Dit / `.`) | `0603` (`1608` Metric) | LCSC **`C2288`** (`KT-0603B`, `175 mcd`). |
| **20** | `D2, D3, D5, D7, D9, D11, D13, D15, D18, D20, D22, D24, D26, D28, D30–D33, D35` + `D42` | **Red SMD LEDs** (19× Dah / `-` + 1× Back `CHG`) | `0603` (`1608` Metric) | JLCPCB Basic **`C2286`** (`KT-0603R`, `300 mcd`). `D42` reuses the same `0603` Red LED. |
| **1** | `D41` | **Center Key Indicator LED** | `0603` (`1608` Metric) — **White** | JLCPCB Basic **`C2290`** (`KT-0603W`, `360 mcd`). |
| **14** | `R1–R14` | **`100 Ω` SMD Resistors** | `0805` (`2012` Metric), `1%`, `1/8 W` *(or `1/4 W`)* | JLCPCB Basic **`C17408`** (Charlieplex buses + ADC button ladder + `D41`). |
| **2** | `R15–R16` | **`100 kΩ` SMD Resistors** | `0805`, `1%`, `1/8 W` *(or `1/4 W`)* | JLCPCB Basic **`C17407`** (1:1 LiPo voltage divider → `GPIO 6`). |
| **1** | `R17` | **`4.7 kΩ` SMD Resistor** | `0805`, `1%`, `1/8 W` *(or `1/4 W`)* | JLCPCB Basic **`C17673`** (`U2` `PROG` → `~213 mA` charge current). |
| **1** | `R18` | **`1 kΩ` SMD Resistor** | `0805`, `1%`, `1/8 W` *(or `1/4 W`)* | JLCPCB Basic **`C17513`** (current limiter for back `CHG` LED `D42`). |
| **1** | `C1` | **`100 nF` SMD Ceramic Cap** | `0805`, `50 V`, `X7R` | JLCPCB Basic **`C49678`** (`BAT_ADC` decoupling). |
| **2** | `C2–C3` | **`1 µF` SMD Ceramic Caps** | `0805`, `16–50 V`, `X7R/X5R` | JLCPCB Basic **`C28323`** (`U2` input/output bypass). |
| **1** | `D40` | **Schottky Diode (`SS14`)** | `SMA` (`DO-214AC`) | JLCPCB Basic **`C2480`** (USB/battery power-ORing). |
| **1** | `U2` | **`TP4054` Linear LiPo Charger** | `SOT-23-5` (`0.95 mm` pitch) | LCSC **`C32574`** (`~213 mA`, auto-terminates at `4.20 V`). |
| **3** | `SW1–SW3` | **Kailh Choc v1 Switches** | `PG1350` (Red / White / Pink / Brown / Sunset) | Low-profile tactile/linear/clicky. |
| **3** | `SW1–SW3` | **Kailh Choc v1 Hot-Swap Sockets** | `CPG135001S30` | Soldered on Back (`B.Cu`). |
| **3** | — | **Kailh Choc v1 Keycaps** | `1u` low-profile (`18.0 mm` pitch) | Fits both `16.2 × 16.2 mm` flat-top caps and `17.5 × 16.5 mm` MBK caps. |
| **1** | `RV1` | **`B103` `10 kΩ` Thumbwheel Pot** | `16 × 2 mm` wheel, `4.0 mm` pin pitch + 2 anchor tabs | Mounted on Back, upper-right edge. |
| **1** | `BZ1` | **Passive Piezo Buzzer Disc** | `12–15 mm` **passive** brass piezo disc (`3–4 kHz`) | **Must be PASSIVE** (no built-in oscillator). Bonded to inside of back acrylic. |
| **1** | `J2` | **JST-PH `2.0 mm` 2-Pin SMD** | Right-angle SMD (`S2B-PH-SM4-TB`) | Standard Adafruit/SparkFun polarity (`+` on LEFT looking into plug). |
| **1** | `SW4` | **SPDT Side-Actuated Slide Switch** | **`MSK-12C02`** (`LCSC C431540`/`C431541`) or drop-in **`MSK-12C01`** (`2.0H` / `1.5H`) | Sits inside right-edge acrylic finger notch. |
| **1** | — | **3.7 V Protected LiPo (2-Wire)** | `502030` (`20 × 30 × 5 mm`, `250–350 mAh`), 2-wire `JST-PH` plug | Fits marked `30 × 20 mm` back bay. **Verify `+`/`-` polarity before plugging in!** |

---

## B. Clear Acrylic Sandwich Case, M2 Hardware & Feet

| Qty | Item | Exact Spec | Notes |
| :---: | :--- | :--- | :--- |
| **1** | **Front Acrylic Plate** | `70 × 64 mm`, **`2.0 mm` Clear Cast Acrylic** | Laser-cut & underside-engraved from [`hardware_case/`](../hardware_case/). |
| **1** | **Back Acrylic Plate *(2 versions)*** | `70 × 64 mm`, **`2.0 mm` Clear (or Smoked) Cast Acrylic** | Standard solid back OR `_fc030_feet` variant (+4× `Ø 3.0 mm` holes for `FC-030` feet). |
| **4** | **Rear M2 Standoffs** | **M2 × `8.0 mm`** Female–Female **Black** (Nylon/Anodized) *(or Brass)*, **`AF ≤ 4.0 mm`** | Keep `AF ≤ 4.0 mm` with **no washer at `H2`** so `RV1` spins freely. |
| **4** | **Front M2 Spacers** | **M2 × `4.5 mm` or `5.0 mm`** **Black** *(or Brass)* Spacers | Safe clearance over `~4.0 mm` flush-soldered OLED glass. |
| **8** | **M2 Flat-Top Wafer Screws** | **M2 × `4 mm` or `5 mm`** **Black** Ultra-Low Flat-Top Wafer / Pan-Head | **Flat underside only** — avoid 90° conical countersunk heads on acrylic. |
| **4** | **Snap-In Silicone Feet *(Recommended)*** | **`FC-030`** Silicone Feet (`Ø 7.8 × 2.4 mm`, `Ø 3.0 mm` hole, Translucent or Black) | Snaps cleanly into `_fc030_feet` back plate (lifts piezo off desk, zero desk sliding). |
| **Misc** | **Adhesives & Tape** | `1 mm` double-sided foam tape (LiPo) + `B-7000` glue (piezo outer rim only) + **Kapton tape** | Insulate under `U1` belly & clipped `J1` pins. Never use super glue near clear acrylic! |

---

## C. Compact 3.0 mm MDF Storage Box *(Optional)*

| Qty | Item | Exact Spec | Notes |
| :---: | :--- | :--- | :--- |
| **1 sheet** | **`3.0 mm` MDF** | `≥ 300 × 175 mm` (fits A4-size piece!) | Cuts all 10 panels from [`mrse_box_3mm_mdf_laser_sheet.dxf`](../hardware_box/mrse_box_3mm_mdf_laser_sheet.dxf) (`295.4 × 168.7 mm`). |
| **1 sheet** | **`5.0 mm` Black EVA / EPE Foam** | Uniform `5 mm` black packaging foam | Cut: `82 × 74 mm` bottom pad, 4× `22.5 mm` tall side strips (`2× 82 mm` + `2× 64 mm`), and `88 × 80 mm` lid ceiling pad. |
| **Misc** | **PVA Wood Glue** | Standard white wood glue | Thin bead on the single centered tenon tabs; wipe squeeze-out with a damp cloth. |
