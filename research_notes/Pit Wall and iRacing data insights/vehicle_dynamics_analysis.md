# Vehicle dynamics and setup analyses from telemetry, and what iRacing's data supports (Aston Martin Valkyrie AMR-LMH, GTP, no hybrid)

Notes for the report writer. Markers used throughout:
- **LIVE** = possible from the live shared-memory SDK while the car is running (what a pit-wall app sees in real time).
- **IBT** = possible only from the `.ibt` disk telemetry file after the run (or by reading the file as it grows, which I did not verify).
- **PIT** = only refreshed when the car is in the pit stall (snapshot).
- **NO** = not possible from iRacing data.
- "App already does" refers to the companion app's existing features listed in the brief (corner timing and inputs, mid-corner yaw-based balance, ARB and brake-bias suggestions, tyre sliding work, tyre cards at stops, tow/wind, gears, kerbs, fuel-weight lap model).

The iRacing data-availability question comes first because every other catalogue entry depends on it. A consolidated catalogue table is at the end of that first section's Inferences.

## iRacing-specific limits: which channels are live, which are .ibt-only, and which are pit-only

### Takeaway
iRacing writes the same 60 Hz channel set to two places, a live API and the `.ibt` file, but several vehicle-dynamics channels carry a disk-only flag: per-corner and centre **ride heights**, tyre **surface temperatures** (L/M/R) and **hot tyre pressures**. **Shock deflection and shock velocity, yaw/pitch/roll rates, body velocities, accelerations, steering angle and steering torque, brake line pressure and wind** are flagged as both live and disk. Tyre carcass temperatures and wear are flagged live, but they only refresh at pit stops. So a live pit wall can do balance, slip angle, brakes, dampers and gearing. Aero-platform (ride height) and on-track tyre-temperature analysis need the `.ibt` file after the run.

