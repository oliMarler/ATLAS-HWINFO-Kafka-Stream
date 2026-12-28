# Pit Wall PW_ audit: PW_Slip / PW_Gain, PW_Circuit / PW_Car / PW_Driver, PW_TimeLoss, and FDL / workbook consistency

Read-only audit, 28 Dec 2026, of `/home/user/iracing-live-data-viewer-om-2` (HEAD `572dc1e`). Nothing in that repo was edited. Scratch scripts are in `/tmp/claude-0/s/441980211396/scratchpad/scripts/` (`tc_audit.py`, `tc_exports.py`, `corner_fdl_vs_stream.py`, `timeloss_example.py`). Generator output is in `/tmp/claude-0/s/441980211396/scratchpad/gen_fdl/`. Pack exports pulled from the zips are in `/tmp/claude-0/s/441980211396/scratchpad/tc_audit_963dtn/`; every zip member path was checked first and none contained `..` or started with `/`. iRacing manuals are in `/tmp/claude-0/s/441980211396/scratchpad/manuals_tc/`. File paths below are relative to the Pit Wall repo unless they are absolute.

**Verdict summary**

| Channel | Verdict | Severity | One-line reason |
|---|---|---|---|
| PW_Slip / PW_Gain on the Valkyrie | Correct | — | Two recorded garages with slip ≠ gain show dcTractionControl = slip and dcTractionControl2 = gain |
| PW_Slip / PW_Gain on the Porsche 963 | Correct with caveat (not verified) | Low–medium | Every recorded 963 session ran slip 5 / gain 5, so the data cannot confirm the order. It rests on the driver's word plus iRacing using the same garage labels as on the Valkyrie |
| PW_Slip / PW_Gain on the Acura ARX-06 | Doubtful: may be swapped | Medium | iRacing's own garage string labels Gain "(TC1)" and Slip "(TC2)", the reverse of the manual table the code follows |
| PW_Slip / PW_Gain on the F4 and other cars | Correct | — | Not added: no dc TC channel, or no name known |
| PW_Slip / PW_Gain when not in the car | Caveat | Low | iRacing reads all dc* as 0 while watching, so the stream shows "TC slip 0 / gain 0" |
| PW_Circuit / PW_Car | Correct (the "%s" fix is unconfirmed on the rig) | Low | Constant 0 with a one-entry text lookup. The CONV_ ID is deterministic, one per distinct text |
| PW_Driver | Correct with caveat | Medium for team races | Fixed at bridge start; after a driver swap it still names the first driver |
| PW_TimeLoss | Works as coded, but misleading in ATLAS, and off by default | Low–medium | It is an event whose value is the *next* lap number, not seconds lost, timed at the call (68–85 s after the corner in the examples) |
| FDL PW_Corner vs streamed PW_Corner | Wrong if regenerated; the committed copy is stale | Medium (old sessions only) | Overlapping ±3 % length windows mix tracks: 3,682 of 5,794 m wrong at Sebring |
| Other FDL functions vs stream | Same formulas | — | Only known, documented differences (K fixed vs learned; Wheelspin vs SpinPct) |
| Workbook | Every PW_ name it uses is streamed | Nit | Never shows PW_Slip, PW_Gain, PW_LockPct or the labels; still plots raw dcTractionControl |

## PW_Slip / PW_Gain: which iRacing channels feed them, and is the TC1 = slip, TC2 = gain mapping right for each car?

### Takeaway
PW_Slip and PW_Gain are straight per-tick copies of `dcTractionControl` and `dcTractionControl2`. They exist only for cars whose names contain "Valkyrie", "963" or "ARX-06". Recorded garage data proves the mapping for the Valkyrie and cannot test it for the 963, where every recorded session ran 5/5. For the Acura, iRacing's own garage string contradicts the manual the code follows, so the Acura's names may be swapped. The F4 and every other car get neither channel.

