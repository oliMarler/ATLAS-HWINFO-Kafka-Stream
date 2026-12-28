# Pit Wall vs sim racing and pro motorsport data tools (as of 17 Dec 2026)

Scope note for the report writer. "Pit Wall" facts come from the project's own notes, [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md), and from the feature list in the research brief, cited as [PW brief]. The notes file was read only; nothing in that folder was changed. No Pit Wall, team or personal details went into any web search. Tool facts come from vendor pages, docs, release notes and a few third-party guides. Vendor bias: Coach Dave Academy (CDA) sells Delta and setups, and its comparisons describe competitors (Garage 61, VRS), so its claims about rivals are marked. Several sites could not be fetched:
- thecrewchief.org returned 403.
- traxion.gg returned 403.
- garage61.net renders only "Loading…" without JavaScript.
- docs.garage61.net is outside this session's allowed network, so the Garage 61 API docs could not be read. That host would have to be allowed in the session's network settings.

Facts about those three products therefore lean on secondary sources and are flagged.

---

## 1. What each tool currently does that matters to an endurance team

### Takeaway
The market splits into five groups:
1. **Voice assistants:** Crew Chief, Simulator Controller, Trophi's Mansell, and iRacing's own spotter.
2. **Coaching and reference-lap platforms:** Garage 61, Track Titan, Delta, VRS and Trophi.
3. **Overlays:** RaceLab, iOverlay, irDashies and SimHub.
4. **Strategy and planning:** iRacePlan, StintForge, Kutu, and iRacing AutoFuel.
5. **Pro analysis tools:** Pi Toolbox, MoTeC i2 and ATLAS.

The closest all-round rival to Pit Wall is **Simulator Controller**, which is free for non-commercial use and has spoken AI engineer, strategist, spotter and LLM driving coach, plus a team server. Most tools in the other groups were not found by the earlier comparison.

### Cited Findings

