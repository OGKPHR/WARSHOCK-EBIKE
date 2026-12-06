# WARSHOCK-EBIKE

**Electric motorcycle build: 72 V LFP pack, 3 kW hub motor.**

A personal project: I designed and built an electric motorcycle from scratch. I designed the frame in SketchUp, then cut and welded it myself, assembled a 96-cell LFP battery pack, and wired and tuned the electronics. It reaches **90–100 km/h** on a budget of **25,000–30,000 THB (~US$750–900)**.

<p>
<img src="web/build-30.jpg" width="49%" alt="Rolling chassis with hub motor">
<img src="web/build-22.jpg" width="49%" alt="Finished battery pack with BMS wiring">
</p>

## Specifications

| Part | Spec |
|---|---|
| Battery | 96 × JSK LFP cylindrical cells, 3.2 V 15 Ah, **24S4P** → 76.8 V nominal ("72 V class"), 60 Ah, **≈ 4.6 kWh** |
| BMS | JK-BD6A24S10P Smart Active Balance BMS (24S, 0.6 A active balancing) <!-- TODO: add the current rating from the BMS label. In JK model codes "10P" usually means 100 A continuous. --> |
| Motor controller | VOTOL EM-100S (72350) |
| Motor | 3 kW hub motor |
| Frame | Steel, designed in SketchUp, cut and welded by me |
| Charging | 10 A charger: 0–100 % in ~6 h (cells are rated for 1C charging, so ~1 h is possible with a 60 A charger) |
| Top speed | **90–100 km/h** (91 km/h recorded on 16 Aug 2026) |
| Range | ~115–125 km estimated (see [Results](#results)); I plan trips at ≤ 80 km for a safety margin |
| Cost | 25,000–30,000 THB (~US$750–900) |

## Why I built it

I wanted to build my own electric motorcycle for a long time, but I kept worrying about the risks. What changed my mind was simple: if I built it, the worst case was that I'd learn a lot. Since I had already built an electric go-kart, it was more likely that it would actually ride. If I only kept worrying, I'd end up with nothing. So I started, and it rides.

## 1. Design (SketchUp)

I modeled the frame, the rear suspension mounts and the battery box before cutting any steel, to check the geometry and make sure the pack fits. The full 3D model is in [`cad/ebike-model.skp`](cad/ebike-model.skp) (SketchUp 2023; opens in SketchUp or the free SketchUp Viewer).

<p>
<img src="web/build-12.jpg" width="32%" alt="CAD: rear suspension mount">
<img src="web/build-24.jpg" width="32%" alt="CAD: battery box">
<img src="web/build-25.jpg" width="32%" alt="CAD: frame">
</p>

## 2. Battery pack (24S4P LFP, ≈ 4.6 kWh)

96 cells in holders, built as 24 groups in series of 4 cells in parallel. I checked the cells with a meter during assembly. The JK BMS protects each of the 24 series groups against over-voltage, under-voltage, over-current and over-temperature, and actively balances them at 0.6 A.

<p>
<img src="web/build-01.jpg" width="24%" alt="Cells arriving">
<img src="web/build-03.jpg" width="24%" alt="Cells in holders">
<img src="web/build-04.jpg" width="24%" alt="Pack assembly">
<img src="web/build-07.jpg" width="24%" alt="Testing with a meter">
</p>

## 3. Frame fabrication

I measured the hub motor to design its mounts, then cut the steel, welded the frame and fitted the front fork, rear shocks and hub-motor wheel.

<p>
<img src="web/build-08.jpg" width="24%" alt="Measuring the hub motor">
<img src="web/build-10.jpg" width="24%" alt="Cut steel parts">
<img src="web/build-16.jpg" width="24%" alt="Welded frame">
<img src="web/build-17.jpg" width="24%" alt="Frame with shocks and hub motor">
</p>

## 4. Electronics

I wired the VOTOL EM-100S controller, the JK BMS and the main power path with overcurrent protection, then tuned the controller for the 3 kW hub motor.

<p>
<img src="web/build-23.jpg" width="32%" alt="Controller wiring">
<img src="web/build-27.jpg" width="32%" alt="Frame with electronics">
<img src="web/build-29.jpg" width="32%" alt="Assembly at night">
</p>

## Results

- **Top speed: 90–100 km/h.** 91 km/h was recorded on 16 Aug 2026.
- **Energy use: ≈ 33 Wh/km at full throttle.** A 14 km full-throttle test used 10 % of the pack (≈ 460 Wh of 4.6 kWh).
- **Range: ~115–125 km estimated.** Extrapolating that test gives ~140 km at full throttle, but range depends on speed, load, wind and temperature, so I quote a lower figure. For real trips I plan on **≤ 80 km**.
- **Charging:** ~6 h from empty with the 10 A charger.

## Safety design

- **LFP chemistry:** far more thermally stable than the NMC lithium-ion cells used in many e-bikes and scooters, so the risk of thermal runaway is much lower.
- **BMS protection:** cuts power on over-voltage, under-voltage, over-current or over-temperature, and keeps the cells balanced.
- **Controller current limits** protect the motor and the pack.
- **Conservative range planning:** I plan trips at about two-thirds of the estimated range.

## What I learned

<!-- TODO: add 2–3 real lessons in your own words, e.g. a problem you hit (wiring, welding, controller settings, BMS setup) and how you fixed it. -->
- Range figures need a stated test method. A single full-throttle test is a useful lower-bound data point, not a guarantee.

## Build timeline

| Date (2026) | Step |
|---|---|
| 23 May | Cells arrive; pack assembly and testing |
| 24 May | Hub-motor measurements; cutting steel |
| 30–31 May | CAD design; welding the frame; fitting fork, shocks and wheel |
| 1–8 Jun | Battery pack with BMS; controller wiring; battery-box design |
| 13 Jun | Rolling chassis complete |
| 16 Aug | Top-speed test: 91 km/h |

## Earlier project

**Electric go-kart (2020–2021):** 1.5 kW 48 V BLDC motor, a self-built 16S5P LiFePO4 pack, 50–70 km/h top speed and ~60 km range, built for ~20,000 THB (~US$600). The experience from that build gave me the confidence for this one.