### Cited Findings
- iRacing telemetry comes in three variants. The `.ibt` file is "data written to an .ibt file 60 times a second". The live API is also 60 times a second. The session string is YAML with "more or less static information", which is also appended to the .ibt. Each variable carries a Disk flag and a Live flag. — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- Per-variable flags in that documentation (disk / live). The documentation lists the LF/LR members of each family under a "Legacy 2015" section with blank flags, and gives flags for the RF/RR and centre members:
  - **Ride heights** `CFrideHeight`, `CRrideHeight`, `CFSRrideHeight`, `RFrideHeight`, `RRrideHeight` (m): disk 1 / live 0.
  - **Shock deflection** `CFshockDefl`, `CRshockDefl` ("car-specific"), `RFshockDefl`, `RRshockDefl` (m): disk 1 / live 1.
  - **Shock velocity** `CFshockVel`, `CRshockVel`, `RFshockVel`, `RRshockVel` (m/s): disk 1 / live 1.
  - **Sub-tick variants**: `shockDefl_ST`, `shockVel_ST`, `YawRate_ST`, `PitchRate_ST`, `RollRate_ST`, `VelocityX/Y/Z_ST`, `LatAccel_ST`, `LongAccel_ST`, `VertAccel_ST` and `SteeringWheelTorque_ST` are marked "NEW", with no flags given.
  - **Tyre surface temperatures** `RFtempL/M/R` and `RRtempL/M/R`: disk 1 / live 0.
  - **Carcass temperatures** `RFtempCL/CM/CR`: disk 1 / live 1.
  - **Wear** `RFwearL/M/R` (% tread remaining): disk 1 / live 1.
  - **Hot pressure** `RFpressure`: disk 1 / live 0. `RFcoldPressure`: 1 / 1.
  - **Wheel speed** `RFspeed`, `RRspeed` (m/s): 1 / 1.
  - **Body motion**: `YawRate`, `PitchRate`, `RollRate`, `Pitch`, `Roll`, `Yaw`, `VelocityX/Y/Z`, `LatAccel`, `LongAccel` and `VertAccel` (the last three "include gravity"): 1 / 1.
  - **Driver inputs and brakes**: `SteeringWheelAngle` (rad), `SteeringWheelTorque` (N·m), `RRbrakeLinePress` (bar), `dcABS`: 1 / 1. `BrakeABSactive` (bool) is "NEW", with no flags.
  - **Engine**: `RPM`: 1 / 1. `CarIdxRPM` and `CarIdxGear` (all cars): disk 0 / live 1.
  - **Weather**: `WindVel` and `WindDir` (measured at start/finish): 1 / 1. `AirDensity` exists, with no flags shown.

  — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0) (community-hosted copy of the SDK variable documentation. I could not check every flag against iRacing's own header.)
- iRacing's own documentation, as quoted by a tyre guide, says the tyre information "is updated only at pit stops" and shows "the last set of tyres taken *off* the car". "iRacing does not expose live tyre temperature through its data output", and overlays that appear to show live temps read the pit snapshot. Article dated 31 Aug 2026. — [GitGud Racing Academy](https://gitgudracingacademy.com/guides/iracing-tire-management/)
- "For most cars, iRacing doesn't give you real-time tyre information while driving, so you need to pit to get this data." — [Coach Dave Academy, tyre pressures in iRacing](https://coachdaveacademy.com/tutorials/understanding-tire-pressures-in-iracing/) (via the sibling research notes in `research_notes/Brake steering and throttle technique/tyre_wear_and_control.md`)
- A user summary of an iRacing forum position: tyre temps and pressures are not made available to third-party apps live, and the stance was "no real-time tyre data in telemetry, as an anti cheat measure". This is a user post, not an official statement. — [Steam DashPanel discussion](https://steamcommunity.com/app/715670/discussions/0/598530063829344913/)
- An iRacing-published article (Matt Holden, "Commodore's Garage #21 – Telemetry", 3 Mar 2017):
  - Disk telemetry tyre temps are "instantaneous, like an infrared reading" and show more lap-to-lap change than garage pyrometer readings.
  - The article uses ride height averages and rake, damper/suspension position, wheel speeds (a lockup math channel), tyre pressures and driver inputs.
  - It says telemetry is "extremely valuable for diagnosis purposes" but "should never be used as a guide during the tuning stages", and that after the aero check "we'll basically turn telemetry off and go from the garage temperatures alone".

  — [iRacing, Commodore's Garage #21](https://iracing.com/?p=226974)
- iRacing's 2025 Season 1 "Vehicle Telemetry Update" added a separate anonymised race-telemetry collection system. "No changes are required for 3rd parties using the existing telemetry system as it is not changing." Data is collected after the driver exits the session, and members can opt out. — [iRacing support article](https://support.iracing.com/support/solutions/articles/31000175681-2025-season-1-vehicle-telemetry-update-2025-02-18-01-)
- A SimHub plugin reference names the per-corner families `{c}tempCL/CM/CR`, `{c}rideHeight`, `{c}shockDefl`, `{c}shockVel` and `{c}suspDefl`. It notes that tyre and suspension channels are "player car only", not valid for a spectated car. It also says iRacing removed `CarIdxThrottlePct`, `CarIdxBrakePct` and `CarIdxClutchPct` from the SDK. — [simsteward SimHub plugin docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-TELEMETRY.md)
- Open-source `.ibt` analysers already do suspension work:
  - TheSearchForSpeedAnalyzer uses the native shock-velocity channel, or estimates it by differentiating shock deflection. — [release v0.4.3](https://github.com/philliphenry215-eng/TheSearchForSpeedAnalyzer/releases/tag/v0.4.3)
  - TRACE.IT reports "No shock velocity data found" when the channel is missing. — [TRACE.IT](https://github.com/naizens/TRACE.IT)

### Inferences
- **Practical rule for the app:** treat live data as sufficient for anything built from inputs, body motion, wheel speed, brake pressure and shock motion. Treat `.ibt` as needed for ride height, tyre surface temperatures and hot pressures. Treat carcass temps and wear as stop-to-stop snapshots, which the app's tyre cards already use correctly.
- Because `.ibt` surface temps are continuous on track (iRacing's 2017 article and the disk flag), a **post-session** tyre-temperature trace analysis is possible: the temperature rise per corner, which tyre overheats where, and the I/M/O spread at mid-corner rather than after the pit-lane cool-down. Live, it is not possible.
- Ride heights being disk-only is the biggest gap for a high-downforce LMH car. A **live proxy** is possible: front and rear `shockDefl` relative to their values at low speed on the straight, times a motion ratio. That gives a "dynamic deflection" of the platform. Calibrate it once against `.ibt` ride heights from the same car and setup, then use the live proxy for platform trends (fuel burn, wind, tow). This is unverified, and it needs a Valkyrie `.ibt` to fit.
- The `CF`/`CR` "car-specific" shock channels are likely heave or third elements. Whether the Valkyrie publishes them is unknown: check its `.ibt` header.
- 60 Hz is coarse for high-speed damper events. Kerb strikes and wheel hop are short, and Nyquist at 60 Hz is 30 Hz. Histograms at 60 Hz will under-represent the >200 mm/s tail. The `_ST` sub-tick channels, if the Valkyrie publishes them, should improve this.
- `LatAccel`/`LongAccel` "include gravity", so they behave like real accelerometers. On banking (Daytona) and on crests, lateral g differs from the true centripetal acceleration. Yaw rate × speed (`YawRate × VelocityX`) is a cleaner centripetal acceleration for balance work.

#### Consolidated catalogue (synthesis; thresholds marked "rule of thumb" are generic, not Valkyrie-specific)

| # | Analysis | What it tells you | Channels and maths | Typical values / thresholds | How it is acted on | iRacing | App already? |
|---|---|---|---|---|---|---|---|
| 1 | Understeer angle / neutral-steer yaw comparison | Balance at each point on track | `SteeringWheelAngle`/steering ratio = δ. Neutral-steer δ₀ = L·r/V (r = `YawRate`, V = `VelocityX`). Understeer angle = δ − δ₀ (sign by direction of turn) | Sign only; gate out \|ay\| < ~0.5 g and V < ~15 m/s (rule of thumb) | ARB, springs, diff, rake/wing by phase and speed | LIVE | Yes (mid-corner); extend to phases and speed |
| 2 | Understeer gradient K | Balance trend with lateral g, per speed band | Slope of δ vs ay (rad/g) over steady mid-corner samples | K>0 understeer, K<0 oversteer | Mechanical (low-speed) vs aero (high-speed) changes | LIVE | No |
| 3 | Body sideslip β and axle slip angles | How much the rear is rotating the car; front vs rear slip | β = atan2(`VelocityY`,`VelocityX`). αf ≈ β + a·r/V − δ, αr ≈ β − b·r/V (a, b = CG to axles) | — (car-specific) | Rear stability on exit, entry rotation | LIVE | No |
| 4 | Balance by phase (entry/mid/exit) | Where the balance problem lives | #1 split by brake/throttle state and steering phase (app already detects phases) | — | Entry: brake bias, diff preload/coast, front LS bump. Exit: diff power, rear LS rebound, TC | LIVE | Partly |
| 5 | Balance vs speed (aero/mechanical) | Aero balance shift with speed | #1/#2 binned by speed; compare slow vs fast corners | — | Rake / pushrod offset / wing for high-speed; ARB/springs for low-speed | LIVE | No |
| 6 | Steering-torque front-saturation proxy | Front tyres near peak slip (SAT drops before Fy peaks) | `SteeringWheelTorque` vs δ; torque plateau or drop while δ rises | — | Driver coaching (over-driving the front); front grip setup | LIVE | No |
| 7 | Ride height and rake under load | Aero platform and aero balance | `CFrideHeight`, `CRrideHeight`, per-corner RH; rake = rear − front; vs V² | Bottoming ≈ RH ≤ 0 (unverified community threshold) | Static RH, pushrods, heave/third springs, packers | IBT (live proxy via shockDefl) | No |
| 8 | Bottoming / porpoising | Plank or splitter strikes, aero stall oscillation | RH minima; `VertAccel` spikes; oscillation in RH/`PitchRate` at speed (FFT) | — | Raise RH, stiffer heave, packers | IBT (RH); LIVE (VertAccel/PitchRate proxy) | No |
| 9 | Shock velocity histograms | Damper bump/rebound balance, LS vs HS | `shockVel` × 1000 → mm/s; bins ~20 mm/s over ±250 mm/s | Bands 0–5 friction, 5–25 LS, 25–200 HS, >200 kerbs; target near-symmetric; L/R matched | LS/HS bump and rebound clicks | LIVE / IBT | No |
| 10 | Damper position / bump-stop contact | Coil bind, packers, travel used | `shockDefl` traces; flat tops = bind | — | Packers, springs, RH | LIVE / IBT | No |
| 11 | Kerb strike count and severity | Kerb usage cost, chassis upset | `shockVel` > ~200 mm/s events, `VertAccel` | Rule of thumb >200 mm/s | HS damping; driver line | LIVE | Yes (kerb use) |
| 12 | Tyre temperature spread I/M/O | Camber (edges) and pressure (middle) | `tempL/M/R` remapped to inner/outer per side | Inner–outer ~10–20 °C mid-corner ballpark; ~1 psi per 5 °C (forum) | Camber, pressure, toe | PIT (snapshot, live API); IBT (on-track trace) | Yes (cards) |
| 13 | Tyre wear pattern and rate | Wear per zone, laps to limit | `wearL/M/R` per stop; Δ% per lap | — | Camber/pressure; stint length; double-stint call | PIT | Yes (cards) |
| 14 | Degradation model over stint | Pace loss from tyres | Lap time corrected for fuel mass (app's model) vs laps on tyre / wear % | — | Pit window, tyre call | LIVE | Partly (fuel model) |
| 15 | Wheel slip / lock detection | Locking, wheelspin, ABS/TC working | Slip ratio = (`speed`wheel − V)/V; wheel vs opposite wheel | iRacing article: 20 mph wheel-vs-opposite = lockup | Brake bias, ABS/TC map, driver | LIVE per flags (verify LF/LR); IBT | No |
| 16 | g-g diagram and grip utilisation | Envelope used, combined grip on entry/exit | `LatAccel` vs `LongAccel`, by speed band | — | Coaching (trail-brake, throttle pick-up); aero vs mech grip | LIVE | No |
| 17 | Brake bias effectiveness | Which axle locks first; decel achieved | `dcBrakeBias`, brake line pressures, `LongAccel`, slip ratios F vs R | — | Bias per corner (app does) | LIVE | Yes |
| 18 | ABS activity | Over-reliance on ABS; ABS map choice | `BrakeABSactive` (if published), `dcABS` | — | ABS setting, bias | LIVE (flag unknown) | No |
| 19 | Deceleration efficiency | Braking performance vs speed (aero decel) | Peak/mean `LongAccel` vs V; decel at a given speed lap to lap | — | Driver brake pressure; bias | LIVE | Partly (brake peak) |
| 20 | Brake-bias shift with fuel load | Bias drift through stint | #17 trend vs fuel mass | — | Adjust bias during stint | LIVE | No |
| 21 | Shift points, time in gear, limiter time | Gearing fit, missed shifts | `RPM`, `Gear`; time with RPM ≥ limiter | — | Gear ratios, shift-light coaching | LIVE | Yes (gear choice) |
| 22 | Top speed vs drag | Drag level, wing/rake trade | V_max per straight corrected for tow/wind (app has) | — | Wing/rake | LIVE | Partly (tow/wind) |
| 23 | Theoretical best / optimal lap | Lap time left on the table | Sum of best sectors or best corners | — | Driver focus areas | LIVE | Partly (corner timing) |
| 24 | Driver vs car separation | Is the gap setup or driving? | Same-car laps overlaid; TDiff; channel deltas per corner | — | Coaching vs setup work | LIVE | Partly |
| 25 | Downforce / aero map from loads | Downforce and balance vs RH | Spring forces from shockDefl × spring rate × MR² vs V² | — | Aero map | NO for direct loads (no load cells); rough IBT estimate only | No |
| 26 | Steering ratio and wheelbase | Constants needed for #1–#3 | Ratio from low-speed corners: SWA·V/(L·r) | — | Calibrate once per car | LIVE | Unknown |
| 27 | Engine power and fuel mapping | Power curve, fuel per map | `RPM`, `LongAccel`, `FuelUsePerHour` | — | Map choice | LIVE | Partly (fuel) |
| 28 | Hybrid deployment | — | — | — | — | NO (no hybrid in iRacing's Valkyrie) | n/a |

### Gaps
- iRacing's own `irsdk` header and the Valkyrie's own `.ibt` header are the authoritative sources for the live/disk flags. I checked a community copy only. The flags for the LF/LR channels, `BrakeABSactive` and the `_ST` channels were blank in that copy. The `_ST` sample rate (often described as several sub-samples per 60 Hz tick) was not confirmed.
- Unconfirmed whether wheel speeds (`LFspeed`…) are really live for the GTP class. The gist's flags say yes, but I found no second source.
- Unconfirmed whether a growing `.ibt` can be read mid-session to recover ride heights in near real time.
- No official statement on why ride heights are disk-only. The anti-cheat explanation is only reported for tyre data.

## Balance: understeer gradient, yaw rate against neutral-steer yaw rate, slip angle, phase and speed split, and how engineers present it

### Takeaway
The standard measure compares the steering the driver applies with the steering a neutral car would need for the measured yaw rate and speed (L·r/V). Positive excess means understeer. Fitting the slope of steer angle against lateral g in steady sections gives the understeer gradient. All required channels are live in iRacing, so this is fully possible live. The app's existing mid-corner measure is the right basis. The extensions are phase and speed splitting, sideslip, and steering-torque saturation.

### Cited Findings
- The understeer gradient is "the rate of change of the understeer angle with respect to lateral acceleration on a level road for a given steady state operating condition". Positive means understeer, negative oversteer, zero neutral. Speed and lateral acceleration must be stated with any reported value, because the result depends on test procedure. — [Wikipedia, Understeer and oversteer](https://en.wikipedia.org/wiki/Understeer_and_oversteer)
- AiM's application note builds understeer/oversteer from difference math channels between gyro yaw rate and a GPS/accelerometer-derived yaw. A positive difference flags understeer and a negative one oversteer (verify the sign convention on your own data). — [AiM application note, Adria](https://support.aimshop.com/donloads/on-track-session/Adria.pdf) (search summary)
- A data forum contributor says comparing measured yaw rate with the calculated angular velocity is "probably more accurate" than the method using the difference between wheelbase/radius and steered angle. — [Rennlist, Understeer/Oversteer Visualization](https://rennlist.com/forums/data-acquisition-and-analysis-for-racing-and-de/1006776-understeer-oversteer-visualization-3.html) (search summary)
- MoTeC i2 Standard ships a built-in "oversteer" global math channel. A user reports it throws "Binary operator does not apply to these operands" in i2 Standard but works in i2 Pro. MATLAB/Python are used as alternatives. — [MoTeC forum, Oversteer maths formula](https://forum.motec.com.au/viewtopic.php?p=7621) (search summary)
- Recommended references for these calculations: Bob Knox, *A Practical Guide to Race Car Data Analysis*; Graham Templeman, *The Competition Car Data Logging Manual*; Pacejka for yaw-rate methods. — [Rennlist thread](https://rennlist.com/forums/data-acquisition-and-analysis-for-racing-and-de/1006776-understeer-oversteer-visualization-3.html); [MoTeC forum](https://forum.motec.com.au/viewtopic.php?p=7621) (search summaries)
- Jorge Segers' *Analysis Techniques for Racecar Data Acquisition* (SAE R-367, 2008; second edition R-408, 2014) covers analysis methods "with a focus on vehicle dynamics". SAE says the same techniques apply from F1 to street cars. — [SAE Mobilus R-367](https://saemobilus.sae.org/books/analysis-techniques-racecar-data-acquisition-r-367); [SAE R-408](https://saemobilus.sae.org/content/R-408)
- iRacing exposes `YawRate` (rad/s), `VelocityX/Y/Z` (body axis, m/s), `LatAccel`, `SteeringWheelAngle` (rad) and `SteeringWheelTorque` (N·m), all live and on disk. — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)

### Inferences
- **Core maths (standard kinematics, not quoted from a source):**
  - Road-wheel angle: δ = SteeringWheelAngle / steering ratio.
  - Neutral-steer angle: δ₀ = L·r / V (L = wheelbase, r = YawRate, V = VelocityX).
  - Understeer angle: U = sign(r)·(δ − δ₀). Positive means understeer.
  - Equivalent: compare the measured r with the neutral-steer yaw rate r₀ = V·δ / L. The ratio r/r₀ < 1 means understeer.
  - Understeer gradient K = dδ/da_y, the slope of δ (or U) against a_y. Fit it over steady samples (|dδ/dt| small, |a_y| above a threshold).
- **Gating matters.** Below roughly 0.3–0.5 g, and at low speed, the L·r/V term is noisy and U is dominated by steering-ratio error and Ackermann geometry. Exclude those samples, kerb strikes and large `VertAccel` spikes. These thresholds are rules of thumb, not sourced.
- **Constants:**
  - Steering ratio and wheelbase are needed. If the ratio is not in the session-string setup, estimate an effective ratio from slow, steady corners where K·a_y is small: ratio ≈ SWA·V / (L·r).
  - An error in the ratio scales δ and moves U's zero point. Track **changes** (setup A vs B, start vs end of stint) rather than absolute U if the constants are uncertain.
- **Sideslip:**
  - β = atan2(VelocityY, VelocityX) is directly available. Real cars need GPS/optical sensors for this, so iRacing is better off here.
  - Axle slip angles: α_f ≈ β + a·r/V − δ and α_r ≈ β − b·r/V, with a and b from the weight distribution shown in the garage.
  - Rear slip angle growing on exit while throttle rises flags power oversteer. A large β with small U flags a car rotating on the rear.
- **Phase split (entry/mid/exit):**
  - Reuse the app's brake-release and throttle-pickup markers: entry = brake on to brake release, mid = coast/min speed, exit = throttle to corner end.
  - Typical levers, as standard engineering practice: entry relates to brake bias, diff coast/preload, front low-speed bump, rear low-speed rebound. Mid relates to ARBs, springs and ride heights. Exit relates to diff power ramp, rear low-speed bump, front rebound, TC.
- **Speed split (aero vs mechanical):** bin U or K by corner minimum speed, for example below 120, 120–200 and above 200 km/h. If the car is neutral in slow corners but understeers in fast ones, the aero balance moves rearward with speed, so rake or the front aero needs to change rather than the ARB.
- **Steering-torque proxy:** self-aligning torque peaks before front lateral force (falling pneumatic trail). Torque plateauing while steering angle keeps rising is a live, model-free sign that the front axle is saturated. This is standard tyre physics, not sourced here.
- **How engineers present it:**
  - Track map coloured by U (blue understeer / red oversteer).
  - XY scatter of U against a_y, one colour per speed band.
  - Per-corner table of U by phase.
  - Lap-to-lap or stint-trend plots of U at a fixed corner, to show drift with fuel and tyre wear.
  - Only the MoTeC built-in channel and the AiM difference channel are sourced above. The presentation forms are common practice, inferred.

### Gaps
- Could not retrieve the exact MoTeC built-in oversteer formula or the Knox formula (MoTeC forum redirected and Rennlist returned 403). One Rennlist user asked about an unexplained 2.5× factor in the Knox calculation.
- Valkyrie wheelbase, steering ratio and CG position for iRacing's model were not researched. Read them from the car's session-string setup, or estimate them.
- No source with typical understeer-gradient values for an LMH or prototype in deg/g.

## Aero platform: ride height and rake under load, porpoising and bottoming, aero balance shift with speed

### Takeaway
For a high-downforce prototype, the platform analysis is ride height and rake against speed, plus bottoming events. In iRacing this is **IBT-only**, because ride-height channels are disk-only. A live proxy from shock deflection is plausible but would need calibrating. Rake (rear minus front ride height) is the main aero-balance lever in iRacing GTP cars, through the pushrod offsets.

### Cited Findings
- iRacing ride-height channels (`CFrideHeight`, `CRrideHeight`, `CFSRrideHeight` "front spring ride height", per-corner RH) are flagged disk 1 / live 0. Shock deflection and velocity are disk 1 / live 1. — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- iRacing's 2017 telemetry article:
  - Uses front and rear ride-height averages built as math channels from the four corner channels.
  - Defines rake as rear average minus front average.
  - Checks these "to check aerodynamics at a new track" before relying on garage data.
  - Reads damper traces: flat sections suggest coil bind. Traces that hover around one position suggest stiff suspension. A high-rate bump stop looks similar but without the flat sections.

  — [iRacing, Commodore's Garage #21](https://iracing.com/?p=226974)
- iRacing's Cadillac V-Series.R GTP manual: more rake moves aero balance forward (oversteer) and less rake moves it rearward (understeer). The rear pushrod length offset changes balance without changing downforce trim. The Acura ARX-06 manual says the same. — [Cadillac V-Series.R manual (manuals.plus copy)](https://manuals.plus/cadillac/v-series-iracing-r-gtp-vehicle-manual); [Acura ARX-06 manual (manuals.plus copy)](https://manuals.plus/iracing/acura-arx-06-gtp-buggy-manual)
- Community GTP setup "skill" pages give unverified bottoming thresholds:
  - Any per-corner ride height ≤ 0 mm at speed counts as bottoming.
  - Centre front splitter ride height < 5 mm at speed counts as a splitter risk.
  - A claimed 30 mm minimum front static ride height conflicts with a manual figure of about 20 mm.

  — [skills.lc iracing-gtp-engineer](https://skills.lc/tfunk1030/isetup/tfunk1030-isetup-gtp-setup-builder-skill-skill-md) (unverified, AI-generated community content)
- Stiffer corner springs give a better aero platform (less ride-height change) but less mechanical grip over bumps. Set ride height and rake first, then springs, ARBs and dampers. — [Sim Racing Manual](https://simracingmanual.com/setups/springs-dampers-arbs/); [Mental Apex Racing](https://mentalapexracing.com/setups-guide/) (search summaries; which source said which is not certain)
- A MoTeC user (in ACC, not iRacing) saw about 0° rake on the straights despite a positive static rake. This shows why dynamic rake must be checked in data. — [Steam ACC discussion](https://steamcommunity.com/app/805550/discussions/0/2646360117221471469) (search summary)
- A 2026 blog on high-downforce setup reports that aero balance in iRacing's garage aero "calculator" depends on ride height, and that the calculator inputs are best taken from telemetry. — [WS Speed Analytics, May 2026](http://wsspeedanalytics.blogspot.com/2026/05/setup-rationalization-for-high.html) (search summary; which page carried this exact claim is not fully certain)

### Inferences
- **Analyses (all IBT):**
  - Front and rear RH, and rake, plotted against V². Linear fits give each axle's aero "compliance" (mm per (m/s)²).
  - Minimum RH per corner and straight, and the count of samples at or below the bottoming threshold.
  - Rake at the apex of high-speed corners compared with the garage aero-calculator inputs. Feed the measured dynamic RH back into the calculator to read the actual aero balance per corner.
  - Pitch and roll under braking and cornering (`Pitch`, `Roll`, live) as platform-attitude checks.
- **Live proxy:** `shockDefl` front and rear, less their values in a low-speed straight-line reference window. Differenced and averaged per axle, this gives heave and pitch travel, scaled by a motion ratio fitted against `.ibt` RH. The same proxy can drive a "platform drift over stint" alert as fuel burns. Unverified approach.
- **Porpoising / aero oscillation:** look for a sustained oscillation in RH, `PitchRate` or `VertAccel` on straights above a speed threshold. An FFT or a band-pass RMS works. Whether iRacing's aero model produces porpoising at all for the Valkyrie is unknown. Treat this as a detector that may never fire.
- **Speed-dependent balance:** combining the RH-vs-speed fits with balance-vs-speed (Balance section) separates "aero balance moves with speed because rake changes" from "tyre or mechanical balance".
- **Downforce estimate:** spring rate × (shock deflection) × motion-ratio² summed per axle, minus static load, gives an approximate aero load per axle. In principle that is a downforce and aero-balance estimate, but iRacing's dampers, bump stops and heave elements make it rough. It needs setup-sheet spring rates and motion ratios that iRacing does not publish. Mark as NO for reliable values.

### Gaps
- No iRacing statement on the Valkyrie's aero map, its minimum legal or sensible ride height, or whether its model includes porpoising.
- No verified bottoming threshold for iRacing GTP or LMH cars. The figures above are community and unverified.
- Motion ratios and heave-spring layout for iRacing's Valkyrie not found.

## Dampers and springs: shock velocity histograms, bump and rebound balance, kerb strikes

### Takeaway
Damper histograms are fully possible in iRacing, **live and from .ibt**, because shock velocity is published on both. The professional method uses whole fast laps and roughly ±250 mm/s in ~20 mm/s bins. Read it by band: 0–5 mm/s friction, 5–25 low speed (transient balance and aero platform), 25–200 high speed (bumps), above 200 kerbs. Aim for near-symmetry and left/right match. Aero cars often run more low-speed rebound. 60 Hz sampling limits the high-speed tail.

### Cited Findings
- HP Academy damper histogram method:
  - **Range and laps.** Road racing uses about +250 to −250 mm/s in bins about 20 mm/s wide. Use whole fast laps only, excluding in-laps, out-laps and safety-car laps. Look at all four corners together.
  - **Bands.** 0–5 mm/s is dominated by friction. 5–25 mm/s (low speed) is the main range for transient entry/exit balance, heave, pitch, roll and aero. 25–200 mm/s (high speed) comes mainly from bumps. Above 200 mm/s is kerb strikes, where blow-off settings matter.
  - **Targets.** The baseline target is a histogram symmetric between compression and rebound, from an energy-balance argument. It is a starting point, not always optimal. Left and right should match on each axle. Aero-focused cars often run more low-speed rebound to hold chassis attitude.
  - **Method.** Predict how each change will move the histogram, then confirm it against run-to-run noise. Pair the histogram with driver feedback and lap time.

  — [HP Academy, damper histogram](https://www.hpacademy.com/courses/professional-motorsport-data-analysis/damper-analysis-damping-histogram/)
- A velocity histogram "is nothing more than a time counter for specific velocity bins". One experienced poster is "used to seeing bump of roughly 50% of the rebound damping", while another doubts that bump/rebound balance targets are useful. Repeatability of the histogram shape when the car works well matters more. Shock velocity needs the motion ratio from sensor to shaft. — [Rennlist, shock histogram](https://rennlist.com/forums/data-acquisition-and-analysis-for-racing-and-de/875745-shock-histogram.html) (search summary; forum opinion)
- AiM's Suspension Analysis tool separates low and high speed bump and rebound at configurable thresholds, with the low-speed band shown as "Normal". — [AiM Suspension Analysis guide (me-mo-tec)](https://www.me-mo-tec.de/content/media/2229_Suspension_analysis_100_eng.pdf) (search summary)
- iRacing publishes per-corner `shockVel` (m/s) and `shockDefl` (m), plus car-specific centre `CFshockVel`/`CRshockVel`, live and on disk at 60 Hz. Sub-tick `_ST` variants are listed as new. — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- iRacing's article reads damper traces for coil bind (flat tops) and stiffness. — [iRacing, Commodore's Garage #21](https://iracing.com/?p=226974)

### Inferences
- **Implementation:**
  - `shockVel` × 1000 gives mm/s. Check the sign convention against braking: front shocks should read compression under brakes.
  - Histogram over valid green laps. Report the % of time per band, a compression/rebound skew per band, and the L–R difference per axle.
  - Report separately for straights and corners (the app already segments corners). Low-speed content in corners is what matters for balance; high-speed content on straights shows bumps.
- **Kerbs:** count samples above 200 mm/s per corner. This extends the app's kerb-use feature with chassis-side severity, showing which corner's kerb is costing platform.
- **Springs and travel:** a `shockDefl` histogram (position, not velocity) shows travel used and time near the bump-stop/packer region. Combine it with ride-height minima (IBT) for spring and packer choice.
- **Caveat:** these are sim dampers. iRacing gives damper clicks, not force curves, so "symmetric" means time balance only. Matching it to clicks is empirical: change, re-run, compare, as HP Academy's predict-then-confirm method describes.

### Gaps
- iRacing's `shockVel` sign convention and whether it is shaft velocity or wheel velocity were not confirmed.
- Whether the Valkyrie in iRacing has separate LS/HS bump/rebound adjusters, or heave dampers, was not researched.
- No source quantifies how much 60 Hz under-represents the high-speed tail.

## Tyres: temperature spreads, wear patterns, degradation over a stint, wheel slip and locking, and the traction circle

### Takeaway
I/M/O temperature spreads diagnose camber (edges) and pressure (middle). In iRacing they are **PIT-snapshot live** and **continuous in .ibt**, so a post-run trace analysis is possible but not a live one. Wear is PIT-only. Degradation over a stint is best modelled live from fuel-corrected lap time, which the app's fuel model already supports. Wheel slip and locking can be detected from wheel speeds (iRacing's own article used a 20 mph wheel-to-opposite-wheel lockup rule). g-g diagrams from LatAccel and LongAccel are fully live.

### Cited Findings
- The middle temperature is mainly driven by pressure, the edges mainly by camber and toe. Lower pressure shifts load to the shoulders. About 10–20 °C inner-to-outer at mid-corner is a ballpark. — [HP Academy, IR tyre temp sensors](https://hpacademy.com/courses/professional-motorsport-data-analysis/advanced-sensors-ir-tyre-temp-sensor) (search summary)
- A 20–30 °C inner-edge excess points to too much camber or toe-out. — [HP Academy Q&A](https://www.hpacademy.com/q-and-a/my-tyre-is-hotter-on-the-outside-what-does-this-mean/) (search summary)
- Forum rules of thumb, all anecdotal:
  - About 1 psi per 5 °C of middle-vs-average difference. — [Corvette Forum](https://www.corvetteforum.com/forums/autocrossing-and-roadracing/1784252-what-does-this-tire-temp-data-show-me-a-x-app.html)
  - Spread targets range from 3–5 °C to 10–20 °C. — [Rennlist pyrometer thread](https://rennlist.com/forums/racing-and-drivers-education-forum/473538-tuning-with-a-pyrometer.html)
- In iRacing, "there is no single correct number across iRacing". Use the pattern across bands between stints to judge camber and pressure. Some cars show live pressures that rise as the tyre warms, which the article calls "a rough proxy". Wear is "percent tread remaining" (100% = new). — [GitGud Racing Academy](https://gitgudracingacademy.com/guides/iracing-tire-management/)
- iRacing's older blog: temperature is "highly transient and tends to spike as the result of high cornering loads". A slow pit-lane run cools the tyre and can reflect straight-line camber. Lock-ups, spins or contact make end-of-run data unreliable. — [iRacing, "Hot and tired"](https://www.iracing.com/hot-and-tired/) (via sibling notes; dated 2010)
- Coach Dave's iRacing **GT3** baseline is hot pressures 1.50–1.55 bar and hot tyre temperatures 80–90 °C. It gives no GTP figures. — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/understanding-tire-pressures-in-iracing/) (via sibling notes)
- iRacing's article defines a lockup math channel as a 20 mph difference between a wheel and its opposite wheel. It also uses left/right pressure differences and arranges temps by position on the car to spot chassis issues, such as a cold RR in turns 1 and 2. — [iRacing, Commodore's Garage #21](https://iracing.com/?p=226974)
- A G-G diagram characterises a vehicle's operating envelope across speed and acceleration. Linearised stability analysis applies only to the steady-cornering part of the envelope. — [Oxford ORA paper](https://ora.ox.ac.uk/objects/uuid:52e68647-08da-4262-a5c6-85b38085ec47/files/m1f5cf7d8eca3dde84814b184ee17a4eb). g-g diagrams are often built from simulation or quasi-steady-state optimisation. — [arXiv 2504.10225](https://arxiv.org/pdf/2504.10225)
- VRS's paid "Competitive" tier adds advanced channels including tyres, wheel slip and ride height for iRacing. — [RaceData, best telemetry software 2026](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)

### Inferences
- **Remapping:** iRacing names tread zones Left/Middle/Right, so inner and outer swap between the left and right sides of the car. The app must remap before applying "inner slightly hotter" logic. This was inferred in the sibling tyre notes as well.
- **IBT temperature trace (new capability):**
  - Per corner, the temperature rise of each tyre and the I/M/O spread at the apex.
  - Which tyre saturates first over a stint. In a clockwise vs anticlockwise track, the loaded outside-front usually limits.
  - Compare with the app's "tyre sliding work" per corner. If work and temperature rise do not correlate, the model needs recalibrating.
- **Degradation model (live):**
  - Lap time minus the fuel-mass effect (the app's model), regressed on laps on the tyre. Use green laps only, and exclude traffic and tow laps using the app's tow detection.
  - The slope is s/lap of tyre loss. If its curvature rises, the tyre is past its cliff.
  - Pair with Δwear%/lap from stop snapshots to project laps until a wear limit, which supports the double-stint decision.
- **Slip ratio:**
  - SR = (wheel speed − vehicle speed)/vehicle speed, with vehicle speed from `VelocityX` or the mean of the non-driven fronts on throttle.
  - Locking shows as SR ≪ 0 under braking. Wheelspin shows as rear SR ≫ 0 on throttle.
  - Peak-grip slip for race slicks is typically a few to ~10%. That is general tyre knowledge, not sourced here; calibrate on the car.
  - Without live wheel speeds, fall back on `BrakeABSactive` and on decel shortfall against the previous lap.
- **g-g use:**
  - Plot LatAccel vs LongAccel per speed band. Note that LatAccel includes gravity, so use YawRate×V where banking matters.
  - The outer envelope at high speed vs low speed shows aero grip growth.
  - The "fill" of the envelope in the combined quadrants shows trail-braking and throttle-on-exit use, a driver-coaching view.
  - Grip utilisation per corner = measured |a| ÷ envelope |a| at that speed and direction.

### Gaps
- No published operating temperature window or hot-pressure target for iRacing's GTP/LMH tyres (also a gap in the sibling notes).
- No confirmation that wheel speeds are live for GTP cars. Flags are from a single community copy.
- No sourced slip-ratio threshold for locking beyond iRacing's 2017 "20 mph difference" rule, which is crude at high speed.

## Brakes: bias effectiveness, locking, ABS activity, deceleration efficiency, bias shift with fuel load

### Takeaway
Brake analysis is largely live in iRacing. Brake line pressure, ABS setting and (where published) ABS-active, wheel speeds, and LongAccel cover bias effectiveness, which axle locks, ABS reliance, and deceleration against speed. Bias shift through a stint has to be inferred from trends, because no source quantifies it.

### Cited Findings
- iRacing publishes brake line pressure per corner (`RRbrakeLinePress`, bar, live and disk), `dcABS` (in-car ABS setting, live and disk) and the newer `BrakeABSactive` (bool; flags not shown). — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- iRacing's article uses wheel speeds for lockups (20 mph wheel vs opposite wheel) and overlays brake input with speed to compare drivers. — [iRacing, Commodore's Garage #21](https://iracing.com/?p=226974)
- iRacing GTP endurance advice: re-check brake bias during a stint as tyres wear. — [Box This Lap GTP endurance guide](https://boxthislap.org/iracing-gtp-endurance-guide-beginners/) (via sibling notes)

### Inferences
- **Bias effectiveness:**
  - Ratio of front to rear line pressure (should match the bias setting; this also verifies the channel).
  - Which axle shows the first negative slip excursion in each braking zone. Front-first is the stable default.
  - Peak decel achieved.
  - Per corner, the app already suggests bias. Adding "which axle hit the ABS or lock limit first" turns that suggestion into evidence.
- **ABS activity:** % of braking time with ABS active, per corner and per lap. High ABS time with no decel gain means bias or pressure is too aggressive or the ABS map too intrusive. Rising ABS time through a stint means tyres or fuel load are changing.
- **Deceleration efficiency:**
  - Peak and mean `LongAccel` in each zone against entry speed. A high-downforce car decelerates harder at high speed.
  - The ratio to the same corner's best lap isolates driver variation.
  - Plotting decel against speed across the lap gives an aero-plus-tyre braking envelope.
- **Bias shift with fuel:** in prototypes the fuel cell sits behind the driver, near the CG. As fuel burns, mass falls and the static front/rear split may shift slightly. The trend in "first axle to lock" against fuel mass, over a stint, is the evidence base. No source quantifies the shift for the Valkyrie; derive it from data.

### Gaps
- Whether all four `brakeLinePress` channels and `BrakeABSactive` are published for the Valkyrie.
- Whether the Valkyrie in iRacing has ABS at all (real LMH cars run ABS). Not researched.
- No sourced brake-bias-vs-fuel sensitivity.

## Gearing and engine: shift points, time in gear, top speed against drag, rev-limiter time

### Takeaway
All of this is live from `RPM`, `Gear`, speed, and the app's existing tow and wind models. Top-speed-vs-drag needs the tow and wind correction the app already has.

### Cited Findings
- `RPM` is live and on disk. `CarIdxRPM` and `CarIdxGear` (every car) are live-only. `WindVel` and `WindDir` are measured at start/finish. — [iRacing Telemetry Documentation gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- iRacing's ATLAS example workbook uses math functions such as `F_SpeedKPH` and `F_LatAccelG` and a circuit map built from `LapDistance`. — [iRacing ATLAS quickstart (PDF)](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf)

### Inferences
- **Shift-point analysis:** the RPM at each upshift against the RPM where wheel-force curves cross. Approximate the cross from `LongAccel` at full throttle in adjacent gears against speed, from the car's own data. Report early or late shifts per straight.
- **Time in gear and limiter time:** a histogram of RPM per gear, and time at or above about 98% of the limiter. Use the session-string shift-light/redline fields if present; not verified here. Limiter time on a straight's end means gearing is too short for that straight, or that tow is present (the app's tow flag).
- **Top speed against drag:** with the same power, V_max ∝ (P/CdA)^(1/3). Comparing V_max per straight, corrected for tow and headwind, across setups (wing, rake) gives a relative drag index. Wind is only measured at start/finish, so the correction is approximate.
- **Other cars' gearing:** `CarIdxRPM` and `CarIdxGear` are live for every car, so competitor gear and RPM at a speed-trap point can be compared live. This is a competitor-intelligence extension, if allowed by series rules.

### Gaps
- Valkyrie power curve and gear ratios in iRacing not researched.
- The exact session-string field names for redline and shift lights were not verified in this research.

## Lap time simulation, theoretical best or optimal lap, and separating the driver from the car

### Takeaway
The pro toolset compares laps in distance mode with a time-difference trace (ATLAS's TDiff, iRacing's own ATLAS example), uses sector and corner best sums for a theoretical best, and uses a lap-time simulator for setup sensitivity. In iRacing, theoretical best and driver-vs-car comparisons are fully live from the app's corner segmentation. A true lap simulator is not possible from iRacing data alone (no tyre or aero model export), though a quasi-steady g-g-based estimate is.

### Cited Findings
- iRacing's ATLAS quickstart:
  - Load two `.ibt` sessions as layers, show overlays and get a "TDiff" variable showing the time difference between layers, "very useful in measuring time gained or lost from lap to lap".
  - Distance mode, set by the Distance and Speed parameters, plots data against distance around the track for run-to-run comparison.
  - Circuit segments define corners and straights for navigation.

  — [iRacing ATLAS quickstart (PDF)](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf)
- Garage 61 lets drivers compare laps with other drivers in the same car, and syncs setups and ghost laps. RaceData says it "does not explain the gap for you". — [RaceData, best telemetry software 2026](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software); [Coach Dave, Delta vs Garage 61](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
- Coach Dave Delta splits each corner into braking, entry, apex and exit, and offers "Auto Insights" corner coaching. — [RaceData, best telemetry software 2026](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)
- g-g diagrams are often built from simulated experiments or quasi-steady-state optimisation. — [arXiv 2504.10225](https://arxiv.org/pdf/2504.10225)

### Inferences
- **Theoretical best:**
  - Sum of each driver's best corners. The app already segments corners. Report it per driver and for the team-combined best.
  - The gap between theoretical and actual best shows consistency. The gap between a driver and the team-best corner shows driver delta.
  - Use corner segments rather than fixed sectors, so they match the app's coaching units.
- **Driver vs car separation:**
  - Compare drivers in the **same** car and setup at similar fuel and tyre age, using the app's fuel model to correct.
  - Time lost where the car is at the grip envelope (high g-g utilisation, stable balance) is a car or setup limit.
  - Time lost where utilisation is low (late throttle, early brake, coasting) is a driver issue.
  - In practice: per-corner Δtime split into inputs (driver) vs envelope (car).
- **Quasi-steady lap estimate:**
  - Fit the car's g-g-V envelope from the team's own fast laps.
  - Run a forward/backward speed-profile integration along the track curvature (curvature = YawRate/V from data).
  - This gives a "what the envelope allows" lap and a per-corner potential. It is useful to rank where time is available, not to predict setup changes. Building it from data is feasible offline.
- **Setup sensitivity:** iRacing exposes no tyre or aero model, so true lap simulation for setup sensitivity is NO. A/B testing on track remains the method.

### Gaps
- No source on whether MoTeC i2, Pi Toolbox or ATLAS have a built-in "theoretical best from segments" feature in their current versions. Not searched successfully.
- No public lap-time simulator calibrated for iRacing's Valkyrie found.

## Which analyses are standard in MoTeC i2, Pi Toolbox, ATLAS, and the iRacing sim tools (Garage 61, VRS, Track Titan, Coach Dave Delta)

### Takeaway
Engineering tools (ATLAS, MoTeC i2, Pi Toolbox, AiM Race Studio) give the raw capability: math channels, histograms, XY plots, overlays and distance mode. They can read iRacing data, and iRacing itself shipped an ATLAS 9 importer. The sim coaching tools (Garage 61, Track Titan, Coach Dave Delta, VRS) focus on driver inputs, lap comparison, AI coaching and setups. Only VRS's paid tier is described as exposing tyre, wheel-slip and ride-height channels. None of the sim tools is documented as doing balance, damper or aero-platform analysis, which leaves room for the app.

### Cited Findings
- **ATLAS:**
  - iRacing provided an ATLAS 9 importer (`iracingSession.dll`, "iRacing binary telemetry" format), a sample MX-5 workbook and a function library. Its features cover user math functions (Function Editor), distance mode, two-layer overlays with TDiff, and a circuit definition editor with corner and straight segments.
  - The document shows a 2011 sample file and does not state its own date.

  — [iRacing ATLAS quickstart (PDF)](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf)
- **MoTeC i2:**
  - i2 Pro is free. It shows channels such as ride height and suspension travel, with math channels. iRacing needs a converter. — [RaceData, best telemetry software 2026](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)
  - Conflict: another guide says MoTeC and Cosworth Pi Toolbox can read `.ibt` directly. — [Trophi.ai iRacing telemetry guide](https://www.trophi.ai/post/how-to-use-iracing-telemetry-to-find-faster-lap-times-a-practical-guide) (search summary)
  - i2 has a built-in oversteer global math channel. — [MoTeC forum](https://forum.motec.com.au/viewtopic.php?p=7621) (search summary)
- **AiM:** publishes an iRacing setup guide for its sim software. Its Suspension Analysis tool has low/high-speed bump/rebound bands. — [AiM iRacing guide (PDF)](https://www.aim-sportline.com/download/doc/eng/simracing/iRacing_102_eng.pdf); [AiM Suspension Analysis](https://www.me-mo-tec.de/content/media/2229_Suspension_analysis_100_eng.pdf)
- **Garage 61:**
  - Free and iRacing-only, with Pro at about €5/month billed yearly. It offers real-time team telemetry for free, setup and ghost-lap sync, and no AI explanation. — [RaceData, best telemetry software 2026](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)
  - Live timing has been free since May 2026. — [Coach Dave, Delta vs Garage 61](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
  - Another source says everything is free during alpha, with an optional Pro plan. — [PickMerit](https://pickmerit.com/blog/iracing-telemetry-and-coaching-apps)
- **VRS:** iRacing-only. Free, Dedicated $4.99/month, Competitive $9.99/month. The Competitive tier adds tyre, wheel-slip and ride-height channels, and coach setups come in data packs. The free plan keeps telemetry for 3 months. — [RaceData](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software); [PickMerit](https://pickmerit.com/blog/iracing-telemetry-and-coaching-apps)
- **Track Titan:** multi-sim. The free tier has a live overlay with delta and pedal inputs. Plus ($7.99/month) adds AI tips, and there are Setup and Ultra plans. — [RaceData](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software); [PickMerit Track Titan vs Delta](https://pickmerit.com/blog/track-titan-vs-coach-dave-delta-sim-racing-telemetry-coaching)
- **Coach Dave Delta:** $12.99/month or $109/year in one source; £11.99/£12.49 in others. No free plan. It splits corners into braking, entry, apex and exit, offers Auto Insights, and installs setups. — [RaceData](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software); [PickMerit](https://pickmerit.com/blog/iracing-telemetry-and-coaching-apps); [Coach Dave setup subscriptions 2026](https://coachdaveacademy.com/tutorials/best-iracing-setup-subscriptions-in-2026-compared/)
- **Trophi.ai:** live AI voice coaching for iRacing, ACC, LMU and F1 25; $14.99/month list price. — [RaceData](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)
- **Source caveat:** the RaceData article (published 27 Nov 2026, updated 14 Dec 2026) is written by a competing tool. It does not cover Pi Toolbox, and does not say whether any tool has histograms or a theoretical/optimal lap. — [RaceData](https://www.racedata.ai/blogposts/best-sim-racing-telemetry-software)

### Inferences
- **What the app could add that the sim tools are not documented as doing** (in order of value and feasibility, given the live and IBT split):
  1. Phase- and speed-split balance (U and K), plus sideslip and steering-torque saturation. Live.
  2. Live damper histograms and kerb severity from `shockVel`. Live.
  3. Brake-axle-lock-first and ABS-time evidence for the bias suggestions. Live, if wheel speeds and ABS-active are published.
  4. Post-session `.ibt` pass for ride height, rake against speed, bottoming, and on-track tyre temperature traces. IBT.
  5. Fuel-corrected degradation slope and a wear projection. Live plus pit snapshots.
  6. Theoretical-best and driver-vs-car split per corner. Live.
- ATLAS, MoTeC and Pi Toolbox are where the team's engineer could do ad-hoc checks. The app's value is automating the checks above per corner and per stint, which those tools leave to the user.

### Gaps
- No current (2026) source found for Cosworth Pi Toolbox's iRacing support, or for whether the iRacing ATLAS importer still works with current ATLAS 10/11 versions.
- Channel-level feature lists for Garage 61, Track Titan and Coach Dave Delta were not available. Official docs were not reached, and comparison blogs did not list channels.
- Prices conflict between comparison sites; all are affiliate-style or competitor-written.