**Crew Chief** (free, MIT). The official site was blocked, so these are secondary sources.
- Voice spotter and race engineer that replaces the in-sim spotter and reports incidents by driver and location — [CDA, 10 must-have free apps, updated 3 Dec 2026](https://coachdaveacademy.com/tutorials/10-must-have-free-apps-for-iracing/)
- Supports RaceRoom, iRacing, rFactor/2, Le Mans Ultimate (LMU) and Assetto Corsa, under the MIT licence; project created 16 Nov 2018 — [GitLab CrewChiefV4](https://gitlab.com/mr_belowski/CrewChiefV4)
- Logs fuel use lap by lap and calculates when to pit and how much fuel to add; offers a pit-box distance countdown; can plan stops so the pit crew knows the fuel amount and tyre change — [simracingcockpit Crew Chief setup](https://simracingcockpit.com/crew-chief-setup/), [CDA strategy guide](https://coachdaveacademy.com/tutorials/guide-to-strategy-in-iracing/) (summary-only from search)
- Changelog 4.9.10.1: "prevents fuel consumption estimates being skewed by full course yellow flags". Crew Chief already had the caution-lap fuel exclusion Pit Wall added on 17 Dec 2026. The entry is old and undated — [Crew Chief changelog mirror](https://tonywhitley.github.io/Help/About_ChangeLog.html) (summary-only)

**Simulator Controller** (Oliver Juwig; CC BY-NC-SA, donations; latest stable 7.4.1.0, date not shown).
- AI Race Engineer "Jona", AI Race Strategist "Cato", AI Race Spotter "Elisa" and AI Driving Coach "Aiden" are all integrated with the iRacing plugin.
- It supports OpenAI, Mistral and local models (Ollama, GPT4All).
- It includes a Telemetry Browser, Race Reports, and a "Strategy Workbench" built from past session data.

Source: [GitHub repo](https://github.com/SeriousOldMan/Simulator-Controller)
- **Aiden** uses an LLM for conversation and a rule engine for telemetry. It gives short corner-by-corner instructions *before* each corner, brake-point countdowns, line coaching, and feedback after each corner against the previous lap. Reference laps come from your own session or a session database that can include community data. Listed LLMs include **Claude 3 Opus**, Mistral, Gemini 2 Flash and GPT4All. Ideal-line coaching in iRacing is limited by the API's position data — [AI Driving Coach wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/AI-Driving-Coach)
- **Team Server** shares the assistants' memory, standings, telemetry and tyre pressures between drivers in a team race, handing them over at pit stops. It is self-hosted (.NET 8, SQLite) or a managed pay-per-use server for patrons. A 24 h race with two drivers may need about 16 GB of RAM — [Team Server wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Server)
- **Team Center** lets any team member, driving or not, see telemetry and standings, simulate and release strategies, assign drivers to stints, and "prepare the next pitstop for the current driver", with values "transferred to the Race Engineer of the active driver". It is a Windows app with no browser or mobile view. In iRacing the pitstop window offers "Only chosen cold tyre pressures", and automatic next-driver selection is ACC, rF2 and LMU only — [Team Center wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Center)
- **Strategy Workbench** plans pit stops, tyres, driver order and weather, using "stochiastic modeling" of tyre degradation and optimizer variations. It does **not** mention Monte Carlo or a traffic model, and the page names no iRacing specifics — [Strategy Workbench wiki](https://github-wiki-see.page/m/SeriousOldMan/Simulator-Controller/wiki/Strategy-Workbench)

**Trophi.ai / Mansell** (Driver61).
- Real-time voice coach: corner-by-corner advice on braking, trail braking, throttle, gear and line. Speech is timed to arrive as you reach the corner and is skipped if there isn't time. It uses track landmarks, gives spoken lap summaries and tracks patterns over laps. Sims: ACC, LMU, iRacing, F1 — [Mansell page](https://www.trophi.ai/sim-racing-features/mansell)
- Plans:
  - Premium: Mansell, Brake Point Assist, Pace Notes, live overlays, stint analysis.
  - Premium + Setups: "Grid & Go" data packs of iRacing setups, telemetry and reference laps, covering IMSA among others.
  - Team: 3 licences.
  - Professional: adds monthly 45-min 1:1 coaching with Driver61 and personalised AI insight reviews.

  The page showed a holiday offer of $99.99 a year and listed no monthly prices; all plans carry a 30-day refund and run on PC only — [Trophi pricing](https://trophi.ai/pricing). An aggregator lists Premium at $12.99 a month (unverified) — [aitoolscoop](https://aitoolscoop.com/tool/trophi-ai/)

**Track Titan**
- Free plan: unlimited laps, analysis and a **live overlay** of delta and pedal inputs against the reference lap.
- Pro and community reference laps.
- "Timekiller" names the biggest mistake.
- 3D Replay Deck shows the reference as a blue ghost car.
- Esports-pro setups are auto-installed.
- 1:1 coaching from $40.
- Sims: iRacing, LMU, ACC, AC, AC EVO, AMS2, F1 26, Forza.
- No team or voice features are mentioned.

Source: [tracktitan.io](https://www.tracktitan.io/)
- **Morpheus** picks a "personalised reference lap", now weighing tyre compound and fuel load, and laps can still be chosen by hand. At that time Timekiller worked in ACC only, with iRacing "in a matter of days" (CW24 2025, older) — [Track Titan update CW24 2025](https://www.tracktitan.io/post/cw-24-2025-track-titan-update)
- Live overlay free for all members from Oct 2025, borderless-windowed only; "Coaching Flows" (Nov 2025) cost each mistake with a simulation engine — [search summary of Oct/Nov 2025 updates](https://www.tracktitan.io/post/october-2025-track-titan-update-new-live-overlays-for-all-sims), [Nov 2025 Coaching Flows](https://www.tracktitan.io/post/november-2025-update-coaching-flows) (summary-only; no 2026 posts found)
- Plans are Community, Plus, Premium and Ultra; prices were not retrieved — [Track Titan help](https://intercom.help/track-titan/en/articles/11847935-pricing-and-subscription)

**Coach Dave Delta** (vendor's own pages).
- Auto Insights: per-lap, per-corner AI feedback on braking, turn-in, apex and exit against a faster reference lap. Coaching is ready when you pit between runs, plus session and lap summaries. It allows for fuel load and air temperature. No live or voice mode is described. Sims: iRacing, LMU, ACC, AC EVO, AC, AMS2.
- Price: £12.49 a month, £29.99 a quarter or £109 a year.

Source: [Auto Insights](https://coachdaveacademy.com/delta/auto-insights/)
- Auto-installs pro setups for up to 8 series on joining a session; side-by-side video against the reference; leaderboards. **No team pages and no live timing** — [CDA Delta vs Garage 61, updated 7 Dec 2026](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
- Delta auto-installs setups, lap files, telemetry and replays (dated 1 Aug 2023, older) — [Delta iRacing upgrade](https://coachdaveacademy.com/announcements/delta-gets-a-major-iracing-upgrade/)

**Garage 61** (iRacing only). Primary site unreadable; source is CDA, a competitor, updated 7 Dec 2026.
- Free tier keeps the last year of data; Pro costs €5 a month billed yearly and adds unlimited storage, advanced filters and team features.
- Browser analyser with racing line, fuel and tyre stats; **CSV export**.
- Database of "hundreds of millions" of laps; ghost laps.
- Agent syncs setups, setup-shop data packs and ghosts into iRacing.
- Team pages, shared setups and ghosts, live analysis notes, iRacing team linking.
- **Live timing free since May 2026**, with track map, gaps, stints and iRacePlan strategy.
- Web app usable on phone or tablet.
- No AI coaching or video.

Source: [CDA comparison](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)

**VRS (Virtual Racing School)**

| Tier | Price | Teammates' data | Notes |
|---|---|---|---|
| Casual | Free | 1 team, 4 h a week in one sitting | Non-premium datapacks |
| Dedicated | €4.99/mo or €49.99/yr | 1 team, same limits | One datapack unlocked |
| Competitive | €9.99/mo or €99.99/yr | Unlimited teams | All non-addon datapacks; side-by-side video; advanced telemetry (tyres, wheel slip, ride height); group/1:1 coaching as paid add-ons |

- Datapacks hold setups, replays, ghost laps and tutorial videos.
- Teams and cloud storage are still in beta.
- No live overlay, AI coaching or export is listed.

Source: [VRS pricing](https://virtualracingschool.com/pricing/). Datapacks are per car and series, cover the season's tracks, and include a hotlap replay, setups and telemetry — [VRS FAQ](https://virtualracingschool.com/faq/) (summary-only)

**RaceLab**
- 33 iRacing overlays, among them fuel calculator, relative, standings, radar, track map, delta and inputs.
- VR in-headset overlays (Pro).
- **Fuel Sharing**: a teammate's fuel shown in team races; one Pro member sets it up and the others join free.
- "Lap Spy" compares laps with rivals.
- "Race Events" lists incidents, overtakes and pit stops for replay.
- Basic is free; Pro costs €49.90 a year.

Source: [racelab.app/iracing](https://racelab.app/iracing)
- RacelabVR 3.0 renders overlays natively in the headset (OpenXR/OpenVR/SteamVR) — [RaceLab VR 3 stable](https://garage.racelab.app/news/2025/06/03/2025/racelab-vr-3-stable/) (summary-only)

**iOverlay**
- Free: standings, relative, fuel calculator, track map.
- Pro: info panel, delta, inputs, pit helper, spotter, traffic indicator, **team fuel sharing**.
- Pro costs €4.95 a month, €9.95 for 3 months or €29.95 a year; version 2.0.1. VR is not mentioned.

Source: [ioverlay.app](https://ioverlay.app/)
- Overlays show only in windowed or borderless mode, per the FAQ — [ioverlay help](https://ioverlay.app/help) (summary-only)

**irDashies** (MIT, free)
- Widgets: relative, standings, fuel calculator (min/max, 3- and 10-lap averages, pit window, 0–20 % margin), radar, track map, blind-spot monitor, "Gantry Teams" view.
- **Stint Plan and Strategy Timeline widgets need an iRacePlan plan loaded with an iRacePlan API key.**
- VR only through hosts such as OpenKneeboard.

Source: [GitHub tariknz/irdashies](https://github.com/tariknz/irdashies), [v3.0.0 release](https://newreleases.io/project/github/tariknz/irdashies/release/v3.0.0)

**SimHub**
- 9.13.9 released 30 Nov 2026; 2026 fixes for iRacing team names and the Ferrari 296 TC display; ShakeIt improvements.
- Dashboards and overlays come mostly from the community (e.g. the Romainrob iRacing pack).

Source: [SimHub download page](https://www.simhubdash.com/download-2/) (summary-only). No endurance-specific features found.

**iRacePlan**
- Stint Planner (driver rotations, fuel, pit stops), driver availability timeline, viewing Garage 61 live timing, mobile-friendly. Free.
- **Automatic in-race plan updates need Garage 61 Pro.**

Source: [iraceplan.com](https://iraceplan.com/). Stint Preferences for driver assignment — [iRacePlan blog](https://iraceplan.com/blog/introducing-stint-preferences-smarter-driver-assignment-for-endurance-racing)

**StintForge**: driver availability grids, auto stint planner, fuel calculator ("exact litres needed at each stop"). Only a Netlify marketing page was found; no developer, price or iRacing confirmation — [StintForge](https://stintforgewebsite.netlify.app)

**Kutu's iRacing Browser Apps** ([ir-apps.kutu.ru](https://ir-apps.kutu.ru/#!/)): fuel calculator, **setup comparison tool**, VR helmet overlay — [CDA, 3 Dec 2026](https://coachdaveacademy.com/tutorials/10-must-have-free-apps-for-iracing/)

**MoTeC i2**: iRacing `.ibt` files are converted with the third-party **Mu** (1.9.4.0) for i2. CDA says i2 Standard is free and enough for iRacing analysis — [CDA MoTeC guide, updated 27 Oct 2025](https://coachdaveacademy.com/tutorials/how-to-use-motec-data-in-iracing/)

**Cosworth Pi Toolbox (iRacing edition)**

| Tier | Price | Adds |
|---|---|---|
| Lite | Free | Native `.ibt` support |
| Plus | £5/mo (£50/yr) | More iRacing data, official ghost laps (.BLAP/.OLAP), **real-time telemetry**, Excel export, advanced template (delta breakdown, grip/slip, dampers, fuel) |
| Pro | £40/mo | — |
| Ultra | £60/mo | — |

Source: [iRacing, 26 Nov 2025](https://www.iracing.com/?p=285893)
- **ONE TIMING plugin** (PACETEQ), out 19 Nov 2026 at £5 a month or £50 a year on top of Plus:
  - "Standings" live timing of the whole field: class position, gaps, sectors, speed trap, tyre compound, stint, pit stops.
  - "Circle of Doom".
  - Per-car timing channels usable in Pi Math (rivals' sectors plotted against yours).
  - Timing saved with the session.
  - Needs Pi Toolbox 14.1 pre-release.

  Source: [iRacing, 19 Nov 2026](https://www.iracing.com/pi-toolbox-meets-one-timing-what-you-get-in-iracing-and-how-to-save-20-this-black-friday/)

**iRacing built-in**
- **AutoFuel** sets the next stop's fuel from the leader's average lap time, the predicted lap count and your average consumption, with a laps margin (keep ≥1.0 in timed races). It is disabled without fuel data for that car and track, or outside races. Changing the Add amount turns it off. Article updated 2 Feb 2026 — [iRacing support](https://support.iracing.com/support/solutions/articles/31000169381-how-to-use-autofuel)
- 2026 S4: the Fuel Calculator widget's estimates were improved — [iRacing 2026 S4 notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (summary-only)
- 2026 S3: the in-sim fuel calculator, incident tracker and a dynamic track map widget were added — [Traxion S3 2026](https://traxion.gg/iracings-season-3-2026-build-adds-free-bmw-and-new-nascar-track/) (summary-only; the page returned 403)
- Spotter fixes in 2026, including the spotter "quitting after a driver swap" (S3 P3) and pacing-start messages (S4 P1) — [2026 S3 P3 notes](https://support.iracing.com/support/solutions/articles/31000179134-2026-season-3-patch-3-release-notes-2026-07-10-04-) (summary-only)
- Telemetry is the `.ibt` log (toggle ALT-L), read natively by Pi Toolbox, by MoTeC through Mu, and by ATLAS through the iRacing importer DLL — [CDA MoTeC guide](https://coachdaveacademy.com/tutorials/how-to-use-motec-data-in-iracing/), [iRacing ATLAS quickstart](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf) (summary-only)

**Others found in passing**
- **SDK Gaming Live Timing**: timing on any device through a web browser and a shared event page. From £8.33 a month; team subscription from £24.99 a month — [SDK Gaming](https://www.sdk-gaming.co.uk/shop/iracing-live-timing-live-hud-and-live-streamer-app-subscription/)
- **MySimRacingEngineer** (Steam, "in active development") — [Steam](https://store.steampowered.com/app/4545560/) (summary-only)

### Inferences
- For a team, the important change since the earlier comparison is that Garage 61 live timing became free (May 2026, per CDA) and that Pi Toolbox ONE TIMING arrived (Nov 2026). Live whole-field timing away from the sim is now cheap or free.
- Simulator Controller was not in the earlier quick comparison. It has to be in this one, because it overlaps the most Pit Wall areas: voice engineer, strategist, spotter, LLM coach and team server.

### Gaps
- Crew Chief's current feature list and release date could not be read (site 403), so pit-command and driver-swap details rest on older or secondary sources.
- Garage 61's primary pages and API docs could not be read in this session. Pricing and live-timing facts come only from CDA (a competitor) and iRacePlan (a partner).
- No prices found for Track Titan plans, Trophi monthly plans, StintForge or SimHub.
- No 2026-dated Track Titan release notes found, so it is unclear whether Timekiller and Coaching Flows now run on iRacing.

---

## 2. Feature-by-feature comparison: what the leaders do, what Pit Wall does, ahead / level / behind

### Takeaway
Pit Wall is **ahead** on live race engineering for its own car:
- Monte Carlo strategy with traffic.
- Pit window by traffic, rivals' pit cycles.
- Fair-share driver planning.
- Rivals' tyre switches.
- Per-corner times for every class car.
- Rig health per lap.
- Live ATLAS streaming.

It is **level** on voice engineering and spotting (Crew Chief, Simulator Controller), LLM Q&A (Simulator Controller) and the depth of its corner coaching measures.

It is **behind** on:
- Anything that needs other people's data or content: faster drivers' reference laps, ghosts and video, pro setups, a shared web database, human coaches.
- Overlays and VR (by choice).
- Off-sim mobile live timing.

### Cited Findings (comparison table)

| # | Capability area | Leading tools and what they do | Pit Wall | Verdict |
|---|---|---|---|---|
| 1 | Voice spotter | Crew Chief replaces the in-sim spotter ([CDA](https://coachdaveacademy.com/tutorials/10-must-have-free-apps-for-iracing/)); Simulator Controller "Elisa" ([repo](https://github.com/SeriousOldMan/Simulator-Controller)); iRacing's own spotter, with 2026 fixes ([S3P3](https://support.iracing.com/support/solutions/articles/31000179134-2026-season-3-patch-3-release-notes-2026-07-10-04-)); RaceLab radar and overtake alert ([RaceLab](https://racelab.app/iracing)) | Neural-voice spotter: pre-rendered phrases play ~10 ms after the call; "car alongside" needs 2 samples, "clear" is said on the first; radio held while the driver talks ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md), voices.py entry) | **Level.** Crew Chief and iRacing's spotter are free and proven; Pit Wall's latency work is detailed but has no independent comparison |
| 2 | Spoken race engineer (fuel, gaps, flags, pits) | Crew Chief: fuel per lap, when to pit and how much, pit-box countdown ([simracingcockpit](https://simracingcockpit.com/crew-chief-setup/)); Simulator Controller Jona and Cato ([repo](https://github.com/SeriousOldMan/Simulator-Controller)) | Engineer with box brief (fuel to add, tyres, rejoin position, traffic in-lap vs next lap), catch and traffic calls naming the corner, rivals' pit cycles, finish check, damage/repair, weather; calls held for straights; radio call log ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead on depth** of multiclass traffic and pit-cycle reasoning; **level** on concept, since Crew Chief and Simulator Controller are established spoken engineers |
| 3 | Timing calls to the driver's workload | Mansell times speech to land before a corner and skips if there isn't time ([Trophi](https://www.trophi.ai/sim-racing-features/mansell)); Aiden speaks before corners ([wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/AI-Driving-Coach)) | `RadioWindow` holds non-urgent calls for a straight (throttle, brake, steer, time to the next braking point) ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Level** (added 17 Dec 2026) |
| 4 | LLM "AI engineer" / voice questions | Simulator Controller: LLM chat over voice, providers incl. Claude 3 Opus, OpenAI, Gemini, local ([Aiden wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/AI-Driving-Coach)) | Claude engineer fed per-corner numbers, car balance, strategy, standings and its own earlier findings; structured outputs; talk button with Whisper; race debrief ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md), ai_engineer.py) | **Level** on concept (not unique); likely **ahead** on what the model is fed for endurance (strategy, standings, rules) — inference, not benchmarked |
| 5 | Live in-car driving coach | Mansell (real-time, landmarks, lap summaries) ([Trophi](https://www.trophi.ai/sim-racing-features/mansell)); Aiden (corner instructions, brake countdowns) ([wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/AI-Driving-Coach)); Track Titan live delta/input overlay ([TT](https://www.tracktitan.io/)) | Driver coach and car coach: technique chain (brake → turn-in → release → exit), trail/grip use, kerbs, tow, wind, lift-and-coast plan, homework calls, overlap beep ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Level/ahead** on measures; **behind** on the reference (own best only, see row 7) |
| 6 | Post-session / automated review | Delta Auto Insights (per corner, ready at the pit, fuel- and temperature-aware) ([CDA](https://coachdaveacademy.com/delta/auto-insights/)); Trophi Coach Report and AI insight reviews ([pricing](https://trophi.ai/pricing)); Track Titan Timekiller and Coaching Flows ([TT](https://www.tracktitan.io/post/cw-24-2025-track-titan-update)) | Session packs uploaded automatically → morning review with spoken audio and feedback page; homework sent back into live calls; review checks the radio log ([PW brief]; [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md) lines on pack upload, review notes, homework) | **Ahead** in form (overnight spoken review covering strategy, coaching and rig, with a closed homework loop); **level** in function with Delta/Trophi per-corner reviews |
| 7 | Reference laps from faster drivers | Garage 61 database of "hundreds of millions" of laps ([CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)); Track Titan pro/community laps + Morpheus ([TT](https://www.tracktitan.io/post/cw-24-2025-track-titan-update)); VRS datapacks ([VRS](https://virtualracingschool.com/pricing/)); Delta pro laps; Trophi Grid & Go (incl. IMSA) ([Trophi](https://trophi.ai/pricing)); Aiden community laps | Own best lap (kept across sessions), best-ever corners, teammate's laps; `tools/ibt_corners.py` can analyse a fast-lap `.ibt` against best corners, but needs the file; "Open: other drivers' fast laps" ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** (the largest coaching gap) |
| 8 | Ghost / visual / video comparison | Garage 61 ghost sync into iRacing; Track Titan 3D ghost; VRS and Delta side-by-side video; Pi Toolbox Plus official ghost laps ([iRacing](https://www.iracing.com/?p=285893)) | "Last lap against your best" variance card; ATLAS overlays and compare via the streamed session and PW workbook pages ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** on ghosts and video; **level** on trace compare (through ATLAS) |
| 9 | Fastest car in class, per corner | Pi Toolbox ONE TIMING: rivals' **sector** times as channels ([iRacing](https://www.iracing.com/pi-toolbox-meets-one-timing-what-you-get-in-iracing-and-how-to-save-20-this-black-friday/)); RaceLab Lap Spy compares laps with rivals ([RaceLab](https://racelab.app/iracing)) | Every class car timed through every **corner** from `CarIdxLapDistPct`; the fastest named; fed to the AI; teammate watched in any class ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md), class_fastest/corner_clock) | **Ahead** in granularity (corner vs sector); not unique in idea |
| 10 | Pro-grade telemetry analysis | ATLAS, Pi Toolbox (Lite free, Plus £5/mo), MoTeC i2 Standard (free, via Mu) | Streams every live channel into ATLAS with PW FDL functions, workbook pages, circuit segments, markers and events ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Level** with the pro tools (uses ATLAS itself) |
| 11 | Live telemetry into a pro tool | Pi Toolbox Plus "real-time telemetry" ([iRacing](https://www.iracing.com/?p=285893)); the iRacing ATLAS integration is an importer DLL for `.ibt` after the session ([quickstart](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf)) | Live gRPC/Kafka stream into ATLAS at 60 Hz, `_ST` arrays at 360 Hz, markers per call ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Level** with Pi Toolbox Plus on "live pro telemetry"; **unique** for live ATLAS among tools found |
| 12 | Fuel calculator and auto-fuel | iRacing AutoFuel (leader pace, lap count, average use, margin) ([iRacing](https://support.iracing.com/support/solutions/articles/31000169381-how-to-use-autofuel)); irDashies/RaceLab/iOverlay calculators; Crew Chief | Fuel engine (consumption, caution laps excluded, weight model), auto-fuel only armed by a click on the sim PC, never from the mirror or teammate ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Level** (AutoFuel is free and built in; Pit Wall's value is that the plan drives it) |
| 13 | Race strategy simulation / optimiser | Simulator Controller Strategy Workbench: stochastic tyre modelling, optimizer variations, weather, driver order; **no Monte Carlo or traffic model documented** ([wiki](https://github-wiki-see.page/m/SeriousOldMan/Simulator-Controller/wiki/Strategy-Workbench)); iRacePlan Stint Planner ([iRacePlan](https://iraceplan.com/)); pro: Catapult RaceWatch ML live modelling ([Catapult](https://www.catapult.com/solutions/racewatch)) | Monte Carlo (2,000 races, lap/fuel/pit scatter, multiclass traffic); optimiser with sequential vs simultaneous service rules, tyre plan across stints, stop-count gate (extra stop must win 20 s), repairs ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** of every sim tool found; **behind** RaceWatch only on data breadth (video, radio, GPS feeds) |
| 14 | Pit window with traffic; rivals' pit cycles | RaceWatch: "traffic views and predicted gaps", competitors' pit strategies ([Catapult](https://www.catapult.com/solutions/racewatch)); ONE TIMING shows stint and pit stops per car | `pit_window.assess` (in-lap, rejoin, out-lap traffic), net gaps after stops, undercut/cover calls, rival-entered-pits calls ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** of sim tools; comparable in idea to RaceWatch |
| 15 | Driver change / fair share / stint planner UI | iRacePlan: driver availability timeline, stint preferences, rotations ([iRacePlan](https://iraceplan.com/)); Simulator Controller Team Center stint plan ([wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Center)); StintForge availability grids | `driver_plan` seats drivers, moves swaps to stops ≥ 30 s, enforces the fair-share minimum, live fair-share tracking; "Driver change at next stop" checkbox ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** on rule enforcement in race; **behind** on scheduling UI (availability calendars) — minor for two drivers |
| 16 | Live timing for team members away from the sim | Garage 61 live timing, free since May 2026, phone/tablet web ([CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)); iRacePlan follow teammates live ([iRacePlan](https://iraceplan.com/)); SDK Gaming browser timing; ONE TIMING (desktop) | Mirror page on the LAN (`:8889`); racestrat.uk live page posted every 20 s (track, lap, fuel, position, last spoken call, last-lap trace); team link to the teammate's Pit Wall ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** for a whole-field, phone-friendly timing screen; **ahead** for "our car's engineering state" off-sim |
| 17 | Team telemetry sharing (live) | RaceLab/iOverlay team fuel sharing ([RaceLab](https://racelab.app/iracing), [iOverlay](https://ioverlay.app/)); Simulator Controller Team Server (assistant memory, telemetry, standings) ([wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Server)) | Team link: the teammate's every channel at its own rate + fuel snapshots, 1 frame/s through a Cloudflare relay, into ATLAS (data source `Team`) and the fuel engine; resend after drop-outs ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** (full-channel live relay into ATLAS; others share fuel or assistant state) |
| 18 | Shared team database across sessions | Garage 61 team pages, shared setups and ghosts, notes (Pro €5/mo) ([CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)); VRS teams (unlimited on Competitive) ([VRS](https://virtualracingschool.com/pricing/)) | Local session archive (laps, stints, teammate laps), session packs uploaded to a GitHub repo, review notes fetched back ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** on browsable team UI; **level** on retention |
| 19 | Remote pit-stop preparation by a teammate | Simulator Controller Team Center: any member prepares the next stop and sends it to the active driver's engineer (iRacing limited to cold pressures) ([wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Center)) | Auto-fuel armed only by a click at the sim PC, never from the mirror or teammate (safety choice) ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** by design |
| 20 | Weather and tyre-switch calls | Simulator Controller plans tyre stops before forecast weather changes ([wiki](https://github-wiki-see.page/m/SeriousOldMan/Simulator-Controller/wiki/Strategy-Workbench)) | Wetness/rain/trend crossover logic tied to the stop, **watches same-class cars that switch first and their pace** ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** (rival-switch evidence not found elsewhere) |
| 21 | Incidents | Crew Chief reports incidents by driver/location; RaceLab Race Events; iRacing incident tracker widget (S3 2026, summary-only) | Incident calls with place and the session's `IncidentLimit` (projection) ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md); [PW brief]) | **Level/ahead** (penalty projection not found elsewhere; not exhaustively checked) |
| 22 | Setups: pro setups and comparison | Pro setups: Delta, Track Titan, Trophi Grid & Go (IMSA), VRS datapacks; Garage 61 community setups plus setup-shop pack sync; Kutu setup-compare tool | Setup log per run with changes vs the last run, Setup tab with "was" values and suggestions, AI setup review, Coach Dave quick-adjustment guide for GTP ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** on pro setups (by choice: buy); **ahead** on measured "what the last change did" |
| 23 | Overlays incl. VR | RaceLab 33 overlays + native VR (€49.90/yr); iOverlay; irDashies (OpenKneeboard); SimHub; Track Titan/Trophi live overlays | None (left to RaceLab) ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Behind** (deliberate) |
| 24 | Mobile / second screen | Garage 61 web app on phone/tablet; iRacePlan mobile-friendly; Kutu browser tools; SIMRacingApps web HUD ([CDA](https://coachdaveacademy.com/tutorials/10-must-have-free-apps-for-iracing/)) | Mirror in any browser on the LAN; racestrat live page | **Level** on LAN; **behind** on the off-site phone experience |
| 25 | Rig / PC health per lap | Not found in any tool reviewed; iRacing exposes FrameRate/ChanLatency channels that Pi Toolbox/ATLAS can plot | `lap_health` per lap (fps dips and where, CPU/GPU, page faults, net quality/latency, pedal max %, FFB clipping %), HWiNFO in ATLAS, USB drop-outs, pre-race check card ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** (likely unique, see §3) |
| 26 | Human coaching | VRS group/1:1 add-ons; Track Titan 1:1 from $40; Trophi Professional monthly 1:1 | None (AI only) | **Behind** (buy if wanted) |
| 27 | Pit lane craft | Crew Chief pit-box countdown | Per-stop record: limiter timing, lane speed, line-to-box, in/out lap vs median ([PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)) | **Ahead** on post-stop analysis |

### Inferences
- Pit Wall is strongest on things that need understanding of *this car in this race*: strategy, traffic and team state. It is weakest on things that need *other people's content*: fast laps, setups, video and coaching hours. The second group is mostly bought or imported, not built.
- Many of Pit Wall's "level" areas (spotter, auto-fuel, overlays) are free elsewhere, so there is little value in investing further there.

### Gaps
- No independent benchmark compares spotter latency, call quality or LLM answers between Pit Wall, Crew Chief and Simulator Controller.
- RaceWatch's endurance claims come from the vendor; the WEC/IMSA team lists were not confirmed on the fetched page.

---

## 3. Which Pit Wall features appear unique (checked)

### Takeaway
Do **not** claim uniqueness for:
- A spoken engineer with strategy (Crew Chief, Simulator Controller).
- An LLM engineer with voice questions (Simulator Controller supports Claude among others).
- Live pro-grade telemetry (Pi Toolbox Plus).
- Corner-by-corner voice coaching (Mansell, Aiden).
- Team state sharing (Simulator Controller Team Server, RaceLab/iOverlay fuel sharing).

Plausibly unique among the tools checked:
- Live streaming into **ATLAS** with markers and events.
- **Per-lap rig/PC health** (fps, network, USB, HWiNFO) tied to the lap record.
- An **automated overnight review of uploaded session packs, with spoken audio, a feedback page, and homework fed back into live calls**.
- A **Monte Carlo race simulation with multiclass traffic** driving the live engineer and the auto-fuel.
- **Watching rivals' tyre switches** to time slicks.
- A **full-channel live teammate relay**.

### Cited Findings
- Simulator Controller already pairs spoken AI engineer, strategist and spotter with an LLM coach (Claude 3 Opus listed) and a team server, so "spoken engineer integrated with strategy" and "LLM engineer with voice" are **not unique** — [repo](https://github.com/SeriousOldMan/Simulator-Controller), [Aiden wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/AI-Driving-Coach)
- Its Strategy Workbench documents stochastic tyre-degradation modelling and optimizer variations, but no Monte Carlo races and no traffic model — [Strategy Workbench wiki](https://github-wiki-see.page/m/SeriousOldMan/Simulator-Controller/wiki/Strategy-Workbench)
- Pit Wall's race simulation is a 2,000-race Monte Carlo with lap-time, fuel and pit scatter and multiclass traffic; auto-fuel arms only by a click at the sim PC — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Pi Toolbox Plus offers "real-time telemetry" for iRacing at £5/month, so live pro-grade telemetry is not unique — [iRacing](https://www.iracing.com/?p=285893)
- The iRacing ATLAS route documented by iRacing is a post-session `.ibt` importer DLL — [iRacing ATLAS quickstart](https://ir-core-sites.iracing.com/members/atlas/atlas_quickstart.pdf) (summary-only). No live iRacing → ATLAS streaming product was found.
- Mansell already times speech to arrive before a corner and skips when there isn't time, so "calls held for the straights" is **not unique** in principle — [Trophi Mansell](https://www.trophi.ai/sim-racing-features/mansell)
- Crew Chief already excluded full-course-yellow laps from fuel estimates, and Pit Wall notes RaceLab did the same, so this is a **catch-up**, not a lead — [Crew Chief changelog](https://tonywhitley.github.io/Help/About_ChangeLog.html); [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Delta Auto Insights and Trophi's AI insight reviews already deliver per-corner post-session coaching. What none of the pages describe is an **unattended overnight review with spoken audio** that also covers strategy and the rig — [Delta Auto Insights](https://coachdaveacademy.com/delta/auto-insights/), [Trophi pricing](https://trophi.ai/pricing)
- RaceLab and iOverlay share a teammate's **fuel**; Simulator Controller shares assistant state and telemetry at stops. None describe relaying the teammate's full channel set live into a pro analysis tool — [RaceLab](https://racelab.app/iracing), [iOverlay](https://ioverlay.app/), [Team Server wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Server)
- No tool reviewed records rig health per lap. SimHub, RaceLab and the coaching platforms list no such feature on the pages fetched.

### Inferences
- The safe phrase for the report is "not found in any of the N tools checked", not "unique". The search was by product page, not by testing every app.
- Where Pit Wall leads is in integration: one model of the car, race and team feeding voice, strategy, ATLAS and a nightly review. Taken one by one, most of its parts have an equivalent somewhere.

### Gaps
- Crew Chief's current pages could not be read. It may have features (pit-window or penalty logic) that would weaken a uniqueness claim.
- Simulator Controller's Team Server page was read only to 100,000 of 103,914 characters, and Team Center to 100,000 of 133,734. Its "Race Reports" and Cato's live behaviour pages were not read.
- No exhaustive check for per-lap rig-health tools: forums and SimHub plugins could hold one.

---

## 4. Pricing and integration: can Pit Wall import Garage 61, VRS or iRacePlan data? Public APIs?

### Takeaway
- **Garage 61** has an OAuth2 API used by third parties, but it reaches **only your own and your teammates' laps**. Faster drivers' laps would come only through the analyser's **CSV export** by hand, and whether that works on other drivers' laps was not confirmed.
- **iRacePlan** plans are readable with an **iRacePlan API key**, which irDashies already does, so Pit Wall could follow the same pattern.
- **VRS** and **Trophi** packs contain setups, replays and telemetry, but no API or export format is published.
- **Pi Toolbox and MoTeC** read `.ibt`, Pit Wall's native input. A fast `.ibt` from any source fits Pit Wall's existing `tools/ibt_corners.py`.

### Cited Findings
- Garage 61's API: REC states "you can only access laps driven by you or your teammates due to Garage61 API limitations", through OAuth2 with the "Read your driving data and that of your teammates" permission; Garage 61 data is "less detail" than `.ibt` — [REC manual](https://race-engineering-center.github.io/rec-user-manual/analyzer/cloud_db)
- Garage 61 API data seen by a third party:
  - Laps and sector times.
  - Telemetry channels: speed, throttle, brake, steering angle, RPM, gear, GPS lat/lon, lap distance and percentage, "typically 60 Hz".
  - OAuth2 tokens that last 2 hours.

  Source: [b4mad docs](https://docs.b4mad.racing/docs/data-sources/garage61)
- Garage 61 has CSV export in its analyser (CDA, competitor source) — [CDA comparison](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
- VirtualCoach documents "How to Import a G61 Lap" for coaches and teams — [VC docs](https://vc-docs.pages.dev/more/coachesandteams) (summary-only)
- iRacePlan → irDashies: "Load your iRacing endurance plan through Tools > Race Plan using an iRacePlan API key". The plan auto-refreshes and stays available offline — [irDashies](https://github.com/tariknz/irdashies), [v3.0.0](https://newreleases.io/project/github/tariknz/irdashies/release/v3.0.0)
- iRacePlan plans update automatically in-race only with Garage 61 Pro — [iRacePlan](https://iraceplan.com/)
- VRS datapacks hold setups, replays, ghost laps and telemetry; no export or API is listed on the pricing page — [VRS pricing](https://virtualracingschool.com/pricing/)
- Trophi "Premium + Setups" includes Grid & Go data packs (iRacing setups, telemetry, reference laps), covering IMSA — [Trophi pricing](https://trophi.ai/pricing)
- Pit Wall's `tools/ibt_corners.py` replays a `.ibt` at 20 Hz into the driver coach and compares the quickest lap's corners `--against` a best_corners.json. Pit Wall's own notes list "Open: other drivers' fast laps (Garage 61's CSV export into tools/ibt_corners.py)" — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Pi Toolbox Lite (free) reads `.ibt` natively; the iRacing Telemetry Converter is needed for ONE TIMING — [iRacing](https://www.iracing.com/?p=285893), [iRacing ONE TIMING post](https://www.iracing.com/pi-toolbox-meets-one-timing-what-you-get-in-iracing-and-how-to-save-20-this-black-friday/)
- Track Titan's desktop app can forward game telemetry to other IPs and ports (UDP sims; not relevant to iRacing shared memory) — [TT CW24 2025](https://www.tracktitan.io/post/cw-24-2025-track-titan-update)

**Price summary (Dec 2026 unless marked)**

| Tool | Price |
|---|---|
| Garage 61 | Free (1 year of data); Pro €5/mo billed yearly (CDA) |
| Coach Dave Delta | £12.49/mo, £29.99/quarter, £109/yr |
| VRS | Free; €4.99/mo; €9.99/mo |
| Track Titan | Free plan; paid tiers unpriced; 1:1 coaching from $40 |
| Trophi | 7-day trial; $99.99/yr holiday offer; others unpriced |
| RaceLab | Free; Pro €49.90/yr |
| iOverlay | Free; Pro €4.95/mo or €29.95/yr |
| irDashies, Crew Chief | Free (MIT) |
| Simulator Controller | Free non-commercial; managed team server pay-per-use |
| iRacePlan | Free (auto-update needs G61 Pro) |
| Pi Toolbox | Lite free; Plus £5/mo; ONE TIMING +£5/mo; Pro £40; Ultra £60 |
| MoTeC i2 Standard | Free (CDA) |
| SDK Gaming Live Timing | From £8.33/mo |

### Inferences
- The cheapest path to faster-driver references is probably Garage 61 Pro plus a manual CSV export of a top GTP Valkyrie lap, adapted into `ibt_corners.py` (CSV in place of `.ibt`). The other path is a purchased pack's telemetry (Trophi Grid & Go IMSA, VRS) if it ships as `.ibt`. Both are unconfirmed.
- The Garage 61 API is still useful for **team** data: both drivers' laps, pulled automatically into Pit Wall's archive or the morning review.
- Pit Wall could load an iRacePlan plan with the user's API key, as irDashies does, if the team plans in iRacePlan. The API is not publicly documented (seen only through irDashies).

### Gaps
- Garage 61 API docs (docs.garage61.net) were unreachable from this session, so endpoints, rate limits, CSV column format, and whether CSV export works on other drivers' laps are unconfirmed. Also unconfirmed: whether setup-shop "data packs" sync includes telemetry.
- VRS and Trophi pack telemetry formats (`.ibt` or proprietary) are not stated.
- The iRacePlan API is not publicly documented.

---

## 5. What a "full" pro endurance engineering stack covers, and where Pit Wall sits

### Takeaway
A pro stack splits into:
- **Data and live telemetry:** ATLAS, Pi Toolbox, MoTeC.
- **Strategy and timing:** Catapult RaceWatch.
- **Comms and video:** radio, onboard and broadcast video.
- **Multi-site collaboration:** pit wall, garage, factory.

Pit Wall covers data and telemetry (through ATLAS itself), strategy and timing (at sim scale), radio (synthetic voices plus a call log) and a thin remote layer (relay, mirror, live page). What it lacks against a pro stack is video integration, multi-engineer dashboards, and human-to-human comms tooling.

### Cited Findings
- ATLAS:
  - Live telemetry from ECUs, sensors, **simulators** and wind tunnels at low latency.
  - Secure sharing across organisations under RDA licensing, and remote access to telemetry for offsite analysis.
  - MATLAB/Simulink integration.

  Source: [ATLAS use cases](https://docs.atlas.motionapplied.com/introduction/use-cases/)
- ATLAS is "used from Formula 1 through to endurance racing"; Motion Applied systems (VCU-500, ATLAS, TPMS) are in the H24EVO programme at Le Mans 2026 — [Motion Applied ATLAS](https://www.motionapplied.com/brands/ATLAS), [Le Mans 2026 news](https://mclarenapplied.com/news/24-hours-of-le-mans-2026) (summary-only)
- Catapult RaceWatch:
  - Combines timing feeds with GPS, telemetry and race control messages; ML live modelling; pit-stop planning and analysis.
  - Rival lap times, tyre performance and onboard video; team radio and live video integration; weather.
  - "Traffic views and predicted gaps"; dashboards shared across pit wall, garage and factory.

  Source: [Catapult RaceWatch](https://www.catapult.com/solutions/racewatch). For endurance, it tracks own-driver stint lengths and competitors' pit strategies — [Catapult search summary](https://www.catapult.com/sports/motorsports) (summary-only). FIA partnership of 15 years — [FIA](https://www.fia.com/news/15-years-fia-and-catapult-how-racewatch-powering-future-motor-sport) (summary-only)
- Pi Toolbox tiers go up to Ultra (£60/mo, advanced maths, auto-export of metrics). Plus adds real-time telemetry and XLS reporting; Pro adds .txt and .MAT export — [iRacing](https://www.iracing.com/?p=285893)
- Pit Wall's ATLAS side:
  - All live channels; PW functions (balance, G, overlap, wheelspin, corner).
  - Workbook pages (braking, balance, platform, engine and fuel, PC health, dampers).
  - Circuit segment file; markers and events per spoken call; teammate session on data source `Team`; circuit, car and driver metadata.

  Source: [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)

### Inferences
Capability map (pro stack → Pit Wall):

| Pro capability | Pit Wall status |
|---|---|
| Live telemetry | Yes (ATLAS) |
| Post-session analysis | Yes (ATLAS + PW pages) |
| Maths and derived channels | Yes (PW FDL functions) |
| Live timing of the whole field | Partial (iRacing standings in PW; no dedicated timing screen like ONE TIMING) |
| Strategy simulation | Yes (Monte Carlo) |
| Competitor strategy tracking | Yes (pit cycles, net gaps) |
| Weather | Yes (wetness/rain; no forecast feed) |
| Radio | Synthetic calls + log |
| Video | None |
| Multi-engineer collaboration | Mirror (view-only) + relay |
| Driver coaching | Yes |
| Tyre models | Measured deg and warm-up |

The biggest structural gap against pros is that a real team has *several humans* working off shared displays. In Pit Wall the second human, the teammate, gets a mirror or relay but cannot act, such as preparing the stop. Simulator Controller's Team Center does allow that.

### Gaps
- No source compared RaceWatch's simulation method with a Monte Carlo approach.
- No public description of IMSA teams' in-house strategy tools was found.

---

## 6. Gaps worth closing, ranked for a two-driver Aston Martin Valkyrie GTP team in iRacing's IMSA endurance series

### Takeaway
Ranked by value to two drivers sharing one GTP car over multi-hour races:

| Rank | Gap | Approach |
|---|---|---|
| 1 | Faster-driver reference laps in the coach | Garage 61 CSV or `.ibt` into `ibt_corners` |
| 2 | Off-sim, phone-friendly live view for the resting driver | Adopt Garage 61 live timing or extend the racestrat page |
| 3 | Pro baseline setups for the Valkyrie | Buy, and log as the "was" baseline |
| 4 | Shared team lap database across sessions | Garage 61 team via API |
| 5 | Teammate-prepared pit stop, with the driver's click kept | — |
| 6 | Ghost / visual comparison | Garage 61 ghost sync, Pi Toolbox Plus |
| 7 | Pit Wall numbers on an overlay | e.g. via irDashies/RaceLab |
| 8 | Human coaching | Buy |
| 9 | Stint-planner UI with availability | Low for two drivers |

The overlay and pro-setup gaps stay "buy, not build", as already decided.

### Cited Findings
- Pit Wall's coaching references are the driver's own best lap, best-ever corners and the teammate. Other drivers' fast laps are listed as open — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Garage 61's lap database, ghosts and CSV export; API limited to own and teammates' laps — [CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/), [REC](https://race-engineering-center.github.io/rec-user-manual/analyzer/cloud_db)
- Trophi Grid & Go packs include IMSA setups, telemetry and reference laps — [Trophi](https://trophi.ai/pricing). VRS datapacks include setups, replays and ghost laps — [VRS](https://virtualracingschool.com/pricing/)
- Garage 61 live timing is free (since May 2026), with track map, gaps, stints and iRacePlan strategy, on a phone or tablet web app — [CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
- Pit Wall's off-sim view: the racestrat.uk live page every 20 s ("right now" only), the LAN mirror, and the team link to the teammate's own Pit Wall — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Pit Wall already uses Coach Dave's Valkyrie/GTP quick-setup guide for its setup notes; there is no published Valkyrie manual — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)
- Simulator Controller Team Center lets any member prepare the next stop for the active driver (in iRacing, only cold pressures) — [Team Center wiki](https://github.com/SeriousOldMan/Simulator-Controller/wiki/Team-Center)
- Pi Toolbox Plus official ghost laps (£5/mo); Garage 61 ghost sync — [iRacing](https://www.iracing.com/?p=285893), [CDA](https://coachdaveacademy.com/tutorials/coach-dave-delta-vs-garage-61-which-is-best-for-you/)
- irDashies shows an external plan (fuel target, box call, next driver) in-sim from an API, which shows the overlay pattern for external numbers — [irDashies](https://github.com/tariknz/irdashies)
- The fair share is enforced in Pit Wall's driver plan, and a declared driver short of it disqualifies the team — [PW notes](/home/user/iracing-live-data-viewer-om-2/CLAUDE.md)

### Inferences (ranking rationale)
1. **Faster-driver reference laps → driver coach. Value: highest. Effort: medium.** GTP pace gaps in multiclass endurance come mostly from driver technique per corner. Pit Wall's coach is detailed but self-referenced, so it can only make the driver as fast as their own best. `ibt_corners.py` already exists, so the gap is data acquisition (Garage 61 CSV or a pack `.ibt`) plus a CSV adapter. Use the same reference for both drivers, so the team converges on one line.
2. **Off-sim live view for the resting driver. Value: high in 6–24 h races. Effort: near zero if adopted.** Garage 61 live timing is free and phone-ready; the team could simply run it next to Pit Wall. Building a whole-field timing screen duplicates it. Pit Wall's unique off-sim value is the car's engineering state (fuel plan, box brief, fair share), which the racestrat page could carry.
3. **Pro baseline setups for the Valkyrie. Value: high for pace. Effort: buy.** Already a "buy" decision. The useful integration is logging the bought setup as run 0, so Pit Wall's "what the last change did" works from a known-good baseline.
4. **Shared team lap database. Value: medium-high.** Two drivers improve faster by comparing corners across weeks. Garage 61 Pro team features plus the OAuth API (teammates' laps allowed) would let Pit Wall pull both drivers' laps into the morning review automatically.
5. **Teammate-prepared pit stop. Value: medium.** In a two-driver team the off driver is spotting and could prepare fuel, tyres and the driver change. Keeping the final arm on the driver's click keeps Pit Wall's safety rule.
6. **Ghost / visual comparison. Value: medium-low.** Free or cheap elsewhere (Garage 61, Pi Toolbox Plus); ATLAS already gives trace compare.
7. **Overlay of Pit Wall's numbers. Value: low-medium.** Fuel target, target-lap delta and box call in the driver's eyeline could help in VR. Feed an existing overlay rather than build one.
8. **Human coaching. Value: situational.** Buy (VRS, Track Titan, Trophi Professional).
9. **Stint-planner availability UI. Value: low for two drivers.** Pit Wall's fair-share engine covers the hard rule.

### Gaps
- The value ranking is judgement, not measured. No source quantifies lap time gained from reference-lap coaching for GTP cars.
- Not confirmed whether Garage 61 holds many Valkyrie GTP laps from top drivers for the series' tracks, or whether CSV export is allowed on them.
- Not confirmed whether Trophi Grid & Go or VRS packs cover the Valkyrie specifically (Trophi says "IMSA" generally).
