# Pit Wall PW_ audit: wheelspin (PW_SpinPct, PW_Wheelspin), lock-up (PW_LockPct) and pedal overlap (PW_PedalOverlap)

Read-only audit, 28 Dec 2026. Repo: `/home/user/iracing-live-data-viewer-om-2` (HEAD 572dc1e). Nothing in it was changed. Tests run first:
`PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider backend/tests/test_slip.py backend/tests/test_derived.py` → **21 passed in 17.03 s**.

Data replays imported the repo's own `backend/bridge/slip.py` read-only (`python3 -I -B`, scripts in `/tmp/claude-0/s/441980211396/scratchpad/scripts/`, outputs in `/tmp/claude-0/s/441980211396/scratchpad/slip_audit/`). The pack exports are sampled at **15 Hz** (SessionTime step 0.0667 s), while the bridge runs at 60 Hz (`backend/config.py:12`). So each export sample was fed to `SlipMeter` 4 times, which keeps its tick-count constants (`STABLE_TICKS`, `MIN_SAMPLES`) at their 60 Hz meaning. Shift transients finer than 67 ms cannot be seen in this data.

Data used:
- **963 Motegi (evening, 26 Dec 2026):** iRacing laps 11–13, `pack_2201/export/…_220005_laps.csv`.
- **963 Motegi (morning):** `pack_m1108`.
- **Valkyrie, Watkins Glen Classic Boot (21 Dec):** `pack_20261221-2057`.
- **ARX-06 Motegi (26 Dec):** `pack_acura1501`.
- **F4 Sebring race (26 Dec):** laps 7–9, `pack_1547`.
- **Archived records:** each pack's `history/*.jsonl` `lap_health` records and `coach/sessions/*.jsonl` lap records.

## 1. What PW_SpinPct / PW_LockPct compute, how the gear ratios are learned, and the arithmetic

### Takeaway
Each tick the streamed channels compute `ratio = RPM / Speed`. They compare it with a per-gear "expected" ratio and report the percentage above it on the throttle (spin) or below it on the brakes (lock). The expected ratio is learned live per session, in memory only, from the lower quartile of part-throttle samples. Until 120 such samples exist, it is taken from flat-out samples above 45 m/s. The arithmetic and the sign convention are correct and match the textbook slip-ratio form. The weak point is the learned baseline (section 4), not the formula.

