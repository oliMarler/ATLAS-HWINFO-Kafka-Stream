# Pit Wall PW_Balance and PW_Corner — correctness audit (read-only, 28 Dec 2026)

Scope: the two handling-balance channels the Pit Wall bridge computes and streams to ATLAS. Repo: `/home/user/iracing-live-data-viewer-om-2` (abbreviated `PW/` below). Nothing in any repo was changed. Scratch scripts: `/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py`, `balance_k_lag.py`, `k_extra.py`; outputs in `/tmp/claude-0/s/441980211396/scratchpad/balance_audit/`. Tests: `backend/tests/test_derived.py` → **11 passed** (run with the command in the brief).

Data used (all are Pit Wall's own 15 Hz coach-sample exports, not the bridge's 60 Hz ATLAS stream — see Gaps): Porsche 963 Motegi evening (pack_2201, laps 11–13) and morning (pack_m1108, laps 18–20); Acura ARX-06 Motegi (pack_acura1501); FIA F4 Sebring (pack_1547); Aston Martin Valkyrie LMH Watkins Glen ×4 (pack1218, pack1220, pack2351, pack_20261221-2057). Car-coach per-corner numbers from `pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl`.

---

## 1. What exactly is PW_Balance? (formula, inputs, units, signs, normalisation)

### Takeaway
PW_Balance = steer·speed/(K·yaw) − 1, clamped to [−1, +2], forced to −1 on countersteer, and *missing* (not 0) outside corners; K is learned per bridge run as the median of steer·speed/yaw in gentle off-brake corners. The arithmetic is implemented exactly as described and is left/right symmetric, but "0 = neutral" really means "0 = the same steering-per-yaw as this car in gentle corners", so a tidy steady mid-corner reads about +0.10 to +0.16 in the 963, not 0.

