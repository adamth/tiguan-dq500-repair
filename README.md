# VW Tiguan DQ500 (0DL) DSG: clutch 2 pressure sensor repair (10668 / P1736)

A DIY repair guide and log for a **2017 VW Tiguan 2.0 TSI 4Motion** with the 7-speed wet-clutch **DQ500** gearbox (gearbox code **0DL**, Bosch control unit).

The fault was **10668 [P1736] "Position sensor for clutch 2, electrical error"**. It was fixed at home by replacing the clutch pressure sensor on the transmission control unit (TCU), then running the transmission basic setting and an adaptation drive. The car shifts normally again.

> [!WARNING]
> This isn't a factory manual. It was cross-checked against every public source I could find, but **not** against the 0DL chapter of VW erWin, which needs a paid login. Some specs are published only for the closely related 0GC (DQ381) gearbox and are marked as such. Check anything marked **Check** before you torque it. You work on your car at your own risk.

## Contents

1. [Outcome at a glance](#1-outcome-at-a-glance)
2. [The fault](#2-the-fault)
3. [Confirm the diagnosis first](#3-confirm-the-diagnosis-first)
4. [Choose a repair path](#4-choose-a-repair-path)
5. [Parts and fluids](#5-parts-and-fluids)
6. [Tools and scan tools](#6-tools-and-scan-tools)
7. [Torque specs](#7-torque-specs)
8. [Procedure](#8-procedure)
9. [What actually happened on the scan tool](#9-what-actually-happened-on-the-scan-tool)
10. [Lessons learned](#10-lessons-learned)
11. [Troubleshooting](#11-troubleshooting)
12. [Follow-up checks](#12-follow-up-checks)
13. [Sources](#13-sources)

### Confidence tags used in this guide

| Tag | Meaning |
| --- | --- |
| **DQ500** | Published for the DQ500 / 0DL specifically |
| **0GC** | Published for the 0GC (DQ381), which uses the same Bosch TCU design and mechatronic layout. Very likely the same, but verify in 0DL erWin if you can |
| **Check** | Sources disagree or nothing public was found. Look it up for your VIN |

erWin sells short-term access (roughly €7–10 an hour or €20–35 a day depending on region), which is worth it to confirm the in-car torques.

---

## 1. Outcome at a glance

| | |
| --- | --- |
| **Car** | 2017 VW Tiguan (AD1, MQB), 2.0 TSI EA888, 4Motion |
| **Gearbox** | DQ500, code 0DL (0DL300011L), Bosch TCU |
| **Fault** | 10668 [P1736 / P173600] Position sensor for clutch 2, electrical error. Confirmed |
| **Root cause** | Clutch 2 pressure sensor on the TCU board drifting |
| **Fix** | Mechatronic removed, TCU split from the hydraulic block, sensor replaced, unit refitted |
| **After the repair** | Clutch pressures at rest: clutch 1 **−0.01 bar**, clutch 2 **−0.03 bar** (pass) |
| **Relearn** | Basic setting completed on the second run with an Autophix 9610, then an adaptation drive |
| **Result** | Shifting normal, no transmission fault codes |

```mermaid
flowchart LR
    A[Diagnose:<br/>rest pressure] --> B[Drain &<br/>remove mechatronic]
    B --> C[Split TCU<br/>on the bench]
    C --> D[Replace sensor<br/>or send TCU out]
    D --> E[Reassemble<br/>& refit]
    E --> F[Fill & set level<br/>35–45 °C]
    F --> G[Clear faults<br/>check rest pressure]
    G --> H[Basic setting<br/>engine running]
    H --> I[Adaptation<br/>drive]
```

---

## 2. The fault

**Codes as read (034SPI app):**

| Module | Code | Status | Meaning |
| --- | --- | --- | --- |
| 02 Transmission | 10668 [P1736] Position sensor for clutch 2, electrical error | Confirmed | Clutch 2 pressure sensor drifted or failed |
| 01 Engine | 30713 [P068B] ECM/PCM power relay de-energized, performance too late | Not confirmed | Unrelated. Usually low battery voltage, a battery disconnect, or a module keeping the bus awake after shutdown. Clear it and chase it only if it returns |

**Why "position sensor" means "pressure sensor".** The DQ500 has no physical clutch position sensor. The TCU estimates each clutch's position from a pressure-travel model fed by two pressure sensors soldered onto the TCU's circuit board, one per clutch circuit ([ecu.eu](https://ecu.eu/pressure-displacement-sensor-dq381500-312.htm)). When the clutch 2 sensor drifts, the TCU sets 10668 / P173600 and drops into limp mode on the odd or even gears. ecu.eu also lists metal particles getting into a sensor's pressure chamber as one cause, which matters later in this guide.

**VW's official fix** for this exact code and symptom on 0DL and 0GC gearboxes is a new mechatronic unit ([Audi TSB 2058504/1](https://static.nhtsa.gov/odi/tsbs/2020/MC-10171334-0001.pdf)). The repairs below fix the same root cause for far less.

---

## 3. Confirm the diagnosis first

A bad sensor shows non-zero clutch pressure when nothing is pressurised.

1. Put a battery charger or maintainer on.
2. Ignition **on**, engine **off**, selector in **P**.
3. In **02 Transmission → live data**, read *Pressure of clutch 1 actual value* and *Pressure of clutch 2 actual value*.

| Reading at rest | Verdict | Source |
| --- | --- | --- |
| 0.00 bar on both | Sensors OK, look elsewhere | [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Either off by **±0.20 bar** or more | Sensor drift | [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Either at **−0.3 bar** or lower | Clear sensor failure | [Langwieser](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv) |

Also note your **TCU hardware part number**. Sensor kits fit Bosch units only.

After the repair, this car read **−0.01 bar** (clutch 1) and **−0.03 bar** (clutch 2):

<img src="images/01-clutch-pressure-at-rest.jpg" alt="Autophix 9610 live data: clutch 2 actual −0.03 bar, clutch 1 actual −0.01 bar, specified 0, engine speed 0" width="420">

---

## 4. Choose a repair path

All three paths start with the same removal job. They differ only in what happens to the TCU on the bench.

| Path | Approx. parts cost | Bench work | Upside | Risk |
| --- | --- | --- | --- | --- |
| **A. Replace the sensors yourself** | €249 for a Bosch pair with 4 seals ([Langwieser](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv)) | Open the sensor cover, swap the sensors, solder with high-temp solder | Cheapest, fastest | Fine soldering. Joints can crack with heat and vibration ([EV Clinic](https://evclinic.eu/product/dq381-dq500-tcu-repair/)). Bosch TCUs only |
| **B. Send the TCU out** | €375 incl. VAT at [EV Clinic](https://evclinic.eu/product/dq381-dq500-tcu-repair/); also [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) | Unbolt the TCU, ship it, refit it | Original software and coding kept; bench tested | Car off the road while it's away |
| **C. New mechatronic** | Highest | Swap the whole unit | VW's official fix | Needs dealer software, coding and component protection |

---

## 5. Parts and fluids

Run every part number through ETKA or a VW parts counter with your VIN. VW supersedes these often.

| Part | Part number | Qty | Confidence |
| --- | --- | --- | --- |
| DSG fluid | G 055 529 A2 (supersedes G 052 182 A2) | **8 L** (see below) | DQ500 |
| Oil filter cartridge | 0BH 325 183 B | 1 | DQ500 |
| Filter housing O-ring | N 910 845 01 | 1 | 0GC |
| Mechatronic cover (pan) with gasket | 0GC 325 201 H (later K / L), sold as fitting DQ500 and DQ381 | 1 | DQ500 / 0GC |
| Mechatronic-to-gearbox bolts | N 105 540 02 | 9 | DQ500 / 0GC |
| Mechatronic cover bolts | N 910 327 02 (VW TPI) or N 911 397 01 (0GC list) | 4 | **Check** |
| Connector seal in cover | 0GC 927 377 | 1 | 0GC |
| Connector retaining clip | Look up in ETKA | 1 | Single-use |
| Mechatronic drain plug + seal | N 106 379 01 (M12×1.5) + N 013 813 2 (12×17×1.5) | 1 each | 0GC |
| Main drain plug seal | N 043 809 2 | 1 | 0GC |
| Contact plate screws | Look up in ETKA | 12 | Single-use |
| Pressure sensor seals | Supplied with the sensor kit or TCU repair | 2–4 | Replace every time |
| Path A: Bosch clutch pressure sensors | Langwieser set (2 sensors, 4 seals) | 1 set | Bosch TCUs incl. 0DL |

### How much oil

Lubricant data from Olyslager, published by [Den Hartog](https://www.denhartogbv.com/productadvies/volkswagen-tiguan-tiguan-2-0-tsi-169-kw-4motion-pf-2017-tm-2020/) for the 2017–2020 Tiguan 2.0 TSI 4Motion, lists the 0DL at:

- **Service fill: 5.5 L**
- **Factory (dry) fill: 6.9–7.1 L**

With the mechatronic out you drain more than a normal service, so the refill lands between the two. **Buy 8 L.** The overflow sets the final level, not the quantity you pour in. The service kit bought for this job was advertised with 7 L but arrived with 6 L, which isn't enough margin for this job.

### Mechatronic drain plug washer

On the 0GC list the seal is a 12×17×1.5 mm flat ring for an M12×1.5 plug. In Australia, the **Tridon TSW011** (pair of copper washers for M12×1.5 sump plugs) is an off-the-shelf option. Its listing doesn't give the outer diameter or thickness, so compare it with your old washer in the shop. It should sit fully on the flat under the plug head without overhanging the seat.

---

## 6. Tools and scan tools

### Hand tools

| Tool | Used for |
| --- | --- |
| 14 mm hex | Main drain plug |
| 8 mm long hex | Overflow pipe inside the main drain hole |
| M8 triple-square (XZN), not Torx | Mechatronic drain plug |
| 24 mm socket | Oil filter housing |
| 10 mm socket | 4 mechatronic cover bolts |
| T30 Torx | 9 mechatronic bolts; 4 TCU screws |
| T20 Torx | 12 contact plate screws |
| Torque screwdriver, 1–10 Nm | Bench torques (2–8 Nm) |
| Torque wrench + angle gauge | Most fasteners are torque + angle |
| DSG fill pump with DQ500 adapter (VAS 6262A or equivalent) | Filling through the drain hole |
| Battery charger / maintainer | Diagnosis and basic settings |
| ESD strap or grounded mat, padded support box | Handling the TCU and mechatronic |
| Path A: temperature-controlled soldering station, high-temp solder, flux, braid, magnifier | Sensor swap |

**Flush a new hand pump into a clean glass jar before using it.** See [lessons learned](#10-lessons-learned).

### Scan tools

You need a tool that can read 02 live data **and** run transmission basic settings.

| Tool | Live data and faults | Basic setting | Notes |
| --- | --- | --- | --- |
| **Autophix 9610** | Yes | **Yes. Completed on this car** | Shows a generic "Error in communication" when the TCU rejects a function. Start the engine before entering the menu |
| 034SPI app (034Motorsport) | Read faults | Not found | Built for flashing, maps and logging |
| VCDS (Ross-Tech) | Yes | Yes | Only works with a Ross-Tech interface (HEX-V2 / HEX-NET). Won't run on other dongles |
| OBDeleven | Free plan | **PRO or ULTIMATE plan** | Check your values show on the free plan before paying |

---

## 7. Torque specs

| Fastener | Spec | New? | Confidence | Source |
| --- | --- | --- | --- | --- |
| TCU to hydraulic block, **short** screws 1 & 4 | 6 Nm → 8 Nm + 30° | – | DQ500 | [Actronics DQ500](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| TCU to hydraulic block, **long** screws 2 & 3 | 4.5 Nm → 5 Nm + 25° | – | DQ500 | [Actronics DQ500](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| Contact plate, 12 screws, in sequence 1→12 | 2 Nm → 3 Nm + 30° | Yes | DQ500 (a VW TPI fragment says 3 Nm + 45°: **Check**) | [Actronics DQ500](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| Mechatronic to gearbox, 9 bolts, in sequence | Hand-tight → 8 Nm → +45° | Yes | 0GC | [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Mechatronic cover (pan), 4 bolts, crosswise in stages | 8 Nm + 60° | Yes (cover too) | 0GC | [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Mechatronic drain plug | 10 Nm + 45° (0GC) **or** 20 Nm (older DQ500 source) | Seal | **Check** | [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm), [Q3 Owners Club](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/) |
| Main drain plug | 45 Nm | Seal | DQ500 / 0GC | [Q3 Owners Club](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/), [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Overflow pipe in main drain hole | Hand-tight (DQ381 family); 3 Nm (0GC) | – | Seat it, don't over-torque | [Unitronic](https://www.getunitronic.com/hardware/images/UH013-DR2/installations/UH013DR2_UNITRONIC_DQ501_TCU_INSTALLATION_GUIDE_REV0001.pdf), [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| Oil filter housing | 20 Nm | O-ring | **Check** (seller figure; plastic cracks if overtightened) | [STR](https://strperformance.com/en/dsg-box-drain-pack/12808-dsg-gearbox-oil-change-kit-for-dq500-dq400-and-dq400e-6-and-7-speed-models-oil-filter-seals-100-genuine-vw-audi-part.html) |

**Tightening patterns.** The numbered positions are only published as pictures. Open them on your phone at the bench:

- TCU screws 1–4: Actronics PDF Step 12, or the [ecu.eu image](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_12_.jpg)
- Contact plate 1–12: Actronics PDF Step 15, or the [ecu.eu image](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_15_.jpg). The PDF's text layer lists the labels as 12, 10, 9, 1, 11… That's where they sit on the page, not the order. Tighten 1→12 at each stage
- Mechatronic bolts 1–9: [ecu.eu image](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_einbauen.jpg)
- Cover bolts: [ecu.eu image](https://cdn1.ecu.de/im/1/6/r/cms/mechatronikoelwanne_aus-_und_einbauen_oben_rechts_.jpg). No numbered sequence is published; go diagonally, light contact → 8 Nm → +60°

**No sealant anywhere.** The mechatronic seats dry on its dowels, the cover seals with its own gasket, and the connector O-ring gets a light wipe of DSG fluid. Sealant squeezed out of a joint can break off into the oil and block the filter or the hydraulic passages.

---

## 8. Procedure

### 8.1 Prep, access and drain

Work with the car **level** and the gearbox at **room temperature**. A hot or cold box can lock the mechatronic onto its dowel pins.

Level matters most at the fill. Front ramps alone are fine for removal, but get all four corners at the same height before setting the oil level, because it's set by overflow.

1. Lift the car level. Selector in **P**, parking brake on, ignition off.
2. Disconnect the battery negative while you work on the connector and TCU.
3. Degrease the outside of the gearbox around the cover and connector before anything is opened.
4. Remove the belly pan and anything blocking the mechatronic cover. On top, remove the airbox to reach the filter housing and connector.
5. Drain:
   1. Main drain plug (14 mm hex)
   2. Overflow pipe inside the drain hole (8 mm hex)
   3. Mechatronic drain plug on the side of the case (M8 triple-square)
   4. Filter housing on top (24 mm); remove the old cartridge
6. Let it drain at least 4–5 minutes. Keep a sample: heavy metal glitter or a burnt smell points to clutch wear that a sensor repair won't fix.

### 8.2 Remove the cover and mechatronic

1. Remove the connector retaining clip (single-use), turn the locking ring anticlockwise and pull the plug forward.
2. Loosen the 4 cover bolts crosswise. Tap the cover free and **don't lever it**. Pull it straight off without tilting the connector passing through it.
3. Ground yourself. Unplug the input speed / clutch temperature sensor plug at the top of the board.
4. Loosen the 9 mechatronic bolts (T30) crosswise. Have a helper hold the unit before the last bolt comes out.
5. Ease it straight off the dowels. If it's stuck, the gearbox is too hot or cold: wait, don't force it.
6. Photograph its orientation, cover the gearbox opening, and carry the unit to a clean bench on padding.

### 8.3 Split the TCU from the hydraulic block (bench)

The mechatronic is three layers: a contact plate, the electrohydraulic control block, and the TCU with its pressure sensors ([Actronics DQ500](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf)).

```mermaid
flowchart TB
    subgraph S1["Steps 1–3: contact plate facing UP"]
        direction TB
        P1["Contact plate<br/>12 × T20 · front up 10 mm max"]
        B1["Electrohydraulic control block"]
        T1["TCU · sensors face DOWN<br/>no weight on this side"]
        P1 --- B1 --- T1
    end
    subgraph S2["Step 4: turned over, TCU facing UP"]
        direction TB
        T2["TCU with both pressure sensors<br/>4 × T30 · 1 & 4 short, 2 & 3 long"]
        B2["Electrohydraulic control block"]
        T2 --- B2
    end
    S1 -- flip --> S2
```

1. Set the unit **contact plate up** on padding. The sensors underneath must take no load.
2. Remove the 12 contact plate screws (discard them). Press the **front** up evenly with your thumbs, **no more than about 10 mm**, then the rear. Lift the plate off evenly.
3. Fold the connection tab sideways **less than 10°** until it clicks into its parked position.
4. Turn the unit over. Remove the 4 TCU screws (**1 & 4 short, 2 & 3 long**; keep them in order) and lift the TCU straight up. Note how the sensor seals sit, and bag the hydraulic block.

### 8.4 Replace the sensor or send the TCU out

**Path A (DIY).** Replace both sensors as a pair if you can; usually both read off.

1. ESD strap on, lint-free surface.
2. Release the sensor plate if fitted, pry open the sensor cover, and photograph each sensor's position.
3. Remove the old sensor, fit the new one **flush** on the board, and solder with high-temp solder. Clean off the flux.
4. Inspect every joint under magnification. A cold or cracked joint is the classic cause of the fault coming back.
5. Refit the cover and fit **new sensor seals**.

**Path B.** Pack the TCU so nothing presses on the sensors. Send it with the codes and your rest-pressure readings, and keep the hydraulic block bagged until it's back.

### 8.5 Reassemble and refit

Each joint closes only after its check passes.

| Check first | Then |
| --- | --- |
| Sensor seals seated, both dowel pins in | TCU onto block: short 6 → 8 Nm + 30°, long 4.5 → 5 Nm + 25° |
| Every valve contact tongue centred in its slot | Contact plate on, 12 **new** screws: 2 → 3 Nm + 30°, sequence 1→12 |
| Gearbox opening clean | Mechatronic onto dowels, 9 **new** bolts: hand-tight → 8 Nm → +45°, in sequence. Reconnect the speed/temp plug |
| Sealing face clean and dry, connector O-ring oiled | **New** cover and gasket, 4 **new** bolts crosswise: 8 Nm + 60°. **New** clip, bent side facing the gearbox |

Then refit the mechatronic drain plug with a new seal.

### 8.6 Fill and set the oil level

The DQ500 is filled from below through the main drain hole, and the level is set by the **overflow pipe** with the engine running at **35–45 °C**.

1. New filter cartridge and O-ring on top.
2. **Screw the overflow pipe back in, hand-tight, before filling.** Without it the gearbox drains as fast as you fill.
3. Reconnect the battery and put the charger on.
4. Screw the fill adapter into the drain hole and pump in about **5.5–6 L** of G 055 529 A2.
5. Set the level:

```mermaid
flowchart TD
    A["Oil below 45 °C, car level,<br/>engine idling, foot on brake"] --> B["Select P, R, N, D<br/>~10 s each, back to P, keep idling"]
    B --> C{"Oil temp<br/>35–45 °C?"}
    C -- "above 45 °C" --> X["Stop, let it cool, start again"]
    C -- yes --> D{"Open adapter:<br/>oil keeps running?"}
    D -- yes --> E["Let it run to a drip,<br/>fit plug, new seal, 45 Nm"]
    D -- "no / only a dribble" --> F["Add 0.5–1 L,<br/>engine running"]
    F --> D
```

VW's Elsa notes that a little oil dribbles out at first even when the level is low ([VWWatercooled, quoting Elsa](https://www.vwwatercooled.com/forum/vw-off-roaders/tiguan-5n-2007-2016/95902-question-about-dgs-oil-level?t=116514)). Wait for a steady flow.

**Overflow pipe colour.** The 0GC manual describes a beige pipe (back it out two turns for the check) and a red one (leave it in). **This car's pipe was black.** No public 0DL source covers black, and the Tiguan DQ500 Elsa excerpt sets the level with the pipe screwed in, so it was left in, hand-tight. The pipe's length sets the level, so if the gearbox has been serviced before, have a VW parts counter confirm the correct 0DL pipe for your VIN.

### 8.7 Electronics: check, relearn, adapt

Don't drive the car until the basic setting has completed.

```mermaid
flowchart TD
    A["Charger on · ignition ON, engine OFF"] --> B["Read & clear faults in all modules"]
    B --> C{"Clutch 1 & 2 actual<br/>≈ 0.00 bar?"}
    C -- "no, ±0.20 bar or more" --> Z["Stop: sensor or solder joint"]
    C -- yes --> D["Optional: Resetting of all adaptation values<br/>(ignition on, engine off)"]
    D --> E["START ENGINE first, then enter<br/>02 → Basic settings → Basic setting of transmission"]
    E --> F["In P · parking brake ON · foot on brake<br/>no throttle · oil 15–100 °C · don't interrupt"]
    F --> G{"Completed?"}
    G -- "aborted / codes / dropout" --> H["Clear codes · ignition off ≥30 s<br/>fix the condition · run again"]
    H --> E
    G -- yes --> I["Save: ignition off ≥10 s, then on<br/>clear codes, re-read 02"]
    I --> J["Adaptation drive"]
```

**Basic setting conditions** ([Actronics DQ500](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf), [Ross-Tech wiki](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_(DSG/0BH/0BT))):

- Engine idling, selector in **P**, electric parking brake **on**, **foot on the brake for the whole run**, no throttle
- Transmission oil 15–100 °C (some tools want 35–45 °C)
- No faults in the engine, ESP, parking brake, selector or energy management. P175F00 (basic setting not performed) doesn't block it
- Loud clunks and shifting noises are normal. Don't interrupt it unless it shows no progress for over a minute
- The TCU only stores what it learned at **ignition off**, so do the 10-second off before driving

The official sequence after a TCU repair is: check and correct the oil level, run the basic setting, then do an adaptation drive ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). Resetting adaptations first is recommended by sensor sellers, but if your tool rejects it, the basic setting is the essential step.

### 8.8 Adaptation drive

The basic setting teaches positions at standstill. The adaptation drive teaches each clutch's engagement under load. Clutch 1 runs the odd gears and reverse; clutch 2 runs the even gears.

1. **Manual mode.** Use every gear, **including reverse**, for at least **3 seconds** each.
2. **10 minutes in 5th or 7th** at **1,800–3,000 rpm** (clutch 1).
3. **10 minutes in 6th** at the same revs (clutch 2).
4. One brief full-throttle moment. High speed isn't needed.
5. Back in **D**, drive through all gears and do a reverse manoeuvre. If shifts are still rough, repeat the 10-minute runs.

Pass check, if your tool shows them: kiss-point counters **10C9** (clutch 1) and **10EA** (clutch 2) at **4 or more**.

---

## 9. What actually happened on the scan tool

Recorded with an **Autophix 9610** after the mechatronic went back in. Shared because most of these screens look alarming and none of them turned out to be a problem.

**1. Clutch pressures at rest: pass.** Clutch 2 −0.03 bar, clutch 1 −0.01 bar (photo in [section 3](#3-confirm-the-diagnosis-first)).

**2. P176F00 "Clutch 2 closes unintentionally"** before the basic setting. Expected: ecu.eu lists P175D, P175E, P176E and P176F after this kind of work as clutch adaptation deviations, not a faulty part. Clear them before the basic setting; any that won't clear can be cleared after it completes.

<img src="images/02-p176f00-clutch-2-closes.jpg" alt="Autophix: 02 fault codes, P176F00 Clutch 2 closes unintentionally" width="300">

**3. U110100 "Component protection active".** VW's anti-theft for modules. With the original TCU refitted, it was a leftover from the battery and module disconnect. Cleared, ignition cycled, and it **didn't come back**. If it returns immediately, only a dealer with an online factory tool can clear it.

<img src="images/03-u110100-component-protection.jpg" alt="Autophix: 02 fault codes, U110100 Component protection active" width="420">

**4. Basic settings menu.** The Autophix 9610 offers both functions under 02 Transmission → 05 Basic Settings.

<img src="images/04-basic-settings-menu.jpg" alt="Autophix: 05 Basic Settings menu showing Basic setting of transmission and Resetting of all adaptation values" width="420">

**5. "Error in communication with vehicle ECU".** Fault codes could still be read, so the link was fine. The TCU was **rejecting the function** because the engine wasn't running. **Start the engine first**, then go into the menu.

<img src="images/05-communication-error.jpg" alt="Autophix: Error in communication with vehicle ECU" width="420">

**6. P17D100 and P060700 during the first basic setting run.** P17D1 (clutch 1 maximum pressure exceeded) is documented as occurring sporadically or from an interrupted, incomplete basic setting. P0607 is the one to watch: ecu.eu ties P0607 with symptoms 10925 or 10926 to a complete mechatronic replacement. Both were **cleared, the ignition was cycled, and neither came back**, which points to the interrupted run, not the freshly soldered TCU. If P0607 returns on its own, inspect the solder joints and talk to a TCU repairer.

<img src="images/06-p17d100-clutch-1-pressure.jpg" alt="Autophix: P17D100 Clutch 1 pressure upper limit exceeded" width="420"> <img src="images/07-p060700-control-module.jpg" alt="Autophix: P060700 Control Module Performance" width="420">

**7. Second basic setting run: completed successfully.** Codes cleared, then the adaptation drive. Shifting normal.

---

## 10. Lessons learned

- **A new hand pump shed aluminium particles into the fresh oil.** Shiny glitter showed in the overflow on the first fill. Metal in the oil is exactly what can damage the pressure sensors, so the gearbox was drained and refilled with clean oil. Before using a new pump, run some fresh fluid through it into a clean glass jar. If you're unsure where glitter came from, run a magnet through the drained oil: aluminium won't stick, steel will, and steel means wear inside the gearbox.
- **Buy 8 L of fluid.** The service kit arrived 1 L short of what was advertised, and this job uses more than a normal service.
- **Start the engine before going into the basic setting menu.** Budget scanners show a generic communication error when the TCU refuses a routine.
- **Expect scary codes during the relearn.** P176F, U1101, P17D1 and P0607 all appeared and all cleared once the basic setting completed. Clear, cycle the ignition, and only worry about codes that come back on their own.
- **Keep a battery charger on** for the whole electronics phase.
- **No sealant**, and replace every single-use bolt, clip and seal.
- **The overflow pipe was black**, which matches neither colour described in the 0GC manual. It was left in, hand-tight.

---

## 11. Troubleshooting

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Mechatronic won't come off the dowels | Gearbox too hot or cold | Let it reach room temperature; never lever it |
| P175D / P175E / P176E / P176F after the first start | Old adaptations meeting correct pressures | Clear, run the basic setting. Not a part failure |
| P17D1 / P17D2 clutch maximum pressure exceeded | Interrupted or incomplete basic setting | Clear, repeat the basic setting under the exact conditions |
| U110100 component protection active | Leftover from a disconnect, or a genuinely unmatched module | Clear and cycle the ignition. If it returns at once, a dealer must clear it online |
| P0607 control module performance | Interrupted routine, or a real TCU problem (symptoms 10925/10926) | Clear and recheck without running anything. If it returns, check the TCU |
| Scanner: "Error in communication" on a function | TCU rejecting it (conditions not met) or a voltage dip | Charger on; start the engine before entering the menu; clear faults |
| Basic setting won't complete | Conditions, stored faults, low voltage | Fix and repeat, several times if needed. Then let it cool for several hours and retry. Still failing: clutches may be worn |
| 10668 returns, rest pressure not 0.00 bar | Sensor or solder joint not right | Recheck rest pressure; inspect joints or send the TCU out |
| Leak at the cover | Reused cover, gasket or bolts; sealant; dirty face | New parts, clean face, no sealant |

---

## 12. Follow-up checks

- Re-scan 02 after a few days of normal driving. 10668 / P1736 is the code that would come back if the repair wasn't right.
- Check the cover, both drain plugs and the filter housing for seepage the next day and again after a week.
- Clear the old engine code P068B and only chase it if it returns.
- Shifts can feel slightly off for the first few drives while the smaller adaptations finish.

---

## 13. Sources

- [Audi TSB 2058504/1 (via NHTSA)](https://static.nhtsa.gov/odi/tsbs/2020/MC-10171334-0001.pdf): P173500 / P173600 on 0DL and 0GC, official remedy
- [Actronics: DQ500 mechatronic disassembly and assembly (PDF)](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf): DQ500 bench procedure, TCU and contact plate torques, basic setting, adaptation drive
- [ecu.eu: DQ381 / DQ500 technical workshop information](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm): diagnosis thresholds, removal and installation (from VW erWin, 0GC), fill and level check, fault code guidance
- [ecu.eu: pressure-displacement sensor DQ381/500](https://ecu.eu/pressure-displacement-sensor-dq381500-312.htm): why the "position sensor" code means the pressure sensor
- [Unitronic: DQ381-family TCU installation guide (PDF)](https://www.getunitronic.com/hardware/images/UH013-DR2/installations/UH013DR2_UNITRONIC_DQ501_TCU_INSTALLATION_GUIDE_REV0001.pdf): in-car fastener counts, tools, 0GC part numbers, hand-tight fill tube
- [Ross-Tech wiki: DQ500 (0BH/0BT) basic setting](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_(DSG/0BH/0BT)): basic setting procedure for the DQ380/381/500 family
- [Ross-Tech wiki: Component Protection active](https://wiki.ross-tech.com/wiki/index.php/U1101)
- [Q3 Owners Club: DQ500 service info](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/): drain tools and torques (forum post)
- [VWWatercooled: DQ500 oil level, quoting Elsa](https://www.vwwatercooled.com/forum/vw-off-roaders/tiguan-5n-2007-2016/95902-question-about-dgs-oil-level?t=116514)
- [Den Hartog / Olyslager: Tiguan 2.0 TSI 4Motion lubricant data](https://www.denhartogbv.com/productadvies/volkswagen-tiguan-tiguan-2-0-tsi-169-kw-4motion-pf-2017-tm-2020/): 0DL service and factory fill
- [Langwieser: Bosch pressure sensor set](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv) and [mechatronic cover 0GC 325 201 H](https://www.langwieser-performance.com/products/mechatronic-7-speed-dsg-cover-with-seal-0gc325201h-dq500-dq381)
- [STR Performance: DQ500 fluid and filter kit](https://strperformance.com/en/dsg-box-drain-pack/12808-dsg-gearbox-oil-change-kit-for-dq500-dq400-and-dq400e-6-and-7-speed-models-oil-filter-seals-100-genuine-vw-audi-part.html)
- [EV Clinic: DQ381 / DQ500 TCU repair](https://evclinic.eu/product/dq381-dq500-tcu-repair/)
- [Supercheap Auto: Tridon TSW011](https://www.supercheapauto.com.au/p/tridon-tridon-oil-drain-plug-washer-pair-tsw011/626603.html)
- [OBDeleven: Basic settings](https://obdeleven.com/features/features-basic-settings) and [Live data](https://obdeleven.com/features/live-data) plan requirements
- [Ross-Tech HEX-V2](https://ross-tech.com/vcds/hex-v2.php): VCDS licence built into the interface

All diagrams are original schematics showing order and orientation, not traced from VW artwork. Scanner photos are from this repair.
