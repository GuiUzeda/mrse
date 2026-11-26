# MRSE (`-- .-. ... .`) — Open-Source Pocket Morse Code Trainer

**MRSE** (`-- .-. ... .`) is a compact, open-source pocket Morse code trainer built around a **Matte Black `66 × 60 mm` 2-layer PCB (`Rev 5.0`)**, a **39+1 LED Butterfly Morse Tree**, **3× Kailh Choc V1 hot-swap keys**, a **0.91" OLED display**, an **onboard single-USB-C `TP4054` LiPo charger**, a **laser-engraved clear acrylic + Stealth Black M2 sandwich case**, and a **compact 3.0 mm MDF telescoping storage box**.

> [!NOTE]
> **Hardware Ready · Firmware Coming Soon:** The `Rev 5.0` PCB (`0` ERC / `0` DRC / `12/12` fab checks PASS), clear acrylic sandwich case, and `3.0 mm` MDF storage box are complete and ready to fabricate. **Firmware & software are currently in development and will be published here soon!**

<p align="center">
  <img src="docs/renders/mrse_turntable_explode.gif" alt="MRSE 360° Rotating & 16-Tier Exploding 3D CAD Animation" width="72%" />
</p>

| Front Hero | Back Hero |
| :---: | :---: |
| ![MRSE Front Hero](docs/renders/mrse_hero_front.png) | ![MRSE Back Hero](docs/renders/mrse_hero_back.png) |

| 16-Tier Exploded Assembly | Compact 3.0 mm MDF Storage Box |
| :---: | :---: |
| ![MRSE Exploded 3D CAD Assembly](docs/renders/mrse_exploded_iso.png) | ![MRSE MDF Storage Box Open](docs/renders/mrse_box_open.png) |

> **More renders & interactive 3D CAD:** Browse all 15 high-res stills + HD MP4 in [`docs/renders/`](docs/renders/), or open [`docs/3d_cad/mrse_3d_assembly.kicad_pcb`](docs/3d_cad/mrse_3d_assembly.kicad_pcb) in KiCad and press **`Alt+3`** (or open [`docs/3d_cad/mrse_full.wrl`](docs/3d_cad/mrse_full.wrl) in FreeCAD / Blender / [3dviewer.net](https://3dviewer.net)).

---

## Highlights

- **Backlit Butterfly Morse Tree:** 39 Charlieplexed `0603` LEDs (`20× Blue` Dit / `19× Red` Dah, driven by 7 GPIOs) + 1 center white key LED (`D41`) behind underside-engraved **Victor Mono SemiBold** clear acrylic with **solid frosted diamonds (`◆`)** on pass-through/root nodes.
- **Pocket Form Factor (`72 × 64 × 22.8 mm`):** `66 × 60 mm` matte-black PCB with `ESP32-C6 SuperMini` mounted flat via castellated pads on the back, `0.91"` I2C OLED flush under the front glass, and 3× `18 mm`-pitch Kailh Choc V1 hot-swap keys.
- **Portable Power & Single-USB-C Charging:** `502030` LiPo bay, `TP4054` onboard charger (`~213 mA`) tapping `U1`'s single USB-C port with rear `CHG` LED (`D42`), `SS14` power-ORing, `MSK-12C02`/`MSK-12C01` slide switch, and `BAT_ADC` voltage sense.
- **Loud Push-Pull Audio:** `6.6 Vpp` complementary piezo driver with a side-protruding `B103` `16 × 2 mm` volume thumbwheel (`0%` true mute to `100%` max) bonded to the solid back acrylic soundboard.
- **Complete Mechanical Package:** Ready-to-cut SVG/DXF files for both the `2.0 mm` clear acrylic sandwich (with optional `FC-030` snap-in silicone feet) and the compact `3.0 mm` MDF telescoping storage box (`94.7 × 86.7 × 39.0 mm`, uniform `5 mm` black foam).

---

## Hardware Architecture

```mermaid
flowchart LR
    USBC["USB-C (5V / Data)"] --> U1["U1: ESP32-C6 SuperMini"]
    USBC --> TP["U2: TP4054 Charger (213mA) + D42"]
    TP <--> BATT["502030 LiPo (3.7V)"]
    BATT --> SW4["SW4: Slide Switch"]
    SW4 --> OR["D40: SS14 Power-OR"]
    OR --> U1
    SW4 --> DIV["100k/100k -> GPIO6 BAT_ADC"]

    U1 -- "7x 100R" --> TREE["39x 0603 Butterfly LEDs"]
    U1 -- "GPIO16" --> D41["D41: Center White LED"]
    U1 -- "I2C" --> OLED["J1: 0.91in OLED"]
    U1 -- "GPIO0 ADC" --> KEYS["SW1-SW3: 3x Choc V1 Keys"]
    U1 -- "Push-Pull" --> RV1["RV1: B103 Wheel -> BZ1 Piezo"]
    U1 -. "Optional" .-> J3["J3: 4-Pin Expansion (DNP)"]
```

---

## Documentation & Files

| Resource | What's Inside |
| :--- | :--- |
| **[`docs/BOM.md`](docs/BOM.md)** | Complete verified BOM (electronics, LCSC/JLCPCB parts, exact reference modules, acrylic hardware, feet & MDF box foam). |
| **[`docs/HARDWARE.md`](docs/HARDWARE.md)** | Full ESP32-C6 pinout, single-value `100 Ω` button ADC ladder table, and mechanical stackup specs. |
| **[`docs/BUILD_GUIDE.md`](docs/BUILD_GUIDE.md)** | Gerber/PCBA ordering, acrylic & MDF laser settings, **Solder Wire vs. Solder Paste guide**, and step-by-step assembly order. |
| **[`hardware_kicad/`](hardware_kicad/)** | Self-contained KiCad 10 project, verified [`fab/mrse_66x60_gerbers.zip`](hardware_kicad/fab/mrse_66x60_gerbers.zip), BOM/CPL CSVs, 3D STEP models & [`datasheets/`](hardware_kicad/datasheets/). |
| **[`hardware_case/`](hardware_case/)** | Clear acrylic sandwich SVG/DXF laser sheets (`_fc030_feet` & solid back) + 1:1 A4 printable mockup PDF. |
| **[`hardware_box/`](hardware_box/)** | Compact `3.0 mm` MDF telescoping storage box SVG/DXF laser sheets (`295.4 × 168.7 mm`). |

---

## License

Released under the **[MIT License](LICENSE)** — free to build, modify, remix, distribute, and use commercially or privately.
