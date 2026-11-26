# MRSE (`-- .-. ... .`) — Fabrication, Laser-Cutting & Assembly Guide

---

## 1. Ordering the PCB & Optional JLCPCB SMT Assembly

1. Upload [`hardware_kicad/fab/mrse_66x60_gerbers.zip`](../hardware_kicad/fab/mrse_66x60_gerbers.zip) (`66.0 × 60.0 mm`, 2-layer, `1.6 mm`, **Matte Black** soldermask, **White** silkscreen, **ENIG** or **Lead-Free HASL**).
2. *(Optional)* Toggle **PCB Assembly (PCBA)** at JLCPCB:
   - **Top Side Only (40× `0603` LEDs)**: [`jlcpcb_bom_top_only.csv`](../hardware_kicad/fab/jlcpcb_bom_top_only.csv) + [`jlcpcb_cpl_top_only.csv`](../hardware_kicad/fab/jlcpcb_cpl_top_only.csv).
   - **Full 2-Sided SMD (64 parts)**: [`jlcpcb_bom_full_smd.csv`](../hardware_kicad/fab/jlcpcb_bom_full_smd.csv) + [`jlcpcb_cpl_full_smd.csv`](../hardware_kicad/fab/jlcpcb_cpl_full_smd.csv).
   - Always inspect JLCPCB's interactive placement preview to confirm every front `0603` LED cathode points **LEFT** (Pin 1) and `D40` cathode band points toward `VIN_5V`.

---

## 2. Laser-Cutting the Clear Acrylic Sandwich ([`hardware_case/`](../hardware_case/))

Load [`mrse_case_combined_laser_sheet.svg`](../hardware_case/mrse_case_combined_laser_sheet.svg) (or `_fc030_feet` for `FC-030` snap-in silicone feet; `.dxf` included — `148 × 68 mm`, both plates in one pass) into **LightBurn**, **RDWorks**, **LaserGRBL**, or **Glowforge** on **`2.0 mm` clear cast acrylic**:

| Color (SVG) | DXF Layer (ACI) | Laser Operation | What It Draws |
| :---: | :--- | :--- | :--- |
| **Red** (`#FF0000`) | `CUT` (`1`) | **Through-Cut** | `70 × 64 mm` outer profiles, side notches (`RV1`, `SW4`, `USB-C`), 4× `Ø 2.2 mm` M2 holes, front open-bottom Choc key bay, and (on `_fc030_feet`) 4× `Ø 3.0 mm` silicone feet holes. |
| **Blue** (`#0000FF`) | `ENGRAVE_SCORE` (`5`) | **Light Vector Score** | Butterfly tree branch lines and front floating-shadow `-- .-. ... .` outline. |
| **Black** (`#000000`) | `ENGRAVE_FILL` (`7`) | **Deep Fill / Frost Engrave** | Victor Mono SemiBold Morse tree letters, **solid frosted diamonds (`◆`)** (`1.12 mm` on the 3 blank nodes & `1.60 mm` on center root `D41`), vertical Morse `V1`, `M R S E` under OLED, and floating-shadow `-- .-. ... .` & `BY UZD`. |

> **Underside Engraving Note:** Both plates in the combined sheets are **already horizontally mirrored**. Keep the protective film on the bottom face, engrave + cut into the **top face** on the laser bed, then flip the finished plates so the **engraved face points inward toward the PCB**. The outside stays mirror-smooth while the LEDs backlight the frosted artwork from underneath!

---

## 3. Laser-Cutting the Compact 3.0 mm MDF Storage Box ([`hardware_box/`](../hardware_box/))

- **Combined Sheet (`295.4 × 168.7 mm`, all 10 panels — fits an A4-sized piece of `3.0 mm` MDF)**: [`mrse_box_3mm_mdf_laser_sheet.dxf`](../hardware_box/mrse_box_3mm_mdf_laser_sheet.dxf) / [`.svg`](../hardware_box/mrse_box_3mm_mdf_laser_sheet.svg) (also split into `_lid_only` and `_tray_only`).
- **Layer Convention**: `RED = CUT`, `BLACK = ENGRAVE_FILL` (`-- .-. ... .` on lid top, `M R S E` on lid front, subtle pure-Morse `BY UZD` on tray bottom — glue `tray_bottom` face-down so `BY UZD` reads normally on the outside underside).
- **Uniform `5 mm` Black Packaging Foam Cut List** *(all 6 pads from ONE `5 mm` sheet)*:
  - **Bottom Pad**: `82 × 74 × 5 mm`
  - **4 Side Walls**: `5 mm` thick × `22.5 mm` tall strips (`2× 82 mm` + `2× 64 mm`)
  - **Lid Ceiling Pad**: `88 × 80 × 5 mm` glued inside the lid roof (rests gently on tray rim & cushions the keycaps)

