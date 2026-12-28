# Pit Wall motion channels (PW_SpeedKph, PW_GLat, PW_GLong, PW_GTotal) and the shared PW_ plumbing: read-only audit, 28 Dec 2026

Scope: what the bridge computes for the four motion channels, hand-checked arithmetic, iRacing input definitions, recorded data, the FDL equivalents for older sessions, and the plumbing every PW_ channel shares (registration, ranges, missing values, timing, packets). Nothing in any repository was changed. Repo paths below are relative to `/home/user/iracing-live-data-viewer-om-2/`. The scratch scripts are in `/tmp/claude-0/s/441980211396/scratchpad/scripts/` (`pw_motion_check.py`, `pw_motion_check_laps.py`, `pw_banking_check.py`, `pw_worked_example.py`), and their outputs are in `/tmp/claude-0/s/441980211396/scratchpad/pw_audit_out/`.

**Verdicts at a glance** (severity: none / low / medium / high)

| Channel | What it is | Verdict | Severity | Proposed fix (described only, not applied) |
|---|---|---|---|---|
| PW_SpeedKph | `Speed` (m/s) × 3.6, rounded to 0.01 km/h | Correct | Low (display only) | Raise the workbook's PW_SpeedKph axes from 0–320 to 0–350, the channel's own range. The Valkyrie reaches 322.9 km/h at Daytona. |
| PW_GLat | `LatAccel_ST`/`LatAccel` (m/s²) ÷ 9.80665 | Correct, with caveat | Low | Give the sign in the description ("+ = acceleration to the car's left, i.e. left-hand corners; − = right-hand"). Also say it is accelerometer-style, so banking, camber and roll add gravity. Optionally widen ±4 g to ±5 g. |
| PW_GLong | `LongAccel_ST`/`LongAccel` (m/s²) ÷ 9.80665 | Correct ("braking negative" verified) | Low | Optionally add "includes gravity on gradients" to the description. Add a test that asserts a braking value comes out negative. |
| PW_GTotal | √(lat² + long²) ÷ 9.80665, vertical left out | Arithmetic correct; description overclaims | Low | Reword "how much of the grip circle is in use" to "combined in-plane g, √(lat²+long²)". It is not normalised to available grip (downforce, banking load). |
| Shared plumbing | registration, None/NaN → MISSING, tick-aligned timestamps, one packet per parameter, one group | Correct, with caveats | Low–medium (timing, not PW-specific) | Keep a running batch start time as the repo's own rule 4 asks. Add tests for the 60 Hz fallback values, NaN and sign. Check in ATLAS that MISSING samples show as gaps. |

## Q1. What exactly is computed for each channel, and does the arithmetic hold up when worked by hand?

### Takeaway
All four channels are plain pointwise conversions with no filtering, state or smoothing. Speed is multiplied by 3.6. The two accelerations are divided by the exact standard gravity 9.80665, at 360 Hz from the `_ST` sub-sample arrays when the car has both, otherwise at 60 Hz. GTotal is `hypot(lat, long)/9.80665`. Every worked example reproduces the code's output to the last rounded digit.

### Cited Findings
- **Constant:** `G = 9.80665` at `backend/bridge/derived.py:46`. Channel set: `DERIVED_KEYS` at `derived.py:47`. The docstring at `derived.py:8-11` says "PW_GLat lateral g, 360 Hz from LatAccel_ST (60 Hz from LatAccel without it)" and "PW_GLong … braking negative".
- **Input selection (`plan`):**
  - PW_SpeedKph reads `Speed` (`derived.py:184-185`).
  - The 360 Hz path is used only when `LatAccel_ST` and `LongAccel_ST` both exist with equal count > 1 (`derived.py:186-188`). Otherwise it falls back to `LatAccel`/`LongAccel`.
  - PW_GLat is fed by `lat`, PW_GLong by `lon`, and PW_GTotal by both (`derived.py:189-194`).
  - The sub-sample count is stored per channel (`derived.py:195-196`). A 360 Hz channel gets `frequency=60*n`, `samples_per_tick=n` and " (360 Hz)" appended to its description (`derived.py:216-218`).
- **Per-tick values (`update`):**
  - `PW_SpeedKph = round(Speed*3.6, 2)` (`derived.py:255-257`).
  - `PW_GLat`/`PW_GLong = round(x/G, 4)`, per sub-sample on the 360 Hz path, otherwise a single value (`derived.py:258-265`).
  - `PW_GTotal = round(math.hypot(x, y)/G, 4)`, per sub-sample pair or single (`derived.py:266-274`).
  - `_num()` turns anything that is not a finite int or float (None, NaN, ±inf, bool) into None (`derived.py:99-100`).
  - `subs()` returns `[None]*n` when the array is missing or the wrong length (`derived.py:247-251`). `one()` takes the last element of a list (`derived.py:241-245`).
