# Ohara-75

![Ohara-75 PCB](images/pcb-top.png)

> A handheld e-ink reader with One Piece vibes, powered by an ESP32-S3 and a 7.5" e-paper display for reading manga and novels with zero eye strain.

![MicroPython](images/badge-micropython.png)
![e-paper](images/badge-epaper.png)
![PCB](images/badge-pcb.png)

Hi! This is my 3rd PCB project (I'm 13 and built this for reading manga and books at school without staring at a bright LCD all day).

---

## What Is This?

Ohara-75 is a custom handheld e-ink reader built around a 7.5-inch e-paper screen, an ESP32-S3, a microSD card slot for offline books, a LiPo battery with USB-C charging, two Kailh Choc page-turn switches, and a 3D-printed case.

The PCB is 98×98 mm so it stays under JLCPCB's 100×100 mm budget pricing tier (I originally wanted a straw-hat-shaped board outline, but a rectangular e-reader fits the screen and enclosure way better).

---

## Features

- **7.5" e-paper display** (800×480, 1-bit) — easy on the eyes even when reading late at night
- **ESP32-S3-WROOM-1** running MicroPython
- **microSD card slot** (for a 32 GB card full of offline books and manga)
- **USB-C** at the bottom edge for charging and programming (with differential-pair USB routing)
- **TP4056** LiPo charger + **AP2112K** 3.3 V regulator + JST-PH battery connector
- **2× Kailh Choc v1 page buttons** (`NEXT` / `PREV`) for fast page turns
- **5-way navigation header** (`UP`, `DOWN`, `LEFT`, `RIGHT`, `PRESS`, `GND`)
- **Power slide switch** (`PWR`), plus `BOOT` and `RESET` tactile buttons
- **Full front silkscreen labels** for every port and header pin so you don't need the schematic open while soldering
- **3D-printed base tray and lid** with a U-shaped USB-C pass-through (STLs, STEPs, and full assembly STEP in `3d/`, plus [Onshape CAD](https://cad.onshape.com/documents/ea0aa5899e68c988299c6c01/w/444ee3a1f6598db6ea51fffb/e/8477d663f29412e1f5501389))

![Ohara-75 3D Assembly](images/assembly-3d.png)

![Ohara-75 PCB Layout](images/pcb-layout.png)

![Ohara-75 PCB 3D Viewer](images/pcb-3d.png)

![Ohara-75 PCB Bottom](images/pcb-bottom.png)

---

## USB-C Cable Cutout

The USB-C port sits flush at the bottom edge of the PCB, so the base tray includes a U-shaped pass-through (14 mm wide × 8 mm tall, centered at `x = 140.75 mm`, cutting through the 2.2 mm front wall). A USB-C cable plugs straight in cleanly without needing to modify the printed case.

![USB-C cutout](images/usb-c-cutout.png)

Case files are in `3d/` (`Ohara-75-Base-Tray.step`/`.stl`, `Ohara-75-Lid.step`/`.stl`, and `Ohara-75-Assembly.step`).

---

## Silkscreen Pin Labels

Just like my earlier Starbie and Tone Dial boards, every port and header pin is labeled on the front silkscreen:

| Port | Labels |
| :--- | :--- |
| **J5 NAV 6-pin** | `1 UP · 2 DOWN · 3 LEFT · 4 RIGHT · 5 PRESS · 6 GND` |
| **J4 BATT 2-pin** | `1 VBAT · 2 GND` |
| **J1 EPD FPC** | `EPD` + pin-1 marker (0.5 mm pitch is too fine for all 24 pin labels) |
| **J2 microSD** | `microSD` |
| **J3 USB-C** | `USB-C` |

The switches and buttons are also labeled `NEXT`, `PREV`, `PWR`, `BOOT`, and `RESET`.

---

## Important Note About Q1 (Read Before Building!)

The MOSFET `Q1` (AO3400A) in the current schematic/netlist has its pins swapped:

**Current netlist wiring:**
- Q1 pin 1 (G) → switch node
- Q1 pin 2 (S) → `/EPD_GDR`
- Q1 pin 3 (D) → `/EPD_RESE`

**Correct wiring:**
- Q1 pin 1 (G) → `/EPD_GDR`
- Q1 pin 2 (S) → `/EPD_RESE`
- Q1 pin 3 (D) → switch node (L1/D1 side)

If you assemble the board as-is, the e-paper boost supply won't turn on and the display will stay blank. Rework `Q1` (or jumper the pins) on rev 1; I caught this with my dad while reviewing the schematic and will fix it in rev 2.

---

## Files in This Repo

```text
pcb/Ohara-75.kicad_pcb          KiCad PCB layout (updated edge USB-C, diff pair, 45° routing)
pcb/Ohara-75.kicad_sch          KiCad schematic
pcb/Ohara-75.kicad_pro          KiCad project file
pcb/Ohara-75.pretty/            Custom footprints (Kailh Choc v1, microSD)
pcb/fp-lib-table                Project footprint library table
3d/Ohara-75.step                PCB + onboard electronics 3D STEP model
3d/Ohara-75-Base-Tray.stl       Base tray with USB-C pass-through (STL)
3d/Ohara-75-Base-Tray.step      Base tray with USB-C pass-through (STEP)
3d/Ohara-75-Lid.stl             Front lid / bezel (STL)
3d/Ohara-75-Lid.step            Front lid / bezel (STEP)
3d/Ohara-75-Assembly.step       Full 3D assembly STEP (enclosure + PCB + electronics)
gerbers/                        Fabrication Gerber files + Ohara-75.zip
JOURNAL.md                      Build log / devlog
BOM.csv                         Bill of materials ($68.00 grant total + $0 self-funded parts)
firmware/frimware.py            Simple ~100-line MicroPython reader firmware
firmware/archive/               Full production firmware (menus, bookmarks, sleep)
images/                         PCB renders and 3D assembly screenshots
```

---

## How to Build It

1. **Order the PCB.** Use `gerbers/Ohara-75.zip` (98×98 mm, 2-layer, 1.6 mm thickness, HASL finish).
2. **Solder the components.** ESP32-S3, USB-C, microSD slot, 24-pin EPD FPC connector, TP4056, AP2112K, passives, switches, and battery connector. The 0.5 mm FPC connector is small, so use flux and magnification if available.
3. **Rework Q1.** Fix the Q1 pin swap noted above (`G → /EPD_GDR`, `S → /EPD_RESE`, `D → switch node`).
4. **Print the enclosure.** Print `3d/Ohara-75-Base-Tray.stl` and `3d/Ohara-75-Lid.stl`.
5. **Flash MicroPython** onto the ESP32-S3.
6. **Upload the firmware.** Copy `firmware/frimware.py` as `main.py` for the minimal reader, or use `firmware/archive/firmware_production.py` for menus, bookmarks, and settings.
7. **Load books onto the microSD card.** Use `/sd/book.txt` for the simple firmware, or put `.txt` / `.md` files in `/sd/books/` for the full firmware.
8. **Power on over USB-C or LiPo.** If the screen stays white, double-check the Q1 rework first.

---

## Controls

### Simple firmware (`firmware/frimware.py`)
- **NEXT** / **PREV** turn pages in `/sd/book.txt`
- Fixed-width text wrapping, distraction-free reading

### Full firmware (`firmware/archive/firmware_production.py`)
- **UP / DOWN**: navigate menus
- **PRESS**: select / open book menu while reading
- **LEFT**: go back
- **NEXT / PREV** (or **LEFT / RIGHT**): turn pages
- Includes bookmarks, jump-to-page, theme/line spacing settings, fast/full refresh, auto-sleep, and SD progress saving

---

## Roadmap / TODO

- [x] Design schematic and 98×98 mm PCB
- [x] Polish routing (edge USB-C, differential pair, 45° chamfers, clean DRC)
- [x] Design 3D-printed enclosure with USB-C pass-through + export STEP & full assembly
- [x] Add silkscreen port/pin labels
- [x] Write simple and full MicroPython firmware
- [ ] Fix Q1 netlist in rev 2
- [ ] Test e-paper driver on assembled hardware
- [ ] Add manga / CBZ image support
- [ ] Add a battery voltage divider for accurate battery percentage
- [ ] Add a Straw Hat silkscreen logo on the back for rev 2

---

## Why I Made This

I wanted a dedicated e-ink reader I can actually use for school and manga without eye strain from a bright phone or tablet screen. Designing the schematic, component placement, routing, and 3D case in KiCad and Onshape for my 3rd PCB project was a big challenge — especially untangling the routing and fixing the review issues — and I learned a ton putting it all together.

---

## Credits

- **Hack Club / Half Life** for the build motivation and grant support
- **HC Reviewers** for the detailed PCB, CAD, and BOM feedback
- **My dad** for helping catch the Q1 MOSFET pinout issue
- **Waveshare** for the MIT-licensed 7.5" e-paper init sequence
- **KiCad**, **Onshape**, **JLCPCB**, and everyone who helped answer questions

---

## License

The e-paper initialization sequences are adapted from Waveshare's MIT-licensed driver and remain MIT-licensed. Everything else in this repository is open for anyone to build and learn from — credit and build photos are always appreciated!
