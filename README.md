# MRSE (`-- .-. ... .`) — Open-Source Pocket Morse Code Trainer

**MRSE** (`-- .-. ... .`) is an open-source, pocket-sized Morse code trainer designed around a **Matte Black `66 × 60 mm` 2-layer PCB (`Rev 5.0`)**, a **39+1 LED Butterfly Morse Tree**, **3× Kailh Choc V1 Low-Profile Hot-Swap keys (`18.0 mm` pitch)**, a **0.91" OLED display**, an **onboard single-USB-C `TP4054` LiPo charger**, a **Victor Mono SemiBold laser-engraved clear acrylic + Stealth Black M2 sandwich case**, and a **compact 3.0 mm MDF telescoping storage box**.

> **Status**: Hardware, acrylic sandwich case, and 3.0 mm MDF storage box are **Rev 5.0 finalized & verified** (`0` ERC / `0` DRC / `12/12` fab checks PASS). Firmware is kept separate for now and will be published in a future release.

<p align="center">
  <img src="docs/renders/mrse_turntable_explode.gif" alt="MRSE 360° Rotating & 15-Tier Exploding 3D CAD Animation" width="72%" />
</p>

<p align="center">
  <img src="docs/renders/mrse_wide_front_iso.png" alt="MRSE Wide Front 3D CAD Render" width="49%" />
  <img src="docs/renders/mrse_exploded_iso.png" alt="MRSE 15-Tier Exploded 3D CAD Assembly (Right)" width="49%" />
</p>

| Orthogonal Front View (1:1 Plan) | Orthogonal Back View (1:1 Plan) |
| :---: | :---: |
| ![MRSE Orthogonal Front](docs/renders/mrse_ortho_front.png) | ![MRSE Orthogonal Back](docs/renders/mrse_ortho_back.png) |

| Wide Front Isometric (Flat-Top Transparent Keycaps) | Wide Back Isometric (Clear Acrylic + Black Standoffs & `FC-030` Feet) |
| :---: | :---: |
| ![MRSE Wide Front Iso](docs/renders/mrse_wide_front_iso.png) | ![MRSE Wide Back Iso](docs/renders/mrse_wide_back_iso.png) |

| Exploded Assembly (Left Angle — USB-C & Clear Keycaps) | Exploded Assembly (Underside — LiPo, Piezo & ESP32-C6) |
| :---: | :---: |
| ![MRSE Exploded Left View](docs/renders/mrse_exploded_left.png) | ![MRSE Exploded Back View](docs/renders/mrse_exploded_back.png) |

| Close-Up Front Hero | Side Controls Profile (`B103` Wheel + `SW4`) |
| :---: | :---: |
| ![MRSE Front Hero](docs/renders/mrse_hero_front.png) | ![MRSE Side Profile 3D CAD Render](docs/renders/mrse_side_controls.png) |

| Back PCB Internals (`ESP32-C6`, `TP4054`, `502030` LiPo, Kailh Choc Sockets) | Left Edge (`USB-C` Relief & Transparent Key Deck) |
| :---: | :---: |
| ![MRSE Back PCB Internals](docs/renders/mrse_pcb_internals_back.png) | ![MRSE Left USB-C Angle](docs/renders/mrse_usb_left_angle.png) |

