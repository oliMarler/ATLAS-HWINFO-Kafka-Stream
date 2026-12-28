# iRacing data available to third-party software (as of 17 Dec 2026), and its limits

Scope: every iRacing data source a Windows desktop companion app can read: live shared memory (irsdk), the session-info YAML string, `.ibt` disk telemetry, broadcast commands, and the web Data API. For each: what it holds, how often it updates, and what is missing. The context is a live engineering app for a GTP Aston Martin Valkyrie AMR-LMH team that reads live memory at 20 Hz.

Source quality: iRacing's official SDK documentation and header files are only on the members' forum, which needs a subscription and could not be fetched. The variable lists below therefore come from community dumps of the SDK's own self-describing variable headers. iRacing's official release notes and support articles are used where they exist. Items marked **(internal)** come from the team's own tool repositories on this machine. They record what those tools actually observed in a Valkyrie, not anything published by iRacing.

---

## 1. Live shared memory (irsdk / pyirsdk): what it holds, update rates, and player-only versus all-car data

### Takeaway
Live memory is a self-describing block of roughly 330–410 named variables, depending on the car. It updates at 60 Hz. About 22 "_ST" channels each carry six sub-samples per 60 Hz tick, which gives 360 Hz. Only about 27 `CarIdx*` arrays cover other cars: lap position, timing, pit road, gear, RPM, steering angle, tyre compound and flags. Everything else (pedals, fuel, tyres, shocks, dc* adjustments, engine) is for the player's own car only. Tyre carcass temperatures and wear in live memory are not live: they change only at a pit-stall visit, tow, reset or car exit.