- **Worked arithmetic** (repo code run on these inputs by `scripts/pw_worked_example.py`; output is in the run log):
  - **PW_SpeedKph:** 78.2771 m/s (963 top speed, Motegi lap 12) × 3.6 = 281.79756 → `round(…, 2)` = 281.80 → shown "281.8" with `%5.1f`. Code output: 281.8 ✓.
  - **PW_GLat:** −31.125 m/s² (963 peak, 90 Degree Corner, lap 12) ÷ 9.80665 = −3.173867 → −3.1739 ✓. +9.80665 → 1.0 ✓.
  - **PW_GLong:** −25.5 m/s² ÷ 9.80665 = −2.600276 → −2.6003 ✓. −2.0 ÷ 9.80665 = −0.203943 → −0.2039 ✓.
  - **PW_GTotal:** for (−31.125, −2.0), √(968.766 + 4) = √972.766 = 31.18920, ÷ 9.80665 = 3.18042 → 3.1804 ✓. For (−25.0, −25.5), √(625 + 650.25) = 35.71064, ÷ 9.80665 = 3.64147 → 3.6415 ✓. The test case (3, 4) gives 5 ÷ 9.80665 = 0.509858 g.
  - **NaN, None and inf:** a NaN or None lat sub-sample gives None for PW_GLat and PW_GTotal. An inf long sub-sample gives None for PW_GLong and PW_GTotal, while that sub-sample's PW_GLat stays valid. A 5-element `LatAccel_ST` in a 6-sample plan gives six Nones for PW_GLat and PW_GTotal, while PW_GLong is unaffected. All of this is code output from `pw_worked_example.py`.
- **Rounding resolution:** 0.0001 g = 0.00098 m/s², and 0.01 km/h. Both are far finer than the display formats `%5.2f` (0.01 g) and `%5.1f` (0.1 km/h) (`derived.py:82-85`).
- **9.80665 vs 9.81:** the ratio is 9.81/9.80665 = 1.000342, a 0.034 % difference. At the 963's −31.125 m/s² peak that is 3.1739 vs 3.1728 g, and both display "−3.17". 9.80665 m/s² is the exact defined standard acceleration of gravity (2022 CODATA, "Exact") — [NIST](https://physics.nist.gov/cgi-bin/cuu/Value?gn).

### Inferences
- The code does what its docstring and CLAUDE.md:212 say. I found no arithmetic, unit or sign error in any of the four channels.
- PW_GLat and PW_GLong pass the iRacing sign straight through, with no negation, so their sign convention is iRacing's (see Q2).
- The choice of g constant does not matter at display precision. 9.80665 is the right constant to keep, and it matches the FDL (Q5).

### Gaps
- None for the arithmetic itself.

## Q2. Which iRacing channels feed each PW channel, what are their official units and sign conventions, and do the signs match the descriptions and the ATLAS workbook?

### Takeaway
- **Units:** iRacing's own telemetry headers give `Speed` as "GPS vehicle speed" in m/s, and `LatAccel`/`LongAccel` in m/s², each described as "(including gravity)".
- **Lateral sign:** recorded data at three tracks show iRacing uses a right-handed X-forward, Y-left, Z-up car frame. PW_GLat is **positive in left-hand corners and negative in right-hand corners**.
- **Longitudinal sign:** PW_GLong is **negative under braking**, which matches its description.
- **What needs fixing:** PW_GLat's sign is documented nowhere in the description, the tests or the workbook. The tests' "right-hander" fixture is a left-hander in iRacing's convention.

### Cited Findings
- **Units and descriptions from iRacing itself.** These are the sim's own variable headers, captured live by Pit Wall's channel probe into the pack export at `/tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json` (`channels[]`):
  - `Speed`: m/s, "GPS vehicle speed".
  - `LatAccel`: m/s^2, "Lateral acceleration (including gravity)".
  - `LongAccel`: m/s^2, "Longitudinal acceleration (including gravity)".
  - `VertAccel`: m/s^2, "Vertical acceleration (including gravity)".
  - `VelocityY`: m/s, "Y velocity". `YawRate`: rad/s.
  - The same header lists `LatAccel_ST` and `LongAccel_ST` as array channels (`array_channels_not_probed`).