### Cited Findings
- **Inputs.** `NEEDS = ("RPM", "Speed", "Gear", "Throttle", "Brake")`, plus the optional `Clutch`. The channels are added only when the car's live headers report all of NEEDS. — [slip.py:36-38](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); [channel_registry.py:382-399](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py)
- **Bridge loop.** `bridge_engine` builds one `SlipMeter()` per streaming session. Each tick it calls `slip_meter.update(RPM, Speed, Gear, Throttle, Brake, Clutch)` and stores the two results as `PW_SpinPct` / `PW_LockPct` SampleValues. The PW keys themselves are never read from iRacing. — [bridge_engine.py:188-196, 212-214, 284-288](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py)
- **ATLAS definitions.** Both channels have units `%`, format `%5.1f`, display range 0–30, group "Pit Wall". Descriptions: "revs ahead of the gear's road speed on the throttle (wheelspin)" and "revs behind the gear's road speed on the brakes (driven wheels locking)". — [channel_registry.py:382-389](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py)
- **Constants:**
  - `MIN_SPEED_MS 12.0`, `MIN_SAMPLES 120` ("2 s at 60 Hz"), `KEPT 1800` (30 s at 60 Hz), `REFIT_EVERY 60`, `QUANTILE 0.25`.
  - `SPIN_THROTTLE 0.30`, `SPIN_BRAKE 0.05`, `LEARN_THROTTLE (0.05, 0.90)`, `FAST_MS 45.0`.
  - `LOCK_BRAKE 0.10`, `CLUTCH_IN 0.95`, `STABLE_TICKS 15` (0.25 s at 60 Hz).
  - Source: [slip.py:40-50](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- **Which samples are learned from.** The car must be in gear (≥ 1), at 12 m/s or more, with RPM > 0, the clutch "engaged" (Clutch ≥ 0.95, or no Clutch channel), Brake < 0.05, and the gear held for ≥ 15 ticks. From those:
  - 5 % ≤ Throttle < 90 % goes into the "clean" pool.
  - Throttle ≥ 90 % at Speed ≥ 45 m/s goes into the "fast" pool.
  - Flat out below 45 m/s is never learned from.
  - Source: [slip.py:94-102](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- **How the ratio is fitted.** `GearRatios.add` keeps up to 1800 samples per gear per pool in a deque. It refits every 60 new samples, using the clean pool if it has ≥ 120 samples and the fast pool otherwise. The ratio is the sorted list's element at `int(0.25*(n-1))`, i.e. the lower quartile. — [slip.py:62-73](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- **Storage.** The ratios live only in the `SlipMeter` object created at bridge start, so they are per bridge session and are not saved to disk. — [bridge_engine.py:196](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py); [slip.py:56-60](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- **Formulas.**
  - Spin = `max(0, (ratio/expected − 1)·100)`, only when engaged, Throttle ≥ 0.30, Brake < 0.05 and the gear held ≥ 15 ticks.
  - Lock = `max(0, (1 − ratio/expected)·100)`, only when engaged, Brake ≥ 0.10 and the gear held ≥ 15 ticks. There is no throttle condition.
  - Both are rounded to 2 decimals.
  - So lock is only computed under braking and spin only on the throttle off the brakes, as the descriptions claim.
  - Source: [slip.py:106-114](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- **Textbook slip ratio.** SAE J670 defines it from the wheel's angular velocity Ω, the free-rolling tyre's effective radius R_C ("can be calculated from the revolutions per kilometer") and the vehicle's forward speed V. The slip ratio is the gap between ΩR_C and V as a percentage of V. — [Wikipedia: Slip ratio](https://en.wikipedia.org/wiki/Slip_ratio)
  - With RPM ∝ Ω × gear ratio and `expected` = revs per m/s at free rolling, `ratio/expected − 1` = ΩR_C/V − 1. That is the driving slip with the right sign. `1 − ratio/expected` is the braking slip as a positive number, so 100 % means a stopped wheel.
- **Hand check, synthetic (the test's numbers).**
  - Spin: gear 4 learned at 146.5 rpm per m/s. At 40 m/s with RPM = 146.5 × 40 × 1.12 = 6563.2, ratio = 6563.2 / 40 = 164.08, and spin = (164.08 / 146.5 − 1) × 100 = **12.0 %**.
  - Lock: RPM = 146.5 × 38 × 0.8 = 4453.6 at 38 m/s gives ratio 117.2, and lock = (1 − 117.2 / 146.5) × 100 = **20.0 %**.
  - The tests assert 12 ± 0.6 and 20 ± 0.6. — [test_slip.py:22-36, 63-69](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_slip.py)
- **Hand check, real data (963, lap 11, Turn 10 hairpin exit, 3246.5 m, 2nd gear).**
  - RPM 7278.1 at Speed 34.935 m/s gives ratio 208.33. The learned 2nd-gear ratio is 193.34, so PW_SpinPct = (208.33 / 193.34 − 1) × 100 = **7.75 %**.
  - Relative to the coasting ratio of 187.56 (section 4), the same sample is (208.33 / 187.56 − 1) × 100 = **11.07 %**.
  - Sources: [export CSV](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005_laps.csv); [replay output](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **Learning speed from a cold start.** On the 963's lap 11, every gear in use had a ratio within the first lap: 2nd at 7.6 s, 5th at 13.4 s, 4th at 26 s, 3rd at 38 s, 1st at 68 s and 6th at 79 s. 388 of 3179 samples (12 %) came out None.
  - Valkyrie at Watkins Glen: all 7 gears within 90 s.
  - ARX-06: by 27 s.
  - F4: 2nd gear (used only at the Sebring hairpin) was not learned in 2.7 laps and needed a second pass.
  - Source: [963 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [Valkyrie](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/valkyrie_wg.txt); [ARX-06](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/arx06_motegi.txt); [F4](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)
- **Design notes in the repo's CLAUDE.md agree with the code:**
  - Line 211: lower quartile of part throttle (5–90 %), 1800 kept, refit every 60, used from 120; spin ≥ 30 % throttle off the brakes; lock on brake ≥ 10 % with the gear held 15 ticks and the clutch in; missing until learned; 0 below 12 m/s.
  - Line 216: the fast pool was added on 10 Nov.
  - Source: [CLAUDE.md:211, 216](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)

### Inferences
- The formula, the signs and the gating match the docstring and the design notes, and the tests pass. Any error comes from what `expected` is (section 4), not from the sums.
- All tick-based constants assume the 60 Hz default. If `sample_frequency_hz` is lowered to 20 Hz, the gear-held gate becomes 0.75 s and MIN_SAMPLES becomes 6 s. This is a caveat, not a bug.

### Gaps
- No 60 Hz recording was available, so behaviour inside a shift (< 67 ms) is inferred from 15 Hz data.

## 2. Does engine RPM against iRacing's Speed measure driven-wheel slip? (reference speed, diff, tyres, shifts, clutch, hybrid, front locks, wheel-speed channels)

### Takeaway
Mostly yes. iRacing's `Speed` is GPS (chassis) speed, not wheel speed. With the clutch engaged, engine RPM is fixed to the driven axle's average wheel speed through the gear ratio. So RPM / Speed measures the **rear axle's average** longitudinal slip on these rear-drive cars.

Caveats:
- A single spinning wheel shows only partly through the differential.
- Driveline wind-up during shifts can show up as apparent slip.
- Front lock-ups cannot be seen at all, and the suggested ABS fallback (`BrakeABSactive`) never fires in these cars' data.
- iRacing publishes no per-wheel speeds live.

Neither hybrid system breaks the kinematics: on the LMDh cars the motor sits in the gearbox, ahead of the wheels. The Valkyrie (in reality and in iRacing) has no hybrid at all.

### Cited Findings
- **iRacing's own channel descriptions** (header text recorded in the pack export):
  - `Speed`: "GPS vehicle speed", m/s.
  - `RPM`: "Engine rpm".
  - `Clutch`: "0=disengaged to 1=fully engaged".
  - `ThrottleRaw`: "Raw throttle input".
  - `BrakeABSactive`: "true if abs is currently reducing brake force pressure".
  - Source: [963 export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json); same text in a third-party SDK variable list: [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/v0.6.0/variables.md)
- **No per-wheel speed channel exists.** The SDK variable list has only the vehicle-level `Speed`. Its per-wheel variables cover shocks, tyre temperatures and wear, pressures and brake line pressure. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/v0.6.0/variables.md)
  - The 963's export lists all 310 channels its live header published, and none is a wheel speed. — [963 export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json)
  - The SimHub forum admin, 9 Dec 2021: "Such data is not available from iRacing as it's considered as an 'unfair advantage' by iRacing developers", listing wheel slip and wheel lock among the missing channels. This is a community statement, not iRacing's own. — [SimHub forum](https://simhubdash.com/community-2/simhub-support/iracing-individual-wheel-lock-up-property)
  - Whether .ibt files carry wheel speeds was not confirmed (see Gaps).
- **RPM measures the axle average.** In a differential the ring gear turns at the mean of the two half-shaft speeds: ω_ring = (ω_L + ω_R)/2. — [Wikipedia: Differential](https://en.wikipedia.org/wiki/Differential_(mechanical_device)); [MathWorks Open Differential](https://www.mathworks.com/help/autoblks/ref/opendifferential.html)
  - So a lone inside rear wheel spinning 10 % with the outside rolling would show as about 5 % on an open diff. A limited-slip diff narrows that gap. The setups here have clutch-pack rear diffs (Valkyrie preload 40 Nm, 963 preload 80 Nm, 4 friction plates). — [Valkyrie export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_20261221-2057/export/pitwall_channels_Aston_Martin_Valkyrie_LMH_20261221-205747.json); [963 export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json)
- **Professional practice.** A professional data-analysis course measures drive slip as driven wheel speed over undriven wheel speed minus 1. It says the ideal is "logging each wheel speed separately". Estimating driven speed from engine speed, gear ratios, final drive and tyre radius is a fallback where "there's a lot of scope for errors to creep in". — [HP Academy, traction and drive slip](https://hpacademy.com/courses/professional-motorsport-data-analysis/acceleration-and-gearing-traction-and-drive-slip)
- **Peak slip.** The same lesson puts the peak drive slip ratio for its example tyre at about 4 %. Other sources put the peak at roughly 4–10 % depending on tyre and load. — [HP Academy](https://hpacademy.com/courses/professional-motorsport-data-analysis/acceleration-and-gearing-traction-and-drive-slip); search summary of [LFS forum](https://lfs.net/forum/post/593902) (forum claim, low weight)
- **Tyre radius changes with speed.** The effective rolling radius grows with speed because centrifugal force pushes the tread outward. — Patent text surfaced by search: [USPTO 12221088](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12221088)
  - In-data size of the effect: flat out in the same gear, the ratio drops 0.5–0.8 % between below and above 45 m/s (963 3rd: 159.85 → 158.52; Valkyrie 3rd: 177.27 → 175.92; F4 4th: 147.30 → 146.52). This mixes tyre growth with falling drive force at higher speed. — [963](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt), [Valkyrie](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/valkyrie_wg.txt), [F4](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt) replays
- **Reference speed: Speed versus body-frame VelocityX.** Speed/VelocityX − 1 has a median of 0.02–0.04 % and a 99th percentile of 0.23–0.79 % across the four cars. GPS speed rather than longitudinal velocity therefore adds well under 1 % error except in big slides. — section J of each replay output, e.g. [963](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **LMDh hybrid layout (963, ARX-06).** The Bosch MGU sits in the bellhousing between engine and gearbox, attached to the front face of the spec Xtrac P1359 gearbox and driving it through a geartrain. Its torque reaches the rear wheels through the gears. — [Autosport, the spec hybrid spine of LMDh cars](https://www.autosport.com/imsa/news/inside-the-spec-hybrid-spine-of-lmdh-cars/10412541/); [Bosch Motorsport LMDh hybrid](https://bosch-motorsport.com/products-and-services/product-highlights/hybrid-system-lmdh/)
  - In the 963's data `PowerMGU_K` reads about +40 kW at full throttle, about −6 kW coasting and about −190 kW under braking. The hybrid therefore adds rear braking torque in every braking zone. — [963 ratio-by-throttle output](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_ratio_by_throttle.txt); [963 rows near 4683 m](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_lap12_end_stop_rows.txt)
- **The Valkyrie is not a hybrid.** The Valkyrie AMR-LMH runs without the road car's hybrid system, with a 6.5 L Cosworth V12 and a 7-speed Xtrac sequential. — [Wikipedia: Aston Martin Valkyrie AMR-LMH](https://en.wikipedia.org/wiki/Aston_Martin_Valkyrie_AMR-LMH); [evo](https://www.evo.co.uk/aston-martin/valkyrie/206179/heres-the-aston-martin-valkyrie-lmh-in-its-final-le-mans-ready-form)
  - iRacing's Valkyrie export has no `PowerMGU_K` channel at all, while the 963 and ARX-06 exports do. The brief's "both hybrid" is wrong for the Valkyrie. — [Valkyrie export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_20261221-2057/export/pitwall_channels_Aston_Martin_Valkyrie_LMH_20261221-205747.json)
- **Front locks.** The docstring itself says "Front lock-ups don't show in the revs of a rear-drive car: on cars with ABS, BrakeABSactive (streamed with the live channels) is the one to read". CLAUDE.md:211 repeats it. — [slip.py:25-26](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); [CLAUDE.md:211](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
  - In all four exports `BrakeABSactive` has status "dead" (never left 0, max 0.0), even though the 963, Valkyrie and ARX-06 have an adjustable `dcABS`. — [963](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json), [Valkyrie](file:///tmp/claude-0/s/441980211396/scratchpad/pack_20261221-2057/export/pitwall_channels_Aston_Martin_Valkyrie_LMH_20261221-205747.json), [ARX-06](file:///tmp/claude-0/s/441980211396/scratchpad/pack_acura1501/export/pitwall_channels_Acura_ARX-06_20261226-150017.json), [F4](file:///tmp/claude-0/s/441980211396/scratchpad/pack_1547/export/pitwall_channels_FIA_F4_20261226-154729.json) export JSONs
- **The coach's front lock went unseen.** On iRacing lap 11 the car coach flagged a **front lock** at T7–T8 S Curve (coach lap 5, `front_lock: true`). Front locks are invisible to RPM, and `BrakeABSactive` stayed 0, so ATLAS has no channel that shows it. — [coach session jsonl](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl)
- **The car coach infers lock-ups from the chassis, not from wheel speed:**
  - Rear lock: countersteer, body slip angle over its limit, or yaw with no steering, at brake > 0.6.
  - Front lock: a deceleration dip below 80 % of the window peak at brake > 0.85, or the balance index jumping under braking.
  - So the coach's "rears locking" calls and PW_LockPct measure different things.
  - Source: [car_coach.py:216-218, 1164-1189](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
- **Shifts.**
  - The `Gear` channel reads **0 mid-shift**. In those samples `Throttle` shows the auto-blip (0.75) while `ThrottleRaw` is 0 and the brake is on (25 samples on the 963's laps 11–12, 59 on the ARX-06, 13 on the F4).
  - The slip code returns (0, 0) for gear < 1 and restarts the gear-held count.
  - In the 15 Hz data, the error on the first upshift sample is up to +18.4 % (963, 2→3 at 1761 m) and is gone by the next sample.
  - The 0.25 s gate covers about 4 samples, so upshift spikes are blocked. The same gate also hides up to 0.25 s of real spin after a 1→2 shift at a corner exit (963 lap 11 at 1714 m: +9.1 %, +1.4 %, +5.8 %).
  - Source: [963 replay, sections A, G, H](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **Clutch.**
  - On the 963, Valkyrie and F4, `ClutchRaw` stays 1.0 while driving (paddle shifts).
  - `Clutch` dropped below 0.95 at speed only 30 times on the 963 laps, all in one straight-line stop in 5th at the end of the run, where the anti-stall opened it to about 0.22. It never dropped during a shift at 15 Hz.
  - The clutch gate is therefore effectively an anti-stall gate. Source: [963 rows](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **Pit limiter and rev limiter.** Neither changes the engine-to-wheel coupling. No special handling is in the code, and none is needed. TC does not reduce `Throttle` below the 30 % spin gate when `ThrottleRaw` is ≥ 30 %: zero such samples in all four cars. — [slip.py:94-114](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); replays section A

### Inferences
- **"Driven wheels" is correct.** For the 963, ARX-06 and F4 (rear-wheel drive) PW_LockPct is the rear axle's braking slip. On the 963 it includes the effect of −190 kW of regen applied through the gearbox. That is real rear slip worth seeing, but it is not a "lock-up" in the usual sense.
- **Regen-driven slip caveat.** The MGU-K regen is not modulated by the hydraulic ABS as far as the data shows; this is an inference.
- **Downshift oscillation caveat.** In the 963's T5 downshift sequence (lap 11, 1572–1585 m, 4th gear, brake 0.74, regen −192 kW) the ratio swung 116.5 → 126.6 → 116.9 → 114.6 → 124.3, i.e. ±5 % at 15 Hz. That looks like driveline wind-up or a shift transient rather than a steady tyre slip. RPM measures the crank end of the driveline, not the wheel. The published 13.1 % peak there should be read with that in mind. This is an inference; the 15 Hz data cannot settle it.
- **Front locks are not covered.** They are the common lock-up on these cars under hard braking, and the ATLAS session has no channel for them. Wheel speeds would fix that, but iRacing does not publish them live.

### Gaps
- Whether iRacing .ibt files (as opposed to live telemetry) contain per-wheel speeds was not established. The sources found cover live/SDK variables only, and an iRacing "Commodore's Garage" telemetry article in the search results hints at wheel-speed math channels but was not read.
- Why `BrakeABSactive` never fires: ABS never engaged, or the flag is not implemented for these cars. Not determinable from the exports.
- The ATLAS function `PW_Wheelspin`'s note, the brief's "Segers" reference, and SAE J670's own text could not be accessed; Segers' book contents were not found online (only catalogue pages, e.g. [SAE R-367](https://saemobilus.sae.org/books/analysis-techniques-racecar-data-acquisition-r-367)).

## 3. What is sent when not learned yet, or when the gates are closed (None vs 0.0)

### Takeaway
None goes to ATLAS as `DATA_STATUS_MISSING` only when an input is missing or the gear's ratio is not yet learned. Every other "cannot measure" case is sent as a valid **0.0**: neutral, reverse, mid-shift Gear = 0, below 12 m/s, clutch disengaged, the gear held for less than 0.25 s, off the throttle or off the brakes. A 0.0 therefore often means "not measured", not "no slip".

### Cited Findings
- **The return values:**
  - (None, None) if any of RPM, Speed, Gear, Throttle or Brake is None.
  - (0.0, 0.0) if gear < 1, Speed < 12 m/s or RPM ≤ 0.
  - (None, None) if the gear has no learned ratio.
  - Otherwise spin and lock both start at 0.0 and are filled only when their gates pass.
  - Source: [slip.py:88-114](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
- The docstring states "Before a gear has `MIN_SAMPLES` of either the channels are missing, not 0". The test asserts `(None, None)` before learning and `(0.0, 0.0)` at 5 m/s. — [slip.py:20-21](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); [test_slip.py:101-105](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_slip.py)
- **How ATLAS receives them.** `atlas_writer` sends any non-number as `DoubleSample(value=0.0, status=DATA_STATUS_MISSING)` and numbers as `DATA_STATUS_VALID`. — [atlas_writer.py:453-460](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py)
- **How often the gates hide braking samples.** On the 963's laps (warm meter), 199 of 737 braking samples (Brake ≥ 10 %, v ≥ 12) read lock exactly 0.0. 170 of those are because the gear had been held under 15 ticks (back-to-back downshifts) and 27 because the clutch was out. — [963 replay, section F](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
  - F4: 122 of 540, 99 of them the gear-held gate. — [F4 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)

### Inferences
- About a quarter of braking-zone samples on the 963 and F4 read 0.0 % "lock" because they could not be measured, and these cluster exactly where rear locks after downshifts happen.
- A reader of ATLAS, or the AI tool that reads the .ssn2 (CLAUDE.md:211), could take those zeros as "no lock". The same applies to spin in the first 0.25 s after each upshift and below 43 km/h.

### Gaps
- None.

## 4. Real-data check: do the learned ratios and readings make sense?

### Takeaway
The spin channel behaves as designed:
- Top-gear flat out reads about 0 %, partly by construction.
- Slow-corner exits spike to 5–12 %, in the same corners where the car coach logged wheelspin and "stepped out" (963: Turn 10 hairpin, Turn 5, Victory Corner).

The **learned baseline is biased high.** Coasting ratios match the garage's gear-step pattern within about 0.4 %. The learned "part-throttle lower quartile" sits **+1.3 % to +3.1 %** above them on the GTP cars (963 morning 1st gear +5.0 %) and **+2.2 % to +8.0 %** on the F4. The cause is that the tyres are already slipping at part throttle.

Effects:
- PW_SpinPct under-reads spin by about that amount: the F4's Sebring-hairpin spin is largely hidden.
- PW_LockPct over-reads by the same amount, so every braking zone shows 3–7 % "lock" with no lock-up.
- A genuine rear lock is still seen clearly: 22 % on a straight-line stop in 5th.

### Cited Findings
- **Revs per m/s rise steadily with throttle.** 963 Motegi 2nd gear, by throttle band:

  | Throttle band | rpm/(m/s) | LongAccel (m/s²) |
  |---|---|---|
  | 0–5 % (coast) | 187.56 | −2.99 |
  | 5–20 % | 188.51 | −2.22 |
  | 20–50 % | 192.20 | −0.26 |
  | 50–90 % | 195.66 | +3.73 |
  | 90 %+ | 202.99 | +9.06 |

  1st gear runs from 233.79 coasting to 254.55 flat out. — [963 ratio-by-throttle output](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_ratio_by_throttle.txt)
- **The garage's speed-in-gear figures** (`SpeedInFirst…Seventh` in the car setup, a zero-slip kinematic quantity) reproduce the coasting ratios' gear steps.
  - 963 (Short stack, 123.1/153.4/187.5/… km/h), anchored on 2nd's coast 187.56: 1st = 187.56 × 153.4 / 123.1 = **233.73** vs coast 233.79; 3rd = 153.45 vs coast 153.81.
  - ARX-06: 269.47 vs 268.85; 184.96 vs 185.15; 160.36 vs 160.87.
  - Valkyrie: 172.74 vs 173.04; 143.96 vs 143.78.
  - Source: [garage_vs_learned.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/garage_vs_learned.txt)
- **Learned ratio against coast / garage step, per gear:**

  | Car (session) | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th |
  |---|---|---|---|---|---|---|---|
  | 963 Motegi evening | +2.95 % | +3.08 % | +1.83 % | +2.11 % | +1.72 % | +1.59 % | – |
  | 963 Motegi morning | +5.04 % | +3.42 % | +1.58 % | +1.76 % | +1.61 % | +1.46 % | – |
  | ARX-06 | +2.53 % | +2.98 % | +1.64 % | +1.62 % | +1.63 % | +1.43 % | +1.29 % |
  | Valkyrie WG | +0.63 % | +0.29 % | +1.17 % | +1.39 % | +0.92 % | +0.81 % | +0.55 % |

  Source: [garage_vs_learned.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/garage_vs_learned.txt)
- **F4 Sebring (no garage gear speeds), learned against coast medians:**

  | Gear | Learned | Coast | Offset |
  |---|---|---|---|
  | 2nd | 238.23 | 220.65 | **+7.97 %** |
  | 3rd | 184.04 | 177.08 | +3.93 % |
  | 4th | 146.34 | 142.03 | +3.03 % |
  | 5th | 121.71 | 118.31 | +2.87 % |
  | 6th | 106.62 | 104.31 | +2.21 % |

  Source: [F4 replay, sections B and C](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)
- **The docstring's premise.** It calls part throttle the regime "where the tyres hardly slip and any slip only pushes it up". It also claims the fast pool is "within 1 % of the part-throttle figure". — [slip.py:12-20](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
  - The fast-pool claim holds (963 4th: fast 132.24 median vs part 131.64).
  - The premise does not hold: the part-throttle lower quartile in 1st–3rd is 1.5–3 % above coasting on the GTP cars.
- **Top-gear cruise, flat out, warm meter.** Median PW_SpinPct:
  - 963: 0.00 % in 4th above 60 m/s, 0.11 % in 5th, 0.04 % in 6th.
  - Valkyrie: 0.05 % in 6th, 0.03 % in 7th.
  - ARX-06: 0.06 % in 6th.
  - Low-gear flat out reads more: 963 2nd at 30–45 m/s 4.96 %; ARX-06 2nd 4.37 %.
  - Source: replay section E: [963](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt), [Valkyrie](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/valkyrie_wg.txt), [ARX-06](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/arx06_motegi.txt)
- **Spin against the coach, 963 lap 11.** On iRacing lap 11 (= coach lap 5, ended 21:56:41), PW_SpinPct ≥ 4 % runs per corner compare with the car coach's logged `exit_wheelspin_s`:

  | Corner | PW_SpinPct ≥ 4 % | Coach `exit_wheelspin_s` |
  |---|---|---|
  | T10 Hairpin | 1.33 s (peak 7.9 %, 2nd) | 1.13 s, `exit_stepped_out: true` |
  | T5 | 1.27 s (peak 11.7 %, 1st) | 0.67 s |
  | T13–T14 Victory Corner | 0.99 s | 0.53 s |
  | T9 V Corner exit | 1.07 s | 0.27 s |
  | T11 90 Degree | 0.80 s | 0.20 s |
  | T1–T2 | 0.27 s | 0.07 s |

  Lap 12 gives the same ranking. — [963 replay, section D](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [coach session jsonl](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl)
- **The car coach's own wheelspin baseline is different:**
  - It is the median of the last 300 ratios off the brakes (brake < 0.02, v > 15), which includes flat-out spinning samples.
  - Spin is a ratio ≥ 4 % above that median, with ThrottleRaw ≥ 0.3, counted only in the "exit" phase (throttle > 0.4).
  - Source: [car_coach.py:227-234, 1136-1142, 2105-2119](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
  - On 963 2nd gear, that median of off-brake samples is about 194–195. That is already 3.5–4 % above coast, so the coach's threshold sits at about +8 % over free rolling; PW_SpinPct's 4 % sits at about +7.2 %. — derived from [963 replay, section B](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **Lock readings in normal braking.** PW_LockPct ≥ 3 % appeared in 66 runs over 963 laps 11–12, covering every braking zone, typically 3.5–8 % with a median of 2.57 % over all braking samples. On the same laps the coach logged `rear_lock: false` in every corner.
  - Worked example, T1 lap 11, 6th gear at 250 km/h: the peak 5.6 % means a ratio of 102.10 × (1 − 0.056) = 96.38. Against the garage-step ratio of 100.49 that is (1 − 96.38/100.49) × 100 = **4.1 %** braking slip. About 1.5 points of the reading is the baseline offset.
  - Source: [963 replay, section F](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [garage_vs_learned.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/garage_vs_learned.txt)
  - F4: lock median 3.94 % over braking samples, 90th percentile 8.16 %. — [F4 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)
- **A genuine rear lock.** In the 963's straight-line stop in 5th at the line (lap 12 4720 m → lap 13 31 m, brake 0.59–0.81, regen about −188 kW, Clutch 1.00), the ratio fell 114.5 → 108.6 → 102.1 → 95.5 → 89.5 as speed fell from 48 to 35 m/s.
  - At t = 1219.77: 3105 rpm / 34.71 m/s = 89.46, so lock = (1 − 89.46/114.51) × 100 = **21.9 %**.
  - The next sample (Clutch 0.98, which passes the 0.95 gate, while the anti-stall began opening it) gives 2312/33.67 = 68.67, i.e. **40.0 %**. Part of that is clutch slip. Clutch then reads 0.22.
  - Source: [963 replay, section F](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [963_lap12_end_stop_rows.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_lap12_end_stop_rows.txt) (rows 1217.43–1219.90)
- **The F4's Sebring hairpin.** 2nd gear is used only there. Its learned ratio is the lower quartile of hairpin-exit part throttle (p25 238.48, median 241.88 against coast 220.65). So PW_SpinPct flat out in 2nd reads a median of 0.00 %, peaking about 5–6 %, while revs per m/s are 7–14 % above coasting. — [F4 replay, sections B, D, E](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)

### Inferences
- **The learned baseline contains the tyre's normal drive slip** at part throttle in that gear: about 0.3–1.4 % for the Valkyrie, 1.3–3 % for the 963 and ARX-06 (5 % in the 963's 1st on one pack), 2–8 % for the F4. The coast ratios agree with the garage's zero-slip gear steps to about 0.4 %, so coasting (or very light throttle) is much nearer free rolling. Coasting carries a little engine-braking and regen slip, about −6 kW of MGU on the 963.
- **PW_SpinPct is therefore "spin above this car's usual part-throttle slip in this gear"**, not a slip ratio. It reads about 1.5–3 points low in low gears on the GTP cars and up to about 8 points low in the F4's 2nd gear. A 7.8 % hairpin-exit reading on the 963 is about 11 % against free rolling.
- **Spin readings cannot be compared fairly across gears or cars**, because the offset is larger in low gears, which are learned at higher torque.
- **PW_LockPct reads high by the same offset.** It also includes normal braking slip (rear brakes plus about 190 kW of regen on the 963). A 3–7 % reading is ordinary braking, not a lock-up; a real rear lock looked like 20 %+. The description "driven wheels locking" invites misreading.
- **"Same story" check.** PW_SpinPct and the car coach point to the same corners (T10 hairpin, T5, Victory Corner on the 963). Durations differ because the two use different baselines and gates. PW_LockPct and the coach's `rear_lock` do not tell the same story: the coach infers lock-ups from yaw, PW_LockPct reports rear braking slip.

### Gaps
- The garage's speed-in-gear assumes some reference rpm (about 8000 for the 963 and Valkyrie, about 9800 for the ARX-06, implied by the coast ratios). It validates the gear **steps**, not the absolute free-rolling ratio. The absolute zero-slip value lies between coast and the 5–20 % throttle band (963 2nd: 187.56–188.51).
- The F4 setup has no `SpeedIn*` fields, so its baseline offsets rest on coast medians alone.

## 5. PW_Wheelspin: legacy name, streamed or not, conflicts, and whether the FDL matches the streamed version

### Takeaway
`PW_Wheelspin` exists only as an ATLAS FDL function (`PW_Wheelspin:Functions`) for sessions recorded before 10 Nov 2026. It is **not streamed** and has a different name and source from `PW_SpinPct:iRacing`, so there is no double-definition conflict. It differs from PW_SpinPct in almost every respect:
- fixed Valkyrie ratios;
- ThrottleRaw instead of Throttle;
- 10 m/s instead of 12;
- no brake, clutch or gear-held gates;
- medians that include spin, instead of a lower quartile.

It is wrong on any car but the Valkyrie: the 963 always reads 0, and the ARX-06 reads 12–17 % "spin" constantly in 4th–7th. On the Valkyrie it is blind below about 3–4 % in 1st–3rd, and it spikes 11–15 % on upshifts.

### Cited Findings
- The generator's docstring says that since 10 Nov 2026 the bridge streams these values ("PW_SpinPct in slip.py for PW_Wheelspin") and "These functions are now only for sessions recorded before then". — [make_atlas_functions.py:1-6](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- derived.py: "The function PW_Wheelspin isn't here: PW_SpinPct (slip.py) is the same measure with each car's gear ratios learned". — [derived.py:26-27](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- CLAUDE.md: the slip channels are "named apart from the stateless ATLAS function `PW_Wheelspin`, which stays for old sessions". The workbook now points PW_Wheelspin traces at PW_SpinPct. — [CLAUDE.md:211-212](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- The workbook lists `PW_SpinPct` on two pages and **PW_LockPct on none**. — [make_atlas_workbook.py:42-43, 92](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py)
- **The FDL:** `stack = 1`; if 1 ≤ g ≤ 7 and v > 10 and ThrottleRaw ≥ 0.3, then spin = (RPM/v/ratio − 1)·100, kept only if > 0.
  - Fixed ratios: Short 277.0/219.5/178.3/146.5/127.5/110.6/95.9; Long 252.5/200.1/159.9/132.1/115.1/100.0/86.7.
  - The comment says they are the "median off the brakes, above 15 m/s".
  - The shipped .xfn file matches the generator.
  - Source: [make_atlas_functions.py:39-41, 95-114, 143](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py); [PW_Wheelspin.xfn](file:///home/user/iracing-live-data-viewer-om-2/tools/atlas_functions/PW_Wheelspin.xfn)
- **The FDL replayed against PW_SpinPct** (throttle ≥ 30 %, off the brakes, v ≥ 12):
  - **Valkyrie, Short stack, the right car:** FDL median 0.00 % in every gear, and > 0 on only 0–3 % of samples in 1st–2nd. PW_SpinPct medians are 2.08 % / 0.97 % there.
  - **963:** FDL is 0.00 % in all gears, > 0 on ≤ 1 % of samples.
  - **ARX-06:** FDL medians run from 3.35 % in 2nd and 7.00 % in 3rd up to 11.85 %, 12.97 %, 14.53 % and 16.84 % in 4th–7th, and are > 0 on 100 % of samples. PW_SpinPct medians are 0.06–1.9 %.
  - **Upshifts:** the FDL's first sample after an upshift reads up to 14.5 % (Valkyrie) and 27.5 % (ARX-06).
  - Source: [fdl_vs_stream.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/fdl_vs_stream.txt)
- **The FDL's Valkyrie ratios against the Watkins Glen Valkyrie's garage-step ratios** (same "Short" stack): 1st 277.0 vs 265.6 (+4.3 %), 2nd 219.5 vs 211.9 (+3.6 %), 3rd 178.3 vs 172.7 (+3.2 %), 4th +1.8 %, 5th +1.3 %, 6th +1.1 %, 7th +0.8 %. — [garage_vs_learned.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/garage_vs_learned.txt)
- An earlier check, recorded in the repo, found the FDL "within a few % of the learned version" over 8 Oct Long Beach laps. — [CLAUDE.md:100](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)

### Inferences
- The FDL's medians off the brakes include flat-out spin, so its low-gear ratios are inflated even more than PW_SpinPct's lower quartile. It is the least accurate of the three wheelspin measures: FDL, PW_SpinPct and the car coach.
- Because it is unused for new sessions, its harm is limited to someone applying it to a non-Valkyrie or post-10-Nov session in ATLAS.

### Gaps
- Whether any pre-10-Nov sessions in the ATLAS store are from cars other than the Valkyrie could not be checked.

## 6. PW_PedalOverlap: definition, thresholds, units, and agreement with lap_health and the car coach

### Takeaway
PW_PedalOverlap = min(ThrottleRaw, BrakeRaw) when both are above 5 %, else 0.0; it is None if a pedal reading is missing. The value is a fraction from 0 to 1. The streamed version and the FDL are identical. Its value is the same quantity lap_health uses for "both past 30 %" and the beep uses for a "deep" overlap: min(brake, throttle) ≥ 0.30.

On real laps, a replica of lap_health's rule reproduced the archived `pedal_overlaps` records exactly. Every lap_health overlap and the coach's "0.4 seconds" call appear in the ATLAS trace. The trace also shows 1–4 extra light overlaps per lap, between 5 % and the coach's 10 % / 15 %. **Correct.**

### Cited Findings
- **Streamed definition.** `t > 0.05 and b > 0.05` → `round(min(t, b), 3)`, else 0.0; None if either is missing. The inputs are ThrottleRaw/BrakeRaw, falling back to Throttle/Brake if a car lacks the raw ones. Units "", format `%4.2f`, display range 0–1. — [derived.py:87, 200-202, 278-281](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **The FDL is the same:** `if (t > 0.05 && b > 0.05) r = min`, else 0, reading `$ThrottleRaw`/`$BrakeRaw`. — [make_atlas_functions.py:83-91](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py); [PW_PedalOverlap.xfn](file:///home/user/iracing-live-data-viewer-om-2/tools/atlas_functions/PW_PedalOverlap.xfn)
- **lap_health:**
  - An overlap is BrakeRaw > 0.10 and ThrottleRaw > 0.15 off pit road, lasting at least two readings.
  - It records the run's maximum of min(br, thr).
  - Per lap it records the `count`, `longest_s` (first to last reading) and `both_past_30pct` (overlaps whose max min ≥ 0.30, with their positions).
  - Source: [lap_health.py:152-163, 245-250](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/lap_health.py)
- **The car coach:**
  - Same thresholds (brake > 10 %, throttle > 15 %, raw pedals so "the downshift blip doesn't count").
  - Excludes pit road, below 15 m/s, out laps, warm-up and pace laps.
  - Spoken call when the overlap lasts ≥ 0.35 s.
  - Beep at ≥ 0.35 s, or when both pedals are ≥ 0.30 for 0.05 s (two 20 Hz readings), then each second.
  - Source: [car_coach.py:194-203, 1282-1334](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py); [CLAUDE.md:148, 284](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- **Why the raw pedals matter.** iRacing's processed `Throttle` shows the auto-blip during downshifts: 0.75 with ThrottleRaw 0, Gear 0, brake on, in 25 samples on 963 laps 11–12. With `Throttle` instead of ThrottleRaw each blip would read as an overlap of min(0.75, brake). — [963 replay, section A](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)
- **963 Motegi, lap 11.**
  - Replica: count 7, longest 0.40 s, both ≥ 30 % 7 times at [107, 797, 1481, 2139, 2608, 3005, 3809] m.
  - Archived lap_health for lap 11 (start 1015.5 s): **identical**.
  - Source: [963 replay, section I](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [history jsonl](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/history/Mobility_Resort_Motegi_-_Full_Road_Course__Porsche_963_GTP/20261226_offline213821_0_OfflineTesting.jsonl)
- **963 Motegi, lap 12.** Count 8, longest 0.27 s, both ≥ 30 % 8 times at [103, 786, 1488, 2149, 2610, 3011, 3798, 4683] m, **identical** to the archive. — same sources
- **F4 Sebring race, laps 7 and 8.**
  - Replica: 5 / 0.13 s / [819, 1841, 2638, 3130, 3884] m and 5 / 0.13 s / [818, 2635, 3889] m.
  - Archived `20261226_91029435_2_Race.jsonl` laps 7 and 8: **identical**.
  - Source: [F4 replay, section I](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt); [F4 history](file:///tmp/claude-0/s/441980211396/scratchpad/pack_1547/history/Sebring_International_Raceway__FIA_F4/)
- **What the ATLAS trace shows on the same laps.** PW_PedalOverlap > 0 forms 10 runs on 963 lap 11 and 10 on lap 12, against 7 / 8 lap_health overlaps. The extras are light:
  - lap 11: 960 m (0.67 s, peak 0.09), 4181 m (0.05), 4270 m (0.07);
  - lap 12: 2354 m (0.13), 4199 m (0.17).
  - Each lap_health deep overlap appears as a PW run with peak ≥ 0.30 at the same position. The T5 one on lap 11 (1481 m, peak 0.49, 0.47 s including the last sample) is the one the coach called as "Brake and throttle together into T5, 0.4 seconds".
  - F4: 6 and 9 PW runs against 5 and 5.
  - Source: [963 replay, section I](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [history jsonl call record](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/history/Mobility_Resort_Motegi_-_Full_Road_Course__Porsche_963_GTP/20261226_offline213821_0_OfflineTesting.jsonl); [F4 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/f4_sebring.txt)

### Inferences
- ATLAS and Pit Wall's spoken calls tell the same story for the overlaps that matter. A PW_PedalOverlap trace ≥ 0.30 is exactly lap_health's "both past 30 %" and the beep's deep overlap. Traces above roughly 0.10–0.15 that last ≥ 0.35 s are the spoken calls.
- The only mismatch is presentational: the 5 % floor shows small overlaps the coach ignores, and PW is not excluded on pit road or out laps. The unit is a fraction (0–1) on a "%"-styled pedal input, which is consistent with iRacing's own pedal channels.

### Gaps
- None.

## 7. Verdicts, severity and proposed fixes (in words, not applied)

### Takeaway
- **PW_PedalOverlap:** correct.
- **PW_SpinPct:** correct sums, systematic baseline bias. Correct with caveat, **medium**; effectively wrong for the F4's 2nd gear.
- **PW_LockPct:** correct sums, but biased high, misleading name/description, about a quarter of braking samples written as 0 when unmeasured, and blind to front locks. Correct with caveat, **medium**.
- **PW_Wheelspin (FDL):** legacy, not streamed. Wrong outside the Valkyrie and inaccurate on it. **Low**, because it is unused for new sessions.

### Cited Findings
- **PW_SpinPct — correct with caveat, Medium.**
  - Arithmetic and sign verified: 12.0 % / 7.75 % worked examples, section 1.
  - The baseline sits +1.3–3.1 % above free rolling on the GTP cars and +2.2–8.0 % on the F4 (section 4).
  - The 0.25 s gate after each upshift and the < 12 m/s cutoff are written as 0.0 (section 3).
  - Sources: [slip.py:12-20, 98-111](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); [garage_vs_learned.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/garage_vs_learned.txt)
- **PW_LockPct — correct with caveat, Medium.**
  - It reads 3–7 % in every 963 braking zone with no lock-up flagged by the coach. The reading combines normal rear braking slip, regen and the baseline offset.
  - It caught a genuine rear lock (22 %), and let a 40 % sample through at Clutch 0.98.
  - 199 of 737 braking samples were written as 0.0 because they could not be measured.
  - Front locks are invisible, and the documented `BrakeABSactive` fallback never left 0 in four cars.
  - No workbook page shows PW_LockPct.
  - Sources: [963 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt); [slip.py:25-26, 112-113](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py); [make_atlas_workbook.py:42-43, 92](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py)
- **PW_Wheelspin (FDL) — wrong outside the Valkyrie, Low.** [fdl_vs_stream.txt](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/fdl_vs_stream.txt); [make_atlas_functions.py:39-41, 95-114](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- **PW_PedalOverlap — correct, no change needed.** It matches lap_health exactly on four laps of two cars. [derived.py:278-281](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); [963 replay](file:///tmp/claude-0/s/441980211396/scratchpad/slip_audit/963_motegi.txt)

### Inferences
Proposed fixes, described only:

1. **Baseline (spin and lock, Medium).**
   - Learn each gear's free-rolling ratio from near-zero-force samples instead of part throttle: coasting (throttle < 5 %, brake < 5 %, clutch in, gear held), or the lightest throttle band.
   - For gears that rarely coast (the 963 had 0 coast samples in 4th and 6th), carry the ratio across from a gear that does. Use the garage's `SpeedInFirst…Seventh` gear steps when the session's setup publishes them; they matched coast to about 0.4 % on three cars.
   - Keep today's part-throttle / fast pools only as a fallback, and document the offset they carry.
   - Re-validate with `test_slip.py`-style synthetic data that has a realistic throttle-dependent slip, and against these packs. Expected effect: low-gear spin reads 1.5–3 points higher on the GTP cars and up to about 8 points higher in the F4's 2nd; lock reads lower by the same amount.
2. **Lock semantics (Medium).**
   - Describe PW_LockPct as "rear axle braking slip (includes regen on hybrids)", not "driven wheels locking".
   - Say in the description that a few percent is normal braking. Optionally add a lock-up flag at a threshold (for example 15–20 %), and add the channel to a workbook page.
   - Tighten `CLUTCH_IN` (for example 0.99 for a few ticks), so the anti-stall's first slipping sample is not reported as lock.
3. **Missing versus 0 (Low–Medium).** Send None (DATA_STATUS_MISSING) when the measurement is impossible: clutch out, gear held under 15 ticks, Gear ≤ 0, below 12 m/s. Keep 0.0 only for "measured, no slip" or "pedal not applied", so ATLAS readers and the AI tool do not read gaps as clean.
4. **Front locks (documentation, Low).** Remove or qualify the claim that `BrakeABSactive` covers front locks: it never fired in these cars' data. State plainly that front lock-ups are not in any PW channel. The car coach's deceleration-dip method is the only detector.
5. **Pedal channel for spin (Low).** Use ThrottleRaw for the spin gate and learning, to match the car coach and the FDL. No difference was seen in these packs beyond auto-blips.
6. **Coach consistency (Low).** The car coach's wheelspin baseline (median of all off-brake samples, including spin) and PW_SpinPct's should be unified on the same free-rolling baseline, so the spoken "wheelspin" and the ATLAS trace agree on magnitude, not only location.
7. **PW_Wheelspin FDL (Low).** Mark it in its description as Valkyrie-only and stack-specific, for pre-10-Nov sessions. If it is kept, regenerate its ratios from coast-consistent values (for example garage speed-in-gear steps) rather than medians off the brakes.
8. **PW_PedalOverlap (optional, cosmetic).** Note in the description that ≥ 0.30 is lap_health's "both past 30 %" and the beep's deep overlap. Raising the floor to the coach's 10 % / 15 % is not needed for correctness.

### Gaps
- The impact of fix 1 on the car coach's calls and on TC analysis that may read PW_SpinPct was not traced, because those consumers are outside this scope.
- No 60 Hz data was available to confirm shift-transient behaviour or the downshift ±5 % oscillation.
