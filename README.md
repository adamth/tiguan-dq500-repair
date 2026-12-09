# VW Tiguan DQ500 (0DL) DSG: fixing the clutch 2 pressure sensor fault (10668 / P1736)

I fixed this fault on my **2017 VW Tiguan 2.0 TSI 4Motion** (7-speed wet-clutch DSG, gearbox code **0DL**) at home. I replaced the clutch pressure sensors on the gearbox control unit, then ran the basic setting with a cheap scan tool. When I started, I couldn't find one place that explained my options, what parts I needed, and where the scan tool menus were. This is the guide I wanted a week ago.

> [!WARNING]
> I'm not a mechanic, and this isn't a factory manual. I cross-checked everything against the public sources at the bottom, but not against VW's 0DL repair manual (erWin), which needs a paid login. Torques marked **0GC** come from the closely related DQ381 gearbox. Work on your car at your own risk.

**Contents:** [Is this your problem?](#is-this-your-problem) · [Your options](#your-options) · [What I did](#what-i-did) · [Parts and fluid](#parts-and-fluid) · [Tools and scan tool](#tools-and-scan-tool) · [Torque specs](#torque-specs) · [Step by step](#step-by-step) · [Scan tool steps (Autophix 9610)](#scan-tool-steps-autophix-9610) · [Codes you'll probably see](#codes-youll-probably-see) · [Tips I wish I'd known](#tips-i-wish-id-known) · [Sources](#sources)

---

## Is this your problem?

You're probably in the right place if:

- The gearbox has gone into limp mode, or only some gears work (odd or even)
- The transmission module shows **10668 [P1736 / P173600] "Position sensor for clutch 2, electrical error"** (or 10666 / P1735 for clutch 1)

**"Position sensor" really means pressure sensor.** The DQ500 has no physical clutch position sensor. The gearbox control unit (TCU) works out each clutch's position from two pressure sensors soldered onto its circuit board, one per clutch ([ecu.eu](https://ecu.eu/pressure-displacement-sensor-dq381500-312.htm)). When one drifts, you get this code.

### Check it before you take anything apart

With a scan tool: ignition **on**, engine **off**, selector in **P**. Open the transmission live data and find **Pressure of clutch 1 actual value** and **Pressure of clutch 2 actual value**. Nothing is pressurised, so both should read about zero.

| Reading at rest | What it means |
| --- | --- |
| About 0.00 bar on both | Sensors are fine, look elsewhere |
| Either one off by **±0.20 bar** or more | Sensor drifting: this guide applies |
| Either at **−0.3 bar** or lower | Clear sensor failure |

Thresholds from [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) and [Langwieser](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv). This is what mine read **after** the repair:

<img src="images/01-clutch-pressure-at-rest.jpg" alt="Autophix 9610 Datastream: Pressure of clutch 2 actual value −0.03 bar, clutch 1 actual value −0.01 bar, specified values 0, engine speed 0" width="420">

---

## Your options

Every option starts with the same job: drain the gearbox and remove the mechatronic unit (the gearbox's hydraulic block and control unit, under a cover on the side of the box). They differ in what you do with the control unit once it's out.

| Option | Rough cost | What's involved | Good if |
| --- | --- | --- | --- |
| **A. Replace the sensors yourself** (what I did) | Sensors from about A$110–410 a pair, depending on brand. My LuK pair was A$279 plus A$19.99 shipping | Split the control unit off the mechatronic and swap the sensors on its board | You're comfortable with fine soldering |
| **B. Send the control unit away** | About A$615 at [EV Clinic](https://evclinic.eu/product/dq381-dq500-tcu-repair/), plus postage to Europe and back; [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) also does it | Remove it and post it; they replace and test the sensors | You don't want to solder. Your original software and coding stay |
| **C. Dealer: new mechatronic** | By far the most expensive | VW's official fix ([Audi TSB 2058504/1](https://static.nhtsa.gov/odi/tsbs/2020/MC-10171334-0001.pdf)) | You want the by-the-book repair |

Prices are in AUD, converted from euros at about A$1.64 per euro (December 2026), so check current prices. Sensor kits only fit control units made by **Bosch**. Check the part number on yours before buying.

---

## What I did

| | |
| --- | --- |
| **Repair** | Option A: replaced **both** clutch pressure sensors with a **LuK TFPS0000375** pair |
| **Replaced** | Oil filter **and its O-ring**; washers on **both** drain plugs |
| **Reused** | Both drain plugs, all bolts and screws, the mechatronic cover and its gasket |
| **Oil** | Just under **5.5 L** to refill |
| **Scan tool** | Autophix 9610, a cheap handheld. It read live data and fault codes and ran the basic setting |
| **Result** | Basic setting completed, adaptation drive done, shifting normal, no fault codes |

VW calls for new bolts, screws and a new cover and gasket (see [Parts and fluid](#parts-and-fluid)). I reused mine and had no leaks after the first drives. New parts are the by-the-book choice.

---

## Parts and fluid

Check part numbers against your VIN with a VW parts counter. VW supersedes them often.

| Part | Part number | What VW specifies | What I did |
| --- | --- | --- | --- |
| Clutch pressure sensors | **LuK TFPS0000375** (pair), listed against VW 0DE927711A / 0DE927711B. Bosch originals are listed as SMP132-532 | Replace as a pair | **LuK TFPS0000375 pair** from LRI Autoparts: A$279 plus A$19.99 shipping |
| Sensor seals | Come with the sensors | New | New |
| DSG fluid | G 055 529 A2 (or an equivalent that meets the spec) | – | Penrite DCT fluid from DIY Motorsport's DQ500 service kit. Just under 5.5 L |
| **Oil filter** | 0BH 325 183 B | New | **Replaced** |
| **Oil filter O-ring** | N 910 845 01 (0GC number) | New | **Replaced** |
| Main drain plug washer | N 043 809 2 (0GC number) | New | Replaced |
| Mechatronic drain plug washer | N 013 813 2: 12 × 17 × 1.5 mm, M12 × 1.5 plug (0GC numbers) | New | Replaced |
| Drain plugs | – | Reuse is normal | Reused |
| Mechatronic cover with gasket | 0GC 325 201 H (later K / L) | New | Reused |
| Mechatronic bolts (9) | N 105 540 02 | New (torque + angle) | Reused |
| Cover bolts (4) | Check ETKA | New (torque + angle) | Reused |
| Contact plate screws (12) | Check ETKA | New | Reused |

**Don't skip the oil filter O-ring.** A lot of videos change the filter cartridge and never mention the O-ring on the housing. Replace both.

**Drain plug washer in Australia:** the Tridon **TSW011** (copper, M12 × 1.5) is an off-the-shelf option for the mechatronic drain plug. Hold it against your old washer in the shop to check the size.

### How much oil

My refill took **just under 5.5 L**. That matches the published **service fill of 5.5 L** for the 0DL. The factory (dry) fill is **6.9–7.1 L** ([Olyslager data via Den Hartog](https://www.denhartogbv.com/productadvies/volkswagen-tiguan-tiguan-2-0-tsi-169-kw-4motion-pf-2017-tm-2020/)). The overflow sets the final level, not the amount you pour in. Buy 6–7 L so you don't run short mid-fill. If you have to drain and refill again (I did, see [Tips](#tips-i-wish-id-known)), you'll need another full fill.

I bought the **DSG Transmission Service Kit (DQ500)** from DIY Motorsport, Penrite Plus option, for **A$225 plus A$25 shipping**. The listing said 7 L, but mine arrived with 6 L. That's enough for one refill, but not if you have to redo it.

---

## Tools and scan tool

### Hand tools

| Tool | For |
| --- | --- |
| 14 mm hex | Main drain plug |
| 8 mm long hex | Overflow pipe inside the main drain hole |
| M8 triple-square (XZN), not Torx | Mechatronic drain plug |
| 24 mm socket | Oil filter housing (on top of the gearbox) |
| 10 mm socket | 4 mechatronic cover bolts |
| T30 Torx | 9 mechatronic bolts, 4 control unit screws |
| T20 Torx | 12 contact plate screws |
| Torque screwdriver (1–10 Nm) | The small bench torques |
| Torque wrench and angle gauge | Most bolts are torque plus angle |
| Fill hose with a DQ500 drain-hole adapter, plus a hand pump **or** the [bottle trick](#filling-without-a-pump-the-bottle-trick). **Not** the Penrite Little Mate | Filling from underneath |
| Soldering station, high-temp solder, flux, magnifier | Swapping the sensors (option A) |
| Trolley jack and **4 jack stands** (what I used), or 2 front ramps | Room underneath. See [Getting the car up](#getting-the-car-up) |
| Battery charger or maintainer | Keeps the voltage up for the scan tool work |
| Something padded to rest the mechatronic on | The sensors face down and mustn't take any weight |

**The bit socket sets I bought.** All from Amazon Australia, about A$25 each, and all did the job well. Between them they cover every Torx, hex and triple-square fitting in this repair:

| Set | Covers | Price paid |
| --- | --- | --- |
| WORKPRO 13-piece Torx bit socket set (T8–T60) | T20 contact plate screws, T30 mechatronic bolts and control unit screws | A$25.49 |
| MIXPOWER 13-piece hex bit socket set | Hex fittings: overflow pipe and main drain plug | A$25.47 |
| CASOMAN 10-piece triple-square (XZN) bit socket set, M4–M18 | M8 triple-square mechatronic drain plug | A$26.67 |

**Torque wrenches:** I used a **HORUSDY 1/4", 3/8" and 1/2" drive click torque wrench set** with case, from eBay for **A$109.99**. Three wrenches cover everything from the small bench screws to the 45 Nm drain plug. Check the bottom of the 1/4" wrench's range before you start. Many 1/4" click wrenches start around 2.3 Nm, just above the 2 Nm first stage of the contact plate screws. If yours does, use a torque screwdriver for that stage.

### The scan tool: what it needs to do

Whatever you use, it has to:

1. **Read live data** from the transmission module (the clutch pressure values above, plus transmission oil temperature for the fill)
2. **Read and clear fault codes**
3. **Run the transmission basic setting.** This one rules out most cheap readers

| Tool | Notes |
| --- | --- |
| **Autophix 9610** (what I used) | Cheap handheld. Did all three. Menus are [below](#scan-tool-steps-autophix-9610) |
| VCDS (Ross-Tech) | Well documented, but only works with a Ross-Tech cable (HEX-V2 / HEX-NET) |
| OBDeleven | Live data on the free plan; **basic settings need a PRO or ULTIMATE plan** |
| 034SPI app | Read my codes, but I found no sign it can run the basic setting |

**About the Autophix:** the most frustrating part of this job was finding no information online for my specific tool. Almost every guide assumes VCDS or OBDeleven, and nobody seems to have written about this cheap scanner, so I couldn't tell beforehand whether it could do the basic setting. It can. The exact screens I used are below.

---

## Torque specs

Every bolt in the job, in the order you'll tighten them on the way back together. Where there are two stages, take **every** bolt in the group to stage 1 before starting stage 2. "+30°" means turn a further 30° after reaching the torque, so use an angle gauge.

| # | Fastener | Qty | Tool | Torque | Order | Source |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Control unit to hydraulic block, **short** screws (1 and 4) | 2 | T30 | Stage 1: **6 Nm**<br>Stage 2: **8 Nm + 30°** | Back in their original holes | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 2 | Control unit to hydraulic block, **long** screws (2 and 3) | 2 | T30 | Stage 1: **4.5 Nm**<br>Stage 2: **5 Nm + 25°** | Back in their original holes | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 3 | Contact plate screws | 12 | T20 | Stage 1: **2 Nm**<br>Stage 2: **3 Nm + 30°** | 1 → 12 at each stage ([picture](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_15_.jpg)) | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 4 | Mechatronic to gearbox | 9 | T30 | Hand-tight, then **8 Nm**, then **+45°** | Numbered sequence ([picture](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_einbauen.jpg)) | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 5 | Mechatronic cover (pan) | 4 | 10 mm | **8 Nm + 60°** | Diagonally, in stages | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 6 | Mechatronic drain plug (side of the case) | 1 | M8 triple-square | **10 Nm + 45°** (what I used, no leaks). An older DQ500 forum post says 20 Nm | – | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm); [Q3 OC](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/) |
| 7 | Oil filter housing (top of the gearbox) | 1 | 24 mm | **20 Nm**. It's plastic, so don't overdo it | – | [STR](https://strperformance.com/en/dsg-box-drain-pack/12808-dsg-gearbox-oil-change-kit-for-dq500-dq400-and-dq400e-6-and-7-speed-models-oil-filter-seals-100-genuine-vw-audi-part.html) |
| 8 | Overflow pipe (inside the main drain hole) | 1 | 8 mm hex | **Hand-tight**, no more than 3 Nm | Before you start filling | [Unitronic](https://www.getunitronic.com/hardware/images/UH013-DR2/installations/UH013DR2_UNITRONIC_DQ501_TCU_INSTALLATION_GUIDE_REV0001.pdf), [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 9 | Main drain plug | 1 | 14 mm hex | **45 Nm** | After the level is set | DQ500 and 0GC, [Q3 OC](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/), [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |

**DQ500** = published for this gearbox. **0GC** = published for the closely related DQ381, which uses the same control unit and layout; confirm in VW's 0DL manual if you can.

The belly pan, airbox and any trim you removed for access aren't torque-critical. Just do them up snug.

The bolt numbering is only published as pictures. Have these open at the bench: [control unit screws](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_12_.jpg) · [contact plate](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_15_.jpg) · [mechatronic bolts](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_einbauen.jpg) · [cover bolts](https://cdn1.ecu.de/im/1/6/r/cms/mechatronikoelwanne_aus-_und_einbauen_oben_rechts_.jpg). The [Actronics PDF](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) has the same pictures (Steps 12 and 15).

**No sealant anywhere.** The cover seals with its own gasket, and the connector O-ring just gets a wipe of DSG fluid.

---

## Step by step

```mermaid
flowchart LR
    A[Check rest<br/>pressures] --> B[Drain] --> C[Remove<br/>mechatronic] --> D[Swap sensors<br/>on the bench] --> E[Refit] --> F[Refill &<br/>set level] --> G[Basic<br/>setting] --> H[Adaptation<br/>drive]
```

### Getting the car up

You need room underneath to drop the mechatronic, and the car has to be **level** when you set the oil level at the end. I wasn't sure at first whether I even needed to lift it.

**What I did:** a trolley jack and **4 jack stands** for the drain, the mechatronic work and the first fill. Then I **lowered the car onto flat ground** to run the engine and set the final oil level. I didn't want to start the car and run through the gears while it was sitting on stands.

**A cheaper way that should work (I haven't tried the ramps part):**

1. Instead of stands, drive the front onto **2 ramps** for the drain, the mechatronic work and the first fill. Chock the rear wheels, and put stands under the front jacking points as a backup before you go under.
2. Pump in about 5.5 L. A little over is fine. Refit the main drain plug.
3. Get the car off the ramps onto **flat, level ground**. Rolling it back off in **N** with your foot on the brake is better than driving it, because driving before the oil level and basic setting are done can log clutch codes. They clear after the basic setting anyway.
4. Set the level on the ground, the same way I did, as in [step 6](#6-refill-and-set-the-oil-level): engine idling, gears cycled, and at 35–45 °C reach under and open the drain plug. Because you started slightly over, extra oil just runs out until it drips. You shouldn't need to pump more in while lying under the car.

Leave the belly pan off until the level is set. Clearance on the ground is tight, but you only need an arm, a hex key and a shallow tray under the drain plug.

### 1. Prep and drain

Work with the gearbox at room temperature. A hot or cold box can make the mechatronic stick on its locating pins.

1. Car in **P**, parking brake on. Clean the outside of the gearbox around the cover and connector before opening anything.
2. Remove the belly pan and anything in front of the mechatronic cover. On top, remove the airbox to reach the oil filter housing.
3. Drain in this order:
   1. Main drain plug, underneath (14 mm hex)
   2. The **overflow pipe** screwed inside that hole (8 mm hex). Most of the oil only comes out once it's removed
   3. Mechatronic drain plug on the side of the case (M8 triple-square)
   4. Oil filter housing on top (24 mm). Pull out the old filter
4. Let it drain 5 minutes or so.

### 2. Remove the mechatronic

1. Unplug the main gearbox connector: pull out its retaining clip, turn the ring anticlockwise, and pull it forward.
2. Undo the 4 cover bolts diagonally. Tap the cover loose rather than levering it, and pull it straight off so the connector passing through it isn't bent. More oil comes out here.
3. Unplug the small sensor plug at the top of the circuit board.
4. Undo the 9 mechatronic bolts (T30) diagonally. Have someone hold the unit before the last one comes out.
5. Ease it straight off its pins, take a photo of which way round it goes, and cover the hole in the gearbox.

### 3. Split the control unit off (on the bench)

The mechatronic is three layers: a contact plate, the hydraulic block, and the control unit with the sensors.

```mermaid
flowchart TB
    subgraph S1["Contact plate facing UP (steps 1–3)"]
        direction TB
        P1["Contact plate · 12 × T20"]
        B1["Hydraulic block"]
        T1["Control unit · sensors face DOWN<br/>rest it on padding"]
        P1 --- B1 --- T1
    end
    subgraph S2["Turned over, control unit facing UP (step 4)"]
        direction TB
        T2["Control unit · 4 × T30<br/>1 & 4 short, 2 & 3 long"]
        B2["Hydraulic block"]
        T2 --- B2
    end
    S1 -- flip --> S2
```

1. Rest the unit **contact plate up** on padding. The sensors underneath must not take any weight.
2. Undo the 12 contact plate screws. Lift the **front** of the plate evenly with your thumbs, **no more than about 10 mm**, then the back, and lift it off.
3. Fold the connection tab sideways (less than 10°) until it clicks out of the way.
4. Turn the unit over. Undo the 4 control unit screws (**1 and 4 are short, 2 and 3 are long**, so keep them in order) and lift the control unit straight up.

### 4. Replace the sensors

1. Ground yourself (an ESD strap is ideal) and work on a clean surface.
2. Open the sensor cover and photograph how each sensor sits.
3. Remove the old sensors. Fit the new ones **flat against the board** and solder them with high-temperature solder.
4. Check every joint under a magnifier. A dull or cracked joint is how this fault comes back.
5. Close the cover and fit the **new sensor seals**.

### 5. Put it back together

| Check first | Then |
| --- | --- |
| Sensor seals seated, both locating pins in | Control unit onto the block: short screws 6 Nm, then 8 Nm + 30°; long screws 4.5 Nm, then 5 Nm + 25° |
| Every valve contact tongue sits centred in its slot | Contact plate on, 12 screws in order 1→12: 2 Nm, then 3 Nm + 30° |
| Hole in the gearbox is clean | Mechatronic onto its pins, 9 bolts: hand-tight, 8 Nm, then +45°. Reconnect the small sensor plug |
| Sealing face clean and dry, connector O-ring wiped with DSG fluid | Cover on, 4 bolts diagonally: 8 Nm + 60°. Clip the connector back on |

Then refit the mechatronic drain plug with a new washer.

### 6. Refill and set the oil level

The DQ500 is filled from **underneath** through the main drain hole. The overflow pipe sets the level with the engine running.

1. Fit the **new oil filter and new O-ring** on top.
2. **Screw the overflow pipe back in, hand-tight.** Without it, the oil runs straight back out.
3. Screw the fill adapter into the drain hole and pump in about **5–5.5 L**. I used the [bottle trick](#filling-without-a-pump-the-bottle-trick) below instead of a pump.
4. The car must be **level**. I lowered it back onto flat ground for this, so I wasn't running the engine and selecting gears on stands (see [Getting the car up](#getting-the-car-up)). With the front up on ramps you'll set the wrong level.
5. Set the level:

```mermaid
flowchart TD
    A["Engine idling, foot on the brake<br/>oil below 45 °C to start"] --> B["Select P, R, N, D for ~10 s each<br/>back to P, leave it idling"]
    B --> C{"Transmission oil temp<br/>35–45 °C?"}
    C -- "over 45 °C" --> X["Stop, let it cool, start again"]
    C -- yes --> D{"Open the adapter:<br/>does oil keep running?"}
    D -- yes --> E["Let it run down to a drip<br/>fit the plug, new washer, 45 Nm"]
    D -- "no, or just a dribble" --> F["Add 0.5 L with the engine running"]
    F --> D
```

Watch the transmission oil temperature in the scan tool's live data. A little oil dribbles out at first even when the level is low ([VW Elsa, quoted here](https://www.vwwatercooled.com/forum/vw-off-roaders/tiguan-5n-2007-2016/95902-question-about-dgs-oil-level?t=116514)), so wait for a steady flow.

#### Filling without a pump: the bottle trick

**Avoid the Penrite Little Mate pump (EQLMP).** Mine was brand new and pumped masses of metal flakes straight into the fresh oil. You can see the glitter through the whole pan here, and I had to drain it all and start again. It's junk: don't let one near a DSG.

<img src="images/06-metal-flakes-from-pump.jpg" alt="Drain pan of fresh DSG fluid full of fine glittering metal flakes from a new hand pump" width="420">

What worked instead, for essentially nothing:

1. Drill **two holes** in the lid of one of the oil bottles.
2. Push the **fill hose** through one hole **all the way to the bottom** of the bottle. The other end goes to the adapter in the gearbox drain hole.
3. Put an **air compressor blow gun** into the other hole and blow gently. The air pressure on top of the oil pushes it up the hose and into the gearbox.
4. Swap to the next bottle when it's empty.

<img src="images/07-compressed-air-bottle-fill.jpg" alt="DSG fluid bottle with two holes drilled in the lid: a clear fill hose going to the bottom and a compressor blow gun in the second hole" width="320">

Keep it gentle: a plastic bottle can split under full compressor pressure. Use the trigger lightly or turn the regulator right down, and don't seal the air hole tightly, so the gap lets extra pressure escape. Keep the blow gun's tip above the oil so you're not bubbling compressor air through it, and wear eye protection.

---

## Scan tool steps (Autophix 9610)

Don't drive the car until the basic setting has completed. Keep a **battery charger** connected the whole time.

Open the **transmission control unit** (VW address 02). The screens I used inside it were **Read Fault Codes**, **Datastream** (live data) and **Basic Settings**. Titles on my tool: *02-Read Fault Codes*, *Datastream*, *05-Basic Settings*.

**1. Check the new sensors (ignition on, engine off, in P).**
In **Datastream**, the clutch pressure values are near the end of the list (items 36–40 of 41 on my car). Both actual values should be within a few hundredths of 0 bar. See the photo [above](#check-it-before-you-take-anything-apart).

**2. Clear all fault codes.** Seeing codes at this stage is normal. See [Codes you'll probably see](#codes-youll-probably-see).

**3. Basic Settings: start the engine first.**
**05-Basic Settings** has two options: **Basic setting of transmission** and **Resetting of all adaptation values**.

<img src="images/04-basic-settings-menu.jpg" alt="Autophix 05-Basic Settings menu: Basic setting of transmission, Resetting of all adaptation values" width="420">

If you select a function and the conditions aren't met, the Autophix doesn't tell you why. It shows this generic error, even though fault codes still read fine:

<img src="images/05-communication-error.jpg" alt="Autophix: Error in communication with vehicle ECU, check ignition, tester connection and battery" width="420">

For me, that happened when I tried the basic setting with only the ignition on. **Start the engine, then go into the menu.**

**4. Run "Basic setting of transmission".**

- Engine idling, selector in **P**, electric parking brake **on**
- **Foot on the brake for the entire run**, no throttle
- Oil above 15 °C (it will be after setting the level)
- Don't touch anything until it says it's finished. **Loud clunks and shifting noises are normal**, as it learns each gear against the parking lock

My first run threw two codes and didn't finish cleanly. I cleared them, cycled the ignition, and ran it again, and the second run completed successfully. If yours fails, repeat it. If it keeps failing, let the gearbox cool for a few hours and try again ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)).

**5. Save it.** Ignition off, wait at least 10 seconds, ignition on. The control unit only stores what it learned when the ignition goes off. Then clear codes and read again.

### Adaptation drive

The basic setting teaches the gearbox positions while the car stands still. This drive teaches each clutch to engage under load (clutch 1 runs the odd gears and reverse, clutch 2 the even gears).

1. In **manual mode**, use every gear, **including reverse**, for at least 3 seconds each.
2. Drive **10 minutes in 5th or 7th** at **1,800–3,000 rpm**.
3. Drive **10 minutes in 6th** at the same revs.
4. Give it full throttle once, briefly.
5. Back in **D**, drive through all the gears and check the shifts. If they're still rough, repeat the 10-minute runs.

Source: [Actronics DQ500 instructions](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf).

---

## Codes you'll probably see

All of these showed up on my car during the relearn, and none turned out to be a problem. Clear them, cycle the ignition, and only worry about codes that come back on their own.

| Code | When | What it means |
| --- | --- | --- |
| P175F00 Basic setting not performed | Before the basic setting | Expected. Doesn't block the basic setting |
| P176F00 Clutch 2 closes unintentionally (also P175D, P175E, P176E) | First start after the repair | The gearbox's stored clutch values don't match the new sensor yet. Not a faulty part ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). Clears after the basic setting |
| U110100 Component protection active | After reconnecting everything | Leftover from the disconnect when you refit your original control unit. Mine cleared and didn't return. If it comes straight back, only a dealer can clear it |
| P17D100 Clutch 1 pressure upper limit exceeded | During a basic setting that didn't finish | Caused by an interrupted or incomplete basic setting ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). Clear and run it again |
| P060700 Control module performance | Same run | Mine was a one-off. **If it keeps coming back** after clearing, recheck your solder joints or talk to a control unit repairer |
| 10668 / P1736 returns days later | After driving | The sensor or a solder joint isn't right. Recheck the rest pressures |

---

## Tips I wish I'd known

- **Don't use the Penrite Little Mate pump.** My brand-new one put masses of metal flakes into the fresh oil, so I had to drain it and refill with clean oil. Metal in the oil is one of the things that kills these sensors. Either pump some fluid into a clean glass jar first and check it, or skip the pump and use the [compressed-air bottle trick](#filling-without-a-pump-the-bottle-trick).
- **Replace the oil filter O-ring, not just the filter.**
- **My overflow pipe was black.** The manual for the related 0GC gearbox describes beige and red pipes with different instructions, but nothing covers a black one. I left it screwed in hand-tight and set the level as above.
- **Start the engine before going into Basic Settings.** Cheap scan tools show a generic communication error when the gearbox refuses a function.
- **Keep a battery charger on** for all of the scan tool work.
- **No sealant**, anywhere.
- **Expect scary codes** during the relearn. They clear.

### Afterwards

- Re-scan the transmission after a few days of normal driving. 10668 / P1736 is the code that would come back if the repair didn't take.
- Check the cover, both drain plugs and the filter housing for leaks after the first few drives, and again a week later.
- Shifts can feel slightly off for the first few drives while the smaller adaptations finish.

---

## Sources

- [Actronics: DQ500 mechatronic disassembly and assembly (PDF)](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf): bench procedure, control unit and contact plate torques, basic setting, adaptation drive
- [ecu.eu: DQ381 / DQ500 technical workshop information](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm): diagnosis, removal and refit, fill and level, fault codes (based on VW erWin, 0GC)
- [ecu.eu: why the "position sensor" code means the pressure sensor](https://ecu.eu/pressure-displacement-sensor-dq381500-312.htm)
- [Audi TSB 2058504/1 (via NHTSA)](https://static.nhtsa.gov/odi/tsbs/2020/MC-10171334-0001.pdf): VW's official fix for this code
- [Unitronic: DQ381-family control unit installation guide (PDF)](https://www.getunitronic.com/hardware/images/UH013-DR2/installations/UH013DR2_UNITRONIC_DQ501_TCU_INSTALLATION_GUIDE_REV0001.pdf): fastener counts, tools, 0GC part numbers
- [Ross-Tech wiki: DQ500 basic setting](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_(DSG/0BH/0BT)): basic setting conditions for this gearbox family
- [Olyslager data via Den Hartog: Tiguan 2.0 TSI 4Motion](https://www.denhartogbv.com/productadvies/volkswagen-tiguan-tiguan-2-0-tsi-169-kw-4motion-pf-2017-tm-2020/): 0DL oil capacities
- [VWWatercooled: DQ500 oil level, quoting VW Elsa](https://www.vwwatercooled.com/forum/vw-off-roaders/tiguan-5n-2007-2016/95902-question-about-dgs-oil-level?t=116514)
- [Q3 Owners Club: DQ500 service info](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/): drain tools and torques
- [Langwieser: Bosch sensor set](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv) · [EV Clinic: control unit repair](https://evclinic.eu/product/dq381-dq500-tcu-repair/)
- [STR Performance: DQ500 fluid and filter kit](https://strperformance.com/en/dsg-box-drain-pack/12808-dsg-gearbox-oil-change-kit-for-dq500-dq400-and-dq400e-6-and-7-speed-models-oil-filter-seals-100-genuine-vw-audi-part.html) · [Tridon TSW011](https://www.supercheapauto.com.au/p/tridon-tridon-oil-drain-plug-washer-pair-tsw011/626603.html)
- [OBDeleven: Basic settings plans](https://obdeleven.com/features/features-basic-settings) · [Ross-Tech HEX-V2](https://ross-tech.com/vcds/hex-v2.php)

Diagrams are my own schematics. Photos are from my repair.