- **Public documentation is thin.** The community irsdk reference gives only "LatAccel float" and "LatAccel_ST Array", with no description or sign — [irsdkdocs LatAccel](https://sajax.github.io/irsdkdocs/telemetry/lataccel.html) (raw md at github.com/sajax/irsdkdocs, master branch). A web search for the exact header text found no official iRacing page — [search result set incl. iRacing blog pages](https://www.iracing.com/grassy-know/). iRacing's ATLAS quick-start PDF is a scanned image with no extractable text — [iRacing ATLAS quickstart](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf).
- **Sign from recorded data, 963 at Motegi.** Laps 11–12 of pack_2201, 15 Hz export, recomputed by `scripts/pw_motion_check.py`; output in `pw_audit_out/motegi_963_check.txt`. Corner windows come from `analysis_app/track_corners.json` (Motegi 4746.6 m). Mean PW_GLat (lap 11 / lap 12), with the matching mean YawRate and steering:

  | Corner | Direction | Mean PW_GLat (g), lap 11 / 12 | YawRate (rad/s) | Steering (rad) |
  |---|---|---|---|---|
  | T1–2 | right | −0.97 / −0.98 | −0.28 | −0.42 to −0.44 |
  | T3–4 | left | +0.88 / +0.90 | +0.25 | — |
  | T5 | right | −0.59 / −0.66 | — | — |
  | 130R | right | −1.21 / −1.12 | — | — |
  | V Corner | left | +0.99 / +1.00 | +0.35 | +0.60 to +0.62 |
  | Turn 10 hairpin | right | −0.63 / −0.66 | — | — |
  | 90 Degree Corner | right | −0.60 / −0.65 | — | — |
  | T12 | left | +0.72 / +0.71 | — | — |

  The S Curve and Victory Corner are mixed left–right complexes, with means of −0.11 to +0.30 g and peaks of both signs.
- **Further data checks:**
  - LatAccel regressed on Speed×YawRate (centripetal v·r): slope 0.965, r = 0.988–0.989. The sign agrees, so positive yaw (counter-clockwise from above) goes with positive lateral acceleration.
  - VelocityY is positive in right-handers and negative in left-handers: the car's velocity points to its left of the nose in a right turn, which fits Y = left.
- **Sign from recorded data, F4 at Sebring.** Laps 7–8 of pack_1547; output in `pw_audit_out/sebring_f4_check.txt`. Every left corner is positive, for example T1 +0.93, T3 +0.90/+0.97, T5 +1.05/+1.04, T11 +1.04/+1.06. Every right corner is negative, for example T4 −1.27, Tower Turn −1.16/−1.22, Sunset Bend −1.01/−0.93.
- **Sign from recorded data, Valkyrie at Daytona.** Lap 10 of `packs_d23/1129`; output in `pw_audit_out/daytona_banking.txt`. The banked turns of the counter-clockwise road course read +0.9 to +1.5 g, with positive v·r, i.e. left-hand.
- **Rotation signs:**
  - At rest, VertAccel is +9.76 to +9.83 m/s², so Z is up (all pack JSONs, `current` values).
  - Roll is ≈ −0.52 rad, left side down, on Daytona's left-hand banking. At rest, LatAccel has the same sign as g·sin(Roll). Together these fit positive roll = right side down, i.e. positive rotation about +X.
  - At rest, LongAccel (−0.015 to −0.063 m/s²) has the sign of −g·sin(Pitch) (Pitch +0.003 to +0.005 rad), which fits positive pitch = nose down, i.e. positive rotation about a left-pointing +Y.
- **Reference frame:** the X-forward, Y-left, Z-up right-handed frame is the ISO 8855 / SAE J670 "Z-up" vehicle convention. SAE's Z-down variant has Y pointing right — [MathWorks vehicle coordinate systems](https://www.mathworks.com/help/vdynblks/ug/coordinate-systems-in-vehicle-dynamics-blockset.html). (That page's own yaw-sign wording is inconsistent, so it is used for the axes only.) Other sims differ; BeamNG, for example, uses +X = left — [BeamNG coordinate systems](https://documentation.beamng.com/modding/vehicle/coordinate_systems/).
- **Conflict found.** The community reference says SteeringWheelAngle is "positive floats representing radians right of center" — [irsdkdocs SteeringWheelAngle (raw md)](https://raw.githubusercontent.com/sajax/irsdkdocs/master/docs/telemetry/steeringwheelangle.md). The recorded data contradict this: mean steering is negative in every Motegi right-hander (−0.21 to −0.56 rad) and positive in the left-handers (+0.18 to +0.62 rad). The data, which agree with LatAccel, YawRate and known corner directions on three tracks, are taken as authoritative here.
- **Longitudinal sign:** LongAccel regressed on dSpeed/dt (central difference): slope 1.002/1.001, r = 0.997, intercept +0.11/+0.13 m/s² (963 Motegi). Every braking zone has negative minimum PW_GLong, for example T1–2 −2.32/−2.60 g and 90 Degree Corner −2.59/−2.42 g. The description "braking negative" (`derived.py:84`; FDL `tools/make_atlas_functions.py:52`) is correct.
- **Descriptions:**
  - PW_GLat: "Pit Wall: lateral g" (`derived.py:83`), with no sign.
  - PW_GLong: "Pit Wall: longitudinal g, braking negative" (`derived.py:84`).
  - Raw registry entries: `LatAccel` "Lateral acceleration" and `LongAccel` "Longitudinal acceleration", both "m/s2" (`backend/bridge/channel_registry.py:59-60`).
- **Workbook expectations** (`tools/make_atlas_workbook.py`):
  - The G-G scatter uses PW_GLat −4…4 and PW_GLong −4…2, i.e. more room on the negative, braking side (line 44).
  - "Braking: deceleration and gears" uses PW_GLong −4…2 (line 63). "Brake pedal vs deceleration" uses PW_GLong −4…1 (line 65).
  - The lateral axes are symmetric −4…4 (lines 42, 44, 45, 70, 75), so nothing in the workbook depends on the lateral sign.
- **Test fixture.** It is described as "A gentle right-hander at 40 m/s" yet feeds YawRate +0.15, LatAccel +4.5 and positive steering (`backend/tests/test_derived.py:128`, `:138-142`). In iRacing's convention that is a left-hander. The test still passes because the balance index only uses the product steer·yaw.

### Inferences
- PW_GLat follows the ISO-style "+ = left" convention. Many trace readers from other loggers assume the opposite, so the description should say which way is positive. This is a documentation fix with no change to values.
- PW_GLong's sign matches its description and every workbook axis.
- PW_SpeedKph uses the scalar speed magnitude, not VelocityX. In the 963 laps `Speed` − |V| ≤ 0.18 m/s. In an F4 slide (Sebring lap 8, Le Mans Curve) Speed exceeded VelocityX by up to 14.4 m/s. So PW_SpeedKph is ground speed including sideways motion, which is the usual "speed" trace.

### Gaps
- I found no official iRacing publication of the car-frame axes or sign conventions. The convention above comes from iRacing's header text plus recorded data, not from iRacing documentation.
- I found no documentation of the ordering of `_ST` sub-samples. The code assumes oldest first, newest last (`derived.py:241-245` takes `[-1]`; `bridge_engine.py:40-52` puts the newest at the tick timestamp). This could not be checked because no pack records `_ST` data.

## Q3. Does iRacing's LatAccel/LongAccel include gravity on banking and gradients, is any filtering applied, and is PW_GTotal √(GLat²+GLong²) with vertical acceleration deliberately left out?

### Takeaway
Yes, gravity is included. iRacing labels all three accelerations "(including gravity)", meaning accelerometer-style specific force. The Daytona banking data match that exactly: PW_GLat reads about 0.5 g less than the flat-ground centripetal value, and VertAccel climbs to about 2 g. Pit Wall applies no filtering, and whether iRacing filters is undocumented. PW_GTotal is exactly √(lat² + long²)/g with vertical left out, which is right for a g-g or friction-circle measure. Its "how much of the grip circle is in use" wording overclaims, because nothing normalises it to the available grip.

### Cited Findings
- **iRacing's wording:** "Lateral acceleration (including gravity)", "Longitudinal acceleration (including gravity)" and "Vertical acceleration (including gravity)" in the sim's own headers (pack_2201 JSON as above; the same text appears in `pack_1547` and the Daytona pack JSONs).
- **Banking check, Valkyrie at Daytona road course.** `packs_d23/1129`, lap 10, 100 m bins; `scripts/pw_banking_check.py`, output in `pw_audit_out/daytona_banking.txt`.
  - On the flat infield, LatAccel/(v·r) is mostly 0.93–1.06, with braking and turn-in transient bins at 0.77–1.20 (e.g. bin 1400 m: v·r 22.87, LatAccel 22.69, ratio 0.99, VertAccel 10.34 m/s²).
  - On the oval banking, with Roll ≈ −0.47 to −0.53 rad, the ratio falls to 0.55–0.78 and VertAccel rises to 16.2–20.0 m/s².
  - Worked check at bin 4700 m: v = 295.8 km/h, v·r = 19.74 m/s², Roll = −0.517 rad, so sin = 0.4942 and cos = 0.8693.
  - Predicted body-lateral specific force: v·r − g·sinφ = 19.74 − 9.80665×0.4942 = 19.74 − 4.85 = 14.89 m/s² (1.52 g). Measured LatAccel: 14.60 m/s² (1.49 g).
  - Predicted vertical: (v·r/cosφ)·sinφ + g·cosφ = 22.71×0.4942 + 9.80665×0.8693 = 11.22 + 8.53 = 19.75 m/s². Measured VertAccel: 20.01 m/s².
  - Without gravity the reading would be the full 19.74 m/s² (2.01 g), or 22.7 m/s² (2.32 g) in the horizontal plane.
- **At-rest snapshots** (pack JSON `current` values, Speed ≈ 0.0002–0.0006 m/s):
  - 963 Motegi: LatAccel 0.1499 vs g·sin(Roll 0.01495) = 0.1466 m/s².
  - Valkyrie Daytona: 0.1259 vs 0.1144.
  - 963 Daytona: 0.1581 vs 0.1147.
  - Another Valkyrie Daytona snapshot: 0.0781 vs 0.1221.
  - The sign agrees every time and the magnitudes are within roughly 3–40 %. The values may not be simultaneous, and a car on jacks or tilted could account for the spread.
- **Gradient and pitch, 963 Motegi.**
  - The residual (LongAccel − dV/dt) correlates with g·sin(Pitch) at r = −0.43/−0.45, slope −1.18/−1.26. The expected slope is −1 if LongAccel = dV/dt − g·sin(Pitch) with pitch positive nose-down. Chassis dive confounds this.
  - Mean offsets of LongAccel over dV/dt: +0.011–0.014 g (963 Motegi), +0.012–0.018 g (Acura Motegi, `pw_audit_out/motegi_acura_check.txt`), +0.04–0.05 g (F4 Sebring).
  - Worked scale: a 3° grade gives 9.80665 × sin(3°) = 0.513 m/s² = 0.052 g.
- **Pit Wall filtering:** none. `derived.py:255-274` is pointwise, with no filtering, averaging or state. The only aggregation in the bridge is for non-`_ST` array channels, which the reader averages (`backend/bridge/iracing_reader.py:112-117`). LatAccel and LongAccel are scalars in the probed cars, and the `_ST` channels are passed through as lists (`iracing_reader.py:114-115`).
- **GTotal formula:** `math.hypot(x, y)/G` (`derived.py:270`, `:274`). The FDL is `(x*x + y*y) ^ 0.5 / 9.80665` (`tools/make_atlas_functions.py:55-58`). Vertical acceleration is never read for GTotal: its inputs are only `[lat, lon]` (`derived.py:193-194`). Its description is "combined g, how much of the grip circle is in use" (`derived.py:85`).
- **Real-car loggers differ.** Some products deliberately remove gravity; for example, Race Technology's SPEEDBOX INS defines a lateral acceleration "neglecting effects of gravity" — [Race Technology wiki](https://race-technology.com/wiki/index.php/VariableDescriptions/StandardVariables). So "including gravity" is a real distinction worth stating.

### Inferences
- PW_GLat and PW_GLong are what the tyres feel in the road plane. That is the standard accelerometer trace and is what a g-g plot should use.
- On banking, PW_GLat under-reads the horizontal cornering acceleration by g·sinφ: about 0.49–0.52 g at Daytona's 30° banking. A reader comparing "lateral g" between banked and flat corners should know this, so the description should say "accelerometer: includes gravity on banking/camber".
- Including VertAccel in GTotal would add about 1 g even at rest, so leaving it out is correct.
- "Grip circle in use" is only loosely true. The available grip scales with tyre load:
  - On the banking, VertAccel is about 2 g, so a 1.5 g PW_GTotal there uses much less of the grip than 1.5 g on the flat.
  - Aerodynamic downforce raises grip with speed but does not show in VertAccel: on the flat at speed VertAccel stays ≈ 1 g, since specific force excludes gravity and downforce is balanced by the extra tyre load.
  - Rewording the description is enough. A true utilisation channel would be a separate, new design.
- The gradient effect on PW_GLong (≈ ±0.05 g on a 3° slope) is below the significance of the typical −2 to −3 g braking peaks. No change is needed beyond an optional note in the description.

### Gaps
- Whether iRacing filters or decimates the 60 Hz `LatAccel` relative to the 360 Hz `LatAccel_ST` is not documented anywhere I could find. Whether the 60 Hz value equals the newest sub-sample, an average or a filtered value is also unknown. It could not be tested because no pack records `_ST` data; every export lists them under `array_channels_not_probed`.
- The Pitch/gradient attribution is only indicative (r ≈ 0.45), because chassis pitch under braking is confounded with deceleration.

## Q4. How are PW_ channels registered and timed; are the ranges wide enough; what is sent for missing/None/NaN; and are they on the same tick and timestamp as the raw channels (contiguous timestamps, one parameter per packet, single GroupDefinition)?

### Takeaway
- **Registration:** PW_ channels are registered like raw channels, as `<name>:iRacing` FLOAT64 parameters in the single "iRacing" group, with one data-format ID and one packet per parameter.
- **Missing values:** NaN, None, inf and bool are sent as DATA_STATUS_MISSING, not as a bare 0.0.
- **Timing:** PW values carry exactly the same tick timestamp and interval as the raw channels.
- **Ranges:** the ±4 g, 0–4 g and 0–350 km/h ranges hold every 15 Hz-sampled lap value seen, with peaks of 3.34 g lateral, −3.08 g braking and 322.9 km/h. Incident spikes in iRacing's own min/max go far beyond them. The ranges are narrower than the raw channels' ±60 m/s², and the workbook's 0–320 km/h speed axis is already too low for the Valkyrie at Daytona.
- **Main plumbing caveat (not PW-specific):** each batch's start time is re-read from the wall clock rather than advanced from the previous batch. Pit Wall's own CLAUDE.md rule 4 asks for the latter.

### Cited Findings
- **Registration:**
  - `_ch(key, units, desc, fmt, lo, hi, "Pit Wall")` (`derived.py:215`) gives `atlas_identifier=f"{key}:iRacing"`, `atlas_app="iRacing"` and `frequency=60` (`channel_registry.py:33-46`).
  - The 360 Hz variants are re-registered at `frequency=60*n`, `samples_per_tick=n` (`derived.py:216-218`).
  - The ParameterDefinition carries `units`, `format_string`, `min_value`, `max_value` and `frequencies=[ch.frequency]`, as FLOAT64 (`backend/bridge/atlas_writer.py:314-333`).
  - There is one GroupDefinition, "iRacing", for every channel (`atlas_writer.py:336-343`); the "Pit Wall" group name stays in `ChannelDef.group` for the UI.
  - The config goes to both the main stream and the data stream as essential (`atlas_writer.py:359-360`).
  - `GetParameterDataFormatId` is called with a single-element `parameters=[ch.atlas_identifier]` (`atlas_writer.py:369-372`).
  - One `PeriodicDataPacket` with one `SampleColumn` is sent per parameter (`atlas_writer.py:449-482`).
- **Ranges and formats:**
  - PW_SpeedKph km/h `%5.1f` 0–350; PW_GLat g `%5.2f` −4…4; PW_GLong g `%5.2f` −4…4; PW_GTotal g `%5.2f` 0–4 (`derived.py:82-85`).
  - For comparison, the raw channels: `Speed` 0–120 m/s (432 km/h) and `LatAccel`/`LongAccel` −60…60 m/s² (±6.12 g) (`channel_registry.py:55`, `:59-60`). The unit default for m/s^2 is also ±60 (`channel_registry.py:302`).
- **What the range means in ATLAS:**
  - The Stream API protocol defines `min_value` as "Minimum value expected for samples of this parameter" and `max_value` as "Maximum value expected for samples of this parameter", while `format_string` is "applied to sample values for display" — [ATLAS protocol docs](https://docs.atlas.motionapplied.com/developer-resources/secu4/docs/).
  - ATLAS's waveform display sets Display Maximum/Minimum to "Fix the Y range so the scale does not jump", with an optional "Clip Trace" that hides trace drawn outside the range — [ATLAS Waveform display](https://docs.atlas.motionapplied.com/key-functionality/analyse/viewer/displays/waveform/).
  - The registry comment says "ATLAS only uses these for scaling; values outside them are still recorded" (`channel_registry.py:297-298`).
- **Real values vs the ranges** (15 Hz-decimated exports of 60 Hz data; full laps only):

  | Session | Max \|PW_GLat\| (g) | Min PW_GLong (g) | Max PW_GLong (g) | Max PW_GTotal (g) | Max speed (km/h) |
  |---|---|---|---|---|---|
  | 963 Motegi | 3.17 | −2.60 | +1.13 | 3.18 | 283.0 |
  | Acura ARX-06 Motegi | 2.99 | −2.72 | — | 3.03 | 280.7 |
  | F4 Sebring | 3.34 | −2.03 | — | 3.34 | 227.5 |
  | Valkyrie Daytona (lap 9–10) | 3.34 | −3.08 | +1.76 | 3.38 | 322.9 |

  - Valkyrie Daytona: 101 samples (≈ 6.7 s over the two laps, about 3.4 s a lap) are above 320 km/h.
  - No lap sample exceeded ±4 g or 350 km/h. Outputs are in `pw_audit_out/*.txt`.
- **Incident spikes.** iRacing's whole-session min/max (probe `min`/`max` in the pack JSONs) include:
  - Valkyrie Daytona: LatAccel 479.6 m/s² (48.9 g), LongAccel −316.5 m/s² (−32.3 g), Speed 89.99 m/s (323.97 km/h).
  - 963 Motegi: LatAccel 199.4 m/s² (20.3 g), LongAccel −131.3 (−13.4 g), Speed 84.92 m/s (305.7 km/h).
  - F4: LongAccel 196.2 m/s² (20.0 g).
- **Workbook axes:** PW_SpeedKph is drawn 0–320 on every page (`tools/make_atlas_workbook.py:39, 44, 45, 60, 65, 70, 75`, among others), below the Valkyrie's 322.9 km/h.
- **Missing values:**
  - derived.py returns None for missing, NaN, inf or bool inputs (`derived.py:99-100`, `:257`, `:262-274`).
  - The bridge stores the None unchanged; the comment reads "A None value stays None: atlas_writer sends it as DATA_STATUS_MISSING rather than a fake 0.0" (`bridge_engine.py:309-316`).
  - atlas_writer sends any non-number as `DoubleSample(value=0.0, status=DATA_STATUS_MISSING)` (`atlas_writer.py:457-462`).
  - The protocol's DataStatus enum has VALID=1, MISSING=2 and ERROR=3, with no further description — [ATLAS protocol docs](https://docs.atlas.motionapplied.com/developer-resources/secu4/docs/).
  - In ATLAS's legend, "?" marks a default value shown instead of a recorded sample and "=" a recorded sample — [ATLAS Waveform display](https://docs.atlas.motionapplied.com/key-functionality/analyse/viewer/displays/waveform/).
  - This differs from the HWiNFO bridge's rule 13 (None sent as 0.0) in `/home/user/ATLAS-HWINFO-Kafka-Stream/CLAUDE.md`.
- **Same tick, same timestamp:**
  - The reader stamps every key of a tick with one wall-clock `timestamp_ns = int(time.time()*1e9)` (`iracing_reader.py:58`).
  - PW values are computed from that tick's telemetry and stamped with the same `tick_ts = telemetry["Lap"].timestamp` (`bridge_engine.py:283`, `:289-291`).
  - 360 Hz PW channels are spread back from the tick exactly like the raw `_ST` channels, newest at the tick timestamp and step `tick_interval_ns // count` (`bridge_engine.py:40-52`, `:313-314`).
  - Each parameter's packet takes `start_time=values[0].timestamp` and `interval=interval_ns // samples_per_tick` (`atlas_writer.py:477-478`), with `interval_ns = int(1e9/60)` = 16,666,666 ns (`bridge_engine.py:153`), giving 2,777,777 ns at 360 Hz.
  - The loop is paced by pyirsdk waiting up to 32 ms on iRacing's data-valid event each read (`/usr/local/lib/python3.13/dist-packages/irsdk.py:587-591`, `:603-605`, pyirsdk 1.3.8).
- **Contiguous timestamps.**
  - Pit Wall's CLAUDE.md rule 4: "Each batch's `start_time` must equal the previous batch's end time … Track a running `first_timestamp_ns` and advance it after each send" (`CLAUDE.md:54-55`).
  - The code re-reads `first_timestamp_ns = batch[keys[0]][0].timestamp` for every batch. The `first_timestamp_ns += self._interval_ns * n` after sending updates a local variable that is then discarded (`bridge_engine.py:370-375`). atlas_writer uses each channel's own first wall-clock timestamp (`atlas_writer.py:477`).
  - Within a batch the real tick times are replaced by uniform spacing. Truncation makes a 60-sample batch 999,999,960 ns long and a 360-sample batch 999,999,720 ns.
- **Missed ticks.** Pit Wall's own 15 Hz export of the 963 laps shows irregular tick gaps in 17 of 3,043 intervals (3, 5–8, 12 and 14 ticks instead of 4), measured from SessionTime. Pit Wall's reading loop does occasionally miss ticks (`pw_audit_out` run; pack_2201 CSV).
- **Tests** (`backend/tests/test_derived.py`): `PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider backend/tests/test_derived.py` gives **11 passed in 10.70 s**. What they cover:
  - Speed conversion 50 m/s → 180.0 km/h (line 63) and 40 m/s → 144.0 in the bridge run (line 163).
  - PW_GLat for +9.80665 → 1.0 (line 64).
  - PW_GTotal (3, 4) → 5/G and (6, −8) → 10/G (line 65).
  - None propagation (lines 64, 66, 71).
  - 360 Hz frequency and samples (line 42), and 6× samples per batch in the bridge (line 162).
  - Single-channel 60 Hz plan (line 50).

### Inferences
- **Packet rules:** PW_ channels obey the ATLAS packet rules: one group, one parameter per format ID and per packet, and config on both streams. Their timing is identical to the raw channels they come from, so overlays line up sample for sample.
- **What the ranges do:** from the protocol wording and the waveform docs, min/max are expectations and display scaling. Nothing in the bridge clamps values (`derived.py` has no clamp for these four channels), so real values are not clipped in the data. Whether SQLRace itself clamps on ingest is not stated anywhere I could find (see Gaps).
- **Range recommendation:** ±4 g is adequate for clean laps at 15 Hz. At 360 Hz, kerb strikes and contacts will exceed it more often, and the raw channels already use ±6.1 g. Widening PW_GLat and PW_GLong to ±5 g (PW_GTotal 0–5) would cut off-scale drawing; this is cosmetic and low severity. 350 km/h is enough for the speeds recorded. The workbook's 0–320 should become 0–350.
- **What a MISSING 0.0 would look like:** status MISSING is better than a bare 0.0. If any ATLAS view ignores the status and shows the 0.0, it looks plausible for every motion channel, and that is misleading: speed 0 reads as stationary, GLat 0 as straight, GLong 0 as constant speed, GTotal 0 as no load. In practice inputs go missing only when iRacing drops out, a tick read fails, or an `_ST` array has the wrong length; in the last case the whole tick of that channel is MISSING (`derived.py:247-251`).
- **Batch boundaries:** because each batch is re-seeded from the wall clock, they are only as contiguous as the time between ticks is regular. A missed or late tick inside a batch compresses that batch's spacing and leaves a small gap or overlap before the next one. This affects every channel equally, PW_ included, does not shift PW against raw, and is not PW-specific. Fix in words: keep a running start time across batches as `CLAUDE.md:54-55` prescribes, and re-seed only after a reconnect.
- **Test weaknesses:**
  - No PW_GLong value is ever asserted, so "braking negative" is untested; the −9.80665 GLat input at index 3 is never asserted either.
  - The 60 Hz fallback values, NaN and inf handling, and physical left/right sign are untested.
  - Nothing checks the "same sums as the FDL" claim against `make_atlas_functions.py`.
  - The "right-hander" fixture is a left-hander in iRacing's convention.
  - Suggested additions: assert `PW_GLong < 0` for a negative LongAccel; assert the 60 Hz path's values and description without " (360 Hz)"; assert NaN → None; a fixture-driven check that a right-hand corner gives negative PW_GLat; and a cross-check that parses the FDL constants (9.80665, 3.6) from `make_atlas_functions.py`.

### Gaps
- I found no ATLAS or SQLRace documentation on whether samples outside `min_value`/`max_value` are stored unchanged or clamped. The repo's own comment says "still recorded", but that is the repo's claim, not vendor documentation.
- I found no documentation on how ATLAS draws DATA_STATUS_MISSING samples (gap or 0.0) in waveforms or the G-G scatter.
- 360 Hz peaks for the motion channels could not be measured: no pack contains `_ST` data and no ATLAS session was available. The bridge's own logs ("Pit Wall channels worked out by the bridge") are not in the packs, so which cars actually ran the 360 Hz path is unconfirmed from logs.
- The size of the real batch-boundary gaps or overlaps in ATLAS was not measured. That needs a recorded ATLAS session or Kafka dump.
- Le Mans or Monza top speeds for the GTP/LMH cars in iRacing are not in any pack, so whether 350 km/h is always enough is unverified.

## Q5. Does the FDL equivalent in tools/make_atlas_functions.py give the same values as derived.py?

### Takeaway
Yes. The FDL has the same formulas, the same 9.80665 and 3.6 constants, the same signs and the same display ranges and formats. The only differences are the sample rate, the fallback and rounding:
- **Sample rate:** the FDL is declared for 60 Hz evaluation, while the bridge writes all 360 sub-samples.
- **Fallback:** the FDL has no 60 Hz fallback when a car lacks `_ST`.
- **Rounding:** the bridge rounds to 0.01 km/h and 0.0001 g.

### Cited Findings
- **Formulas:**
  - `PW_SpeedKph`: `return($Speed:iRacing * 3.6)` (`tools/make_atlas_functions.py:46-47`).
  - `PW_GLat`: `return($LatAccel_ST:iRacing / 9.80665)` (`:49-50`).
  - `PW_GLong`: `return($LongAccel_ST:iRacing / 9.80665)`, described as "braking negative" (`:52-53`).
  - `PW_GTotal`: `x = $LatAccel_ST`, `y = $LongAccel_ST`, `return((x * x + y * y) ^ 0.5 / 9.80665)` (`:55-58`).
- **Ranges and formats:** km/h `%5.1f` 0–350; g `%5.2f` ±4, ±4, 0–4. These match `derived.py:82-85`.
- **Operator precedence:** in ATLAS FDL, `^` binds tighter than `*`, `/` and `%`, is right-associative, and sits just above unary minus. So `(x*x + y*y) ^ 0.5 / 9.80665` = √(x²+y²)/9.80665 — [ATLAS FDL operators (search-result text; the page itself returned a redirect and then 404 when fetched)](https://atlas.mclarenapplied.com/manual/functions/fdl-operators).
- **The generated `.xfn` files:**
  - They declare `<CalculationMode Frequency="60">XFN_EachSample</CalculationMode>`, `<InterpolateBetweenSamples>true` and `<JoinGapsAroundNull>true` for the four motion channels (`tools/make_atlas_functions.py:176, 181, 182, 207-208`).
  - They use bare channel names (`$LatAccel_ST`) with `:iRacing` stripped (`make_atlas_functions.py:204`). Example: `tools/atlas_functions/PW_GTotal.xfn`.
  - The instructions text says "Function Mode: Instantaneous. Calculation Mode: Each sample point" (`make_atlas_functions.py:153`). CLAUDE.md:100 says "Instantaneous, EachSample at 60".
- **Status:** the functions are "now only for sessions recorded before" 10 Nov 2026 (`make_atlas_functions.py:1-6`; `CLAUDE.md:212`).

### Inferences
- **Value agreement:** at any instant where both evaluate the same input sample, the FDL and the bridge agree to within the bridge's rounding (≤ 0.005 km/h and ≤ 0.00005 g).
- **Peaks:** if ATLAS evaluates the FDL at the declared 60 Hz, interpolating the 360 Hz input, the FDL traces are a 60 Hz sampling of the bridge's 360 Hz traces. Peak values (kerb spikes) can then be lower in old sessions than in new ones. That is a sample-rate difference, not a formula difference.
- **Cars without `_ST`:** the FDL would return nothing for PW_GLat, PW_GLong and PW_GTotal there, while the bridge falls back to 60 Hz `LatAccel`/`LongAccel`. This only matters for old sessions of such cars.
- **Descriptions:** the FDL's "Lateral g (360 Hz)" and the bridge's "Pit Wall: lateral g (360 Hz)" also omit the lateral sign. Any description fix should go into both files so old and new sessions read the same.

### Gaps
- I could not fetch the ATLAS manual page that defines `XFN_EachSample` with a Frequency attribute. Whether ATLAS evaluates at 60 Hz or at every 360 Hz input sample in this mode is unconfirmed, and so is whether the old-session FDL peaks are lower.
- The FDL operator-precedence statement rests on the search engine's extract of the ATLAS manual page. The page itself would not load (301 to docs.atlas.motionapplied.com, then 404).
