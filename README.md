# VW Tiguan DQ500 (0DL) DSG: fixing the clutch 2 pressure sensor fault (10668 / P1736)

I fixed this fault on my **2017 VW Tiguan 2.0 TSI 4Motion** (7-speed wet-clutch DSG, gearbox code **0DL**) at home. I replaced the two clutch pressure sensors on the gearbox control unit, refilled the gearbox, and ran the basic setting with a cheap handheld scan tool. It worked, and the car shifts normally again.

When I started, I couldn't find one place that explained my options, what parts I needed, how much oil it takes, or where the scan tool menus were. This is the guide I wanted a week ago.

**Can you do it yourself?** I think so. If you have garage space, patience and attention to detail, this fix is very achievable.

> [!WARNING]
> I'm not a mechanic, and this isn't a factory manual. I cross-checked everything against the public sources at the bottom, but not against VW's 0DL repair manual (erWin), which needs a paid login. Torques marked **0GC** come from the closely related DQ381 gearbox. Work on your car at your own risk.

> [!TIP]
> **Printable torque sheet:** [`dq500-torque-reference.pdf`](dq500-torque-reference.pdf) has every torque, tool size and key spec on one page for the garage.

## Contents

1. [Is this your problem?](#is-this-your-problem)
2. [Your options](#your-options)
3. [What I did](#what-i-did)
4. [Parts and fluid](#parts-and-fluid)
5. [Tools](#tools)
6. [Scan tool](#scan-tool)
7. [Torque specs](#torque-specs)
8. [Step by step](#step-by-step)
9. [Codes you'll probably see](#codes-youll-probably-see)
10. [Tips I wish I'd known](#tips-i-wish-id-known)
11. [Sources](#sources)

---

## Is this your problem?

You're probably in the right place if:

- The gearbox has gone into limp mode, or only some gears work (odd or even)
- The transmission module shows **10668 [P1736 / P173600] "Position sensor for clutch 2, electrical error"** (or 10666 / P1735 for clutch 1)

**"Position sensor" really means pressure sensor.** The DQ500 has no physical clutch position sensor. The gearbox control unit (TCU) works out each clutch's position from two pressure sensors soldered onto its circuit board, one per clutch ([ecu.eu](https://ecu.eu/pressure-displacement-sensor-dq381500-312.htm)). When one starts to drift, you get this code.

### Check it before you take anything apart

You need a scan tool that can show transmission live data (see [Scan tool](#scan-tool)).

1. Ignition **on**, engine **off**, selector in **P**.
2. Open the transmission live data.
3. Find **Pressure of clutch 1 actual value** and **Pressure of clutch 2 actual value**.

With the engine off, nothing is pressurised, so both should read about zero.

| Reading at rest | What it means |
| --- | --- |
| About 0.00 bar on both | Sensors are fine. Look elsewhere |
| Either one off by **±0.20 bar** or more | Sensor drifting. This guide applies |
| Either at **−0.3 bar** or lower | Clear sensor failure |

Thresholds from [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) and [Langwieser](https://www.langwieser-performance.com/products/set-of-hydraulic-pressure-sensor-for-7-speed-dsg-gearbox-dq381-dq500-0cg-0bh-0bt-0dl-0dv). This is what mine read **after** the repair, with the new sensors in:

<img src="images/01-clutch-pressure-at-rest.jpg" alt="Autophix 9610 Datastream: Pressure of clutch 2 actual value −0.03 bar, clutch 1 actual value −0.01 bar, specified values 0, engine speed 0" width="420">

---

## Your options

Every option starts with the same job: drain the gearbox and remove the **mechatronic unit**. That's the gearbox's brain and hydraulics in one block, behind a cover on the side of the gearbox. The options differ in what you do with its control unit once it's out.

| Option | Rough cost | What's involved | Good if |
| --- | --- | --- | --- |
| **A. Replace the sensors yourself** (what I did) | Sensors about A$110–410 a pair, depending on brand. My LuK pair was A$279 plus A$19.99 shipping | Split the control unit off the mechatronic and solder new sensors onto its board | You're comfortable with fine soldering |
| **B. Send the control unit away** | About A$615 at [EV Clinic](https://evclinic.eu/product/dq381-dq500-tcu-repair/), plus postage to Europe and back. [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) also does it | Remove it, post it, refit it when it comes back | You don't want to solder. Your original software and coding stay |
| **C. Dealer: new mechatronic** | By far the most expensive. We were quoted **A$4,250** for a full replacement | VW's official fix ([Audi TSB 2058504/1](https://static.nhtsa.gov/odi/tsbs/2020/MC-10171334-0001.pdf)) | You want the by-the-book repair |

Prices are in AUD. Euro prices are converted at about A$1.64 per euro (December 2026), so check current prices. Sensor kits only fit control units made by **Bosch**. Check the part number on yours before buying.

---

## What I did

| | |
| --- | --- |
| **Repair** | Option A: replaced **both** clutch pressure sensors with a **LuK TFPS0000375** pair, which came with leg extenders for soldering |
| **Replaced** | Oil filter **and its O-ring**; washers on **both** drain plugs |
| **Reused** | Both drain plugs, all bolts and screws, the mechatronic cover and its gasket |
| **Oil** | Just under **5.5 L** to refill |
| **Lifting** | Trolley jack and 4 jack stands (two pairs of [Stanfred 2000 kg ratchet jack stands](https://www.bunnings.com.au/stanfred-2000kg-ratchet-jack-stand-pair_p1006540) from Bunnings) for the work; car back on flat ground to set the oil level |
| **Scan tool** | Autophix 9610, a cheap handheld. It read live data and fault codes, and ran the basic setting |
| **Spent** | Parts about **A$549** (sensors A$298.99 and oil kit A$250, both with shipping). Tools about **A$188** (three bit socket sets and a torque wrench set). Plus the scan tool. We'd been quoted **A$4,250** for a full replacement |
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
| Mechatronic drain plug washer | N 013 813 2: 12 × 17 × 1.5 mm, for an M12 × 1.5 plug (0GC numbers) | New | Replaced |
| Drain plugs | – | Reuse is normal | Reused |
| Mechatronic cover with gasket | 0GC 325 201 H (later K / L) | New | Reused |
| Mechatronic bolts (9) | N 105 540 02 | New (torque + angle) | Reused |
| Cover bolts (4) | Check ETKA | New (torque + angle) | Reused |
| Contact plate screws (12) | Check ETKA | New | Reused |

**Get a sensor kit that includes leg extenders.** My LuK sensors came with little leg extenders that made resoldering very easy. It would be difficult without them, so I'd prioritise a replacement kit that includes them. Some kits also include a circuit board, which I think would be a viable option too.

**Don't skip the oil filter O-ring.** A lot of videos change the filter cartridge and never mention the O-ring on its housing. Replace both.

<img src="images/12-old-and-new-oil-filter.jpg" alt="Old DSG oil filter, grey and dirty, next to the new white one" width="420">

*My old filter (left) next to the new one.*

**Drain plug washer in Australia:** the Tridon **TSW011** (copper, M12 × 1.5) is an off-the-shelf option for the mechatronic drain plug. Hold it against your old washer in the shop to check the size.

### How much oil

My refill took **just under 5.5 L**. That matches the published **service fill of 5.5 L** for the 0DL. The factory (dry) fill is **6.9–7.1 L** ([Olyslager data via Den Hartog](https://www.denhartogbv.com/productadvies/volkswagen-tiguan-tiguan-2-0-tsi-169-kw-4motion-pf-2017-tm-2020/)).

You don't need to measure exactly: the overflow pipe sets the final level (see [step 8](#8-set-the-oil-level)). Buy 6–7 L so you don't run short. If you have to drain and refill again (I did, see [Tips](#tips-i-wish-id-known)), you'll need another full fill.

I bought the **DSG Transmission Service Kit (DQ500)** from DIY Motorsport, Penrite Plus option, for **A$225 plus A$25 shipping**. The listing said 7 L, but mine arrived with 6 L. That's enough for one refill, but not if you have to redo it.

---

## Tools

| Tool | For |
| --- | --- |
| 14 mm hex | Main drain plug |
| 8 mm long hex | Overflow pipe inside the main drain hole |
| M8 triple-square (XZN), not Torx | Mechatronic drain plug |
| 24 mm socket | Oil filter housing (on top of the gearbox) |
| 10 mm socket | 4 mechatronic cover bolts |
| T30 Torx | 9 mechatronic bolts, 4 control unit screws |
| T20 Torx | 12 contact plate screws |
| Torque wrenches (1/4", 3/8" and 1/2" drive) | Everything from 2 Nm to 45 Nm |
| Angle gauge | Most bolts are torque plus a further angle |
| Fill hose and a **DQ500 drain-hole fill adapter**. I used the connectors from an A$45 eBay pump kit and filled with the [bottle trick](#filling-without-a-pump-the-bottle-trick). **Avoid any pump with metal parts**, including the Penrite Little Mate | Filling from underneath |
| Soldering station, high-temp solder, flux, magnifier | Swapping the sensors (option A) |
| Trolley jack and **4 jack stands** (what I used: two pairs of [Stanfred 2000 kg ratchet jack stands](https://www.bunnings.com.au/stanfred-2000kg-ratchet-jack-stand-pair_p1006540) from Bunnings), or 2 front ramps | Room underneath. See [Getting the car up](#before-you-start-getting-the-car-up) |
| Something padded to rest the mechatronic on | The sensors face down and mustn't take any weight |

**The bit socket sets I bought.** All from Amazon Australia, about A$25 each, and all did the job well. Between them they cover every Torx, hex and triple-square fitting in this repair:

| Set | Covers | Price paid |
| --- | --- | --- |
| WORKPRO 13-piece Torx bit socket set (T8–T60) | T20 contact plate screws, T30 mechatronic bolts and control unit screws | A$25.49 |
| MIXPOWER 13-piece hex bit socket set | Hex fittings: overflow pipe and main drain plug | A$25.47 |
| CASOMAN 10-piece triple-square (XZN) bit socket set, M4–M18 | M8 triple-square mechatronic drain plug | A$26.67 |

**Torque wrenches:** I used a **HORUSDY 1/4", 3/8" and 1/2" drive click torque wrench set** with case, from eBay for **A$109.99**. The three wrenches covered everything, from the small bench screws to the 45 Nm drain plug. You don't need anything else.

---

## Scan tool

Whatever you use, it has to do three things:

1. **Read live data** from the transmission: the clutch pressure values, and the transmission oil temperature for setting the oil level
2. **Read and clear fault codes**
3. **Run the transmission basic setting.** This one rules out most cheap code readers

| Tool | Notes |
| --- | --- |
| **Autophix 9610** (what I used) | Cheap handheld. Did all three. Screens are in [step 7](#7-check-the-new-sensors-and-clear-codes) and [step 9](#9-run-the-basic-setting) |
| VCDS (Ross-Tech) | Well documented, but only works with a Ross-Tech cable (HEX-V2 / HEX-NET) |
| OBDeleven | Live data on the free plan; **basic settings need a PRO or ULTIMATE plan** |
| 034Motorsport (034SPI) dongle | **Not useful for this job.** It wouldn't do anything to my car because the car doesn't have a custom tune on it |

**About the Autophix:** the most frustrating part of this job was finding no information online for my specific tool. Almost every guide assumes VCDS or OBDeleven, and nobody seems to have written about this cheap scanner, so I couldn't tell beforehand whether it could do the basic setting. It can, and the exact screens I used are below.

---

## Torque specs

Every bolt in the job, in the order you'll tighten them on the way back together. The same table is in the [printable PDF](dq500-torque-reference.pdf).

- **Two stages:** take **every** bolt in the group to stage 1 before starting stage 2.
- **"+30°":** after reaching the torque, turn a further 30°. Use an angle gauge.

| # | Fastener | Qty | Tool | Torque | Order | Source |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Control unit to hydraulic block, **short** screws (1 and 4) | 2 | T30 | Stage 1: **6 Nm**<br>Stage 2: **8 Nm + 30°** | Back in their original holes | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 2 | Control unit to hydraulic block, **long** screws (2 and 3) | 2 | T30 | Stage 1: **4.5 Nm**<br>Stage 2: **5 Nm + 25°** | Back in their original holes | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 3 | Contact plate screws | 12 | T20 | Stage 1: **2 Nm**<br>Stage 2: **3 Nm + 30°** | 1 → 12 at each stage ([picture](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_15_.jpg)) | DQ500, [Actronics](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) |
| 4 | Mechatronic to gearbox | 9 | T30 | Hand-tight, then **8 Nm**, then **+45°** | Numbered sequence ([picture](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_einbauen.jpg)) | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 5 | Mechatronic cover (pan) | 4 | 10 mm | **8 Nm + 60°** | Diagonally, in stages | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 6 | Mechatronic drain plug (side of the case) | 1 | M8 triple-square | **10 Nm + 45°** (what I used, no leaks). An older DQ500 forum post says 20 Nm | – | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm); [Q3 OC](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/) |
| 7 | Oil filter housing (top of the gearbox) | 1 | 24 mm | **20 Nm**. It's plastic, so don't overdo it | – | [STR](https://strperformance.com/en/dsg-box-drain-pack/12808-dsg-gearbox-oil-change-kit-for-dq500-dq400-and-dq400e-6-and-7-speed-models-oil-filter-seals-100-genuine-vw-audi-part.html) |
| 8 | Overflow pipe (black standpipe inside the main drain hole) | 1 | 8 mm hex | Screwed in **until it stops**, **3 Nm** (what I used) | Before you start filling | 0GC, [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |
| 9 | Main drain plug | 1 | 14 mm hex | **45 Nm** | After the oil level is set | DQ500 and 0GC, [Q3 OC](https://www.q3ownersclub.co.uk/threads/some-useful-info-to-service-the-dq500-transverse-mount-gearbox.6111/), [ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) |

**DQ500** = published for this gearbox. **0GC** = published for the closely related DQ381, which uses the same control unit and layout; confirm in VW's 0DL manual if you can.

**Bolt numbering pictures.** The numbered positions are only published as pictures. Have these open at the bench: [control unit screws](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_12_.jpg) · [contact plate](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_zerlegen_und_komplettieren_15_.jpg) · [mechatronic bolts](https://cdn1.ecu.de/im/1/6/r/cms/mechatronik_einbauen.jpg) · [cover bolts](https://cdn1.ecu.de/im/1/6/r/cms/mechatronikoelwanne_aus-_und_einbauen_oben_rechts_.jpg). The [Actronics PDF](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) has the same pictures (Steps 12 and 15).

**No sealant anywhere.** The cover seals with its own gasket, and the connector O-ring just gets a wipe of DSG fluid. The belly pan, airbox and other trim aren't torque-critical. Just do them up snug.

---

## Step by step

The job splits into two halves: spanner work with the car up, then scan tool work with the car back on the ground.

<img src="images/diagram-job-overview.svg" alt="The job in ten steps. With the car up (spanner work): 1 drain, 2 remove the mechatronic, 3 split off the control unit, 4 replace the sensors, 5 put it back together, 6 fill about 5.5 L. Back on the ground (scan tool work): 7 check sensors and clear codes, 8 set the oil level, 9 basic setting, 10 adaptation drive. Don't drive the car until the basic setting has finished." width="720">

### Before you start: getting the car up

You need room underneath to drop the mechatronic out, and the car has to be **level** when you set the oil level. I wasn't sure at first whether I even needed to lift it.

**What I did:** a trolley jack and **4 jack stands** (two pairs of [Stanfred 2000 kg ratchet jack stands](https://www.bunnings.com.au/stanfred-2000kg-ratchet-jack-stand-pair_p1006540)) for the drain, the mechatronic work and the fill. Then I **lowered the car onto flat ground** to run the engine and set the oil level. I didn't want to start the car and run through the gears while it was sitting on stands.

**A cheaper way that should work (I haven't tried the ramps part):**

1. Instead of stands, drive the front onto **2 ramps** for the drain, the mechatronic work and the fill. Chock the rear wheels, and put stands under the front jacking points as a backup before you go under.
2. Put in about 5.5 L. A little over is fine. Refit the main drain plug.
3. Get the car off the ramps onto **flat, level ground**. Rolling it back off in **N** with your foot on the brake is better than driving it, because driving before the oil level and basic setting are done can log clutch codes. They clear after the basic setting anyway.
4. Set the level on the ground, the same way I did, as in [step 8](#8-set-the-oil-level). Because you started slightly over, extra oil just runs out until it drips. You shouldn't need to pump more in while lying under the car.

Leave the belly pan off until the level is set. Clearance on the ground is tight, but you only need an arm, a hex key and a shallow tray under the drain plug.

### 1. Prep and drain

Work with the gearbox at room temperature. A hot or cold box can make the mechatronic stick on its locating pins.

There are four places to open, in this order. [ecu.eu's workshop page](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm) has VW's pictures of the drain plugs and the overflow pipe if you want to see them first.

1. Car in **P**, parking brake on. Clean the outside of the gearbox around the cover and connector before opening anything, so no dirt falls in.
2. Remove the belly pan and anything in front of the mechatronic cover. On top, remove the airbox to reach the oil filter housing.
3. Drain in this order:
   1. **Main drain plug**, underneath (14 mm hex). Only a little comes out at first.
   2. The **overflow pipe** screwed in the middle of that hole (8 mm hex). This black plastic standpipe holds the oil back up to its own height, so most of the oil only comes out once it's removed.
   3. **Mechatronic drain plug** on the side of the case (M8 triple-square). This empties the chamber the mechatronic sits in.
   4. **Oil filter housing** on top (24 mm). Pull out the old filter.
4. Let it drain 5 minutes or so.

### 2. Remove the mechatronic

1. Unplug the main gearbox connector: pull out its retaining clip, turn the ring anticlockwise, and pull it forward.
2. Undo the 4 cover bolts diagonally. Tap the cover loose rather than levering it, and pull it straight off so the connector passing through it isn't bent. More oil comes out here.
3. Unplug the small sensor plug at the top of the circuit board.
4. Undo the 9 mechatronic bolts (T30) diagonally. Have someone hold the unit before the last one comes out.
5. Ease it straight off its pins, take a photo of which way round it goes, and cover the hole in the gearbox.

<img src="images/09-mechatronic-cover-off.jpg" alt="Underneath the Tiguan with the mechatronic cover off: the black mechatronic unit is exposed on the side of the gearbox, with the car on jack stands" width="420">

*Cover off, with the mechatronic still in the car (on the jack stands).*

### 3. Split off the control unit (on the bench)

The mechatronic is three layers stacked together: the contact plate, the hydraulic block and the control unit. The two clutch pressure sensors you're replacing are on the control unit's circuit board. For pictures of each stage of the split, see the [Actronics PDF](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf) or [ecu.eu's workshop page](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm).

<img src="images/10-mechatronic-on-bench.jpg" alt="The DQ500 mechatronic unit out of the car, resting on flattened cardboard on the workbench" width="420">

*My mechatronic out of the car, on cardboard on the bench.*

1. Rest the unit **contact plate up** on padding. The sensors underneath must not take any weight.
2. Undo the 12 contact plate screws. Lift the **front** of the plate evenly with your thumbs, **no more than about 10 mm**, then the back, and lift it off.
3. Fold the connection tab sideways (less than 10°) until it clicks out of the way.
4. Turn the unit over so the control unit faces up. Undo its 4 screws (**1 and 4 are short, 2 and 3 are long**, so keep them in order) and lift the control unit straight up.

### 4. Replace the sensors

1. Work on a clean surface.
2. Open the sensor cover and photograph how each sensor sits.
3. Remove the old sensors. Fit the new ones **flat against the board** and solder them with high-temperature solder. The leg extenders that came with my LuK kit made this very easy (see [Parts and fluid](#parts-and-fluid)).
4. Check every joint under a magnifier. A dull or cracked joint is how this fault comes back.
5. Close the cover and fit the **new sensor seals**.

<img src="images/11-new-sensors-soldered.jpg" alt="Close-up of the two new clutch pressure sensors soldered onto the control unit board, with shiny fresh solder on the joints" width="420">

*My two new sensors soldered in. The shiny parts are the fresh solder; the leg extenders aren't really visible.*

### 5. Put it back together

Each joint gets a quick check before you close it up:

| Check first | Then |
| --- | --- |
| Sensor seals seated, both locating pins in | Control unit onto the block: short screws 6 Nm, then 8 Nm + 30°; long screws 4.5 Nm, then 5 Nm + 25° |
| Every valve contact tongue sits centred in its slot | Contact plate on, 12 screws in order 1→12: 2 Nm, then 3 Nm + 30° |
| Hole in the gearbox is clean | Mechatronic onto its pins, 9 bolts: hand-tight, 8 Nm, then +45°. Reconnect the small sensor plug |
| Sealing face clean and dry, connector O-ring wiped with DSG fluid | Cover on, 4 bolts diagonally: 8 Nm + 60°. Clip the connector back on |

Then refit the mechatronic drain plug with a new washer: 10 Nm + 45°.

### 6. Fill

The DQ500 is filled from **underneath**: the fill adapter screws into the main drain hole, with the **overflow pipe** screwed in. The overflow pipe sets the level. With the oil at the right temperature, the level is correct when a little oil keeps running out of the pipe ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm), which also has VW's pictures of the fill and level check).

1. Fit the **new oil filter and new O-ring** on top.
2. **Screw the overflow pipe back in all the way, until it stops.** I did it up to **3 Nm** with the 8 mm hex, which is also the published figure for the related 0GC gearbox ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). It should screw in smoothly by hand most of the way; don't force it. If it's loose or missing, it can't hold the oil at the right height and the level will come out wrong.
3. Screw the fill adapter into the drain hole and put in about **5–5.5 L**. I used the [bottle trick](#filling-without-a-pump-the-bottle-trick) below, not a pump.
4. Refit the main drain plug for now. You'll open it again to set the level.

#### Filling without a pump: the bottle trick

**Don't use a pump with metal parts in it.** I tried two hand pumps and both put metal flakes into the fresh oil. The first was a DSG fill kit from eBay for about **A$45**: a lever-action hand pump with a metal pump head on a white plastic tank, sold with a red case of fill adapters. It absolutely loaded the oil with metal shavings. You can see the glitter through the whole pan here. I had to drain it all and start again. A brand-new **Penrite Little Mate (EQLMP)** was no better. Don't let either near a DSG.

<img src="images/06-metal-flakes-from-pump.jpg" alt="Drain pan of fresh DSG fluid full of fine glittering metal flakes from the new eBay hand pump" width="420">

<img src="images/08-ebay-fill-pump-kit.jpg" alt="The A$45 eBay DSG fill kit: a lever-action hand pump with an aluminium handle and metal pump head on a white plastic tank with a hose, next to a red case of fill adapters" width="420">

*The eBay kit I bought (the seller's photo). The pump is what shed the metal. The red case of adapters on the left is the useful part.*

**The connectors are the part you actually need.** The eBay kit was still worth buying for one thing: its red case had all the adapters to connect a hose to the DQ500 drain hole, which are the hard part to find. Once you have an adapter and a hose, you don't need a pump at all. If you can't find a kit, you could probably 3D print an adapter (I haven't tried it). Be very gentle screwing a printed one into the drain hole.

With the adapter and hose, this worked well and cost essentially nothing:

1. Drill **two holes** in the lid of one of the oil bottles.
2. Push the **fill hose** through one hole **all the way to the bottom** of the bottle. The other end goes to the adapter in the gearbox drain hole.
3. Put an **air compressor blow gun** into the other hole and blow gently. The air pressure on top of the oil pushes it up the hose and into the gearbox.
4. Swap to the next bottle when it's empty.

<img src="images/07-compressed-air-bottle-fill.jpg" alt="DSG fluid bottle with two holes drilled in the lid: a clear fill hose going to the bottom and a compressor blow gun in the second hole" width="320">

Keep it gentle: a plastic bottle can split under full compressor pressure. Use the trigger lightly or turn the regulator right down, and don't seal the air hole tightly, so the gap lets extra pressure escape. Keep the blow gun's tip above the oil so you're not bubbling compressor air through it, and wear eye protection.

### 7. Check the new sensors and clear codes

From here on it's scan tool work. Lower the car onto flat ground. Don't drive the car until the basic setting has completed.

On the Autophix 9610, open the **transmission control unit** (VW address 02). The screens inside it are titled *02-Read Fault Codes*, *Datastream* (live data) and *05-Basic Settings*.

1. Ignition **on**, engine **off**, selector in **P**.
2. In **Datastream**, scroll to the clutch pressure values. They're near the end of the list (items 36–40 of 41 on my car). Both **actual** values should be within a few hundredths of 0 bar, like the [photo above](#check-it-before-you-take-anything-apart). If either is out by 0.20 bar or more, stop and recheck the sensor work.
3. In **Read Fault Codes**, clear all codes. Seeing codes at this stage is normal (see [Codes you'll probably see](#codes-youll-probably-see)).

### 8. Set the oil level

The car must be **level**. Front ramps will give you the wrong level, which is why I did this with the car back on the ground.

<img src="images/diagram-oil-level-check.svg" alt="Oil level flowchart: car level, engine idling, foot on the brake, select P R N D for about 10 seconds each then back to P. If the oil temperature is under 35 °C keep idling; over 45 °C stop and let it cool. At 35–45 °C take the drain plug out with the overflow pipe left in. If oil keeps running, let it run down to a drip and refit the plug with a new washer at 45 Nm. If nothing or just a dribble comes out, fit the adapter, add 0.5 L with the engine running and check again." width="720">

1. Start the engine and let it idle. With your foot on the brake, select **P, R, N and D** for about 10 seconds each, then go back to **P** and leave it idling.
2. Watch the **transmission oil temperature** in Datastream. Do the check between **35 and 45 °C**. If it goes over 45 °C, stop and let it cool first.
3. Reach under and remove the main drain plug (the overflow pipe stays in).
   - **Oil keeps running out:** you're over the level. Let it run down to a drip, then refit the plug with a new washer at **45 Nm**.
   - **Nothing comes out, or just a dribble:** you're under. Fit the adapter, add about 0.5 L with the engine running, and check again. A little oil dribbles out at first even when the level is low ([VW Elsa, quoted here](https://www.vwwatercooled.com/forum/vw-off-roaders/tiguan-5n-2007-2016/95902-question-about-dgs-oil-level?t=116514)), so wait for a steady flow.

### 9. Run the basic setting

The basic setting teaches the gearbox where its gears and clutches are, now that it has new sensors.

**Start the engine first, then go into the menu.** In **05-Basic Settings** there are two options:

<img src="images/04-basic-settings-menu.jpg" alt="Autophix 05-Basic Settings menu: Basic setting of transmission, Resetting of all adaptation values" width="420">

**Basic setting of transmission** is the one you need. I also ran **Resetting of all adaptation values**, and that's what threw two fault codes on my car (P17D100 and P060700, see [Codes you'll probably see](#codes-youll-probably-see)). I cleared them, and the basic setting itself worked fine.

If you select a function and the conditions aren't met, the Autophix doesn't tell you why. It shows this generic error, even though fault codes still read fine:

<img src="images/05-communication-error.jpg" alt="Autophix: Error in communication with vehicle ECU, check ignition, tester connection and battery" width="420">

For me, that happened when I tried *Resetting of all adaptation values* with only the ignition on. Once the engine was running, it went through.

**While it runs:**

- Engine idling, selector in **P**, electric parking brake **on**
- **Foot on the brake for the entire run**, no throttle
- Oil above 15 °C (it will be after setting the level)
- Don't touch anything until it says it's finished. **Loud clunks and shifting noises are normal** while it learns each gear against the parking lock

Mine completed without any problems. If yours fails, repeat it. If it keeps failing, let the gearbox cool for a few hours and try again ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)).

**Save it:** ignition off, wait at least 10 seconds, ignition on. The control unit only stores what it learned when the ignition goes off. Then clear codes and read again.

### 10. Adaptation drive

The basic setting teaches positions while the car stands still. This drive teaches each clutch to engage under load. Clutch 1 runs the odd gears and reverse; clutch 2 runs the even gears.

1. In **manual mode**, use every gear, **including reverse**, for at least 3 seconds each.
2. Drive **10 minutes in 5th or 7th** at **1,800–3,000 rpm** (clutch 1).
3. Drive **10 minutes in 6th** at the same revs (clutch 2).
4. Give it full throttle once, briefly.
5. Back in **D**, drive through all the gears and check the shifts. If they're still rough, repeat the 10-minute runs.

Pick a quiet road or highway where you can hold a steady speed. Source: [Actronics DQ500 instructions](https://cdn.actronics.nl/media/attachment/instructions_dq500_uk.pdf).

---

## Codes you'll probably see

All of these showed up on my car during the relearn, and none turned out to be a problem. Clear them, cycle the ignition, and only worry about codes that come back on their own.

| Code | When | What it means |
| --- | --- | --- |
| P175F00 Basic setting not performed | Before the basic setting | Expected. Doesn't block the basic setting |
| P176F00 Clutch 2 closes unintentionally (also P175D, P175E, P176E) | First start after the repair | The gearbox's stored clutch values don't match the new sensor yet. Not a faulty part ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). Clears after the basic setting |
| U110100 Component protection active | After reconnecting everything | Leftover from the disconnect when you refit your original control unit. Mine cleared and didn't return. If it comes straight back, only a dealer can clear it |
| P17D100 Clutch 1 pressure upper limit exceeded | While running *Resetting of all adaptation values* | ecu.eu links this code to an interrupted or incomplete basic setting ([ecu.eu](https://ecu.eu/dq381-dq500---technical-workshop-information-303.htm)). Mine cleared, and the basic setting then ran fine |
| P060700 Control module performance | Same run | Mine was a one-off. **If it keeps coming back** after clearing, recheck your solder joints or talk to a control unit repairer |
| 10668 / P1736 returns days later | After driving | The sensor or a solder joint isn't right. Recheck the rest pressures |

---

## Tips I wish I'd known

- **Don't use a pump with metal parts in it.** Both pumps I tried (an A$45 eBay kit, then a new Penrite Little Mate) put metal flakes into the fresh oil, so I had to drain it and refill with clean oil. Metal in the oil is one of the things that kills these sensors. Buy a kit for its **connectors**, then skip the pump and use the [compressed-air bottle trick](#filling-without-a-pump-the-bottle-trick).
- **Screw the overflow pipe in all the way, to 3 Nm.** Mine is black. The workshop info for the related 0GC gearbox describes beige and red pipes with slightly different level checks, but says nothing about a black one. It does list 3 Nm for the pipe and says to screw it in until it stops, so that's what I did, and I set the level with the pipe fully in, as above.
- **Replace the oil filter O-ring, not just the filter.**
- **Start the engine before going into *05-Basic Settings*.** Cheap scan tools show a generic communication error when the gearbox refuses a function.
- **Set the oil level with the car level**, back on its wheels on flat ground.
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

Photos are from my repair. The two flowcharts are my own summaries of the steps in this guide. Pictures of the gearbox and mechatronic are linked from their sources rather than copied here.