### Cited Findings
- **What is computed:** `TC_KEYS = ("PW_Slip", "PW_Gain")`. `TC_NAMES` maps "Valkyrie", "963" and "ARX-06" each to `("dcTractionControl", "dcTractionControl2")`, meaning slip then gain. `tc_channels(car)` matches a lower-case substring of iRacing's car name and returns `{}` for any other car — [backend/bridge/derived.py:56-59, 92-96](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- `plan()` adds a TC channel only when the car's live headers include that dc channel. The display is units "", format "%2.0f", range 0–15, group "Pit Wall", and the description names the dc channel — [derived.py:205-207, 220-223](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- `update()` sends `one(on[key][0])`: the latest value of that dc channel every 60 Hz tick. A missing value becomes None, which goes out as MISSING — [derived.py:284-287](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- The car name comes from `get_session_info()` (DriverInfo → Drivers[DriverCarIdx].CarScreenName, falling back to CarPath). It is read before `plan()` — [backend/bridge/iracing_reader.py:166-174](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/iracing_reader.py); [backend/bridge/bridge_engine.py:197-202](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py)
- iRacing's own channel descriptions, as recorded in the pack: dcTractionControl "In car traction control adjustment", dcTractionControl2 "In car traction control 2 adjustment", dcTractionControlToggle "In car traction control active". All are unitless and say nothing about slip or gain — [pack_2201 export JSON](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json)
- **Valkyrie, recorded proof (two independent garages with slip ≠ gain):**
  - Daytona, exported 21 Dec 12:12: garage `TractionControlGain "3 (TCLA)"` and `TractionControlSlip "4 (TCLO)"`; live dcTractionControl = 4 and dcTractionControl2 = 3.
  - Daytona, exported 21 Dec 21:11: garage Gain "4 (TCLA)" and Slip "5 (TCLO)"; dcTractionControl = 5 and dcTractionControl2 = 4.
  - So TC1 is the slip and TC2 the gain, matching the code — [scratchpad exports, surveyed by scripts/tc_exports.py](file:///tmp/claude-0/s/441980211396/scratchpad/scripts/tc_exports.py)
- **Porsche 963, untestable in the data:** every recorded 963 garage had Gain "5 (TCLA)" and Slip "5 (TCLO)", with both dc channels at 5. That covers Daytona 23 Dec 16:15 and Motegi 26 Dec 11:07 and 22:00. On Motegi 26 Dec, all 3,179 rows of the laps CSV read dcTractionControl 5 / dcTractionControl2 5, toggle 0, and there was no change within any lap. The only in-car moves (5→6→5 on each) went up and back within a moment. This matches the "TC 5/5 all session" note — [pack_2201 laps CSV via scripts/tc_audit.py](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005_laps.csv); [Daytona 963 export](file:///tmp/claude-0/s/441980211396/scratchpad/tc_audit_963dtn/)
- The 963 manual's dash pages give "TCLO – Setting for the Traction Control's Slip parameter" and "TCLA – Setting for the Traction Control's Gain parameter". It does not say which iRacing dc channel or black-box line is TC1 — [Porsche 963 GTP user manual V2](https://s100.iracing.com/wp-content/uploads/2025/03/Porsche-963-GTP-V2.pdf)
- The code's mapping for the 963 rests on the driver ("Only Porsche we drive and is the same") and a pits test in which both TCs moved, but at equal values — [CLAUDE.md:301](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md); [analysis_app/car_manuals.json:90-92](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_manuals.json)
- **Acura ARX-06, a contradiction:**
  - The Acura manual's dash table says "TC1 Map – Currently active Traction Control Slip setting" and "TC2 Map – Currently active Traction Control Gain setting" — [Acura ARX-06 GTP user manual V2](https://s100.iracing.com/wp-content/uploads/2025/01/Acura-ARX-06-GTP-V2.pdf)
  - A third-party guide agrees: "slip (TC1) and gain (TC2)" — [Coach Dave Academy ARX-06 guide](https://coachdaveacademy.com/tutorials/iracing-guide-acura-arx-06-gtp/)
  - **But iRacing's garage string in the recorded Acura session (Motegi, exported 26 Dec 15:00) is `TractionControlGain "5 (TC1)"`, `TractionControlSlip "5 (TC2)"`**, which labels Gain as TC1. Both values were 5, so the dc channels cannot settle it — [Acura export](file:///tmp/claude-0/s/441980211396/scratchpad/tc_audit_963dtn/pitwall_pack_Mobility_Resort_Motegi_-_Full_Road_Course__Acura_ARX-06_20261226-1501/export/pitwall_channels_Acura_ARX-06_20261226-150017.json)
  - The code names the Acura from its manual alone — [derived.py:53](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); [car_manuals.json:66-70](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_manuals.json)
- **Cars left unnamed, as intended:**
  - BMW M Hybrid V8 manual: "TC1 – Displays the current Traction Control Gain setting", "TC2 – … Slip setting" — [BMW M Hybrid V8 manual V2](https://s100.iracing.com/wp-content/uploads/2025/01/BMW-M-Hybrid-V8-V2.pdf)
  - Cadillac manual: "TC A – Current Traction Control Gain setting", "TC B – Current Traction Control Slip setting" — [Cadillac V-Series.R GTP manual V2](https://s100.iracing.com/wp-content/uploads/2025/01/Cadillac-V-Series.R-GTP-V2.pdf)
  - The code returns `{}` for both, and for GT3s, "" and None — [backend/tests/test_derived.py:186-192](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_derived.py)
- **No Valkyrie manual:** iRacing's user-manuals page lists six prototype manuals (Acura, BMW, Porsche 963, Dallara P217, Cadillac, Ligier) and none for the Valkyrie — [iRacing user manuals](https://www.iracing.com/resources/user-manuals/)
- **FIA F4:** the 26 Dec Sebring export and laps CSV have no dcTractionControl* channel at all, and its garage has no TC entries. TC_NAMES has no F4 key, so neither channel is planned and nothing, not even 0, is sent — [pack_1547 export](file:///tmp/claude-0/s/441980211396/scratchpad/pack_1547/export/pitwall_channels_FIA_F4_20261226-154729.json); [derived.py:205-207](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **Numbering direction (identical text in the 963, Acura, BMW and Cadillac manuals):**
  - Gain: "Higher values result in a more aggressive throttle cut to control wheelspin."
  - Slip: "Higher values will activate the Traction Control system with smaller amounts of wheelspin, while lower values will allow slightly more wheelspin prior to activating the system."
  - Both settings can be changed in the F8 black box while driving — [Porsche 963 manual](https://s100.iracing.com/wp-content/uploads/2025/03/Porsche-963-GTP-V2.pdf); [Acura manual](https://s100.iracing.com/wp-content/uploads/2025/01/Acura-ARX-06-GTP-V2.pdf)
- The PW_Slip description says "traction control slip, how much wheelspin it allows before acting", with no direction given. PW_Gain says "how hard it cuts the throttle" — [derived.py:60-61](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py). The class notes do state the direction ("higher = acts on less wheelspin") — [car_manuals.json:15](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/car_manuals.json)
- The coach third-party ARX-06 guide reads TC1 as "how much wheel slip is allowed before electronics restrict engine power delivery". That wording, taken literally, suggests higher = more slip allowed, which is the opposite of iRacing's manual. Treat it as unreliable on direction — [Coach Dave Academy ARX-06 guide](https://coachdaveacademy.com/tutorials/iracing-guide-acura-arx-06-gtp/)

### Inferences
- The Valkyrie mapping is verified by data, not just by the driver's word: two garages where slip ≠ gain both show dc1 = slip.
- The 963 and the Valkyrie use the same garage label strings (Gain "(TCLA)", Slip "(TCLO)"). That suggests iRacing built them on the same TC implementation, which makes the driver's "the same" plausible. It is still not proven, because no recorded 963 session had slip ≠ gain.
- For the Acura, one of iRacing's two artefacts must be wrong, or the dash labels changed after the V2 manual (Jan 2025): the setup string says Gain = TC1, the manual says TC1 Map = Slip. Even the setup label does not say which dc channel is which. By the code's own rule ("a wrong name in ATLAS is worse than none", derived.py:54-55), the Acura should not be named until checked.
- **Proposed fixes (not applied):**
  1. Remove "ARX-06" from `TC_NAMES` until a garage check settles it: set slip ≠ gain, e.g. slip 6 and gain 3, and see which dc channel reads which in the first export, as the 21 Dec Valkyrie exports do.
  2. Run the same 30-second check on the 963 and record it in CLAUDE.md.
  3. Consider an automatic cross-check at session start: if the garage strings `TractionControlSlip` and `TractionControlGain` differ, check that the dc values match the assumed order, and skip the names when they don't.
  4. Add the direction to the PW_Slip description, e.g. "higher = acts sooner, on less wheelspin".

### Gaps
- No source found, official or community, mapping iRacing's `dcTractionControl` / `dcTractionControl2` to a car's TC1/TC2 or TCLO/TCLA. The SDK descriptions say only "traction control adjustment" and "traction control 2 adjustment". The 963 order and the Acura order therefore remain unverified.
- No manual says what value 0 means (TC off, or simply the lowest step) for any of these cars.
- `dcTractionControlToggle` reads 0 with min = max = 0 in every recorded GTP/LMH export. It cannot be used as a "TC on" flag, and why it never changes is unknown.

## PW_Slip / PW_Gain: per tick or per session, units, range, format, and what the recorded data shows

### Takeaway
Both channels are sampled every 60 Hz tick, so a click on the wheel shows up live. They are unitless, displayed 0–15 with "%2.0f", which fits iRacing's ranges of 0–7. One caveat: when the local player is not in the car, iRacing reports every dc* channel as 0, and the stream then shows a plausible-looking "TC 0".

### Cited Findings
- Per-tick copy: `out[key] = one(on[key][0])` runs inside `update()`, which `bridge_engine` calls on every tick. A bridge test with slip changing 5→6 mid-session and gain held at 4 records {5.0, 6.0} and {4.0} — [derived.py:284-287](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); [bridge_engine.py:289-291](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py); [backend/tests/test_derived.py:195-230](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_derived.py)
- Display definition: format "%2.0f", min 0, max 15, units "", frequency 60 — [derived.py:222-223](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); [backend/bridge/channel_registry.py:33-46](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py)
- Ranges iRacing reported in the recorded exports, as min–max of the probe:

  | Car | dcTractionControl | dcTractionControl2 |
  |---|---|---|
  | 963 | 0–7 | 0–6 |
  | Valkyrie (23 Dec) | 0–7 | 0–6 |
  | Acura | 0–7 | 0–7 |

  Values are whole numbers stored as floats (5.0) — [scripts/tc_exports.py output over pack exports](file:///tmp/claude-0/s/441980211396/scratchpad/scripts/tc_exports.py)
- Not in the car: two Valkyrie exports at Watkins Glen (19 Dec 07:23 and 07:31) have 240 channels in status "watching". In both, dcTractionControl, dcTractionControl2 and dcBrakeBias read 0.0 throughout (min = max = 0), even though the second export's garage said Gain 3 / Slip 4 — [scratchpad export lists](file:///tmp/claude-0/s/441980211396/scratchpad/scripts/exports.lst)
- Data check for the 963 at Motegi, 26 Dec: PW_Slip and PW_Gain would have been 5 and 5 on every tick. Mapped through the manual's direction, that is mid-range slip (TCLO 5) and mid-range gain (TCLA 5). Because the two are equal, a swap would not have changed what ATLAS showed for that session — [pack_2201 laps CSV](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005_laps.csv)

### Inferences
- In a team race, the driver's own PC is "watching" while the teammate drives. If the bridge is streaming there, PW_Slip and PW_Gain would read 0 for the whole stint. So would the raw dc channels, but the named channels invite being read as "TC off".
- Proposed fix (not applied): send None (MISSING) for PW_Slip and PW_Gain when iRacing says the player is not driving, e.g. `IsOnTrack` false and not in the garage. Alternatively, send None when every dc* reads 0 at once.

### Gaps
- No recorded session of the driver's car with a teammate driving was available to confirm what the dc channels read in that case. The "watching" exports are the nearest evidence.

## PW_Circuit / PW_Car / PW_Driver: how they are encoded, whether "%s" fixed the display, the CONV_ suffix, and PW_Driver in team races

### Takeaway
Each label is a FLOAT64 parameter that is 0.0 on every tick. It carries a one-entry TextConversion (0 → the text, with the default also the text) and format "%s". The CONV_ suffix is a CRC-32 of the text, so it is the same for the same text every session, not new per session. It is protective, not a problem. The "%s" fix is in the code and tested, but no confirmation from the rig was found. PW_Driver is read once at bridge start and never updated, so after a driver swap it names the wrong driver.

### Cited Findings
- `label_channels()` builds PW_Circuit, PW_Car and PW_Driver from `get_session_info()`:
  - Description "<What>: <text>", format **"%s"**, range 0–1, group "Pit Wall", `text=(text,)`.
  - A value that is "", "Unknown Track", "Unknown Car" or "Unknown Driver" leaves that channel out.
  - The circuit is the display name plus " - <layout>" unless the name already contains the layout.
  — [channel_registry.py:412-445](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py)
- Every tick: `telemetry[k] = SampleValue(tick_ts, k, LABEL_VALUE)` with `LABEL_VALUE = 0.0`. The labels are added after the derived channels and are part of `keys` — [bridge_engine.py:217-225, 306-307](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py); [channel_registry.py:416](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py)
- The conversion: `TextConversionDefinition(conversion_identifier=f"CONV_{name}_{crc32(text):08x}", input_values=[0.0], string_values=[text], default=text[0])`. It is attached as the ParameterDefinition's `conversion` only when `ch.text` is set — [backend/bridge/atlas_writer.py:66-75, 315-334](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py)
- Proto shapes in the repo's generated code:
  - TextConversionDefinition fields: conversion_identifier (string), input_values (double), string_values (string), default (string).
  - ParameterDefinition has `conversion` and also `formula`.
  — [backend/_generated/ma/streaming/open_data/v1/open_data_pb2.py](file:///home/user/iracing-live-data-viewer-om-2/backend/_generated/ma/streaming/open_data/v1/open_data_pb2.py)
- SQLRace's TextConversion `DefaultValue`: "a string that is used when there is no mapping for a supplied value with one of the raw values in the map". Any value therefore reads as the text — [SQLRace API: TextConversion](https://mat-docs.github.io/Atlas.SQLRaceAPI.Documentation/api/MESL.SqlRace.Domain.TextConversion.html)
- Worked check: `zlib.crc32("Sebring International Raceway")` = `b2928323`. That is exactly the `CONV_PW_Circuit_b2928323` the driver saw on 18 Nov. Other values: "Aston Martin Valkyrie LMH" → `36059baa`, "Long Beach" → `026d78f8`. The identifier depends only on the text, so every Sebring session reuses the same conversion ID — [atlas_writer.py:69-71](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py) (computed locally)
- History of the "%s" fix: "with '%.0f' the recorder kept the lookup … but the numeric display printed the raw 0". The format was changed to "%s" on 18 Nov — [CLAUDE.md:192](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md); [channel_registry.py:442-444](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/channel_registry.py). The test asserts `format_string == "%s"`, the conversion's input [0.0], strings [text], default text, the `CONV_PW_Circuit_` prefix, and still a single group — [backend/tests/test_atlas_writer.py:159-191](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_atlas_writer.py). The bridge test checks that the labels share Speed's timeline and are all 0.0 — [backend/tests/test_bridge_hwinfo.py:103-112](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/test_bridge_hwinfo.py). All of these pass.
- PW_Driver comes from `Drivers[DriverCarIdx].UserName`, read once by `get_session_info()` before the session is created — [iracing_reader.py:166-172](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/iracing_reader.py); [bridge_engine.py:198, 219](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py)
- The configuration is never resent, so the channel set and its lookups are fixed for the session — [ATLAS-HWINFO-Kafka-Stream CLAUDE.md, rule 6](file:///home/user/ATLAS-HWINFO-Kafka-Stream/CLAUDE.md)
- In team racing, "the entry information under DriverInfo -> Drivers will change when drivers are swapped. Any parameters pertaining to the driver and not the car will change (e.g. UserName or UserID)" — [iRacing SDK docs (community): contexts](https://sajax.github.io/irsdkdocs/contexts.html)

### Inferences
- PW_Driver shows whoever was in the team car when the bridge started: the user, or the teammate if the teammate was driving then. After a swap it keeps that name for the rest of the ATLAS session. The session name and details (atlas_session_details) have the same staleness.
- A new CONV_ ID appears only for a new text: a new circuit, car or driver name. Same-text sessions share one ID with an identical definition, which should be harmless. The CRC suffix keeps a lookup from one circuit from being taken for another's if SQLRace shares conversions by identifier across sessions, which is the stated reason in the docstring at atlas_writer.py:67-68.
- Proposed fixes (not applied):
  1. Make PW_Driver a lookup of every driver expected in the car, from Pit Wall's race plan or driver plan, or the team roster. Send the index of the current `UserName` per tick, re-read when iRacing's session info changes; unknown drivers would be MISSING.
  2. As a minimum, add a "Driver change: <name>" marker at each swap so ATLAS shows the change.
  3. Confirm on the rig that the numeric display now prints the text. If it still prints 0, the next thing to try is a two-entry lookup, or setting the conversion's own format, before anything else.

### Gaps
- No dated note, log line or pack after 18 Nov confirms that the "%s" change made ATLAS's numeric display print the text. The fix is verified only by unit tests.
- No official ATLAS or SQLRace documentation was found on whether conversions are shared across sessions by identifier, or on how a "%s" format is applied to a text-converted FLOAT64 parameter. The SQLRace TextConversion page does not document FormatString behaviour.
- The "teammate driving at bridge start" case was not observed in any pack.

## PW_TimeLoss: what it is, what value it carries, when it is sent, how the loss is calculated, and whether the timestamp lines up with the corner

### Takeaway
PW_TimeLoss is not a channel. It is one of 26 ATLAS *event* identifiers (`PW_TimeLoss:iRacing`, "PW Time loss"), sent once per driver-coach "timeloss" call. Its only value is the lap number, not the seconds lost; those are only in the "Pit Wall" marker's words. Events are off by default, so PW_TimeLoss is normally never sent. The loss arithmetic checks out exactly on two recorded calls. However, the event and marker are timed when the call is made, after the lap ends, which was 68 s and 85 s after the corner in the examples. They also carry the next lap's number.

### Cited Findings
- Identifier: `_identifier("Time loss")` → `"PW_TimeLoss:iRacing"`. `EVENTS` is one (identifier, "PW <label>", description) per category or speaker label, 26 in all, e.g. PW_Spotter, PW_PitWindow, PW_PCHealth, PW_DriverCoach, PW_AIEngineer — [backend/bridge/call_events.py:11-34](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/call_events.py) (list printed locally)
- Mapping: the driver coach's category "timeloss" maps to "Time loss". A category not in the table falls back to the speaker, so "homework" goes under PW_DriverCoach and an unknown speaker under PW_Engineer — [call_events.py:31-34](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/call_events.py)
- EventDefinition: one FLOAT64 value, format "%3.0f", units "lap", priority MEDIUM — [atlas_writer.py:54-63](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py). Sent as `send_event(identifier, tick_ts, [float(lap)])` — an EventPacket with `timestamp=timestamp_ns` and `raw_values=values` — [bridge_engine.py:356-357](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py); [atlas_writer.py:424-436](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py)
- **Off by default:** `PITWALL_CALL_EVENTS` unset means "off", so no EventDefinitions and no event format IDs, and `send_event` returns False. This has been the default since 10 Nov, because with events in the configuration the rig's session start failed with "UNAVAILABLE: End of TCP stream" — [atlas_writer.py:40-51, 398-402, 424-427](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/atlas_writer.py); [docs/NEXT.md:38-74](file:///home/user/iracing-live-data-viewer-om-2/docs/NEXT.md). Even when switched on, NEXT.md records that events reached Kafka but had not been confirmed in ATLAS's Events viewer.
- **Timing:**
  - A call reaches the bridge by HTTP POST to `/api/marker` from a queue — [analysis_app/atlas_markers.py:24-56](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/atlas_markers.py); [backend/api/routes.py:72-77](file:///home/user/iracing-live-data-viewer-om-2/backend/api/routes.py)
  - It is stamped at the next tick: `tick_ts = telemetry["Lap"].timestamp` in ns, and `lap = int(telemetry["Lap"].value)`. The marker label is "Driver coach: <text>", cut to 80 characters — [bridge_engine.py:283, 292-298](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/bridge_engine.py)
  - iRacing's `Lap` is "Laps started count" — [pack_2201 export descriptions](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/export/pitwall_channels_Porsche_963_GTP_20261226-220005.json)
- **Calculation:**
  - Corner time is the interpolated time at `end_m` minus the time at `start_m` — [analysis_app/driver_coach.py:361-373, 396-452](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
  - Loss is this lap's corner time minus the reference's, or the difference to the end of the following straight when that straight is ≥ 300 m and both laps have the time — [driver_coach.py:88, 542-549](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
  - The call names the single corner with the largest loss ≥ 0.10 s, skipping corners blocked by another car — [driver_coach.py:84, 1950-1962](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
  - It is made in `_judge` just after the line, only when the lap is not a warm-up lap, a reference exists, and the lap is not the new best — [driver_coach.py:1405, 1449-1453](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
  - A last corner before a long straight is judged a lap late, and its call adds "the lap before last" — [driver_coach.py:1431-1442, 1968-1969](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
- **Reference lap:** this run's best lap, merged corner by corner. A new best replaces the corners it had clear; a corner still without a reference takes the first clear lap's — [driver_coach.py:908-918, 1837](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py). Until then it is the saved best from an earlier session, from disk — [driver_coach.py:1863-1891](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
- The run review spoken when the car stops in the pit box (practice and qualifying) also uses category "timeloss". So PW_TimeLoss events would mix corner losses and run reviews — [driver_coach.py:1155-1161](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/driver_coach.py)
- **Worked example 1** (963, Motegi, 26 Dec, offline session 213821):
  - Lap 9's S Curve took 9.84 s. The reference is lap 8, the personal best (101.297 s), with S Curve at 9.49 s: 9.84 − 9.49 = **0.35 s**.
  - Minimum speeds were 119 and 135 km/h: 135 − 119 = **16 km/h**.
  - The straight after was 0 m, so the loss is judged in the corner itself.
  - Pit Wall said "Losing 0.35 in S Curve: minimum speed 16 km/h down on your best." ✓
  - The next-largest loss on lap 9 was Victory Corner at 0.18 s, so S Curve was correctly the worst.
  - **Timing:** the corner was passed at session time 855.42 s and the call recorded at 923.55 s, **68.1 s later**. Its lap field is **10**, not 9.
  — [pack_2201 history JSONL](file:///tmp/claude-0/s/441980211396/scratchpad/pack_2201/history/Mobility_Resort_Motegi_-_Full_Road_Course__Porsche_963_GTP/20261226_offline213821_0_OfflineTesting.jsonl) (via scripts/timeloss_example.py and inline recomputation)
- **Worked example 2** (same session):
  - Lap 11's Turn 5 right took 10.61 s against the reference's 10.39 s: **0.22 s**. Minimum speeds 87 vs 96 km/h: **9 km/h** ✓.
  - The call was "Losing 0.22 in Turn 5 right: braking 11 metres later than your best but over-slowing it, minimum speed 9 km/h down."
  - The pack's rounded braking points (1481 vs 1469 m) give 12 m against the spoken 11; the difference is rounding.
  - Victory Corner also lost 0.22 s (rounded) on that lap, a tie in the pack's two-decimal data.
  - **Timing:** the corner at 1042.15 s, the call at 1126.97 s, **84.8 s later**, with lap field **12** against the corner's lap 11 — same file.

### Inferences
- The loss figure is correct: corner time minus the reference's corner time, reproduced to the hundredth in both examples.
- What ATLAS gets (and only when events are switched on) is "a time-loss call happened here, on lap N+1". It is not "X s lost at corner C on lap N". The marker or event sits about one lap after the corner, in the following lap, so on ATLAS's lap-by-lap views it attaches to the wrong lap.
- Timestamps are in ns as required, using the same tick timeline as the data. Their placement is the problem, not their unit.
- **Proposed fixes (not applied):**
  1. Send the corner's own session time (and lap) with the call to `/api/marker`. The history already records `at_session_time_s` per corner. The bridge would then backdate the marker and event by the difference between the current SessionTime and the corner's.
  2. Set the event's value to the judged lap, and add the seconds lost as a second value. EventDefinition's `data_types` and `format_strings` are repeated fields, so e.g. [lap, loss_s, corner number] is possible.
  3. Give the pit-box run review its own category.
  4. Keep in mind that while `PITWALL_CALL_EVENTS` is off, only the marker reaches ATLAS. Fix 1 matters most for the marker.

### Gaps
- It was not checked whether ATLAS and the Stream Recorder accept a MarkerPacket or EventPacket whose timestamp lies before data already written. Backdating is untested.
- No ATLAS documentation was found describing how the Events viewer groups events (NEXT.md notes that MA's example gives events `Groups`; Pit Wall's have none).
- It was not determined whether a call category the driver muted on the page (Options › "Time loss") still becomes a marker or event. `main.py:760-764` posts every spoken engineer or coach call, and the mute is applied on the page side. Unconfirmed.

## Consistency audit: every PW_ name in the repo, and the FDL and workbook generators against the streamed set

### Takeaway
14 PW_ parameters are streamed. Every PW_ name in the workbook is among them, but the workbook never shows PW_Slip, PW_Gain, PW_LockPct, PW_Circuit, PW_Car or PW_Driver. Seven of the eight FDL functions match their streamed versions apart from known, documented differences. **PW_Corner is the exception.** The committed .xfn and .txt are stale, with 2 tracks against today's 12. Regenerated, the FDL mixes tracks whose ±3 % length windows overlap, and it gives a different corner number than the stream on 64 % of a Sebring lap. The FDL generator runs; the workbook generator needs a template .wbkx, which does not exist on this machine.

### Cited Findings
- **Every PW_ name in the repo** (grep over all files except .git):

  | Name | Defined | Streamed | Workbook | FDL | Tests / docs |
  |---|---|---|---|---|---|
  | PW_SpeedKph | derived.py:47, 82 | yes, `:iRacing` 60 Hz | 5 pages | make_atlas_functions.py:46-47 | test_derived; CLAUDE.md:100, 212 |
  | PW_GLat / PW_GLong / PW_GTotal | derived.py:47, 83-85 | yes, 360 Hz from `_ST` (else 60 Hz) | PW Pit Wall, Braking, Balance | :49-58 | test_derived |
  | PW_Balance | derived.py:47, 86, 118-145 | yes | PW Pit Wall | :60-81 | test_derived; CLAUDE.md:212 |
  | PW_PedalOverlap | derived.py:47, 87 | yes | PW Pit Wall | :83-91 | CLAUDE.md:148 |
  | PW_Corner | derived.py:47, 88, 148-169 | yes | 3 pages | :119-139 | test_derived |
  | PW_Slip / PW_Gain | derived.py:56-61 | yes, named cars only | **no** | **none** | test_derived:172-230; tests/test_tc_names.py; car_manuals.json:85, 92; CLAUDE.md:301 |
  | PW_SpinPct / PW_LockPct | slip.py:36; channel_registry.py:382-389 | yes | SpinPct on PW Pit Wall and PW Engine & Fuel; **LockPct nowhere** | none (PW_Wheelspin is the old function) | test_slip; CLAUDE.md:211 |
  | PW_Wheelspin | make_atlas_functions.py:95-115, 143 | **no**, by design | no | yes | derived.py:26; test_derived.py:43 asserts it is not streamed |
  | PW_Circuit / PW_Car / PW_Driver | channel_registry.py:417 | yes, text lookup | **no** | none | test_atlas_writer:159-191; test_bridge_hwinfo:103-112; CLAUDE.md:192 |
  | PW_TimeLoss, plus 25 other `PW_<Label>:iRacing` event IDs | call_events.py:22-28 (generated; the literal appears only in a comment at :23) | events, off by default | the "Events" display only | none | CLAUDE.md:101; NEXT.md:38-74 |
  | `CONV_PW_Circuit_b2928323` / `CONV_PW_Circuit_` | channel_registry.py:442 (comment); test_atlas_writer.py:187 (prefix) | a conversion ID, not a parameter | — | — | — |

  — [grep, computed locally]; [tools/make_atlas_workbook.py:37-130](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py); [tools/make_atlas_functions.py:45-145](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- No stale `PW_Circuit_<suffix>` *parameter* name exists anywhere. The suffix appears only as the conversion ID. No event identifier collides with a parameter identifier: PW_Car vs PW_CarCoach, PW_Driver vs PW_DriverCoach — [call_events.py](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/call_events.py)
- **Workbook vs stream (computed by importing both modules):**
  - In the workbook but never streamed: **none**.
  - Streamed but never in the workbook: **PW_Slip, PW_Gain, PW_LockPct, PW_Circuit, PW_Car, PW_Driver**.
  - The "Balance: in-car settings" trace still plots the raw `dcTractionControl` (range 0–12) and neither dcTractionControl2 nor PW_Slip/PW_Gain — [make_atlas_workbook.py:73-74](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py)
  - Every workbook trace is renamed to `<name>:iRacing` — [make_atlas_workbook.py:168-176](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py)
- **FDL vs streamed, function by function:**
  - PW_SpeedKph: `Speed*3.6` in both; the stream rounds to 0.01 — [make_atlas_functions.py:46-47](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [derived.py:255-257](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
  - PW_GLat / PW_GLong / PW_GTotal: `/9.80665`, and `(x²+y²)^0.5/9.80665` vs `math.hypot/G`, identical. The stream falls back to 60 Hz LatAccel/LongAccel when the car has no `_ST` channels; the FDL reads `_ST` only — [:49-58](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [derived.py:186-196, 258-274](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
  - PW_Balance:
    - Identical gates: yaw² > 0.0009 and lat² > 16; countersteer when steer·yaw < 0, yaw² > 0.01 and steer² > 0.0009, giving −1; clamp −1 to 2.
    - **K differs:** the FDL fixes it at 40.6 (`K_VALKYRIE`), the stream learns the median of steer·v/yaw in gentle off-brake corners (`K_SAMPLES` 100) and sends MISSING until learned.
    - Worked check: with the 963's learned K of 59.3, a neutral car reads 59.3/40.6 − 1 = **+0.46** in the FDL, matching CLAUDE.md's "+0.46 understeer when neutral".
    — [:37, 60-81](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [derived.py:126-145](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py); [CLAUDE.md:212](file:///home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
  - PW_PedalOverlap: the same 0.05 thresholds and the lesser of the two pedals. The stream falls back to Throttle/Brake when the Raw channels are missing — [:83-91](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [derived.py:200-202, 278-281](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
  - PW_Wheelspin (FDL) vs PW_SpinPct (stream): different by design and under a different name.
    - FDL: v > 10 m/s, ThrottleRaw ≥ 0.3, gear 1–7, no brake, clutch or gear-held condition, fixed Valkyrie ratios chosen by a hand-set `stack`.
    - Stream: Throttle ≥ 0.30, Brake < 0.05, clutch engaged (≥ 0.95), gear held 15 ticks, v ≥ 12 m/s, ratios learned per gear.
    — [make_atlas_functions.py:37-39, 95-115](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [backend/bridge/slip.py:40-50, 85-114](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/slip.py)
  - **PW_Corner:** the FDL sets r only when `p > 0.05`, so it reads **0 for the first 5 % of every lap**. It runs **every** track block whose ±3 % length window contains the measured length, and the last corner that matches wins. The stream picks the *nearest* track within 3 % and keeps using it at p ≤ 0.05 — [make_atlas_functions.py:119-139](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py) vs [derived.py:155-169](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **Overlapping lap lengths in the corner list:**
  - Sebring 5794 m vs Monza 5793 m: 0.017 % apart.
  - Suzuka 5750, Daytona 5730, Sebring and Monza all fall inside each other's ±3 % windows.
  - Fuji 4483 vs Hockenheim 4530: 1.0 %.
  - The measured LapDist/LapDistPct at Sebring (F4, 26 Dec) was **5793.75 m on all 3,710 samples**.
  — [analysis_app/track_corners.json](file:///home/user/iracing-live-data-viewer-om-2/analysis_app/track_corners.json); [pack_1547 laps CSV via scripts/tc_audit.py](file:///tmp/claude-0/s/441980211396/scratchpad/pack_1547/export/pitwall_channels_FIA_F4_20261226-154729_laps.csv)
- **Regenerated FDL PW_Corner vs streamed CornerFinder, metre by metre over a second lap** (scripts/corner_fdl_vs_stream.py):

  | Track | Metres that disagree (rest of lap) | Plus metres in the first 5 % |
  |---|---|---|
  | Sebring | 3,682 of 5,794 | 156 |
  | Suzuka | 4,702 of 5,750 | — |
  | Monza | 3,679 | — |
  | Fuji | 3,102 of 4,483 | — |
  | Daytona | 2,416 | — |
  | Hockenheim | 212 | 197 |
  | Motegi | 0 | 238 (Turn 1, 0–510 m, reads 0 in the FDL) |

  Example at Sebring: at 547 m the stream says 1 and the FDL 2; at 1028 m, 5 vs 1; at 1250 m, 6 vs 3 — the FDL is taking Daytona's, Monza's and Suzuka's corner numbers — [scratchpad script](file:///tmp/claude-0/s/441980211396/scratchpad/scripts/corner_fdl_vs_stream.py)
- **The stream's own margin at Sebring vs Monza:** 5793.75 m is 0.25 m from Sebring's 5794 and 0.75 m from Monza's 5793, so CornerFinder picks Sebring. A Monza lap measuring above 5793.5 m would get Sebring's corners. CornerFinder also re-chooses the track on every sample with p > 0.05 rather than keeping its first choice — [derived.py:158-162](file:///home/user/iracing-live-data-viewer-om-2/backend/bridge/derived.py)
- **Do the generators run?**
  - `python3 tools/make_atlas_functions.py <scratch>/atlas_functions.txt` and `--xfn <scratch>/xfn` both run and write 8 functions.
  - Seven .xfn files are byte-identical to the committed ones, ignoring CR. **PW_Corner.xfn and tools/atlas_functions.txt differ:** the committed copies cover only Fuji and Long Beach; the regenerated ones cover all 12 tracks.
  - `tools/make_atlas_workbook.py` imports and prints its usage, but **no .wbkx template exists** in the repo or on this machine, so it could not be run end to end.
  — [/tmp/claude-0/s/441980211396/scratchpad/gen_fdl/](file:///tmp/claude-0/s/441980211396/scratchpad/gen_fdl/); [tools/atlas_functions/PW_Corner.xfn](file:///home/user/iracing-live-data-viewer-om-2/tools/atlas_functions/PW_Corner.xfn)
- **Stale text:**
  - The FDL generator and the committed .txt still say functions appear as "'<name>:Functions' … which is how the workbook's PW pages refer to them". The workbook has pointed every trace at `:iRacing` since 10 Nov — [make_atlas_functions.py:155](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py); [tools/atlas_functions.txt:7](file:///home/user/iracing-live-data-viewer-om-2/tools/atlas_functions.txt); [make_atlas_workbook.py:168-172](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_workbook.py)
  - NEXT.md says "22 event data formats registered"; there are now 26 EVENTS — [docs/NEXT.md:55](file:///home/user/iracing-live-data-viewer-om-2/docs/NEXT.md)
  - The .xfn files carry `CalculationMode Frequency="60"` while the G functions' descriptions say "(360 Hz)" — [make_atlas_functions.py:49-53, 162-164](file:///home/user/iracing-live-data-viewer-om-2/tools/make_atlas_functions.py)
- **Tests:**
  - `PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider backend/tests`: **59 passed, 9 failed**. All 9 failures are in `backend/tests/test_hwinfo_reader.py` with `TypeError: … unexpected keyword argument 'tagname'`, a Windows-only `mmap` argument that fails on Linux; none is about a PW_ channel.
  - The PW-related files `test_derived.py`, `test_atlas_writer.py`, `test_slip.py` and `test_bridge_hwinfo.py`: 33 passed. `tests/test_tc_names.py`: 3 passed.
  - The TC tests check only that the code agrees with itself and with car_manuals.json. No test checks the mapping against recorded garage strings — [backend/tests/](file:///home/user/iracing-live-data-viewer-om-2/backend/tests/); [tests/test_tc_names.py:28-44](file:///home/user/iracing-live-data-viewer-om-2/tests/test_tc_names.py)

### Inferences
- For sessions recorded since 10 Nov, which carry the streamed PW_Corner, none of this matters. For older sessions, today's committed PW_Corner.xfn gives 0 everywhere except Fuji and Long Beach. Regenerating it with the current generator would give wrong corner numbers on most of Sebring, Suzuka, Monza, Daytona and Fuji. Of the FDL functions, PW_Corner is the only one that is actually wrong.
- **Proposed fixes (not applied):**
  1. In `_corner()`, emit a single nearest-track choice. Either test the windows in order with an `else`-chain, or narrow the tolerance to well under Sebring/Monza's 0.017 % separation; a lap length that close needs another tie-break, such as TrackName. Then regenerate and commit the .txt and .xfn together.
  2. Drop the `p > 0.05` gate for corner lookup, or keep the gate only for identifying the track.
  3. In the streamed CornerFinder, tie-break Sebring and Monza by iRacing's TrackName rather than length alone, since 1 m is within plausible measurement differences.
  4. Fix the stale ":Functions" sentence.
  5. Add PW_Slip and PW_Gain beside or in place of the raw dcTractionControl on "Balance: in-car settings", and PW_LockPct on "PW Braking".
  6. Optionally, add a numeric display with PW_Circuit, PW_Car and PW_Driver; the driver already uses one of their own.

### Gaps
- The workbook generator could not be exercised end to end without a template .wbkx. Only its PAGES table was checked statically.
- iRacing's measured LapDist/LapDistPct at Monza is not in any pack, so the stream's own Sebring/Monza ambiguity is shown to be possible but has not been observed.
- How ATLAS evaluates an .xfn with `CalculationMode Frequency="60"` over 360 Hz inputs was not checked against ATLAS documentation.