### Cited Findings
- **Output formula** (`BalanceIndex.update`): returns `None` if any of steer, speed, yaw, lat is missing; `None` if `K` is unknown or ≤ 0; `None` unless `yaw*yaw > 0.0009` **and** `lat*lat > 16` (|yaw| > 0.03 rad/s and |LatAccel| > 4 m/s²); `-1.0` if `steer*yaw < 0 and yaw*yaw > 0.01 and steer*steer > 0.0009` (opposite lock, |yaw| > 0.1, |steer| > 0.03 rad); otherwise `round(max(-1.0, min(2.0, steer*speed/(K*yaw) - 1.0)), 3)` — [PW/backend/bridge/derived.py:126-145](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **K learning** (same function): a sample is learned when `speed > 20 and 1.5 < |lat| < 5.0 and |yaw| > 0.04 and brake < 0.05 and steer*yaw > 0 and |beta| < 2.5°`, with `beta = degrees(atan2(VelocityY, VelocityX))` when VelocityX > 10 (else 0); the sample stored is `steer*speed/yaw`; K = median of the last `K_KEPT = 3000` samples once `K_SAMPLES = 100` are in, refitted every `K_REFIT = 50` new samples — [PW/backend/bridge/derived.py:63-65, 129-137](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **Inputs** wired in `plan()`: needs `SteeringWheelAngle, Speed, YawRate, LatAccel` (plus `Brake, VelocityX, VelocityY` if present); `update()` takes the newest value of each (`one()`), i.e. the 60 Hz `LatAccel`, not `LatAccel_ST` — [PW/backend/bridge/derived.py:197-199, 241-245, 275-277](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **ATLAS metadata**: units "", format `%5.2f`, display −1…2, description "balance index, 0 neutral, + understeer, - oversteer, -1 countersteer" — [PW/backend/bridge/derived.py:86](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **Official iRacing units** (iRacing's own header descriptions, copied into the pack export): SteeringWheelAngle "Steering wheel angle", **rad**; YawRate "Yaw rate", **rad/s**; Speed "GPS vehicle speed", **m/s**; LatAccel "Lateral acceleration (including gravity)", **m/s²**; VelocityX/VelocityY "X/Y velocity", m/s; Brake 0–1 — [pack_2201 export JSON](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json); same units in a public irsdk variable list — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/v0.6.0/variables.md). Neither source states a sign convention.
- **Sign convention, measured** (median over |lat| > 4 samples per corner, 963 Motegi evening): right-handers (T1-2, T5, 130R, Hairpin, 90 Degree) have steer −0.31…−1.09 rad, yaw −0.30…−0.63 rad/s, lat −13…−17 m/s², VelocityY +0.2…+0.9; left-handers (T3-4, V Corner, T12) have all three positive and VelocityY negative; `steer*yaw > 0` in 89–100 % of cornering samples. Same pattern in the 963 morning, Acura and F4 data. So iRacing reports **positive = left** for steer, yaw and lateral acceleration (and lateral velocity), and the corner directions match `track_corners.json`'s (1-2 right, 3-4 left, 5 right, 9 left, 10 right, 11 right, 12 left) — [balance_audit.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py), [track_corners.json:160](/home/user/iracing-live-data-viewer-om-2/analysis_app/track_corners.json)
- That is the ISO 8855 orientation (x forward, **y left, z up**), as opposed to SAE J670e's y-right/z-down — [MathWorks, Coordinate Systems in Vehicle Dynamics Blockset](https://au.mathworks.com/help/vdynblks/ug/coordinate-systems-in-vehicle-dynamics-blockset.html); search summary of SAE J670 vs ISO 8855 axes — [SAE J670 listing](https://saemobilus.sae.org/content/J670_200801/)
- **Steering zero is clean**: median SteeringWheelAngle on straights (>50 m/s, |yaw| < 0.005, |lat| < 0.5) is −0.0017…+0.0005 rad in every pack — [k_extra.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/k_extra.py)

**Hand-checked arithmetic on real samples** (963 Motegi lap 11, K = 47.9709, the median of that export's learning samples; tool value in brackets):
- Hairpin mid (right): steer −1.5067, V 23.2322, yaw −0.7266, lat −16.77. Gates: yaw² = 0.528 > 0.0009, lat² = 281 > 16, steer·yaw = +1.095 > 0 (no countersteer). steer·V = −35.0040; K·yaw = −34.8557; ratio = 1.00425 → **+0.0043** [0.0043].
- Hairpin exit: steer −0.5109, V 26.341, yaw −0.4435: steer·V = −13.4576; K·yaw = −21.2751; ratio 0.63255 → **−0.367** [−0.3675] (yaw more than the steering explains: oversteer side).
- 130R exit: steer −0.3369, V 62.668, yaw −0.3215: 21.1129 / 15.4227 = 1.36895 → **+0.369** [0.3690].
- T3 mid (left): steer +1.0757, V 30.0523, yaw +0.5479: 32.3273 / 26.2833 = 1.22996 → **+0.230** [0.2300] — positive steer and yaw give the same sign of index as a right-hander, so the index is left/right symmetric.
- "−1" by clamp, not by the countersteer branch: steer −0.2578, V 32.763, yaw +0.0773, lat 6.12: steer·yaw < 0 but yaw² = 0.0060 < 0.01, so the branch is skipped; −8.4462 / 3.7082 − 1 = −3.28 → clamped **−1**. Another: steer −0.0026 (wheel straight), yaw +0.1824, lat 6.08: steer² < 0.0009 → −1.011 → clamped **−1** — [recomputed CSV](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_recomputed.csv)
- Unit test confirms the same numbers on synthetic input: with K 21.5, 40 % more lock than neutral → 0.4, 20 % less → −0.2, opposite lock → −1, straight → None, 9× → clamped 2.0 — [PW/backend/tests/test_derived.py:74-90](/home/user/iracing-live-data-viewer-om-2/backend/tests/test_derived.py)

### Inferences
- The formula is dimensionally consistent: steer [rad] × V [m/s] / yaw [rad/s] = metres·(rad/rad), so K has units of metres of "steering-wheel radians per unit curvature" — for a neutral car K ≈ steering ratio × wheelbase (see §2).
- Because the index is a ratio of two quantities that both flip sign between left and right corners, the left/right convention does not matter as long as iRacing uses the same convention for steer and yaw, which the data shows it does.
- "−1" carries two meanings: genuine opposite lock (the branch) and any index below −1 (clamp), e.g. a straight wheel while the car is still rotating. Both are oversteer-side, but the description "−1 countersteer" is only half the story.
- 0 is not kinematic neutral: K is learned in gentle (0.15–0.5 g) corners, so 0 means "the car's own linear-range response at the learning speed". The tests use only positive (left-hand) steer/yaw for the non-countersteer cases; there is no test with a right-hand (both negative) corner.

### Gaps
- iRacing publishes no sign convention for these channels; the "positive = left" convention above is inferred from recorded data only.
- I could not find an iRacing statement of how much gravity/banking enters `LatAccel` ("including gravity"); it is only used as a gate here, so the effect is limited to gating on banked corners.

---

## 2. Theory check: is steer × speed / yaw a constant? Is K per car, per track? How is K obtained live?

### Takeaway
Only for a neutral-steer car. Linear vehicle-dynamics theory gives steer·speed/yaw = SR·(L + k·V²), so for any understeering car the "neutral" ratio rises with V², and the index of a perfectly linear car is (V/V_char)² rather than 0. The recorded data show exactly this rise (≈ +45–50 % from 45 to 68 m/s in the GTPs), which makes a single K track- and speed-mix-dependent: the same 963 learned 48.0 at Motegi but 59.3 at Suzuka; the same Valkyrie 40.6 at Long Beach but 45–61 at Watkins Glen. The bridge does learn K per car per session (it does **not** use the Valkyrie's 40.6), but one K for all speeds biases slow corners toward "oversteer" and fast corners toward "understeer" by roughly 0.1–0.35.

### Cited Findings
- Steady-state yaw-rate gain of the linear bicycle model: r/δ_f = u / (a + b − m·u²(a·c_f − b·c_r)/((a + b)·c_f·c_r)) (eq. 4); "an understeering vehicle … has increasing yaw rate gain to a speed where the value is maximized … The neutral steer behaviour has linear increase in yaw rate gain with speed" — [Minaker & Ma, "A multibody dynamics approach to the understeer budget", CSME 2025](https://espace2.etsmtl.ca/id/eprint/32460/1/228%20-%20A%20multibody%20dynamics%20approach%20to%20t.pdf)
- Same paper: understeer angle α_u = δ_f − (a + b)·r/u (eq. 11); understeer-angle gain α_u/δ_f = 0.5 at the characteristic speed (eq. 13), u_char = √(g(a+b)/k_us) (eq. 14); "the understeer angle gain can be computed over a range of speeds from only the yaw rate, forward speed, wheelbase, and steer angle"; and Bundorf's understeer budget adds suspension compliance steer, roll steer, camber and pneumatic-trail effects — [Minaker & Ma 2025](https://espace2.etsmtl.ca/id/eprint/32460/1/228%20-%20A%20multibody%20dynamics%20approach%20to%20t.pdf)
- The linear (constant-stiffness) range is quoted as "up to ∼0.3g of lateral acceleration" — [Minaker & Ma 2025](https://espace2.etsmtl.ca/id/eprint/32460/1/228%20-%20A%20multibody%20dynamics%20approach%20to%20t.pdf)
- Understeer angle is measured "at the road wheels, not the hand wheel"; understeer gradient is the rate of change of understeer angle with lateral acceleration; vehicles are nonlinear and "it is normal for U to vary over the range of testing … it is necessary to specify the speed and lateral acceleration whenever reporting understeer/oversteer characteristics" — [Wikipedia, Understeer and oversteer](https://en.wikipedia.org/wiki/Understeer_and_oversteer)
- Downforce grows with speed squared and the front/rear aero split sets high-speed balance, so balance can change with speed independently of setup (qualitative sources only) — [search summary incl. Racecar Engineering and an F1 technical column](https://www.the-race.com/formula-1/gary-anderson-what-renault-should-do-about-its-downforce-oddity.md)
- **Pit Wall's own records of K for one car on different tracks**: "the 963 at Suzuka (9 Nov export) learns 59.3, so the function read it about +0.46 understeer when neutral" — [PW/CLAUDE.md:212](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md); the FDL's Valkyrie K is 40.6 from Long Beach — [PW/tools/make_atlas_functions.py:22-23, 38](/home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- **K recomputed here by the identical learning rule** (median, IQR, n; [balance_k_lag.py](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_k_lag.py)):

| Car / track / export | K | IQR | n | learning-sample median speed |
|---|---|---|---|---|
| 963, Motegi, evening laps 11–12 | 47.97 | 38.0–65.0 | 172 | 49.0 m/s |
| 963, Motegi, morning laps 18–19 | 48.03 | 41.3–57.0 | 127 | 46.9 m/s |
| Acura ARX-06, Motegi | 39.73 | 31.6–48.8 | 206 | 49.4 m/s |
| FIA F4, Sebring | 45.91 | 36.4–55.3 | 395 | 50.7 m/s |
| Valkyrie, Watkins Glen (18 Dec) | 60.99 | 52.1–70.0 | 136 | 60.4 m/s |
| Valkyrie, Watkins Glen (20 Dec pm) | 44.93 | 32.1–58.1 | 189 | 50.6 m/s |
| Valkyrie, Watkins Glen (20 Dec late) | 54.46 | 46.5–65.0 | 176 | 59.2 m/s |
| Valkyrie, Watkins Glen (21 Dec) | 46.83 | 38.4–55.0 | 79 | 50.6 m/s |

- **The learning ratio itself rises with speed in every car** (median steer·V/yaw of the gentle-corner samples by speed band): 963 evening 40–50 m/s 44.4 → 50–60 59.8 → 60–90 66.4; 963 morning 46.2 → 52.5 → 63.5; Acura 30–40 22.1 → 40–50 34.7 → 50–60 43.9 → 60–90 52.1; F4 20–30 27.0 → 30–40 38.7 → 40–50 45.2 → 50–60 49.8 → 60–90 52.3; Valkyrie WG 50–60 49.8–57.1 → 60–90 59.4–68.2 — [balance_k_lag.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_k_lag.py)
- In hard steady corners (|lat| > 4, off brake, throttle ≤ 0.4) the 963's ratio is 52.0 at 15–25 m/s, 53.5 at 25–35, 59.5 at 35–45 m/s (evening; morning 49.6 / 52.5 / 68.7) — [balance_audit.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py)
- **How K is obtained live**: a fresh `DerivedChannels()` (so a fresh `BalanceIndex`, K = None) is created every time the bridge starts streaming — [PW/backend/bridge/bridge_engine.py:200-203](/home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py), [PW/backend/bridge/derived.py:121-124, 174](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py). Nothing is persisted; the coach, by contrast, keeps K per car in `coach/car_<car>.json` and excludes tyre warm-up from learning — [PW/analysis_app/car_coach.py:827, 855, 1028, 1087-1091](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
- At the bridge's 60 Hz, 100 samples is ≈ 1.7 s of gentle cornering. Taking the first 25 learning samples of each 15 Hz export as the equivalent: they were collected within 12–44 s of driving on a single lap and give K −13 % … +17 % from the session's full median (963 45.4 vs 48.0 and 48.7 vs 48.0; Acura 38.6 vs 39.7; F4 47.5 vs 45.9; Valkyrie 71.1 vs 61.0, 39.3 vs 44.9, 58.5 vs 54.5) — [k_extra.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/k_extra.py)
- Left- vs right-hand learning medians are close except the Acura (963 49.6/45.8 and 47.5/48.4; F4 44.5/46.5; Valkyrie 59.0/62.7, 44.8/45.1, 53.2/55.1; Acura 35.5/43.7) — [k_extra.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/k_extra.py)

### Inferences
- **Link to theory.** With δ_f = steer/SR and K_neutral = SR·L, PW_Balance = (δ_f·u)/(L·r) − 1 = α_u / (L·r/u), i.e. the understeer angle divided by the Ackermann angle. It is a monotone transform of Minaker's understeer-angle gain: α_u/δ_f = idx/(1 + idx), so idx = 1 at the characteristic speed. For a linear understeering car eq. 4 gives steer·u/r = SR·(L + k·u²), hence idx = (u/u_char)² with K = SR·L, or idx = (1 + (u/u_c)²)/(1 + (u_K/u_c)²) − 1 when K was learned around speed u_K. The index of a perfectly linear car therefore grows with V², and the data show the rise.
- **Illustrative fit (963, treat as order-of-magnitude):** taking the two sessions' band medians, ≈45.3 at ~45 m/s and ≈65.0 at ~68 m/s: (1 + 2025x)/(1 + 4624x) = 0.697 → x = 2.53 × 10⁻⁴ s²/m², so u_c ≈ 63 m/s and SR·L ≈ 29.9. K = 48 then corresponds to u_K ≈ 48.8 m/s, matching the observed 47–49 m/s learning-speed median. Through K = 48 a linear car would read about **−0.30 at 22 m/s** (Hairpin), **−0.27 at 26 m/s** (T5 / V / 90 Degree), **−0.11 at 41 m/s** (130R / S Curve) and **+0.35 at 68 m/s**. SR·L ≈ 30 with the LMDh wheelbase of about 3.1 m implies a steering ratio of about 9.6:1. That is plausible, but neither the ratio nor the wheelbase was confirmed. The same model puts the 963's Suzuka K of 59.3 at u_K ≈ 62 m/s, consistent with Suzuka's faster sweepers.
- So the claim "K is right for any car" (docstring, derived.py:20-23) holds per car **and per track speed mix**, not per car. Comparing one corner with itself across laps, or before and after a bar change, is valid, because the bias is fixed for a given corner speed. Comparing a hairpin with a fast sweeper in ATLAS mixes real balance with the speed term.
- The low-speed gentle bands (963 30–40 m/s ≈ 10; Acura 22) are almost certainly contaminated by transient samples (turn-in/unwind of slow corners, where yaw lags steering; §3), so the exact slope below 40 m/s is uncertain. The direction of the trend is not.
- Aero (V² downforce, front/rear split, ride-height sensitivity) and steering compliance are further speed-dependent terms on the GTP/LMH cars. They cannot be separated from k·V² with this data, and all of them make a single K speed-biased.
- K differs by car as theory predicts: 963 ≈ 48, Acura ≈ 40, F4 ≈ 46 (Sebring), Valkyrie ≈ 41 at Long Beach and 45–61 at Watkins Glen. Per-car learning in the bridge is therefore necessary. The legacy FDL's fixed 40.6 is wrong for every car but the Valkyrie at Long Beach-like speeds.

### Gaps
- No published steering ratio or exact wheelbase for the iRacing 963/Acura/F4/Valkyrie was found, so the SR·L check is only indicative. `SteeringWheelAngleMax` is 8.43 rad for the 963 (pack JSON), which says nothing about the rack ratio.
- No quantitative source on how much of the speed trend is aero versus a linear understeer gradient or compliance in iRacing's GTP models.
- Segers' *Analysis Techniques for Racecar Data Acquisition* understeer-angle channel could not be retrieved online. The searches found no source for a specific Segers formula.

---

## 3. Edge cases, gates and what is sent when gated

### Takeaway
Gating is sound: outside corners, before K is learned, and on missing inputs the bridge sends `None`, which goes to ATLAS as DATA_STATUS_MISSING, not 0.0. Straights therefore cannot be misread as "neutral". The residual issues are transient bias (yaw lags steering by about 0.05–0.26 s), the two meanings of −1, no warm-up exclusion in K learning, and no body-slip signal, so some of the coach's "stepped out" exits do not show.

### Cited Findings
- Gated → `None`; bridge keeps None ("A None value stays None: atlas_writer sends it as DATA_STATUS_MISSING rather than a fake 0.0") — [PW/backend/bridge/bridge_engine.py:289-316](/home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py); the writer encodes any non-number as `DoubleSample(value=0.0, status=DATA_STATUS_MISSING)` — [PW/backend/bridge/atlas_writer.py:454-461](/home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py); test "a straight: missing, not 0" — [PW/backend/tests/test_derived.py:86](/home/user/iracing-live-data-viewer-om-2/backend/tests/test_derived.py)
- Division safety: output requires |yaw| > 0.03 rad/s *and* |lat| > 4 m/s². Since lat ≈ V·yaw, at the 963's top speed (78.6 m/s in this export) the smallest yaw that passes is ≈ 4/78.6 = 0.051 rad/s, so the denominator K·yaw ≥ ≈ 2.4 and cannot blow up. There is no speed gate on the output (the coach scores only ≥ 15 m/s, `_MIN_SPEED`) — [PW/backend/bridge/derived.py:141](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py), [PW/analysis_app/car_coach.py:147, 1132](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
- Measured gating, 963 Motegi evening (3179 samples): index present on 57 % of samples (1807); −1 by the countersteer branch 48; clamped at −1 without opposite lock 32; clamped at +2 once; present while PW_Corner = 0: 3 (all at the Hairpin's exit edge, LapDist 3260–3263 m); present on pit road: 0. Morning: 56 %, branch −1 65, clamp −1 25, +2 5, between corners 3. Acura 53 %, 73/32/8, 11. F4 58 %, 43/18/26, 1 — [balance_audit.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py)
- Spin (963 lap 13, Turn 1): steer +4.64 rad (full opposite lock), yaw −2.48 rad/s, lat −12.9 → −1 throughout. Once speed fell below ~14 m/s lat dropped under 4 and the index went missing. After the reset LapDist jumped to 4728.9 m with OnPitRoad = 1 → PW_Corner 0, index missing — [recomputed CSV](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_recomputed.csv)
- **Steering→yaw lag** (cross-correlation of steer·V with yaw rate): 963 0.22 s and 0.11 s, Acura 0.11 s, F4 0.08 s, Valkyrie 0.03–0.26 s. Taking yaw that many samples later (a steady-state proxy) moves the phase medians: entry 0.024 → −0.133 and −0.000 → −0.102 (963), 0.028 → −0.072 (Acura), 0.045 → −0.148 (Valkyrie); exit 0.138 → 0.176 and 0.092 → 0.118 (963), 0.051 → 0.081 (Acura), 0.260 → 0.374 (Valkyrie); mid changes ≤ 0.03 — [balance_k_lag.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_k_lag.py)
- Time lags between steering-wheel angle, lateral acceleration and yaw velocity are standard transient-handling characteristics (ISO 7401), i.e. yaw lagging steering is expected vehicle behaviour, not a telemetry fault — [ISO 7401:2011 catalogue page](https://standards.iteh.ai/catalog/standards/iso/a1f9fdfd-8c82-4209-8d6a-f5dc0717bf00/iso-7401-2011)
- The coach counts oversteer by two signals besides the index: countersteer **or** |beta| > its learned beta limit (4–8°); "exit stepped out" = ≥ 2 such samples on the throttle — [PW/analysis_app/car_coach.py:184, 1084, 1092-1100, 1138-1140, 1505](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py). The bridge uses beta only to filter K learning, never in the output — [PW/backend/bridge/derived.py:130-132](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- The bridge's K learning has no warm-up exclusion, while the coach's does (`not warming`) — [PW/analysis_app/car_coach.py:1028, 1087](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py) vs [PW/backend/bridge/derived.py:131](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)

### Inferences
- Straights are safe: a missing sample with JoinGapsAroundNull-style gaps cannot be mistaken for 0. Whether ATLAS draws a recorded (not function) parameter's MISSING samples as gaps or interpolates across them was not verified (see Gaps).
- Transient bias: the instantaneous index reads about +0.04…+0.19 more understeer on entry (wheel winding on before yaw builds) and about 0.01…0.11 more oversteer on exit (wheel unwinding before yaw decays) than a lag-aligned version. The coach uses the same instantaneous formula at 15–20 Hz, so it shares the bias. Part of the "entry pushes / exit steps out" pattern in both is therefore the method.
- Low-speed spins and opposite-lock moments correctly read −1. Kerb strikes on straights with lat > 4 m/s² are rare (1–11 between-corner samples per export).
- The first PW_Balance values after a bridge start use a K from one lap's first ~2 s of gentle cornering, possibly on cold tyres. That can shift the index by about ±0.15 until refits settle it, and every new bridge session starts again from None.

### Gaps
- How ATLAS renders DATA_STATUS_MISSING samples of a recorded parameter (gap vs interpolate) is not documented in the sources I reached.
- Lag estimates come from 15 Hz data (0.067 s steps, parabolic interpolation), so they are ±~0.03 s. The bridge's 60 Hz stream would be better.

---

## 4. PW_Corner: what it is, how it is found, and is it right at Motegi?

### Takeaway
PW_Corner is the first official turn number of the `track_corners.json` corner whose [start_m, end_m) contains LapDist (0 between corners, missing until the track is known). The track is chosen only by lap length (LapDist/LapDistPct, nearest within 3 %). At Motegi and Sebring it is correct in the recorded data: virtually all cornering falls inside a numbered corner and every corner turns the listed way. The numbers are the coach's groups by their first turn (1, 3, 5, 6, 7, 9, 10, 11, 12, 13). Lap-length-only identification is fragile, though: Sebring and Monza are 1 m apart in the list, and an unlisted track within 3 % of a listed one silently inherits its corners.

### Cited Findings
- `CornerFinder.update(dist, pct)`: returns None if LapDist is missing. When pct > 0.05 it computes length = dist/pct and picks the list entry with the smallest |length/lap_length_m − 1|, accepted only within `TRACK_TOLERANCE = 0.03`, and keeps that track afterwards. It then loops all corners and sets `number = c["numbers"][0]` for each corner with `start_m <= dist < end_m` (last match wins, no break) and returns `float(number)`, 0 if none — [PW/backend/bridge/derived.py:66, 148-169](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); added only when the list loaded and LapDist and LapDistPct exist — [derived.py:203-204](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); display 0–20 — [derived.py:88](/home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- The corner list is "keyed by the track name Pit Wall shows (TrackDisplayName - TrackConfigName)", positions "metres from the start/finish line along iRacing's LapDist, each corner including its braking zone; lap_length_m is iRacing's lap distance" — [PW/analysis_app/track_corners.json `_about`](/home/user/iracing-live-data-viewer-om-2/analysis_app/track_corners.json). The bridge ignores the key and matches by length. The track name is available to the bridge at plan time (`session_info["track"]`, used for the session name) but is not passed to `DerivedChannels` — [PW/backend/bridge/bridge_engine.py:198-202, 228](/home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py)
- Motegi entry (since commit 99902de, 26 Dec 2026): key `mobilityresortmotegifullroadcourse`, lap 4746.6 m; corners [1,2] 0–510, [3,4] 570–1200, [5] 1255–1745, [6] 130R 1745–2110, [7,8] S Curve 2110–2540, [9] V Corner 2540–2790, [10] Hairpin 2790–3260, [11] 90 Degree Corner 3575–4075, [12] 4075–4140, [13,14] Victory Corner 4140–4460. Before, the entry was 4796 m with different edges, e.g. Victory Corner 4273–4479 and T12 4101–4273 — [track_corners.json:160](/home/user/iracing-live-data-viewer-om-2/analysis_app/track_corners.json), `git show 99902de`; the coach's Motegi tests (brake points inside their corners, names, directions) — [PW/tests/test_motegi_corners.py](/home/user/iracing-live-data-viewer-om-2/tests/test_motegi_corners.py)
- **Measured lap length** (LapDist/LapDistPct, identical every sample): Motegi 4746.57 m in all three Motegi exports; Sebring 5793.75 m in the F4 export. CornerFinder picked "Mobility Resort Motegi - Full Road Course" and "Sebring International Raceway" respectively — [balance_audit.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py)
- Coverage: of the gated cornering samples, only 3 (963 evening), 3 (963 morning), 11 (Acura) and 1 (F4) fell where PW_Corner = 0. Per-corner median steer/yaw/lat signs match the list's directions (see §1) — [balance_audit.py output](/tmp/claude-0/s/441980211396/scratchpad/scripts/balance_audit.py)
- The coach's corner groups in the same session are labelled T1–T2, T3–T4, T5, T6 130R, T7–T8 S Curve, T9 V Corner, T10 Hairpin, T11 90 Degree Corner, T12, T13–T14 Victory Corner. On coach lap 5 its min speeds (103, 101, 87, 88, 76, 96, 106 km/h at T1, T3, T5, V, Hairpin, 90°, Victory) equal the min speeds inside the bridge's PW_Corner ranges on export lap 11, so the two use the same corners. 130R and T12 differ (coach 128/141 vs 144/150), so the coach's group edges there are not identical — [coach jsonl](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl), [per-corner CSV](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_per_corner.csv)
- **List lengths that are close together** (all within each other's 3 %): Sebring 5794 vs Monza 5793 (1 m, 0.017 %); Daytona 5730 vs Suzuka 5750 (0.35 %); Fuji 4483 vs Hockenheim 4530 (1.05 %). Monza, Daytona, Hockenheim, Mugello and Road America are marked "Not yet checked on a lap" — [track_corners.json:83, 108, 132, 179, 195](/home/user/iracing-live-data-viewer-om-2/analysis_app/track_corners.json)
- Example of an unlisted circuit inside the window: Circuit of the Americas GP is 5.513 km — [Wikipedia](https://en.wikipedia.org/wiki/Circuit_of_the_Americas). That is 2.2 % from Watkins Glen's 5396 m and outside 3 % of Daytona and Suzuka (arithmetic: 5513/5396 = 1.0217).

### Inferences
- At Motegi today PW_Corner is correct: right track, right edges, every cornering sample inside a corner, numbers equal to the coach's group starts. Turns 2, 4, 8 and 14 never appear because grouped corners report `numbers[0]`, and the names are not streamed.
- The rename in 99902de did not change which track the bridge picked, because it never used the name: 4746.6/4796 = 0.9897 (1.03 %, inside 3 %), so Motegi was recognised before the fix too. ATLAS sessions recorded before 26 Dec carry the **old edges**, though: Victory Corner's braking at 4144–4273 m was labelled 12, and the 90 Degree Corner started at 3776 m against its earliest brake point at 3778 m.
- Sebring is identified by a 0.5 m margin (|5793.75 − 5794| = 0.25 m vs |5793.75 − 5793| = 0.75 m). At Monza the result depends on iRacing's real Monza LapDist length, which is unverified. If it is ≥ 5793.5 m, the bridge would stream Sebring's corner numbers at Monza while the coach (keyed by name) would be right, and nothing would flag it.
- Any circuit missing from the list whose iRacing length is within 3 % of a listed one will get that track's corner numbers. COTA is the example: if iRacing's COTA LapDist is near the real 5.513 km, it would get Watkins Glen's corners. A wrong but plausible corner number is worse than a missing one.
- Overlapping ranges resolve to the last-listed corner. The FDL does the same, and the current lists do not overlap (Motegi test asserts it).

### Gaps
- iRacing's actual LapDist lengths for Monza, Daytona, Hockenheim, Mugello, Road America and COTA were not available in any pack examined.
- Whether LapDist in the pit lane follows the racing line's distance (which would put pit-lane samples inside T1 or Victory Corner ranges) was not tested. No pit-lane samples were gated in, so it does not affect PW_Balance.

---

## 5. Does the FDL in tools/make_atlas_functions.py match derived.py?

### Takeaway
For PW_Balance the formula, gates, countersteer rule, clamps and null-outside-corners all match line for line, but the FDL fixes K at the Valkyrie's 40.6. For PW_Corner the FDL is stateless, so it returns 0 for the first 5 % of every lap, inside Turn 1 at Motegi and Sebring. Both functions are legacy (pre-10 Nov 2026 sessions only).

### Cited Findings
- FDL PW_Balance: `K = 40.6`; `if (yaw*yaw > 0.0009 && lat*lat > 16) { if (steer*yaw < 0 && yaw*yaw > 0.01 && steer*steer > 0.0009) r = -1 else { r = steer*v/(K*yaw) - 1; clamp to [-1, 2] } }`, `r = null` otherwise; the `.xfn` sets JoinGapsAroundNull false for it — [PW/tools/make_atlas_functions.py:38, 60-81, 207-208](/home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- FDL PW_Corner: `r = 0; if (p > 0.05) { len = d / p; if (len > lo && len < hi) { if (d >= start && d < end) r = n ... } }` with lo/hi = ±3 % of each list length; first-match-in-list for the track, last-match for the corner — [PW/tools/make_atlas_functions.py:117-138](/home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- Header: "Since 10 Nov 2026 the bridge works these out as it streams … These functions are now only for sessions recorded before then" — [make_atlas_functions.py:1-6](/home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)

### Inferences
- With K fixed at 40.6, a 963 at Motegi (K ≈ 48) reads (1 + idx)·48/40.6 − 1: a true +0.10 shows as **+0.30**, and a neutral 0 shows as +0.18. At Suzuka (K 59.3) neutral shows as +0.46, as CLAUDE.md:212 already records.
- FDL PW_Corner is 0 for LapDist below 5 % of the lap: 0–237 m at Motegi (inside T1–T2's 0–510 m) and 0–290 m at Sebring (inside Turn 1's 134–700 m). The bridge keeps the track, so its version is right there. The FDL also differs on near-equal lengths: its `if` chain lets a later list entry overwrite an earlier one, while the bridge takes the nearest.

### Gaps
- None material; the FDL is no longer used on new sessions.

---

## 6. Data check: does recomputed PW_Balance behave right and agree with the car coach?

### Takeaway
Yes once its offset is removed. On the matched lap (963 Motegi export lap 11 = coach lap 5), PW_Balance minus that lap's mid-corner median reproduces the coach's 26 entry/mid/exit numbers with the same sign in 26 of 26 cases, mostly within 0.01–0.03 and at worst about 0.1. Read raw, as ATLAS shows it, PW_Balance disagrees in sign with the coach in 8 of 26 cases, because the coach's numbers are relative to the car's "typical" mid-corner balance (+0.08…+0.13 here) and PW_Balance is not. Hairpin and 90-Degree exits read clearly negative (oversteer), matching the coach's "stepped out". Exits the coach flagged from body slip alone (T3–T4, T12) do not show.

### Cited Findings
- The coach's per-corner numbers are **normalised**: `summary()` returns `norm = median(idx in phase) − typical`; `typical` = median of the last 10 laps' median mid-corner index; the jsonl logs `entry/mid/exit = norm` and `car_norm_mid = typical` — [PW/analysis_app/car_coach.py:506-512, 611, 1392-1393, 1415-1421, 1494-1499, 1521](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py); thresholds ±0.12 "above the car's own norm" — [car_coach.py:182-183](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
- The coach's index itself uses the same formula and gates as the bridge (`|yaw| > 0.03 and |lat| > 4`, countersteer = `steer*yaw < 0 and |yaw| > 0.1 and |steer| > 0.03` → −1, else clamp(steer·speed/(K·yaw) − 1, −1, 2)) and the same learning rule — [car_coach.py:1083-1091, 1145-1152](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py); phases: entry = Brake > 0.1, exit = Throttle > 0.4, else mid — [car_coach.py:156, 1136](/home/user/iracing-live-data-viewer-om-2/analysis_app/car_coach.py)
- `car_norm_mid` in the 963 evening session: 0.076, 0.116, 0.102, 0.129, 0.115 (coach laps 1–5) — [coach jsonl](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl)
- Recomputed PW_Balance distribution, 963 evening laps 11–12 (K 47.97): entry median +0.036 (p10 −0.27, p90 +0.27), mid +0.124 (p10 −0.04, p90 +0.57), exit +0.138 (p10 −0.71, p90 +0.52); lap mid-corner medians +0.104 (lap 11), +0.159 (lap 12). Morning lap 18: +0.159. Acura lap 4: +0.136. F4 Sebring mid median −0.087 — [balance_audit.py / balance_k_lag.py outputs](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_per_corner.csv)
- **Side-by-side, coach lap 5 vs recomputed export lap 11** (coach norm | raw PW_Balance median | PW_Balance − 0.104), Entry / Mid / Exit:

| Corner | Coach (norm) | PW_Balance raw | PW_Balance − lap mid median |
|---|---|---|---|
| T1–T2 | −0.06 / +0.02 / −0.03 | +0.028 / +0.134 / +0.083 | −0.076 / +0.030 / −0.021 |
| T3–T4 | −0.13 / −0.03 / −0.06 | −0.018 / +0.080 / +0.049 | −0.122 / −0.024 / −0.055 |
| T5 | −0.32 / −0.12 / −0.11 | −0.217 / −0.017 / −0.009 | −0.321 / −0.121 / −0.113 |
| T6 130R | – / – / +0.25 | – / – / +0.347 | – / – / +0.243 |
| T7–T8 S Curve | +0.04 / +0.14 / +0.34 | +0.140 / +0.232 / +0.409 | +0.036 / +0.128 / +0.305 |
| T9 V Corner | −0.10 / +0.06 / −0.11 | −0.005 / +0.158 / −0.038 | −0.109 / +0.054 / −0.142 |
| T10 Hairpin | −0.07 / −0.10 / −0.46 | +0.032 / +0.003 / −0.268 | −0.072 / −0.101 / −0.372 |
| T11 90 Degree | −0.05 / +0.07 / −0.39 | +0.051 / +0.170 / −0.379 | −0.053 / +0.066 / −0.483 |
| T12 | – / – / −0.09 | – / – / +0.034 | – / – / −0.070 |
| T13–T14 Victory | +0.05 / +0.02 / +0.08 | +0.150 / +0.120 / +0.160 | +0.046 / +0.016 / +0.056 |

  Sources: [coach jsonl](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl), [per-corner CSV](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_per_corner.csv). Lap matching: the coach's min speeds per corner equal the export's (see §4). Coach lap 5 is logged at 21:56:41, and export lap 11 is 102.2 s long ending at SessionTime 1117.7.
- Sign agreement, counted from the table: raw PW_Balance vs coach, 18/26 (disagree at T1 entry and exit, T3 mid and exit, Hairpin entry and mid, 90° entry, T12 exit, all cases where the coach is −0.03…−0.13). Offset-removed vs coach, 26/26.
- Coach lap 5 `exit_stepped_out` = True at T3–T4 (5 slides), T10 Hairpin (3) and T12 (2). Recomputed exit medians: Hairpin −0.268 (oversteer ✓), T3–T4 +0.049, T12 +0.034. Opposite-lock samples in those corners on export lap 11: T3 2, T12 0 — [coach jsonl](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl), [per-corner CSV](/tmp/claude-0/s/441980211396/scratchpad/balance_audit/m2201/pitwall_channels_Porsche_963_GTP_20261226-220005_laps_per_corner.csv)
- Hairpin exit across the session: coach norms −0.33, −0.66, −0.05, −0.34, −0.46 (laps 1–5, all but lap 3 above the 0.12 threshold, stepped out on all 5); recomputed raw exit −0.268 (lap 11) and −0.154 (lap 12, 7 opposite-lock samples) — [same sources]
- The coach's calls that session include "S Curve: rear bar 2 … understeer" and "Turn 10 right hairpin: front bar 2 … oversteer" — [coach jsonl](/tmp/claude-0/s/441980211396/scratchpad/pack_2201/coach/sessions/Porsche_963_GTP__Mobility_Resort_Motegi_-_Full_Road_Course__20261226-213836.jsonl)

### Inferences
- The near-exact match (e.g. T5 −0.32 / −0.12 / −0.11 vs −0.321 / −0.121 / −0.113) means the bridge's method and the coach's are the same computation. It also implies the coach's stored 963 K is close to 48. The residual gaps on exits (Hairpin −0.37 vs −0.46, 90° −0.48 vs −0.39) are consistent with slightly different phase or edge sampling.
- In ATLAS a tidy steady mid-corner in the 963 reads about +0.10…+0.16, not 0. Someone reading PW_Balance raw against "0 neutral, + understeer" would see mild understeer almost everywhere, and the wrong sign in about a third of the coach's small-number corners.
- The pattern "fast corners understeer, slow-corner exits oversteer" (S Curve +0.31, 130R +0.24 vs Hairpin −0.37, 90° −0.48) is what a real GTP balance can look like. It is also what §2's speed bias (slow → negative, fast → positive) and §3's exit lag bias would produce on their own. The data cannot tell the two apart, so the coach's S Curve "understeer" and Hairpin "oversteer" bar calls rest partly on the method.
- PW_Balance cannot show the coach's body-slip oversteer: there is no beta in its output. Short slides are also lost in a phase median.

### Gaps
- The ATLAS-recorded PW_Balance stream (60 Hz, the bridge's own K) was not in any pack, so this is a recomputation of the method on 15 Hz coach samples, not a check of the values actually stored in ATLAS.
- The coach's persisted 963 K (`coach/car_<car>.json`) is not in the pack; its value (≈48) is inferred.
- Only one coach lap could be matched one-to-one (export lap 12 had no coach record, and lap 13 was the spin/reset). The morning 963 and Acura coach files were not matched lap by lap.

---

## 7. Verdict, severity and proposed fixes (words only, nothing applied)

### Takeaway
**PW_Balance: correct with caveats.** The arithmetic, units, signs, gating and missing-not-zero handling are right and match the coach and the FDL. The meaning of its zero and its scale depend on a single learned K, which theory and data both show varies with speed and track, and the raw value is offset from the coach's numbers. **PW_Corner: correct at Motegi and Sebring today, but fragile.** Track identification by lap length alone can silently choose the wrong track (Sebring/Monza 1 m apart; unlisted tracks within 3 %).

### Cited Findings
- All formulas, gates and tests as cited in §1–§6; tests 11/11 pass — [PW/backend/tests/test_derived.py](/home/user/iracing-live-data-viewer-om-2/backend/tests/test_derived.py)

### Inferences
Findings ranked by severity:
1. **Medium, interpretation: "0 = neutral" is not true in ATLAS.** Raw PW_Balance sits about +0.10…+0.16 (963), about +0.14…+0.21 (Acura) or about −0.09 (F4) in steady mid-corner, and disagrees in sign with the coach in 8 of 26 corner-phases on the matched lap. *Fix:* also stream the coach-equivalent normalised value (index minus the car's typical mid-corner median over recent laps), or seed the bridge with the coach's K and typical. At minimum, reword the description to "0 = this car's gentle-corner response; compare corners with themselves".
2. **Medium, method: one K for all speeds.** Theory gives index ≈ (V/V_char)² for a linear understeering car. The data show the neutral ratio rising about 45–50 % from 45 to 68 m/s (963, Acura). K moves with track (963: 48 Motegi vs 59.3 Suzuka; Valkyrie: 40.6 Long Beach vs 45–61 Watkins Glen). Slow corners are pushed about 0.1–0.3 toward "oversteer" and fast ones toward "understeer", comparable to the coach's ±0.12 thresholds. The coach's bar calls share this. *Fix:* learn K as a function of speed (speed bins, or a fit K(V) = A + B·V², the linear-model form) and divide by K at the sample's speed. Alternatively stream the understeer angle in degrees (steer/SR − L·yaw/V) for cars whose steering ratio and wheelbase are known. Either way, record the K (or K(V)) used in the session details so values are reproducible.
3. **Medium, latent: PW_Corner picks the track by lap length only.** Sebring (5794) and Monza (5793) are 1 m apart; the measured Sebring 5793.75 m wins by 0.5 m; Monza's real iRacing length is unverified. Unlisted circuits within 3 % (e.g. COTA vs Watkins Glen) would get another track's numbers. *Fix:* key by the track name the bridge already has (`session_info` TrackDisplayName − config, normalised the same way as the list's keys, as the coach does). Use the lap length only as a confirmation with a tight tolerance (well under 0.1 %), stream nothing for a track not in the list, and verify the unchecked lengths on a lap.
4. **Low–medium: K learned from scratch each bridge start, from about 1.7 s of gentle cornering, cold tyres included.** The first K was −13…+17 % off the full median, so the early index is shifted ±0.15. *Fix:* persist K per car and track (or reuse the coach's car file), exclude warm-up laps as the coach does, and raise the sample threshold to time rather than samples (60 Hz vs the coach's 15–20 Hz).
5. **Low–medium: transient (yaw-lag) bias.** Entry reads +0.04…+0.19 more understeer and exit 0.01…0.11 more oversteer than a lag-aligned index (lag 0.03–0.26 s). *Fix:* document it, or compare steer against yaw a few samples later (or low-pass both) before forming the ratio; check on the 60 Hz stream.
6. **Low: body-slip oversteer is invisible and −1 means two things.** The coach's "stepped out" from beta (T3–T4, T12 on the matched lap) reads positive in PW_Balance; −1 comes both from opposite lock and from clamping. *Fix:* stream body slip (atan2 of VelocityY over VelocityX, already read for learning) as its own PW_ channel, or a countersteer/slide flag, and describe −1 as "opposite lock, or oversteer beyond the scale".
7. **Low, legacy: FDL.** K = 40.6 misreads every other car (963 Motegi neutral → +0.18, Suzuka → +0.46). FDL PW_Corner is 0 for the first 5 % of each lap (Motegi 0–237 m, Sebring 0–290 m, both inside Turn 1). Pre-26-Dec Motegi sessions in ATLAS used the old corner edges (Victory Corner braking labelled 12). *Fix:* note these limits in the function text; a per-car K table if the functions are still used.
8. **Low, tests:** add a right-hand (negative steer and yaw) case, a speed-dependence case and a Sebring/Monza-length ambiguity case to `test_derived.py`.

### Gaps
- Final confirmation of items 2 and 5 on the bridge's own 60 Hz ATLAS data (and the actual K the bridge used in a session) needs an ATLAS export or a bridge log, which no pack contained.
- Whether the user's ATLAS workbook displays PW_Balance against a 0 "neutral" line, which would make item 1 more serious, was not checked.