| Open Storage Box (`5 mm` Foam + MRSE + Lid) | Closed Cup-Lid Box | Underside (`BY UZD`) |
| :---: | :---: | :---: |
| ![MRSE MDF Box Open](renders/mrse_box_open.png) | ![MRSE MDF Box Closed](renders/mrse_box_closed.png) | ![MRSE MDF Box Bottom](renders/mrse_box_bottom.png) |

---

## 4. Soldering Guide (Solder Wire vs. Solder Paste)

| Consumable | Exact Spec | Best Used For on MRSE |
| :--- | :--- | :--- |
| **Solder Wire *(Required — builds 100% of board!)*** | **`0.5–0.6 mm` rosin-core `Sn63/Pb37`** (`320–340 °C`) or **`SAC305`** lead-free (`360–375 °C`) | **All Back SMD & Through-Hole parts**: `R1–R18`, `C1–C3`, `D40`, `D42`, `J2`, `SW4`, `SW1–SW3` hot-swap sockets, `U1` castellated ESP32-C6, `RV1`, `BZ1` wires, and `J1` OLED pins. Also works for the 40× `0603` front LEDs (pre-tin one pad, tack with tweezers, solder second pad). |
| **Solder Paste *(Optional — huge time-saver for 2+ units!)*** | **No-clean `T4` syringe** — **`Sn63/Pb37`** (`~225 °C` peak) or **Low-Temp `Sn42/Bi58`** (`~185 °C` peak, extra gentle on `0603` LED lenses!) | **Front 40× `0603` LEDs (`D1–D39`, `D41`)** and **`U2` (`TP4054` SOT-23-5)**. Dab tiny beads (or squeegee with a `0.12 mm` stencil), place all 40 LEDs with ESD tweezers, and reflow on a mini hotplate or hot-air gun in one clean pass! |
| **Tacky Gel Flux *(Strongly Recommended)*** | **No-clean flux syringe** (`NC-559` / `ChipQuik`) + `99%` IPA for cleanup | Helps `U2`, `SW4`, `J2`, `U1` castellated pads, and `0603` LEDs self-align with zero bridges. |

> **Best Multi-Board Workflow (Paste + Wire):** Reflow the **Front 40× `0603` LEDs first** with **solder paste on a hotplate** while the back of the PCB is 100% flat. Then flip the board and **hand-solder all Back SMD & through-hole parts with `0.5 mm` solder wire** so the front LEDs stay locked in place!

**Tools needed:** Temperature-controlled soldering iron (fine bevel/chisel tip `1.2–2.0 mm`, e.g., `T12-BC2` / `T12-D12`), sharp ESD tweezers, multimeter (diode/continuity check), and CO₂ laser cutter access.

---

## 5. Step-by-Step Assembly Order

1. **Front SMD (`F.Cu` — 40× `0603` LEDs)**: Solder `D41` (center White) and the 39× Butterfly LEDs (`20× Blue` + `19× Red`) **first while the PCB sits flat**. **Every front LED has Pin 1 = Cathode on the LEFT** (marked by a tiny silkscreen Morse cathode symbol: `•` Blue, `—` Red, `○` White `D41`).
2. **Back SMD (`B.Cu`)**: Hand-solder with `0.5 mm` wire + flux: `U2` (`TP4054`), `R1–R18`, `C1–C3`, `D40` (`SS14` — verify cathode bar!), `D42` (`0603` Red `CHG` LED), `J2`, `SW4` (`MSK-12C02`/`MSK-12C01`), `U1` (ESP32-C6 SuperMini — place a strip of **Kapton tape** across `U1`'s underside `B+`/`B-` test pads first), and the 3× Kailh Choc hot-swap sockets (`SW1–SW3`).
3. **Through-Hole & Wires**: Solder `RV1` (`B103` thumbwheel on Back — solder both metal anchor tabs!), solder `BZ1` piezo leads on Back, and solder `J1` (`0.91"` OLED, verify **`SDA / SCL / 3V3 / GND`** top-to-bottom) **flush** on Front with bare pins (remove black header spacer, trim pin tips flat on top, insulate clipped backs with Kapton tape).
4. **Electrical Check**: Check `3V3`/`5V`/`GND` for shorts with a multimeter, then connect USB-C to confirm power and `D42` charging indicator. **Verify 2-wire LiPo JST polarity (`+` on LEFT looking into plug) before plugging into `J2`!**
5. **Final Sandwich Assembly**:
   - Tape the `502030` LiPo inside the marked back bay (`1 mm` foam tape).
   - Bond the brass piezo disc (`BZ1`) brass-side-down onto the **inside** of the solid back acrylic centered at **`(33, 45.5)`** (cleanly below `M R S E` and above `BY UZD`) using **3–4 tiny dots of `B-7000` on the outer rim only**.
   - Snap the 4× `FC-030` silicone feet into the back plate, snap the 3× Kailh Choc switches + keycaps into the front sockets, and bolt **Front Acrylic (`4.5–5.0 mm` spacers)** + **PCB** + **Back Acrylic (`8.0 mm` standoffs, `AF ≤ 4.0 mm` with no washer at `H2`)** with 8× flat-top M2 wafer screws.
