# Residential Building Electrical Wiring

![Software](https://img.shields.io/badge/Software-AutoCAD-red)
![Course](https://img.shields.io/badge/Course-EEE%204418-blue)
![Type](https://img.shields.io/badge/Design-Electrical%20Services-green)

A complete **electrical wiring design for a multi-storey residential building**, drawn in **AutoCAD**. The building has a ground floor with parking, three identical residential floors with **4 units per floor (12 units in total)**, and a roof.

The design covers:
- floor plans
- light, fan and socket layouts
- conduit routing
- switchboard connections
- distribution-board diagrams
- lighting, fan and load calculations
- cable and circuit-breaker sizing
- lightning protection

📐 **AutoCAD drawing:** [EEE4418.dwg](EEE4418.dwg)
📄 **Full report:** [Residential_Electrical_Wiring_Report.pdf](Residential_Electrical_Wiring_Report.pdf)

---
## Built with

| Tool | Used for |
|---|---|
| **AutoCAD** | Floor plans, fittings layout, conduit routing and wiring drawings (`EEE4418.dwg`) |
| **Microsoft Word** | Technical report with calculations and board diagrams |

## Drawings

Together, the AutoCAD drawing (`EEE4418.dwg`) and the report include:

- Ground floor, typical floor (1st–3rd) and roof plans
- Fittings and conduit layouts for the ground floor, the typical floor, one unit and the roof
- Switchboard connection diagrams for the floors, garage and roof
- Sub-distribution board (SDB) diagrams
- Emergency switchboard and emergency SDB diagrams
- Main distribution board (MDB) and emergency MDB diagrams

---

## Building layout

| Level | Contents |
|---|---|
| **Ground floor** | 12 garage spaces, caretaker/guard living room, generator room, service room |
| **1st, 2nd and 3rd floors** | 4 identical, symmetrical units per floor |
| **Each unit** | Drawing and dining, 2 bedrooms, 1 attached and 1 common bathroom, kitchen, 2 verandas |
| **Roof** | Water tank and 13 lightning arresters |

---

## Design method

### Lighting: lumen method

```
E = (n × N × F × UF × LLF) / A
```

| Parameter | Value |
|---|---|
| Required illuminance, E | 100 lux (lm/m²) |
| UF × LLF | 0.7 |
| Lamps per luminaire, n | 1 |
| F, A | Lamp flux (lm) and room area (m²) |

### Fans
One **56″ ceiling fan per 100 sq ft** of floor area.

### Loads and currents
Supply 220 V, power factor 0.7, and `I = P / (V × pf)` for single phase. The main and emergency boards are three-phase.

### Example room results (each unit)

| Room | Area (m²) | Lights | Fans |
|---|---:|---|:---:|
| Bedroom 1 | 12.62 | 1 bulb + 1 tube light | 1 |
| Bedroom 2 | 17.42 | 1 bulb + 1 tube light | 2 |
| Dining | 18.50 | 1 bulb + 1 tube light | 1 |
| Drawing room | 18.23 | 1 bulb + 1 tube light | 2 |
| Kitchen | 6.25 | 1 tube light | 1 |
| Toilets and veranda | 1.5 – 3.1 | 1 bulb each | – |

---

## Distribution system

```
                 Main Distribution Board (MDB) ── 200 A TP MCCB
                 │   4 × 150 rm NYY + 75 rm ECC
     ┌───────────┼───────────────────────────────┐
     ▼           ▼                               ▼
 12 × SDB    Garage / rooftop SDBs     Emergency MDB (EMDB) ── 5 kW generator
 (1 per unit)                                    │
     │                                           ▼
 Switchboards (SB) ── lights, fans,     Emergency SDBs ── Emergency switchboards
 sockets, exhaust fans
```

| Board | Design load | Current | Cable | Protection |
|---|---:|---:|---|---|
| **SDB** (per unit) | 5.2 kW | 33.76 A | 2 × 16 rm BYM + 16 rm BYA ECC | 40 A SP MCCB |
| **EMDB** (emergency) | 4.03 kW (5 kW generator) | 8.72 A | NYY + 16 rm ECC | 40 A TP MCCB |
| **MDB** (whole building) | 69.93 kW | 151.38 A | 4 × 150 rm NYY + 75 rm ECC | 200 A TP MCCB |
| Final circuits (switchboards) | 20 – 400 W | 0.13 – 3.1 A | 2 × 1.5 rm BYM + 1.5 rm BYA ECC | 5 A SP MCB |

**SDB load** = lighting/fan load × 0.7 + power-socket load × 0.5 = 1000 × 0.7 + 3 × 3000 × 0.5 = **5200 W**

**MDB load** = 12 × 5200 + 4032 + 5000 × 0.7 = **69,932 W**

### Lightning protection
The roof perimeter is 2 × (69′11″ + 63′2″) ≈ 266 ft. With one arrester every 20 ft, that gives **13 lightning arresters**.

---

## Symbols and conduits

| Symbol | Fitting | Mounting height |
|---|---|---|
| TB | 4 ft 20 W wall-mounted fluorescent tube light | Lintel |
| LB | 20 W fluorescent light | Lintel |
| LC | 20 W fluorescent ceiling light | Ceiling |
| F | 56″ 70 W ceiling fan | Ceiling |
| EX | Exhaust fan | Lintel |
| SB / ESB | Switchboard / emergency switchboard | Mid-wall |
| SDB / ESDB | Sub-distribution board / emergency SDB | Lintel |
| MDB / EMDB | Main distribution board / emergency MDB | Lintel |
| P / SS | Power socket (PC) / switch socket | Lower wall |

| Conduit | Cables | Size |
|---|---|:---:|
| C1 / C2 / C3 | 2 / 4 / 6 × 1.5 rm BYM | ¾″ |
| C4, C5 | 2 × 1.5 rm BYM + 1.5 rm BYA ECC | ¾″ |
| C6 / C7 | 2 × 4 / 2 × 6 rm BYM + ECC | ¾″ |
| C8 / C9 | 4 × 4 / 4 × 6 rm BYM + ECC | ¾″ |

---

## Repository contents

| File | Description |
|---|---|
| `EEE4418.dwg` | AutoCAD drawing: floor plans, fittings and conduit layout |
| `Residential_Electrical_Wiring_Report.pdf` | Full report: layouts, legends, board diagrams and all calculations |

## How to open the drawing

GitHub can't preview `.dwg` files. Click **EEE4418.dwg**, then **Download**, and open it in:
- **AutoCAD** 2007 or newer (the file is saved in AutoCAD 2007 format), or
- free viewers such as **Autodesk DWG TrueView** or **Autodesk Viewer** (in a web browser).

---

*EEE 4418 – Electrical Services Design, Department of Electrical and Electronic Engineering, Islamic University of Technology (IUT)*