### Cited Findings
**Mechanics**
- The live mapping is named `Local\IRSDKMemMapFileName`. `irsdk_header` is 112 bytes. `tickRate` gives samples per second ("commonly 60 or 360"). Live data rotates through up to 3–4 buffers (`numBuf` 1–4; `curBuf` is the latest complete one), and `sessionInfoUpdate` changes whenever the YAML changes. Each variable has a 144-byte header: type, offset, `count` (array length), `countAsTime`, `name[32]`, `desc[64]`, `unit[32]`. Types are char, bool, int, bitField, float and double. — [svappslab irsdk data-format reference](https://svappslab.com/iRacing/IRacingTelemetrySDK/irsdk-data-format/)
- Variables are discovered at runtime from the header rather than fixed. Car-specific sensors "only show up if a car implements that particular sensor type." — [iRacing telemetry documentation gist (based on iRacing's ATLAS docs, dated 11/03/2015)](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- The variable count varies by car: a Ferrari 499P session declared 354 variables and a formula car 336. A merged catalogue across several cars reached 408 names. — [kerb PR #21, merged 19 Sep 2026](https://github.com/mvoof/kerb/pull/21)
- pyirsdk reads variables by name (e.g. `ir['Speed']`). Its docs recommend calling `ir.freeze_var_buffer_latest()` at the start of each loop so that related values, such as several `CarIdx*` arrays, come from the same tick. — [pyirsdk](https://github.com/kutu/pyirsdk) (per search summary of its docs)
- In replays, "some variables may not be available or will be returning incorrect values." Spectator and ghost-driving contexts also change what is populated. — [sajax irsdkdocs: contexts](https://sajax.github.io/irsdkdocs/contexts.html)
- The official C++ SDK (`irsdk_defines.h`, `irsdk_client.h`) is distributed in the forum thread "iRacing SDK", which needs an active subscription. — [forums.iracing.com/discussion/62/iracing-sdk](https://forums.iracing.com/discussion/62/iracing-sdk) (via [sajax irsdkdocs](https://sajax.github.io/irsdkdocs/contexts.html))

**Update rates**
- 360 Hz telemetry output was introduced in the 2017 S1 build. It is off by default and controlled by the app.ini `[Misc]` key `irsdkLog360Hz` (0/1). When enabled, `XXshockDefl`, `XXshockVel` and `SteeringWheelTorque` are logged at 360 Hz. Some memory-mapped 360 Hz variables are always produced and are not written to disk. — [2017 S1 release, overtake.gg](https://www.overtake.gg/threads/iracing-2017-season-1-update-released.129254/) (search summary only; the page returned 403)
- The `_ST` channels are `float[6]`, described as "... at 360 Hz". There are 22 of them: `LFshockDefl_ST`, `RFshockDefl_ST`, `LRshockDefl_ST`, `RRshockDefl_ST`, `CFshockDefl_ST`, `CRshockDefl_ST`, the six matching `*shockVel_ST`, `LatAccel_ST`, `LongAccel_ST`, `VertAccel_ST`, `VelocityX_ST`, `VelocityY_ST`, `VelocityZ_ST`, `PitchRate_ST`, `RollRate_ST`, `YawRate_ST` and `SteeringWheelTorque_ST`. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)
- In each record's `_ST` array, the last sub-sample is the value at the record time and equals the 60 Hz channel. 60 Hz samples fall 16,666,666–16,666,667 ns apart and 360 Hz samples about 2,777,778 ns apart. — **(internal)** `/home/user/ibt-loader-atlas/README.md` (lines 30, 33)
- `ReplayFrameNum` is an "Integer replay frame number (60 per second)". — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)

**Pit-only (not live) values**
- Tyre temperature and wear variables "are not live readings". iRacing refreshes them only "when the car comes into the pit stall, on a tow or reset to pits, and when you leave the car", and they then stay fixed for the stint. After a tyre change they describe the set that came off. — [iRaceDeck template variables](https://iracedeck.com/docs/features/template-variables/)
- iRacing's own F6 Tire Info black box is "only updated at every pit stop" and shows the last set taken off the car. — [iRacing Black Box help](https://support.iracing.com/support/solutions/articles/31000167257-black-box-screen-information-and-controls) (search summary)
- The team's Pit Wall setup notes read "carcass temperatures across the tread (iRacing only updates them in the pit box)". — **(internal)** `/home/user/iracing-live-data-viewer-om-2/CLAUDE.md` line 162
- `LFcoldPressure` (and the other corners) is "tire cold pressure as set in the garage", so it is a setting, not a live reading. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)

**Full live variable catalogue (car-independent core, from the goirsdk dump; names verbatim)**

Each line gives the variables, with the type in brackets where it matters. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md); the same set is in [pyirsdk vars.txt](https://github.com/kutu/pyirsdk/blob/master/vars.txt) (330 lines)

- **All-car arrays (`int/float/bool/bitfield[64]`)**: `CarIdxBestLapNum`, `CarIdxBestLapTime`, `CarIdxClass`, `CarIdxClassPosition`, `CarIdxEstTime` (estimated time to reach the current location), `CarIdxF2Time` (race time behind the leader, or fastest lap otherwise), `CarIdxFastRepairsUsed`, `CarIdxGear`, `CarIdxLap`, `CarIdxLapCompleted`, `CarIdxLapDistPct`, `CarIdxLastLapTime`, `CarIdxOnPitRoad`, `CarIdxP2P_Count`, `CarIdxP2P_Status`, `CarIdxPaceFlags`, `CarIdxPaceLine`, `CarIdxPaceRow`, `CarIdxPosition`, `CarIdxQualTireCompound`, `CarIdxQualTireCompoundLocked`, `CarIdxRPM`, `CarIdxSessionFlags`, `CarIdxSteer`, `CarIdxTireCompound`, `CarIdxTrackSurface` (irsdk_TrkLoc), `CarIdxTrackSurfaceMaterial` (irsdk_TrkSurf).
- **Player inputs**: `Throttle`, `ThrottleRaw`, `Brake`, `BrakeRaw`, `BrakeABSactive`, `Clutch`, `ClutchRaw`, `HandbrakeRaw`, `SteeringWheelAngle`, `SteeringWheelAngleMax`, `Gear`, `RPM`, `Speed` (GPS), `ShiftGrindRPM`, `ShiftPowerPct`, `PushToPass`, `PushToTalk`.
- **Player vehicle dynamics**: `LatAccel`, `LongAccel`, `VertAccel`, `VelocityX/Y/Z`, `Pitch`, `Roll`, `Yaw`, `YawNorth`, `PitchRate`, `RollRate`, `YawRate`, and the `_ST` versions listed above.
- **Player suspension and corners**: `LF/RF/LR/RR` and `CF/CR` `shockDefl` and `shockVel`; `XXbrakeLinePress` (bar); `XXcoldPressure` (kPa, as set in the garage); `XXtempCL/CM/CR` (carcass, pit-only); `XXwearL/M/R` (% tread remaining, pit-only).
- **Engine and fuel**: `FuelLevel` (l), `FuelLevelPct`, `FuelPress`, `FuelUsePerHour` (kg/h), `OilTemp`, `OilPress`, `OilLevel`, `WaterTemp`, `WaterLevel`, `Voltage`, `ManifoldPress`, `EngineWarnings` (bitfield), `Engine0_RPM`, `PlayerCarSLFirstRPM/ShiftRPM/LastRPM/BlinkRPM`, `ManualBoost`, `ManualNoBoost`.
- **Laps and timing (player)**: `Lap`, `LapCompleted`, `RaceLaps`, `LapDist`, `LapDistPct`, `LapCurrentLapTime`, `LapLastLapTime`, `LapBestLap`, `LapBestLapTime`, `LapBestNLapLap`, `LapBestNLapTime`, `LapLastNLapTime`, `LapLasNLapSeq`, and `LapDeltaTo{BestLap, OptimalLap, SessionBestLap, SessionLastlLap, SessionOptimalLap}`, each with `_DD` (rate) and `_OK` (validity) variants.
- **Session**: `SessionNum`, `SessionState`, `SessionFlags`, `SessionTick`, `SessionTime`, `SessionTimeOfDay`, `SessionTimeRemain`, `SessionTimeTotal`, `SessionLapsRemain`, `SessionLapsRemainEx`, `SessionLapsTotal`, `SessionUniqueID`, `SessionJokerLapsRemain`, `SessionOnJokerLap`, `PaceMode`, `DCDriversSoFar`, `DCLapStatus` (driver-change rules), `DriverMarker`.
- **Player standing and status**: `PlayerCarIdx`, `PlayerCarClass`, `PlayerCarPosition`, `PlayerCarClassPosition`, `PlayerCarMyIncidentCount`, `PlayerCarDriverIncidentCount`, `PlayerCarTeamIncidentCount`, `PlayerCarPowerAdjust`, `PlayerCarWeightPenalty`, `PlayerCarDryTireSetLimit`, `PlayerCarTowTime`, `PlayerCarInPitStall`, `PlayerCarPitSvStatus`, `PlayerFastRepairsUsed`, `PlayerTireCompound`, `PlayerTrackSurface`, `PlayerTrackSurfaceMaterial`, `CarLeftRight` (spotter), `OnPitRoad`, `IsOnTrack`, `IsOnTrackCar`, `IsInGarage`, `IsGarageVisible`, `EnterExitReset`.
- **Pit service**: `PitSvFlags`, `PitSvFuel` ("l or kWh"), `PitSvLFP/RFP/LRP/RRP`, `PitSvTireCompound`, `PitstopActive`, `PitsOpen`, `PitRepairLeft`, `PitOptRepairLeft`, `FastRepairAvailable`, `FastRepairUsed`; tyre allocation counters (`TireSetsAvailable/Used`, `Front/Rear/Left/RightTireSetsAvailable/Used`, `LF/RF/LR/RRTiresAvailable/Used`); pit requests `dpFuelAddKg`, `dpFuelFill`, `dpFuelAutoFillActive/Enabled`, `dpFastRepair`, `dpTireChange`, `dpXXTireColdPress`, `dpWindshieldTearoff`, `dpWingFront`, `dpWingRear`.
- **Weather and track (sampled at the start/finish line)**: `AirTemp`, `AirPressure`, `AirDensity`, `RelativeHumidity`, `FogLevel`, `Precipitation`, `Skies`, `WindDir`, `WindVel`, `SolarAltitude`, `SolarAzimuth`, `TrackTempCrew` (`TrackTemp` is deprecated), `TrackWetness` (irsdk_TrackWetness enum), `WeatherDeclaredWet`.
- **Sim and PC performance**: `FrameRate`, `CpuUsageFG`, `CpuUsageBG` (1 s averages), `GpuUsage`, `MemPageFaultSec`, `MemSoftPageFaultSec`, `ChanLatency`, `ChanAvgLatency`, `ChanClockSkew`, `ChanQuality`, `ChanPartnerQuality`.
- **Camera, replay, radio and other**: `CamCameraNumber`, `CamCameraState`, `CamCarIdx`, `CamGroupNumber`; `ReplayFrameNum`, `ReplayFrameNumEnd`, `ReplayPlaySlowMotion`, `ReplayPlaySpeed`, `ReplaySessionNum`, `ReplaySessionTime`, `IsReplayPlaying`; `RadioTransmitCarIdx/FrequencyIdx/RadioIdx`; `IsDiskLoggingEnabled`, `IsDiskLoggingActive`; `DisplayUnits`; force-feedback values (`SteeringWheelTorque`, `SteeringWheelPctTorque*`, `SteeringWheelMaxForceNm`, `SteeringWheelPeakForceNm`, `SteeringWheelLimiter`, damper, intensity and smoothing settings); `TireXX_RumblePitch`; `VidCapActive`, `VidCapEnabled`.
- **Driver adjustments in the dump car**: `dcAntiRollFront`, `dcAntiRollRear`, `dcBrakeBias`, `dcDashPage`, `dcFuelMixture`, `dcPitSpeedLimiterToggle`, `dcPushToPass`, `dcWeightJackerRight`.

**Car-specific additions seen in other cars**
- Driver adjustments include `dcABS`, `dcTractionControl` and `dcTractionControl2`–`4`, `dcTractionControlToggle`, `dcBrakeBiasFine`, `dcPeakBrakeBias`, `dcEngineBraking`, `dcEnginePower`, `dcThrottleShape`, `dcFuelMixture` and `dcDRSToggle`. Hybrid and ERS channels: `PowerMGU_K`, `TorqueMGU_K`, `PowerMGU_H`, `EnergyERSBattery`, `EnergyERSBatteryPct`, `EnergyBatteryToMGU_KLap`, `EnergyMGU_KLapDeployPct`, `DRS_Status`, `DRS_Count`, `P2P_Status`, `P2P_Count` and `dpChargeAddKWh`. — [iRaceDeck template variables](https://iracedeck.com/docs/features/template-variables/)
- Also seen: `dcLaunchRPM`, `dcDashPage2`, `Engine1_RPM`, heave-shock channels, oval-only `LFSH`/`LRSH`/`RFSH`/`RRSH`, and `dpLTireChange`/`dpRTireChange`. In a Ferrari 499P, `dcMGUKDeployMode` reads a constant 3 and `EnergyMGU_KLapDeployPct` a constant 0. The author attributes this to iRacing locking GTPs to a balanced strategy with a 50 % state-of-charge target; that explanation is unverified. — [kerb PR #21](https://github.com/mvoof/kerb/pull/21)
- The Valkyrie in iRacing is a 6.5 L naturally aspirated V12 that "forgoes a hybrid system", with dry and wet compounds. It was added in the 2026 S4 build (9 Sep 2026). — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (as quoted in **(internal)** `research_notes/Daytona 24 driving and fuel strategy/iracing_event_and_sim.md`)
- The Valkyrie's telemetry has "no brake line pressure, wheel speed, ride height or live tyre pressure". The team's damper page shows "six shock/heave velocity histograms" for it (four corners plus front and rear heave). — **(internal)** `/home/user/iracing-live-data-viewer-om-2/CLAUDE.md` line 102

### Inferences
- At 20 Hz the app keeps every third 60 Hz tick. Unless it also reads the `_ST` arrays, it misses about 95 % of the 360 Hz shock, accelerometer and yaw-rate information. To get kerb strikes, bottoming and damper histograms from live data, read the six-element `_ST` arrays on each frame: one 20 Hz read sees only 6 of the 18 sub-samples produced since the last read. A 60 Hz loop would see all of them.
- The Valkyrie has no hybrid, so `PowerMGU_K`, `EnergyERS*` and `dcMGUKDeployMode` should be absent or empty for it. Rival GTPs do declare them, but they are player-only channels, so the app cannot read a rival's deployment.
- The live heave channels are probably `CFshockDefl`/`CRshockDefl` (with `_ST` versions), which the dump describes as "CF/CR shock". This is inferred from the dump names and the six-histogram internal note. The exact names were not checked against a Valkyrie header dump.
- The `dc*` set for the Valkyrie (TC stages, ABS or not, brake-bias fine and migration) cannot be listed from public sources. The definitive method is to enumerate the var headers while sitting in the car.

### Gaps
- No official iRacing list says which variables are live-only versus disk-only today. The only public mapping is the 2015 ATLAS-derived gist.
- No published Valkyrie-specific variable dump was found. The Valkyrie's exact `dc*` names and heave-channel names need a header dump from the car.
- The exact list of variables that are produced in memory at 360 Hz only (the 2017 "three new memory-mapped variables") could not be confirmed, because the release-note page returned 403.

---

## 2. What is notably not exposed

### Takeaway
None of the public variable lists contains brake temperatures, tyre slip or slip angle, tyre contact or suspension loads, aero load or downforce, a damage state model, or other cars' pedal inputs, speed or fuel. Live tyre surface temperatures and live tyre pressures are not in live memory (they are disk-only, see §3). Live carcass temperatures and wear update only in the pits. Wheel speed, ride height and brake line pressure exist for some cars, but the team's tools found none of them in the Valkyrie's telemetry.

### Cited Findings
- Brake temperatures, tyre slip, ride heights, `LFspeed`, `LFpressure` and `BrakeABScutPct` are "not listed" among iRaceDeck's live variables. The nearest items are `LFcoldPressure`, `LFbrakeLinePress` and `BrakeABSactive`. — [iRaceDeck template variables](https://iracedeck.com/docs/features/template-variables/)
- "No brake temperature variables appear" in the 2015 Disk/Live catalogue either. Only brake line pressure is there. — [2015 gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- The goirsdk core dump has no variable for tyre slip, wheel load, suspension force, aero load, downforce, damage per component, brake temperature or brake wear (checked against the full 330-name table). The only damage-related values are `PitRepairLeft` and `PitOptRepairLeft` (seconds of repair) and the `EngineWarnings` bitfield. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)
- For other cars, the arrays carry only position, timing, lap, track surface, pit road, gear, RPM, steering angle, tyre compound, flags, P2P and pacing. There is no `CarIdx` throttle, brake, speed, fuel, tyre wear or damage. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)
- Live tyre surface temperatures (`XXtempL/M/R`), tyre pressures (`XXpressure`) and ride heights (`XXrideHeight`, `CFrideHeight`, `CRrideHeight`, `CFSRrideHeight`) are flagged Disk 1 / Live 0 (dated 2015). — [2015 gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- Wheel speeds (`LFspeed`, etc.) were Disk 1 / Live 1 in 2015. — [2015 gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0). The team's tools report no wheel speed in the Valkyrie's telemetry. — **(internal)** `/home/user/iracing-live-data-viewer-om-2/CLAUDE.md` line 102
- On some cars (e.g. GT3s) the in-car dash shows live tyre pressures and sometimes temperatures, "but overlays don't receive that data." — [pacelense guide](https://pacelense.app/guides/iracing-tire-temperatures-and-wear/) (search summary)
- Some cars publish shock channels as constants: the BMW M4 GT3 "hides its shock channels as constants". — **(internal)** `/home/user/iracing-live-data-viewer-om-2/CLAUDE.md` line 161
- iRacing introduced "an additional, anonymized telemetry system" in Feb 2025 for its own use, separate from the third-party system. "No changes are required for 3rd parties using the existing telemetry system as it is not changing." — [iRacing 2025 S1 Vehicle Telemetry Update](https://support.iracing.com/support/solutions/articles/31000175681-2025-season-1-vehicle-telemetry-update-2025-02-18-01-)

### Inferences
- **Other cars' speed** can be derived as Δ`CarIdxLapDistPct` × track length (from the YAML `TrackLength`) ÷ Δ`SessionTime`. That gives per-car speed traces, closing speeds and the minimum speed in each corner for every rival, at 60 Hz resolution and with quantisation noise.
- **Rival tyre age and stint length** can be inferred from `CarIdxTireCompound`, `CarIdxOnPitRoad` transitions and lap counts. **Rival fuel** can only be estimated from the length of their stints between stops. Each car's `CarIdxFastRepairsUsed` hints at damage.
- **Brake temperature or brake load** can only be proxied, from `Brake` × speed (energy in) and time between braking zones. The Valkyrie has no `brakeLinePress`, so pedal position is the only brake-force signal.
- **Live tyre condition** in-stint can only be modelled, from slip proxies (`YawRate` against `SteeringWheelAngle` and speed, `LatAccel` falloff) or from lap-time degradation. Pit-stall carcass temperatures and wear give one ground-truth point per stop.
- Since the Valkyrie lacks ride height, a bottoming or platform measure has to come from shock or heave deflection, `VertAccel_ST` and pitch. The team's tool already does this.

### Gaps
- There is no official iRacing statement that lists the omissions. Every "not available" claim rests on the absence of a variable from community dumps, or on the team's own Valkyrie observation.
- No source confirms whether wheel speeds or brake line pressure are absent from the Valkyrie's `.ibt` as well as its live memory.

---

## 3. .ibt disk telemetry files

### Takeaway
`.ibt` files use the same header and variable format as live memory, plus a 32-byte disk sub-header. They are written while the player is in the car. They record the player car at 60 Hz, or with 360 Hz `_ST` arrays when enabled. They add channels live memory lacks (live tyre surface temperatures, tyre pressures and ride heights, on cars that publish them) but historically carried no `CarIdx` arrays. A file is written per stint and can be read only after the fact. Pi Toolbox (free, from Cosworth), MoTeC, Garage 61 and ATLAS (through the IBT loader) all work from this data.

### Cited Findings
- `.ibt` shares the 112-byte `irsdk_header` and uses `varBuf[0]`. It adds a 32-byte disk sub-header at offset 112: `sessionStartDate` (int64 Unix seconds), `sessionStartTime` and `sessionEndTime` (double), `sessionLapCount` and `sessionRecordCount`. Truncated files can be repaired by using `min(sessionRecordCount, floor((fileLength − firstRecordOffset)/bufLen))` rows. — [svappslab irsdk data-format reference](https://svappslab.com/iRacing/IRacingTelemetrySDK/irsdk-data-format/)
- "An ibt file is created when you enter the car and ends when you exit the car." Importing `.ibt` directly gives "significantly more detailed data than Garage61 provides." — [Race Engineering Center manual](https://race-engineering-center.github.io/rec-user-manual/analyzer/cloud_db) (search summary)
- Disk-only channels as of 2015 (Disk 1 / Live 0): `XXpressure`, `XXrideHeight`, `XXtempL/M/R`, `CFrideHeight`, `CRrideHeight`, `CFSRrideHeight`. Live-only (Disk 0): every `CarIdx*` array, `SessionFlags`, camera, replay, radio, `DCDriversSoFar`, `DCLapStatus`, `RaceLaps` and others. "Only the disk based parameters are available to ATLAS." — [2015 gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0) (**2015, may be out of date**)
- Disk logging is turned on in-sim (`IsDiskLoggingEnabled`/`IsDiskLoggingActive` report its state). 360 Hz disk logging needs app.ini `[Misc] irsdkLog360Hz=1`. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md); [2017 S1 release](https://www.overtake.gg/threads/iracing-2017-season-1-update-released.129254/) (search summary). Community guides recommend `irsdkEnableMem=1` and `irsdkLog360Hz=0` for normal use. — [search summary of setup guides](https://brookraceworks.com/simhub-setup-guide-iracing-acc-dashboards-telemetry/)
- **New Dec 2026:** "Telemetry now logs all cars out, not just the original 64." Old tools may break; app.ini `[Misc] irsdkLogAllCar=0` reverts it. — [iRacing 2027 S1 release notes, 8 Dec 2026](https://support.iracing.com/support/solutions/articles/31000180089-2027-season-1-initial-release-notes-2026-12-08-01-)
- The team's IBT loader handles `_ST` arrays at 360 Hz. It derives per-lap tyre averages from the `.ibt` carcass temperatures (`LFtempCL/CM/CR`...) "because iRacing's live telemetry only updates tyre temperatures in the pits". Its merge tool can pull channels such as `LFtempL` and `*temp*` from `.ibt` files into a live ATLAS session. — **(internal)** `/home/user/ibt-loader-atlas/README.md` lines 5, 73, 110
- The team's live tool and analysis code reference per-corner `XXtempL/M/R` (surface) as well as `XXtempCL/CM/CR` (carcass) and `XXshockDefl/Vel`. — **(internal)** grep of `/home/user/iracing-live-data-viewer-om-2/backend` and `/analysis_app`
- Cosworth Pi Toolbox has "native support for iRacing's .ibt telemetry files" and is "compatible with all iRacing telemetry exports". Standard Pi Toolbox is free for all iRacing users; Pi Toolbox Plus is a paid licence with "pro templates". The current version is v14. The page does not mention live telemetry. — [Cosworth: Pi Toolbox for iRacing](https://cosworth.com/motorsport/iracing/)
- Garage 61 runs a Windows agent that records driving in the background and uploads laps to garage61.net for comparison with other drivers. It supports iRacing only, and free accounts keep one year of data. — [b4mad docs on Garage 61](https://docs.b4mad.racing/docs/data-sources/garage61); [Coach Dave: Delta vs Garage 61](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/) (search summaries)
- iRacing hosts an "ATLAS quickstart" PDF for iRacing telemetry. — [ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf) (not opened)

### Inferences
- Tyre surface temperatures in the `.ibt` (`XXtempL/M/R`) and the carcass values recorded continuously give in-stint tyre thermal behaviour that live memory cannot. A companion app could read the stint's `.ibt` after each pit stop (the file closes at car exit or driver swap) for a near-live analysis loop.
- If "all cars" logging means `CarIdx*` arrays are now written to `.ibt` (or that arrays now exceed 64 entries), post-session analysis of rivals from a single `.ibt` becomes possible. This needs checking against a 2027 S1 file.

### Gaps
- No current (2025–2026) official list of disk-only channels was found. The release note "logs all cars out" does not say whether this affects `.ibt` only, live memory too, or array length.
- Garage 61's exact channel list and its upload format (raw `.ibt` or a subset) were not found in its own docs.
- MoTeC i2 use with iRacing: no current documentation found in this pass. Historically it went through third-party `.ibt` → `.ld` converters (not verified here).

---

## 4. Session info YAML

### Takeaway
The session-info string is YAML embedded in shared memory and in `.ibt` files. It is rewritten whenever `sessionInfoUpdate` increments. It holds the track and weather setup, the session list with results positions, camera and radio info, every driver's identity (iRating, licence, team, car, class), sector boundaries, and the player car's full garage setup (`CarSetup`, when not hidden). Since the 8 Dec 2026 build it defaults to UTF-8 with properly quoted strings, and it now includes the display locale.

### Cited Findings
- Top-level blocks: `WeekendInfo`, `SessionInfo`, `CameraInfo`, `RadioInfo`, `DriverInfo`, `SplitTimeInfo`, `CarSetup` (and `QualifyResultsInfo` in race sessions; not in this struct file). — [quimcalpe iracing-sdk yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go)
- **WeekendInfo**: track name, ID, length, config, city, country, altitude, latitude and longitude, `TrackNorthOffset`, `TrackNumTurns`, `TrackPitSpeedLimit`, track type and direction, `TrackWeatherType`, `TrackSkies`, `TrackSurfaceTemp`, `TrackAirTemp`, `TrackAirPressure`, `TrackWindVel`/`Dir`, `TrackRelativeHumidity`, `TrackFogLevel`, `TrackCleanup`, `TrackDynamicTrack`, `TrackVersion`, `SeriesID`, `SeasonID`, `SessionID`, `SubSessionID`, `LeagueID`, `Official`, `RaceWeek`, `EventType`, `Category`, `SimMode`, `TeamRacing`, `Min/MaxDrivers`, `DCRuleSet`, `NumCarClasses`, `NumCarTypes`, `HeatRacing`, `BuildVersion`. `WeekendOptions` covers starters, grid, qualifying scoring, cautions, standing start, restarts, weather, time of day, date, `EarthRotationSpeedupFactor`, `IsFixedSetup`, `IncidentLimit`, `FastRepairsLimit`, `NumJokerLaps` and more. `TelemetryOptions.TelemetryDiskFile` gives the current `.ibt` path. — [yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go)
- **SessionInfo.Sessions[]**: `SessionNum`, `SessionLaps`, `SessionTime`, `SessionType`, `SessionTrackRubberState`, `SessionName`, `ResultsPositions` (per-car position, laps, times and incidents; typed loosely in this file), `ResultsFastestLap` (`CarIdx`, `FastestLap`, `FastestTime`), `ResultsAverageLapTime`, `ResultsNumCautionFlags`, `ResultsNumCautionLaps`, `ResultsNumLeadChanges`, `ResultsLapsComplete`, `ResultsOfficial`. — [yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go)
- **DriverInfo**: player-car constants (`DriverCarIdx`, `DriverCarIdleRPM`, `DriverCarRedLine`, `DriverCarFuelKgPerLtr`, `DriverCarFuelMaxLtr`, `DriverCarMaxFuelPct`, gear counts, shift-light RPMs, `DriverPitTrkPct`, `DriverCarEstLapTime`, `DriverSetupName`, `DriverSetupIsModified`, `DriverSetupPassedTech`, `DriverIncidentCount`). `Drivers[]` per car: `CarIdx`, `UserName`, `UserID`, `TeamID`, `TeamName`, `CarNumber`, `CarPath`, `CarID`, `CarClassID`, `CarScreenName`, `CarClassShortName`, `CarClassRelSpeed`, `CarClassMaxFuelPct`, `CarClassWeightPenalty`, `CarClassPowerAdjust`, `CarClassDryTireSetLimit`, `CarClassEstLapTime`, `IRating`, `LicLevel`, `LicSubLevel`, `LicString`, `IsSpectator`, `CarIsAI`, `CurDriverIncidentCount`, `TeamIncidentCount`. — [yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go)
- **SplitTimeInfo.Sectors[]**: `SectorNum`, `SectorStartPct`. Sector times are not given, only the boundaries. — [yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go)
- **CarSetup** (player car only, car-specific tree): `UpdateCount`, plus tyres per corner (`StartingPressure`, `LastHotPressure`, `LastTempsOMI`/`IMO`, `TreadRemaining`), chassis (corner weights, ride heights, spring perch, camber, toe, ARB, wing, fuel, cross weight) and `InCarDials`. The example in this file is an oval car. — [yaml_structure.go](https://github.com/quimcalpe/iracing-sdk/blob/master/yaml_structure.go). The team's tool reads `CarSetup` on every SessionInfoUpdate. It is "empty when hidden". In the Valkyrie garage, ride heights, every `*Defl`, cross weight, the aero calculator and gear speeds are read-outs. — **(internal)** `/home/user/iracing-live-data-viewer-om-2/CLAUDE.md` lines 118, 159
- The session string "is not guaranteed to be static and in fact will change as drivers register for the session." — [2015 gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- **8 Dec 2026 change:** "The session string is now defaulting to properly supporting UTF8, and properly quoting YAML strings." Legacy tools may break; app.ini `[Misc] irsdkUTF8SessionString=0` restores the old behaviour. "The currently selected locale (translation file) will now be added to the iRSDK session string." — [iRacing 2027 S1 release notes](https://support.iracing.com/support/solutions/articles/31000180089-2027-season-1-initial-release-notes-2026-12-08-01-)
- In legacy mode, strings are unquoted (which can break parsing on league names with special characters) and non-ASCII characters are Windows-1252 bytes. The issue names the key `irsdkUTF8SessionStr`, which conflicts with the release note's `irsdkUTF8SessionString`. — [iracedeck issue #1916](https://github.com/iracedeck/iracedeck/issues/1916) (search summary). Read the YAML as UTF-8 when `WeekendInfo` declares `Encoding: UTF8`, otherwise as Latin-1. — [svappslab reference](https://svappslab.com/iRacing/IRacingTelemetrySDK/irsdk-data-format/). An unverified claim says the option first appeared in June 2026. — [kerb README](https://github.com/mvoof/kerb) (search summary)

### Inferences
- `LastHotPressure`, `LastTempsOMI/IMO` and `TreadRemaining` in `CarSetup` are a second route to the pit-stall tyre snapshot. `DriverCarFuelMaxLtr` × `DriverCarMaxFuelPct` gives the BoP-limited usable tank. Each car's `CarClassEstLapTime` and the session `ResultsPositions` give a whole-field cross-check against live `CarIdx*` data.
- A parser that assumes Latin-1 or unquoted YAML will now mis-decode driver and team names with accents. Detect `Encoding: UTF8` and handle both formats.

### Gaps
- No current official schema of `ResultsPositions` fields was fetched (community parsers list `Position`, `ClassPosition`, `CarIdx`, `Lap`, `Time`, `FastestLap`, `FastestTime`, `LastTime`, `LapsLed`, `LapsComplete`, `JokerLapsComplete`, `LapsDriven`, `Incidents`, `ReasonOutId`, `ReasonOutStr`, but this was not verified in this pass).
- The Valkyrie `CarSetup` tree (its exact keys) was not found publicly.

---

## 5. iRacing web Data API (members-ng.iracing.com/data)

### Takeaway
The Data API is a read-only REST service. Most endpoints return a JSON `{link}` pointing to a pre-signed S3 URL. Since 9 Dec 2025, OAuth2 is mandatory and legacy username/password auth has been removed. New OAuth client registration is currently paused, and headless "password_limited" access is limited to fewer than three pre-registered users. It provides post-race data (results, per-lap data, lap charts, event logs) and member, series, car and track info. It gives no live telemetry and no live session data. iRacing grants no explicit authorisation to third parties and can withdraw access without notice.

### Cited Findings
**Authentication**
- Legacy read-only authentication "has been retired with the 2026 Season 1 Release (Dec. 9, 2025)". The retirement was announced 29 Aug 2025 in the 2025 S4 notes. All third-party apps must migrate to OAuth2, and users should not give their password to apps. — [iRacing support: Legacy Read Only Authentication](https://support.iracing.com/support/solutions/articles/31000173894-enabling-or-disabling-legacy-read-only-authentication)
- The old POST `/auth` endpoint now returns 405. Clients moved to OAuth 2.0 `password_limited` at oauth.iracing.com. — [tegataiprime/iracing-client PR #103](https://github.com/tegataiprime/iracing-client/pull/103) (search summary)
- OAuth flows: Authorization Code with PKCE (preferred, and required for distributed or native apps; loopback redirect `http://127.0.0.1:0/callback` for native apps) and **Password Limited**. Password Limited is an in-house extension for headless clients: "fewer than three users", users "pre-registered by contacting iRacing", a confidential secret, and it "does bypass any two-factor authentication". Calls take 2 s or more and are meant for once at start-up, then refresh tokens. Access tokens last about 10 min and refresh tokens about 7 days (single use); "Clients must not rely on the lifetime values above." Scopes are `iracing.auth` and `iracing.profile`, and the Data API audience is `data-server`. — [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html); [Password Limited flow](https://oauth.iracing.com/oauth2/book/password_limited_flow.html)
- "We have paused the creation of OAuth client IDs while we evaluate existing 3rd party usage of iRacing's APIs and SDK." — [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html) (current at fetch, Dec 2026)
- Clients unused for 180 days are disabled, with warnings at 90, 120 and 150 days. — [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html)

**Terms**
- "iRacing does not provide explicit authorization to 3rd parties". Use of the OAuth client, SDK, Data API and data is governed by the Terms of Use/EULA, Conditions of Use and Privacy Policy. iRacing "may restrict or remove access to various data at its discretion and without notice." — [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html)

**Rate limits**
- The Password Limited grant exposes `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` headers. Exceeding the limit returns HTTP 400 `unauthorized_client` with `Retry-After`, and "violations ... will result in the client becoming temporarily unauthorized." No numbers are given. — [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html)
- Data API responses carry an `x-ratelimit-reset` header (Unix time), which the maintained Python client reads, along with the remaining count, to throttle itself. — [iracingdataapi client source](https://github.com/jasondilworth56/iracingdataapi) (v1.4.4, Mar 2026, [PyPI](https://pypi.org/project/iracingdataapi/)). One client surfaces HTTP 429 as a rate-limit error. — [iracing-data-client rate limiting](https://allymurray.github.io/iracing-data-client/guides/rate-limiting)
- **Link fetching**: endpoints return `{"link": ...}` or a `data_url`. Each is a pre-signed S3 URL that must be fetched **without** auth headers. Large results (e.g. lap data) come in chunks. — [iracingdataapi client source](https://github.com/jasondilworth56/iracingdataapi)

**Endpoints wrapped by the current Python client** — [iracingdataapi](https://github.com/jasondilworth56/iracingdataapi)
- Results: `/data/results/get`, `/results/lap_data`, `/results/lap_chart_data`, `/results/event_log`, `/results/search_series`, `/results/search_hosted`, `/results/season_results`.
- Member and stats: `/data/member/get`, `/member/info`, `/member/profile`, `/member/chart_data`, `/member/awards`, `/member/award_instances`, `/member/participation_credits`; `/data/stats/member_recent_races`, `/member_summary`, `/member_bests`, `/member_career`, `/member_yearly`, `/member_division`, `/member_recap`, `/world_records`, `/season_driver_standings`, `/season_team_standings`, `/season_qualify_results`, `/season_supersession_standings`, `/season_tt_standings`, `/season_tt_results`; `/data/driver_stats_by_category/{road, sports_car, formula_car, oval, dirt_road, dirt_oval}` (CSV).
- Teams and leagues: `/data/team/get`, `/team/membership`; `/data/league/get`, `/directory`, `/roster`, `/membership`, `/seasons`, `/season_sessions`, `/season_standings`, `/cust_league_sessions`, `/get_points_systems`.
- Series and seasons: `/data/series/get`, `/series/seasons`, `/series/season_schedule`, `/series/past_seasons`, `/series/stats_series`, `/series/assets`; `/data/season/list`, `/season/race_guide`, `/season/spectator_subsessionids`, `/spectator_subsessionids_detail`; `/data/hosted/sessions`, `/hosted/combined_sessions`; `/data/session/reg_drivers_list`; `/data/time_attack/member_season_results`.
- Cars, tracks and lookups: `/data/car/get`, `/car/assets`, `/data/carclass/get`, `/data/track/get`, `/track/assets`; `/data/constants/categories`, `/divisions`, `/event_types`; `/data/lookup/countries`, `/drivers`, `/flairs`, `/get`, `/licenses`.

### Inferences
- For an endurance team, the useful post-race set is `results/get` (subsession), `results/lap_data` (every lap for each car or team driver, with flags and incidents), `results/lap_chart_data` (positions per lap), `results/event_log` (incidents, pit and driver-change events), `member/recent_races` and `stats/member_*`, and `season_schedule`/`race_guide` for event timing. None of this is live: it appears after the subsession ends.
- Because new client IDs are paused and Password Limited is capped at fewer than three users, a team tool should plan around one already-registered client, or a single owner's OAuth PKCE login.

### Gaps
- `members-ng.iracing.com/data/doc` (the self-describing endpoint index) needs auth and was not read. Endpoints newer than the client library (2026 additions) could not be enumerated.
- Numeric Data API rate limits are not published.
- **Weather forecast**: I found no source confirming a forecast endpoint or a `weather_url` field. Unverified.
- No independent source confirmed whether the Data API exposes per-lap sector times.

---

## 6. Recent changes (2025–2026), including GTP-specific channels

### Takeaway
The main changes to third-party data in 2025–2026: legacy Data API auth was removed (Dec 2025) and new OAuth clients were paused. The 8 Dec 2026 build defaults the session string to UTF-8 with quoted YAML, adds the locale, and "logs all cars out, not just the original 64". The Valkyrie (Sep 2026) is GTP's only non-hybrid car, so it has no ERS or MGU channels. The Dec 2026 build also changed GT4 tyre thermals, added a Weather black box and Tire Flex visuals, and adjusted the Valkyrie's damage model. No new public telemetry variables were announced for tyres, brakes or weather.

### Cited Findings
- 2027 S1 (2026.12.08.01): "Telemetry now logs all cars out, not just the original 64" (`irsdkLogAllCar=0` reverts it). UTF-8 and quoted YAML by default (`irsdkUTF8SessionString=0` reverts it). The locale is added to the session string. A new `displayLocale` key was added to app.ini. — [iRacing 2027 S1 release notes](https://support.iracing.com/support/solutions/articles/31000180089-2027-season-1-initial-release-notes-2026-12-08-01-)
- The same build: GT4 dry-tyre tread thermal model changes ("surface temperatures rise less during lockups and slides and recover more quickly"); Tire Flex visuals on all cars; tyre physics now multi-threaded; a new Weather black box ("air temperature, track temperature, track rubber progression, and track wetness"); and a Track Map compass with wind. GTP: in-car digital flag display, deformable corner assemblies, a higher wheel-damage meatball threshold. Valkyrie: front suspension yield and break strengths adjusted, and stronger front wheel tethers. The notes say nothing about tyre-wear model changes or Data API changes. — [iRacing 2027 S1 release notes](https://support.iracing.com/support/solutions/articles/31000180089-2027-season-1-initial-release-notes-2026-12-08-01-)
- Dec 2025: legacy Data API auth retired; Sep 2025: `/token` omits null optional fields. — [iRacing support](https://support.iracing.com/support/solutions/articles/31000173894-enabling-or-disabling-legacy-read-only-authentication); [iRacing OAuth book](https://oauth.iracing.com/oauth2/book/print.html)
- Feb 2025: a separate anonymised iRacing-internal telemetry system was added; the third-party telemetry is "not changing". — [iRacing 2025 S1 Vehicle Telemetry Update](https://support.iracing.com/support/solutions/articles/31000175681-2025-season-1-vehicle-telemetry-update-2025-02-18-01-)
- Hybrid GTP channels (`PowerMGU_K`, `EnergyERSBatteryPct`, etc.) exist on the Ferrari 499P, where deployment mode reads a locked constant. — [kerb PR #21](https://github.com/mvoof/kerb/pull/21). The Valkyrie "forgoes a hybrid system". — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (via internal research note)
- Rain-era weather channels in live memory: `Precipitation`, `TrackWetness` (enum), `WeatherDeclaredWet`, plus `CarIdxTireCompound`/`PlayerTireCompound`/`PitSvTireCompound` to tell wet from dry tyres. — [goirsdk variables.md](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)

### Inferences
- The UTF-8 and "all cars" changes landed nine days before this note and come with app.ini kill switches. An app that parses the YAML or assumes 64-element `CarIdx` arrays should be tested against the 2027 S1 build. Read `count` from the variable header rather than hard-coding 64.
- `TrackWetness` is a per-track average enum, not a per-corner or racing-line value. Rubber state is in the YAML (`SessionTrackRubberState`) and now in the Weather black box, but no public live variable for rubber progression was found.

### Gaps
- I found no 2025–2026 release note that names new telemetry variables. Whether the Weather black box's "track rubber progression" is exposed through irsdk is unknown.
- I found no source listing the Valkyrie's driver-adjustable `dc*` controls (TC stages, ABS presence, brake migration).

---

## 7. Community channel lists and references

### Takeaway
The most complete public lists come from community dumps of the SDK's own var headers. They are car-dependent and none is official. The best current references: goirsdk `variables.md` (~330 core vars, with types and units), pyirsdk `vars.txt`, iRaceDeck's categorised list (with hybrid, DRS and dc additions and live/not-live notes), and kerb's merged catalogue (~408 names across cars, Sep 2026). The 2015 ATLAS-derived gist is the only one with Disk/Live flags.

### Cited Findings
- goirsdk `variables.md`: name, description, unit and type, including array sizes (`[64]`, `[6]`). — [github.com/mpapenbr/goirsdk](https://github.com/mpapenbr/goirsdk/blob/main/variables.md)
- pyirsdk `vars.txt`: about 330 lines of name, description and unit. — [github.com/kutu/pyirsdk](https://github.com/kutu/pyirsdk/blob/master/vars.txt)
- iRaceDeck template variables: categorised, with a hybrid/ERS section, an in-car adjustments section and the "not live readings" note for tyres. — [iracedeck.com](https://iracedeck.com/docs/features/template-variables/)
- kerb catalogue PR: merged by car; the official headers "carry the runtime layout but no variable names." — [kerb PR #21](https://github.com/mvoof/kerb/pull/21) (search summary for the quote)
- 2015 gist with Disk/Live flags, derived from iRacing's ATLAS telemetry docs. — [gist](https://gist.github.com/teknologika/0127fa9a031ec686537277a954972ad0)
- Format and encoding reference — [svappslab](https://svappslab.com/iRacing/IRacingTelemetrySDK/irsdk-data-format/); SDK contexts — [sajax irsdkdocs](https://sajax.github.io/irsdkdocs/contexts.html)
- Wrappers in other languages: irsdk-node (targets SDK v1.19), irsdkSharp (C#), iracing-telem (Rust), goirsdk (Go). — [irsdk-node README](https://cdn.jsdelivr.net/npm/@irsdk-node/native@5.4.0/README.md); [irsdkSharp](https://github.com/mherbold/irsdkSharp); [iracing-telem](https://lib.rs/crates/iracing-telem)

### Inferences
- The only authoritative list for this car is the one the sim declares at runtime. Dumping every var header (name, unit, count, desc) once in the Valkyrie, and once with disk logging on to compare against the `.ibt` header, settles the open questions in §1–§3.

### Gaps
- The official SDK forum thread and headers were not reachable (subscription wall), so iRacing's own doc text for new variables could not be quoted.