> **Inspect interactively in 3D for free:** Open [`docs/3d_cad/mrse_3d_assembly.kicad_pcb`](docs/3d_cad/mrse_3d_assembly.kicad_pcb) in KiCad PCB Editor and press **`Alt+3`** (or open [`docs/3d_cad/mrse_full.wrl`](docs/3d_cad/mrse_full.wrl) in FreeCAD / Blender / [3dviewer.net](https://3dviewer.net)).

---

## Key Features

- **Visual Butterfly Morse Tree (40× `0603` SMD LEDs + Backlit Victor Mono Acrylic)**:
  - **39 Charlieplexed tree LEDs** driven by only 7 GPIOs (`20× Blue` for Dit/`.` endings, `19× Red` for Dah/`-` endings) + **1 Center Key Indicator LED (`D41`)** right in the heart of the butterfly, aligned 100% mirror-symmetrically by depth level across both wings.
  - **Stealth Matte-Black PCB**: tiny `0.55 mm` assembly letters sit directly *underneath* each `0603` LED (completely hidden once soldered), eliminating double-vision parallax so only the frosted **Victor Mono SemiBold** letters, classic inline `—` / `•` branch symbols, and floating `-- .-. ... .` shadow on the underside of the clear acrylic glow cleanly above the LEDs!
- **Validated Official KiCad Footprints + Component Datasheets**:
  - Uses official **KiCad standard library footprints** (`R_0805_2012Metric`, `C_0805_2012Metric`, `LED_0603_1608Metric`, `SOT-23-5`, `D_SMA`, `JST_PH_S2B-PH-SM4-TB_1x02-1MP_P2.00mm_Horizontal`, `SW_SPDT_Shouhan_MSK12C02`, `MountingHole_2.2mm_M2`) and battle-tested **`Kailh_socket_PG1350`** hot-swap sockets, with all manufacturer technical drawings included in [`hardware_kicad/datasheets/`](hardware_kicad/datasheets/).
- **Optional Multi-Purpose 4-Pin Expansion Pads (`J3`: `3V3 / GND / IO15 / IO9`)**:
  - 100% optional (`DNP` by default, zero PCB cost) SMD pads in the open top-left back pocket so builders can easily add a **`3.5 mm` TRS jack** (external straight key, iambic paddle, or wired 2-player Morse link), a **long-range `915/868/433 MHz` UART LoRa module** (`RYLR998` / `E220`), or a **haptic motor** without redesigning the board.
- **Simple `0805` Back-Side Passives BOM**: `14× 100 Ω` (`R1–R14`) for all LEDs and the 3-key ADC button ladder, `2× 100 kΩ` (`R15–R16`) + `100 nF` (`C1`) for the battery voltage monitor, plus `4.7 kΩ` (`R17`), `1 kΩ` (`R18`), `2× 1 µF` (`C2–C3`), and `D42` (reuses the same `0603` Red LED!) for the onboard charger!
- **ESP32-C6 SuperMini (Back-Side SMD Castellated Mount + Built-In 2.4 GHz Antenna)**: Zero header pins poking through the front artwork, single USB-C flush on the left edge, and a dedicated **2-layer (`F.Cu` + `B.Cu`) RF keepout zone** beneath the SuperMini's onboard ceramic antenna for strong Wi-Fi 6 / BLE 5 / ESP-NOW range.
- **Loud Hardware Push-Pull Piezo + Thumbwheel Volume**: Complementary `6.6 Vpp` `3.5 kHz` piezo tone with a side-protruding **B103 `16 × 2 mm` thumbwheel potentiometer** wired for smooth **0% mute to 100% max** volume, bonded directly onto the solid back acrylic plate as a resonant diaphragm.
- **Portable LiPo Battery Power + Built-In Single-USB-C `TP4054` Charger + Live OLED `%` Readout**: Dedicated `30 × 20 mm` flat LiPo bay marked on the back silkscreen, `JST-PH 2.0 mm` connector (**standard Adafruit / SparkFun polarity**: `+` on LEFT looking into plug), right-edge `MSK12C02` power slide switch, `SS14` Schottky power-ORing diode (`D40`), `100 kΩ / 100 kΩ` + `100 nF` divider (`21 µA` active, `0 µA` when switched OFF) feeding `GPIO 6` (`ADC1_CH6`), and an **onboard `TP4054` (`U2`) LiPo charger (`~213 mA` via `R17 = 4.7 kΩ`)** that draws `5 V` directly from `U1`'s **existing single USB-C port** — with a back-side red `CHG` LED (`D42`) visible through the clear back acrylic that turns off automatically at `4.20 V`!
- **Clear Acrylic + Stealth Black M2 Sandwich Case (`70 × 64 mm`) + Compact 3.0 mm MDF Storage Box**: Ready-to-cut **SVG & AutoCAD R12 DXF** templates aligned 1:1 with the PCB's **`60.4 × 54.4 mm` M2 corner bolt pattern**, open-bottom rounded key bay (no fragile bottom strip!), side notches for `SW4`, `RV1`, and `USB-C`, spotless clear window over the OLED glass, **solid frosted diamonds (`◆`)** on pass-through/root nodes (zero `•`/`O`/`0` ambiguity), optional **`FC-030`** snap-in silicone feet holes, plus a compact telescoping **3.0 mm MDF Storage Box** lined with uniform `5 mm` black foam.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`docs/renders/`](docs/renders/) | High-resolution raytraced 3D CAD renders (12 MRSE stills, 120-frame 15-tier exploding MP4/GIF, and 3 compact MDF Storage Box views). |
| [`docs/3d_cad/`](docs/3d_cad/) | Interactive 3D CAD assembly ([`mrse_3d_assembly.kicad_pcb`](docs/3d_cad/mrse_3d_assembly.kicad_pcb) + [`mrse_full.wrl`](docs/3d_cad/mrse_full.wrl)) ready to spin for free in KiCad (`Alt+3`), FreeCAD, Blender, or 3dviewer.net. |
| [`hardware_kicad/`](hardware_kicad/) | 100% self-contained **KiCad 10** project (`morse_trainer_c6.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, local `morse_trainer.kicad_sym`, validated `morse_trainer.pretty/`, and Kailh Choc V1 `3dmodels/`). |
| [`hardware_kicad/datasheets/`](hardware_kicad/datasheets/) | Official manufacturer PDF datasheets & mechanical drawings for every component on the PCB. |
| [`hardware_kicad/fab/`](hardware_kicad/fab/) | Ready-to-upload JLCPCB Gerber ZIP (`mrse_66x60_gerbers.zip`) and SMT Assembly BOM/CPL CSVs. |
| [`hardware_case/`](hardware_case/) | Ready-to-lasercut **SVG & DXF** files for the clear acrylic sandwich plates (`mrse_case_combined_laser_sheet.svg` / `.dxf`, `_fc030_feet` variant, and individual front/back files) plus the 1:1 A4 printable mockup PDF. |
| [`hardware_box/`](hardware_box/) | Ready-to-lasercut **SVG & DXF** files for the compact 3.0 mm MDF telescoping storage box (`mrse_box_3mm_mdf_laser_sheet.svg` / `.dxf`, `295.4 × 168.7 mm`). |

---

## Complete Bill of Materials (BOM)

> **Exact Reference Modules This PCB (`Rev 5.0`) Was Designed & Verified For** *(full drawings & schematics archived in [`hardware_kicad/datasheets/`](hardware_kicad/datasheets/))*:
> - **`U1` — TENSTAR ROBOT ESP32-C6 SuperMini** (`26 × 18 mm`, 20-pin castellated, `H1: TX, RX, GP0–GP7`, `H2: 5V [direct VBUS], GND, 3V3, GP20, GP19, GP18, GP15, GP14, GP9, GP8` — see [`U1_TENSTAR_ROBOT_ESP32-C6_SuperMini_Pinout_Schematic.png`](hardware_kicad/datasheets/U1_TENSTAR_ROBOT_ESP32-C6_SuperMini_Pinout_Schematic.png)).
> - **`J1` — TENSTAR ROBOT `0.91"` `128 × 32` I2C OLED (`SSD1306`)** (`38 × 12 mm` breakout, **`SDA – SCL – 3V3 – GND`** top-to-bottom holding screen UP with pins on the LEFT, `~4.0 mm` total height → use `4.5–5.0 mm` front spacers; see [`J1_TENSTAR_ROBOT_OLED_091_128x32_Drawing.png`](hardware_kicad/datasheets/J1_TENSTAR_ROBOT_OLED_091_128x32_Drawing.png)).
> - **`RV1` — `B103` `10 kΩ` `16.0 × 2 mm` 3-Pin Thumbwheel Potentiometer** (`10.8 mm` body, `4.0 mm` pin pitch, 2× metal side anchor tabs — see [`RV1_B103_16x2mm_10.8mm_Wheel_Photo.png`](hardware_kicad/datasheets/RV1_B103_16x2mm_10.8mm_Wheel_Photo.png)).

Everything needed to build one complete **MRSE** unit from scratch:

### A. PCB & Electronic Components

| Qty | RefDes | Component | Package / Exact Spec | Sourcing Keywords & Notes |
| :---: | :--- | :--- | :--- | :--- |
| **1** | — | **MRSE Custom PCB** | `66.0 × 60.0 mm`, 2-layer, `1.6 mm` FR4 | Order in **Matte Black** soldermask, **White** silkscreen, **ENIG (Gold)** or Lead-Free HASL. Ready-to-upload ZIP: [`hardware_kicad/fab/mrse_66x60_gerbers.zip`](hardware_kicad/fab/mrse_66x60_gerbers.zip). |
| **1** | `U1` | **ESP32-C6 SuperMini** | Castellated SMD module (`18 × 25.4 mm`, 20-pin) | Solder flat on **Back (`B.Cu`)** via castellated pads; USB-C flush at left edge. |
| **1** | `J1` | **0.91" I2C OLED Display** | `128 × 32` `SSD1306`, `38 × 12 mm`, 4-pin **`SDA-SCL-3V3-GND`** (top-to-bottom, pins on left) | Solder **flush** on **Front (`F.Cu`)** using bare header pins (remove the black plastic spacer & trim pin tips flat on top of the OLED PCB) so the front acrylic rests dead-flush on the glass with zero glare! **Verify pin order matches `SDA / SCL / 3V3 / GND` silkscreen (screen UP, pins LEFT)!** |
| **20** | `D1, D4, D6, D8, D10, D12, D14, D16, D17, D19, D21, D23, D25, D27, D29, D34, D36–D39` | **Blue SMD LEDs** (Dit / `.` nodes) | `0603` (`1608` Metric) | LCSC **`C2288`** (Hubei KENTO `KT-0603B`, `175 mcd`, exact family match for Red `C2286` & White `C2290` — note JLCPCB currently classifies `0603` Blue LEDs as Extended `+$3` setup fee). |
| **20** | `D2, D3, D5, D7, D9, D11, D13, D15, D18, D20, D22, D24, D26, D28, D30–D33, D35` + **`D42`** | **Red SMD LEDs** (19× Dah / `-` nodes + 1× Back `CHG` LED) | `0603` (`1608` Metric) | JLCPCB Basic Part **`C2286`** (Hubei KENTO `KT-0603R`, `300 mcd`). `D42` on Back below `SW4` reuses the exact same `0603` Red LED (ON while charging, OFF when full)! |
| **1** | `D41` | **Center Key Indicator LED** | `0603` (`1608` Metric) — **White** | JLCPCB Basic Part **`C2290`** (Hubei KENTO `KT-0603W`, `360 mcd`). |
| **14** | `R1–R14` | **`100 Ω` SMD Resistors** | `0805` (`2012` Metric), `1%`, `1/8 W` | JLCPCB Basic Part **`C17408`** (`R1–R7` = Charlieplex buses; `R8–R13` = ADC button ladder; `R14` = `D41` center LED). |
| **2** | `R15–R16` | **`100 kΩ` SMD Resistors** | `0805` (`2012` Metric), `1%`, `1/8 W` | JLCPCB Basic Part **`C17407`** (1:1 LiPo voltage divider `VBAT_SW → GPIO 6` `BAT_ADC`, only `21 µA` draw, `0 µA` when switched OFF). |
| **1** | `C1` | **`100 nF` SMD Ceramic Capacitor** | `0805` (`2012` Metric), `50 V`, `X7R` | JLCPCB Basic Part **`C49678`** (`BAT_ADC` SAR-ADC decoupling filter capacitor). |
| **1** | `D40` | **Schottky Diode** (`SS14`) | `SMA` (`DO-214AC`) | JLCPCB Basic Part **`C2480`** (blocks USB `5 V` from back-feeding `VBAT_SW` and automatically shuts down `U2` on battery power). |
| **1** | `U2` | **`TP4054` Linear LiPo Charger IC** | `SOT-23-5` (`0.95 mm` pitch) | LCSC **`C32574`** (taps `5 V` from `U1`'s single USB-C port to charge the LiPo at `~213 mA` to `4.20 V`, auto-terminating at C/10). |
| **2** | `C2–C3` | **`1 µF` SMD Ceramic Capacitors** | `0805` (`2012` Metric), `16–50 V`, `X7R/X5R` | JLCPCB Basic Part **`C28323`** (`C2` = `VIN_5V` input bypass, `C3` = `VBAT_RAW` output stability cap for `U2`). |
| **1** | `R17` | **`4.7 kΩ` SMD Resistor** | `0805` (`2012` Metric), `1%`, `1/8 W` | JLCPCB Basic Part **`C17673`** (`U2` `PROG` charge-current resistor → `~213 mA`, safe for `250–600 mAh` LiPo cells). |
| **1** | `R18` | **`1 kΩ` SMD Resistor** | `0805` (`2012` Metric), `1%`, `1/8 W` | JLCPCB Basic Part **`C17513`** (current-limiting resistor for back charging indicator LED `D42`, `~3.1 mA`). |
| **3** | `SW1–SW3` | **Kailh Choc v1 Low-Profile Switches** | `PG1350` (Red / White / Pink / Brown / Sunset) | Snaps into Front (`F.Cu`) with legs poking through to back sockets. |
| **3** | `SW1–SW3` | **Kailh Choc v1 Hot-Swap Sockets** | `CPG135001S30` | Soldered on **Back (`B.Cu`)**. |
| **3** | — | **Kailh Choc v1 Keycaps** | `1u` low-profile (`18.0 mm` pitch) | Fits BOTH standard **`17.5 × 16.5 mm` MBK** Choc keycaps AND **`16.5 × 16.5 mm` CFX** / custom caps! |
| **1** | `RV1` | **B103 `10 kΩ` Thumbwheel Potentiometer** | `16 × 2 mm` wheel, `3` pins @ `4.0 mm` pitch (`8.0 mm` span) + `2` mounting tabs (`10.4 mm` span, `10.3 mm` C-to-C) | Standard `B103 16x2mm 3-pin dial wheel potentiometer` (mounted on Back, protruding out upper-right edge). |
| **1** | `BZ1` | **Passive Piezo Buzzer Element** | `12–20 mm` bare piezo disc (or 2-wire passive transducer), `3–4 kHz` resonant | **Must be PASSIVE** (no internal oscillator). Mount brass-side-down on the inside of the back acrylic grille and solder 2 short wires to `BZ1` pads. |
| **1** | `J2` | **JST-PH `2.0 mm` 2-Pin SMD Connector** | Right-angle SMD (`S2B-PH-SM4-TB`) | Official KiCad footprint; **standard Adafruit / SparkFun LiPo polarity** (`+` on LEFT looking into plug). |
| **1** | `SW4` | **SPDT Side-Actuated SMD Slide Switch** | **Shouhan `MSK-12C02`** (`LCSC C431540` / `C431541`) or drop-in **`MSK-12C01`** (`2.0H` recommended, `1.5H` also fits) | Official KiCad `SW_SPDT_Shouhan_MSK12C02` footprint (3 signal pins + 4 corner shield pads + 2× `Ø0.85 mm` boss holes); actuator sits inside the right-edge acrylic finger notch. |
| **1** | — | **3.7 V Protected LiPo Battery (2-Wire)** | `402030` / `502030` / `602030` (`20 × 30 mm`, `250–350 mAh`), **2-wire** (`+` red / `-` black) `JST-PH 2.0 mm` plug (Adafruit polarity) | Fits flat inside the marked `30 × 20 mm` back bay and **recharges directly via `U1`'s single USB-C port** at `~213 mA`! **Always verify `+` / `-` polarity before plugging in.** |

### B. Clear Acrylic Sandwich Case, M2 Hardware & Rubber Feet

| Qty | Item | Exact Spec | Notes |
| :---: | :--- | :--- | :--- |
| **1** | **Front Acrylic Plate** | `70 × 64 mm`, **`2.0 mm` Clear Cast Acrylic** | Laser-cut & underside-engraved from [`mrse_case_front_underside_engrave.svg`](hardware_case/mrse_case_front_underside_engrave.svg) (or `.dxf`). |
| **1** | **Back Acrylic Plate *(2 Versions Included!)*** | `70 × 64 mm`, **`2.0 mm` Clear (or Smoked) Cast Acrylic** | **Standard solid back:** [`mrse_case_back_inner_engrave.svg`](hardware_case/mrse_case_back_inner_engrave.svg) (or combined sheet [`mrse_case_combined_laser_sheet.svg`](hardware_case/mrse_case_combined_laser_sheet.svg)).<br>**Snap-in `FC-030` rubber-feet version (+4× `Ø 3.0 mm` holes):** [`mrse_case_back_fc030_feet_inner_engrave.svg`](hardware_case/mrse_case_back_fc030_feet_inner_engrave.svg) (or combined sheet [`mrse_case_combined_laser_sheet_fc030_feet.svg`](hardware_case/mrse_case_combined_laser_sheet_fc030_feet.svg)). |
| **4** | **M2 Standoffs (Back Cavity)** | **M2 × `8.0 mm`** Female–Female **Black** (Nylon or Black-Oxide/Anodized) *(or Brass)*, **`AF ≤ 4.0 mm` hex** (or `Ø 3.5–4.0 mm` round) | Creates the rear cavity for the `502030` LiPo, ESP32-C6, piezo, and hot-swap sockets. **Keep `AF ≤ 4.0 mm` with no washer at `H2`** so the `16 mm` `B103` wheel spins freely! |
| **4** | **M2 Spacers (Front Gap)** | **M2 × `4.5 mm` or `5.0 mm`** **Black** (Nylon/Anodized) *(or Brass)* Spacers | Holds the clear front acrylic cleanly above the `~4.0 mm` flush-soldered `0.91"` OLED glass (`~0.5–1.0 mm` safety clearance so tightening never cracks the glass!). |
| **8** | **M2 Flat-Top Low-Profile Screws** | **M2 × `4 mm` or `5 mm`** **Black** Flat-Top **Wafer / Ultra-Low Pan-Head** Screws *(flat underside — avoid 90° conical countersunk heads on acrylic so they don't wedge/crack the holes!)* | Fits the exact **`60.4 × 54.4 mm`** corner bolt pattern (`Ø 2.2 mm` holes). Brass slotted pan-head screws also fit if you prefer brass hardware. |
| **4** | **Snap-In Silicone Rubber Feet *(Recommended!)*** | **`FC-030`** Silicone Snap-In Feet (**Translucent** or **Black**, `Ø 7.8 × 2.4 mm` dome, `Ø 3.0 mm` hole, `1.6 mm` groove) | Snaps cleanly into the 4× `Ø 3.0 mm` holes on the `_fc030_feet` back plate (zero glue, clears low-profile screw heads, stops desk sliding while keying, and lifts the solid back-acrylic piezo speaker off the table!). *(Or stick 4× `6–8 × 2 mm` clear adhesive silicone bumpons onto the solid back plate.)* |
| **2 pcs** | **Double-Sided Tape / B-7000 Glue** | `1 mm` foam tape (LiPo) + `B-7000` clear adhesive (piezo outer rim only!) + **Kapton tape** (insulation under `U1` belly & clipped `J1` pins) | Holds the `502030` LiPo flat inside the back bay; bond the piezo brass-side-down onto the inside of the solid back acrylic dead-centered at `(33, 45.5)` (cleanly below `M R S E` and above `BY UZD`) using **only 3–4 tiny dots on the outer rim** (never super glue near clear acrylic!). |

### C. Recommended Tools & Soldering Guide (Solder Wire vs. Solder Paste)

| Method / Consumable | Exact Spec to Buy | Best Used For on MRSE |
| :--- | :--- | :--- |
| **Solder Wire *(Required — can build 100% of board!)*** | **`0.5 mm` or `0.6 mm` rosin-core `Sn63/Pb37`** leaded (easiest flow, `320–340 °C`) — or **`SAC305`** lead-free (`360–375 °C`) | **All Back SMD & Through-Hole parts**: `R1–R18`, `C1–C3`, `D40`, `D42`, `J2`, `SW4`, `SW1–SW3` hot-swap sockets, `U1` castellated ESP32-C6, `RV1` thumbwheel, `BZ1` piezo wires, and `J1` OLED header pins. Works for the 40× `0603` front LEDs too (pre-tin one pad, tack LED with tweezers, solder second pad). |
| **Solder Paste *(Optional — huge time-saver for 2+ units!)*** | **No-clean `T4` syringe** — **`Sn63/Pb37`** (`~225 °C` peak) or **Low-Temp `Sn42/Bi58`** (`~185 °C` peak — super gentle on `0603` LED plastics!) | **Front 40× `0603` LEDs (`D1–D39`, `D41`)** and **`U2` (`TP4054` SOT-23-5)**. Dab tiny dots (or squeegee with a `0.12 mm` stencil), place all 40 LEDs with ESD tweezers, and reflow on a mini hotplate or hot-air gun in one clean 2-minute pass! |
| **Tacky Gel Flux *(Strongly Recommended)*** | **No-clean rosin/tacky flux syringe** (e.g., `NC-559` / `ChipQuik`) + `99%` IPA & cotton swabs for cleanup | Makes `U2` (`SOT-23-5`), `SW4`, `J2`, `U1` castellated pads, and `0603` LED touch-ups self-align cleanly with zero bridges. |

> **Pro Tip (Combining Paste + Wire for Multiple Boards):** Reflow the **Front 40× `0603` LEDs first** using **solder paste on a hotplate** while the back of the PCB is 100% flat! Then flip the board and **hand-solder the Back SMD & through-hole parts with `0.5 mm` solder wire** (so the front LEDs stay locked in place and never drop off).

- **Soldering Iron**: Temperature-controlled iron with a fine chisel or bevel tip (`1.2–2.0 mm`, e.g., `T12-BC2`, `T12-D12`, or `T12-K`)
- **Fine ESD Tweezers**: Curved or straight sharp tips (essential for `0603` LEDs & `0805` passives)
- **Multimeter**: Continuity / diode mode to verify `0603` LED polarity, power-rail shorts, and LiPo JST polarity before first power-up
- **Laser Cutter Access**: Local FabLab/makerspace or laser-cutting service (for `2.0 mm` clear cast acrylic + `3.0 mm` MDF storage box)

---

## Hardware Architecture & Pinout (ESP32-C6 SuperMini)

Core MCU functionality avoids all boot strapping pins (`GPIO 8` unused; `GPIO 9` and `GPIO 15` are only broken out to the optional unpopulated `J3` expansion pads — keep `GPIO 9` HIGH/open at power-on boot).

| ESP32-C6 Pin | Net Name | Function | Notes |
| :--- | :--- | :--- | :--- |
| **`GPIO 0`** (`ADC1_CH0`) | `BTN_LADDER` | **3-Key ADC Ladder (`SW1–SW3`)** | Pull-up `R8 (100 Ω)` to `+3V3` — see exact voltage table below. |
| **`GPIO 1`** | `GPIO1_R4` → `BUS_R4` | **Charlieplex Bus `r4`** | Via `R4 (100 Ω)`. |
| **`GPIO 2`** | `GPIO2_R5` → `BUS_R5` | **Charlieplex Bus `r5`** | Via `R5 (100 Ω)`. |
| **`GPIO 3`** | `GPIO3_R6` → `BUS_R6` | **Charlieplex Bus `r6`** | Via `R6 (100 Ω)`. |
| **`GPIO 4`** | `GPIO4_R7` → `BUS_R7` | **Charlieplex Bus `r7`** | Via `R7 (100 Ω)`. |
| **`GPIO 5`** | `GPIO5_R1` → `BUS_R1` | **Charlieplex Bus `r1`** | Via `R1 (100 Ω)`. |
| **`GPIO 17`** (`RX`) | `GPIO17_R2` → `BUS_R2` | **Charlieplex Bus `r2`** | Via `R2 (100 Ω)` (moved here so `GPIO 6` is free for `BAT_ADC`). |
| **`GPIO 6`** (`ADC1_CH6`) | `BAT_ADC` | **LiPo Battery Voltage Sense** | `VBAT_SW` ÷ 2 via `R15/R16 (100 kΩ)` for live OLED `%` display. |
| **`GPIO 7`** | `GPIO7_R3` → `BUS_R3` | **Charlieplex Bus `r3`** | Via `R3 (100 Ω)`. |
| **`GPIO 16`** (`TX`) | `GPIO16_LED` | **Center Butterfly Key LED (`D41`)** | Active-HIGH via `R14 (100 Ω)` → `D41` → `GND` (non-strapping; USB-C uses native USB-Serial-JTAG). |
| **`GPIO 18`** | `PIEZO_P` | **Piezo Push-Pull `+`** | Complementary `3.5 kHz` PWM → `RV1` Pin 1 (`B103` wheel). |
| **`GPIO 14`** | `PIEZO_N` | **Piezo Push-Pull `-`** | Inverted `3.5 kHz` PWM → `RV1` Pin 3 + `BZ1` Pin 2 (`6.6 Vpp`, true mute at 0%). |
| **`GPIO 20`** | `I2C_SDA` | **OLED `SDA`** | `100 kHz` I2C to `J1` (`0x3C`). |
| **`GPIO 19`** | `I2C_SCL` | **OLED `SCL`** | `100 kHz` I2C to `J1` (`0x3C`). |
| **`GPIO 15`** | `EXT_IO15` | **Expansion Pad 3 (`J3`)** | Multi-purpose: TRS Tip (Straight Key / Dit Paddle), UART TX (LoRa / Wired Link), or Haptic/RGB mod. |
| **`GPIO 9`** | `EXT_IO9` | **Expansion Pad 4 (`J3`)** | Multi-purpose: TRS Ring (Dah Paddle) or UART RX (LoRa / Wired Link; keep HIGH/open at power-on boot). |

### Single-Value `100 Ω` Button ADC Ladder (`GPIO 0`, 12-bit ADC)

Using only `100 Ω` resistors (`R8` pull-up to `+3V3`; `SW2` = `R9 || R10 = 50 Ω`; `SW1` = `R11 = 100 Ω`; `SW3` = `R12 + R13 = 200 Ω`), every key and the **`SW1 + SW3` Menu combo** get wide, noise-immune ADC separation:

| Key State | Equivalent Pull-Down | Expected Voltage | 12-Bit ADC (`0–4095`) |
| :--- | :---: | :---: | :---: |
| **Idle (none pressed)** | Open (`∞`) | `3.30 V` | `~4095` |
| **`SW3` (RIGHT / DOWN)** | `200 Ω` (`R12 + R13`) | `2.20 V` | `~2730` |
| **`SW1` (LEFT / UP)** | `100 Ω` (`R11`) | `1.65 V` | `~2048` |
| **`SW1 + SW3` (OPEN MENU)** | `66.7 Ω` (`100 || 200`) | `1.32 V` | `~1638` |
| **`SW2` (MAIN KEY / OK)** | `50 Ω` (`R9 || R10`) | `1.10 V` | `~1365` |

---

## PCB Fabrication & Laser-Cutting Guide

### Ordering the PCB & Optional JLCPCB SMT Assembly
1. Upload [`hardware_kicad/fab/mrse_66x60_gerbers.zip`](hardware_kicad/fab/mrse_66x60_gerbers.zip) (`66.0 × 60.0 mm`, 2-layer, `1.6 mm`, **Black / Matte Black** soldermask, **White** silkscreen, **ENIG** or **Lead-Free HASL**).
2. *(Optional — Recommended!)* Toggle **PCB Assembly (PCBA)** at JLCPCB:
   - **Cheapest (Economic PCBA — Top Side Only, 40× `0603` LEDs)**: Upload [`jlcpcb_bom_top_only.csv`](hardware_kicad/fab/jlcpcb_bom_top_only.csv) + [`jlcpcb_cpl_top_only.csv`](hardware_kicad/fab/jlcpcb_cpl_top_only.csv).
   - **Full 2-Sided SMD PCBA (64 parts — 40× `0603` front LEDs + back `0805` passives, `SS14`, and `TP4054` charger)**: Upload [`jlcpcb_bom_full_smd.csv`](hardware_kicad/fab/jlcpcb_bom_full_smd.csv) + [`jlcpcb_cpl_full_smd.csv`](hardware_kicad/fab/jlcpcb_cpl_full_smd.csv).
   - Always check JLCPCB's interactive **Component Placement Preview** before checkout to confirm every `0603` LED cathode dot points **LEFT** (Pin 1) and `D40` cathode band points toward `VIN_5V`.

### Laser-Cutting the Clear Acrylic Sandwich ([`hardware_case/`](hardware_case/))
Load [`mrse_case_combined_laser_sheet.svg`](hardware_case/mrse_case_combined_laser_sheet.svg) (or `.dxf` — `148 × 68 mm`, both plates in one pass!) into **LightBurn**, **RDWorks**, **LaserGRBL**, or **Glowforge**:

| Color (SVG) | DXF Layer (ACI) | Laser Operation | What It Draws |
| :---: | :--- | :--- | :--- |
| **Red** (`#FF0000`) | `CUT` (`1`) | **Through-Cut** | Outer `70 × 64 mm` rounded profiles with side notches (`RV1` wheel scallop, `SW4` power switch finger notch, back `USB-C` cable notch), 4× `Ø 2.2 mm` M2 corner holes, front open-bottom U-bay for `SW1–SW3`, and (on `_fc030_feet` back) 4× `Ø 3.0 mm` diagonal silicone feet holes. |
| **Blue** (`#0000FF`) | `ENGRAVE_SCORE` (`5`) | **Light Vector Score** | Butterfly tree branch lines and front floating-shadow `-- .-. ... .` outline. |
| **Black** (`#000000`) | `ENGRAVE_FILL` (`7`) | **Deep Vector / Fill Engrave** | `1.12 mm` Victor Mono SemiBold Morse tree letters, solid laser-frosted **diamonds (`◆`)** (`1.12 mm` on the 3 blank nodes & `1.60 mm` on center root `D41` — zero confusion with `•` dit, `O`, or `0`), vertical Morse `V1`, `M R S E` under OLED, and floating-shadow `-- .-. ... .` & `BY UZD`. |

> **Important (Underside Engraving)**: Both plates in `mrse_case_combined_laser_sheet` are **already horizontally mirrored**! Keep the protective film on the bottom face, engrave + cut into the **top face** on the laser bed, then flip the finished plates so the **engraved face points inward toward the PCB**. The outside stays mirror-smooth while the LEDs light up the etched artwork from underneath!

### Laser-Cutting the Compact 3.0 mm MDF Storage Box ([`hardware_box/`](hardware_box/))
A sleek, compact 2-piece **telescoping "cup lid"** protective box designed for **3.0 mm MDF** with minimalist single-tab architectural joinery (1 clean centered tab per seam — no multi-tooth chainsaw edges!), **`-- .-. ... .`** on top, **`M R S E`** on front, and subtle pure-Morse **`BY UZD`** on the bottom:

- **Single Combined Laser Sheet (`295.4 × 168.7 mm`, all 10 panels — fits A4-size 3 mm MDF!)**: [`hardware_box/mrse_box_3mm_mdf_laser_sheet.dxf`](hardware_box/mrse_box_3mm_mdf_laser_sheet.dxf) / [`.svg`](hardware_box/mrse_box_3mm_mdf_laser_sheet.svg) (also split into `_lid_only` and `_tray_only`).
- **Outer Closed Dimensions**: `94.7 × 86.7 × 39.0 mm` (`88.0 × 80.0 × 31.0 mm` inner tray; `0.35 mm`/side smooth telescoping glide; `6.0 mm` lower base reveal for effortless lifting).
- **Uniform `5 mm` Black Packaging Foam Cut List** (all 6 sides cut from **one single `5 mm` foam sheet**, snug around `72 × 64 × 22.8 mm` MRSE):
  - **Bottom Pad**: `82 × 74 × 5 mm`
  - **4 Side Walls**: `5 mm` thick × `22.5 mm` tall strips (2× `82 mm` + 2× `64 mm`, or one `82 × 74 × 22.5 mm` block with a centered `72 × 64 mm` cutout)
  - **Lid Ceiling Pad**: `88 × 80 × 5 mm` glued inside the cup lid roof (rests gently on the tray rim & cushions the Choc keycaps!)

| Open Box (5 mm Foam Cradle + MRSE + Lid) | Closed Cup-Lid Box | Underside (`BY UZD`) |
| :---: | :---: | :---: |
| ![MRSE MDF Box Open](docs/renders/mrse_box_open.png) | ![MRSE MDF Box Closed](docs/renders/mrse_box_closed.png) | ![MRSE MDF Box Bottom](docs/renders/mrse_box_bottom.png) |

---

## Assembly Order

1. **Front SMD (`F.Cu` — 40× `0603` LEDs)**: Solder `D41` (center White LED) and the 39× Butterfly `0603` LEDs (`20× Blue` + `19× Red`) **first while the PCB sits 100% flat** (using **solder paste + hotplate** for fastest batch assembly, or **`0.5 mm` solder wire + flux**). **Every front LED has Pin 1 = Cathode on the LEFT** (marked by an ultra-subtle silkscreen Morse cathode dot `•` for Blue, dash `—` for Red, hollow circle `○` for White `D41`!).
2. **Back SMD (`B.Cu`)**: Hand-solder with `0.5 mm` solder wire + tacky flux: `U2` (`TP4054`), `R1–R14` (`100 Ω`), `R15–R16` (`100 kΩ`), `R17` (`4.7 kΩ`), `R18` (`1 kΩ`), `C1` (`100 nF`), `C2–C3` (`1 µF`), `D40` (`SS14` — check cathode bar!), `D42` (`0603` Red `CHG` LED), `J2` (`S2B-PH-SM4-TB`), `SW4` (`MSK-12C02` / `MSK-12C01`), `U1` (ESP32-C6 SuperMini via castellated edges — place a thin strip of Kapton tape across the center underside of `U1` over its `B+`/`B-` test pads), and the 3× Kailh Choc hot-swap sockets (`SW1–SW3`).
3. **Through-Hole & Wires**: Solder `RV1` (`B103` thumbwheel on Back — solder both metal anchor tabs for mechanical strength!), solder `BZ1` piezo leads on Back, and solder `J1` (`0.91"` OLED, verify `SDA / SCL / 3V3 / GND` top-to-bottom!) **flush** on Front using bare pins (remove black plastic header spacer, trim pin tips flat on top of OLED PCB, and cover clipped backs with a strip of Kapton tape).
4. **Power Check**: Inspect for solder bridges, check `3V3`/`5V`/`GND` with a multimeter, and connect USB-C to verify power & `U2` charging LED (`D42`). **Always verify 2-wire LiPo JST polarity (`+` on LEFT looking into plug) before plugging into `J2`!**
5. **Final Sandwich Assembly**: Tape the `502030` LiPo inside the marked back bay, bond the piezo brass-side-down onto the inside of the solid back acrylic centered at `(33, 45.5)` (below `M R S E`, above `BY UZD`) with 3–4 tiny dots of `B-7000` on its outer rim, snap the 4× `FC-030` silicone feet into the back plate, snap the 3× Kailh Choc switches + keycaps (`16.2 × 16.2 mm` flat-top or `17.5 × 16.5 mm` MBK) into the front sockets, and bolt the **Front Acrylic (`4.5–5.0 mm` M2 spacers)** + **PCB** + **Back Acrylic (`8.0 mm` M2 standoffs, `AF ≤ 4.0 mm` with no washer at `H2`)** together with 8× flat-top M2 wafer screws.

---

## License

Released under the **[MIT License](LICENSE)** — free to build, modify, remix, distribute, and use commercially or privately!
