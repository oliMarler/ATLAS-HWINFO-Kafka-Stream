# Race, strategy, competitor and driver-performance analysis from iRacing data

Scope: what can be learned about the race, strategy, opposition and drivers from iRacing's all-car live data (CarIdx arrays) and the web Data API (results, lap data, lap charts, series/season stats), how real endurance teams and sim tools do each, and what it is worth. Context: two-driver team, iRacing IMSA Endurance Series, GTP (Aston Martin Valkyrie), 2 h 40 + races. Research date 17 Dec 2026. 22 search/fetch calls; several primary sources (iRacing's own rulebook, the Data API's own docs page, Racer's FCY article) could not be read in full. Gaps are listed honestly below.

**Important context correction found during research (verify in-sim):** a third-party calendar mirror of iRacing's series data lists the **IMSA Endurance Series (2027 Season 1, starting 19 Dec 2026)** with **"Local enforced cautions"** for every race, **"Min 1 driver"** (max 16), **"Drive Fair Share – Declare drivers"**, **"Rain possible"**, rolling start, grid by class, strict qualifying scrutiny, and a three-class field (GTP incl. Aston Martin Valkyrie AMR-LMH; Dallara P217 LMP2; GT3) — [iRacing Calendar mirror](https://iracing-calendar.girgetto.it/series/imsa-endurance-series). If correct, (a) **full-course cautions do not happen in the official series** (only local yellows), so caution-probability models matter only for special events/leagues that enable them, and (b) a driver change is **not mandated by a minimum-driver rule**; the binding constraint is the fair-share rule. Coach Dave Academy's guide (updated 4 Dec 2026) likewise says the iRacing Sebring 12 Hours special event has **no full-course yellows** — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/).

---

## 1. Pace analysis of rivals (race vs quali pace, degradation, fuel-corrected pace, consistency, pit times, inferred stint/fuel, undercut/overcut, traffic loss)

### Takeaway
Nearly every rival-pace analysis real strategists run can be rebuilt from iRacing's all-car data, because the CarIdx arrays give every car's lap distance, last/best lap, position, pit-road state and track surface at 60 Hz — but nothing about other cars' fuel, tyres-worn state, throttle or brake, so fuel load, tyre age and "push vs save" must be **inferred** from stint length, pit stall time and lap-time trend. The high-value additions to what the app already does are (1) fuel- and tyre-age-corrected rival pace per stint, (2) per-rival pit-stop service inference (fuel-only vs tyres vs driver change), and (3) a quantified undercut/overcut calculator using measured out-lap/in-lap deltas.

### Cited Findings
**What the live data exposes for every car**
- All-car live/replay variables include `CarIdxLapDistPct`, `CarIdxLap`, `CarIdxLapCompleted`, `CarIdxPosition`, `CarIdxClassPosition`, `CarIdxOnPitRoad`, `CarIdxTrackSurface`, `CarIdxTrackSurfaceMaterial`, `CarIdxLastLapTime`, `CarIdxBestLapTime`, `CarIdxBestLapNum`, `CarIdxEstTime`, `CarIdxF2Time`, `CarIdxRPM`, `CarIdxGear`, `CarIdxSteer`, `CarIdxSessionFlags`, `CarIdxFastRepairsUsed`, `CarIdxTireCompound`, `CarIdxClass`, `CarIdxPaceFlags/PaceLine/PaceRow`, `CarIdxP2P_*` — [simsteward SimHub plugin docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)
- Limits: other cars' throttle/brake/clutch were "deliberately removed from the SDK"; `CarIdxPosition` "is only updated at the start/finish line" (mid-lap order must be inferred from `CarIdxLapDistPct`); other cars' speed is not emitted and must be derived from lap-distance and track length; per-incident points and timestamps for other cars are not exposed anywhere — [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)

**Fuel correction (how it's done in real racing analysis)**
- A commonly used rough constant in F1 analysis is **~0.035 s of lap-time gain per lap of fuel burned**, used to compare tyre performance "as if the car carried the same fuel load throughout" — [Saja Pitstop (Substack)](https://sajapitstop.substack.com/p/why-i-love-f1-race-strategy-when)
- A worked example uses a sensitivity of **0.032 s/kg** and a corrected-lap formula; teams use it to judge whether an early stop pays off — [The Motorsport Metrics](https://themotorsportmetrics.com/fuel-load-and-lap-time/)
- Caution: an open-source F1 strategy project shipped a fuel-correction **sign error** (later fixed) — check the direction of the correction — [GitHub issue](https://github.com/mesonicDEVAJ18/F1StrategyPredictor/issues/19)
- Corrected pace is not the whole story: in one fuel-corrected comparison, the driver with the stronger corrected final-stint pace did not win — [Saja Pitstop](https://sajapitstop.substack.com/p/why-i-love-f1-race-strategy-when)

**Lap-time model used by academic race simulators (older: 2020 paper, F1 2014–2019 data)**
- Heilmeier et al. model lap time as the sum of base lap time + tyre degradation (age, compound) + fuel-mass effect + car/driver ability + start effect + pit in/out-lap losses; overtakes occur when the pursuer's race time is "sufficiently smaller" than the car ahead — [Heilmeier et al., Applied Sciences 2020](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Driver lap-time noise modelled as zero-mean Gaussian with driver-specific σ, e.g. Hamilton **0.459 s**, Verstappen **0.473 s**, Kubica **0.841 s** — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Pit-stop duration per team modelled as a **log-logistic (Fisk) distribution**, e.g. Mercedes F(1.563, −0.046, 0.480) — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)

**Undercut / overcut in endurance racing (2026)**
- Genesis Magma Racing's 2026 WEC guide describes the **overcut**: the strategist holds the car out **two to three laps** to watch a rival pit, then exploits the rival's cold tyres on its out-lap — [Genesis Magma Racing 2026 WEC guide, part 3](https://newsroom.genesis.com/genesis-magma-racings-2026-wec-season-guide-part-3-pit-stops/)

**Pit stops in iRacing IMSA series (2026)**
- iRacing IMSA-licensed series now follow real IMSA-style stop rules: a **mandatory minimum box time** applies "regardless of how much service you request" and the "clock runs until the minimum clears"; a fuel-only stop gets no meaningfully shorter minimum; **simultaneous tyre and fuel service** is now permitted; partial tyre changes are a legitimate option. GTP cars got no fuel-burn BoP change in 2026 S3 (GT4s got +2.5–3.0%) — [iRacerHUB, IMSA Endurance fuel and tyre rules, 2026 S3](https://iracerhub.com/iracing-imsa-endurance-fuel-tire-rules-season-3/) (secondary source; refers to iRacing's 2026 S3 release notes)
- Coach Dave's Sebring 12 h guide (updated Dec 2026; it predates or ignores the min-box-time change) puts iRacing stops at ~30–45 s, says fuel-only is "significantly faster" than fuel+tyres, recommends swapping drivers during tyre changes, and warns a cluttered pit entry can cost **5–10 s** — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/). *Conflict:* iRacerHUB says the 2026 rules make fuel-only stops no shorter than full service; trust the newer rule source and verify in-sim.

**Sim-tool precedent for per-rival pit inference**
- irDashies' "Gantry" Pit Stops tab (merged 14 Nov 2026) tracks each car's pit-road entry/exit, time in stall, drivers either side of the stop, class position, tyre compound and fast repairs; a team view shows stop count, pit-lane total, **average stopped time, average stint**, last and next stop vs your car; it **estimates what service each stop included from stall time using editable per-car profiles**; history persists across the last five sessions. Author noted it had "not tested yet" in iRacing at merge — [irDashies PR #914](https://github.com/tariknz/irdashies/pull/914)

### Inferences
Catalogue of rival-pace analyses (data source → method → worth for this team):

| Analysis | Data | Method | Value |
|---|---|---|---|
| Race pace vs quali pace per rival | Data API `results.get` (quali + race best/avg) for past races; live `CarIdxBestLapTime` vs rolling median of `CarIdxLastLapTime` | Ratio of median green-flag race lap to quali best; flags "quali specialists" vs "racers" | Medium — informs who to fight on lap 1 vs who will come back later |
| Stint degradation per rival | Live last-lap times segmented by `CarIdxOnPitRoad` transitions (stint = laps between stops) | Linear/robust regression of lap time vs laps-in-stint after fuel correction, excluding traffic/off-track laps (`CarIdxTrackSurface`) | High in GTP: tells you whether a rival double-stints tyres and when they fall off |
| Fuel-corrected pace | Own car's fuel-burn per lap (known) × assumed same-class burn; stint length infers start fuel | Add `k × fuel_remaining_est` (k from your own car's measured fuel sensitivity, not F1's 0.03 s/kg) | High — compares rivals early vs late in stints fairly |
| Consistency per rival | Live laps | σ or MAD of clean green laps per stint; % laps within 0.5 s of stint median | Medium — identifies who is likely to make mistakes/lose time in traffic |
| Pit-stop time and inferred service | `CarIdxOnPitRoad` entry/exit and in-stall stationary time (lap-distance stops changing) | Pit-lane time minus drive-through baseline; stationary time vs your own measured fuel rate/tyre time → fuel-only vs tyres vs driver change; with minimum box time, stationary time above the minimum is the informative part | High — reveals rival tyre strategy and fuel loads, which feed the existing fuel engine and pit-cycle tracker |
| Inferred stint length / fuel load | Laps between stops; in-stall time | Max laps per stint × class fuel/lap → tank size used; short stints imply short-fill or a planned splash | High — predicts their next stop (already partly in app via pit-cycle tracking) |
| Undercut/overcut model | Measured out-lap and in-lap deltas (own and rivals), tyre warm-up loss, pit-lane loss, traffic projection | Gain = (rival's old-tyre lap − your new-tyre lap) × laps of offset − out-lap warm-up penalty; Genesis Magma's 2–3 lap overcut window is the endurance norm | High for position fights within GTP |
| Traffic loss per rival | `CarIdxLapDistPct` gaps to slower-class cars (`CarIdxClass`) during the lap | Compare lap time on laps with N multi-class encounters vs clean laps; per-sector loss via lap-distance crossings | Medium–High — explains phantom "pace" swings; feeds the pit-window-with-traffic call |

- Because iRacing enforces a minimum box time, the classic WEC trick of short-fuelling to gain track position is weaker; the **stationary time above the minimum** is what reveals tyre service. This needs one measured "minimum-only" stop per track to calibrate.
- The app's existing corner-by-corner timing from lap-distance crossings can be reused directly for per-sector traffic-loss attribution.

### Gaps
- No primary iRacing source for the exact 2026/2027 IMSA minimum box time value, refuel rate or GTP tank size; iRacerHUB gives no numbers.
- No source quantifying fuel-mass lap-time sensitivity for iRacing GTP cars; must be measured by the team (e.g. low vs high fuel runs).
- No interview with a WEC/IMSA strategist on how they read rival stints was found (search returned F1 analysis and blog material only).
- StintForge: no information found at all.

---

## 2. Caution / safety car: probability models, strategy adaptation, iRacing caution rules (2026)

### Takeaway
In the **official iRacing IMSA Endurance Series there appear to be no full-course cautions** ("Local enforced cautions"), and the iRacing Sebring 12 h special has none either — so a caution-probability model is only relevant for events/leagues that enable them. Where cautions do apply, the established method (Heilmeier/TUM) is an empirical distribution of number-of-cautions per race, start-phase and duration, fitted from historical flag logs; real IMSA FCY frequency is high and variable in 2026 (9 at Road America 6 h, 16 at Petit Le Mans).

### Cited Findings
**iRacing rules**
- IMSA Endurance Series (2027 S1, from 19 Dec 2026) lists "**Local enforced cautions**" for every race; full-course cautions are not mentioned — [iRacing Calendar mirror](https://iracing-calendar.girgetto.it/series/imsa-endurance-series) (third-party mirror)
- iRacing Sebring 12 Hours (2026): "Unlike the real IMSA Sebring 12 Hours, there are **no full-course yellow flag periods**", so lost time must be recovered on track — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/)
- Sebring 12 h incident rule: drive-through after **50 incidents**, then another every **20** more, shared across the team for the whole race — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/)
- iRacing Sporting Code (v.2026.09.09) defines a full-course caution as racing neutralised by race control with yellow at start/finish and all corner stations, with pacing rules and an optional Lucky Dog — [iRacing Sporting Code PDF](https://ir-core-sites.iracing.com/members/pdfs/iRacing_Sporting_Code.pdf) (via search summary; full PDF not read)
- iRacerHUB: under IMSA-style rules "a caution is still a potential pit window", but the minimum stop time limits how much it saves — [iRacerHUB](https://iracerhub.com/iracing-imsa-endurance-fuel-tire-rules-season-3/)
- Live data exposes pace-car order state for every car: `CarIdxPaceFlags`, `CarIdxPaceLine`, `CarIdxPaceRow`, and `CarIdxSessionFlags` — [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)

**Real IMSA (2026) caution frequency**
- Road America 2026 six-hour: **nine full-course yellows**, acknowledged by IMSA as a problem; Petit Le Mans 2026: **sixteen FCYs**, a record; Racer attributes frequency to mixed-class traffic and IMSA having relaxed driving-standards enforcement at the start of 2026 — [Racer, "IMSA has a yellow flag problem", 8 Oct 2026](https://racer.com/2026/10/08/imsa-has-a-yellow-flag-problem-and-everyone-has-different-ideas-about-fixing-it) (figures from search snippets; page returned HTTP 429 so not read in full); see also [Racer, 21 Aug 2026](https://racer.com/2026/08/21/imsa-set-to-hold-drivers-more-accountable-following-recent-dust-ups)
- IMSA publishes per-race **"Flags Analysis with RC Messages"** PDFs (e.g. Petit Le Mans 2026, Long Beach 2026, VIR 2026, Detroit 2026) — a machine-readable-ish source to fit a real-world FCY model — [IMSA/Al Kamel results: Petit Le Mans 2026 flags](https://imsa.results.alkamelcloud.com/Results/26_2026/21_Road%20Atlanta/01_IMSA%20WeatherTech%20SportsCar%20Championship/202610031210_Race/09_Hour%209/25_FlagsAnalysisWithRCMessages_Race.PDF); older: [Rolex 24 2022 flags](https://imsa.results.alkamelcloud.com/Results/22_2022/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202201291340_Race/24_Hour%2024/25_FlagsAnalysis_Race.PDF) (roughly two dozen FCYs over 24 h, per search summary)
- 2026 IMSA Sporting Regulations (redline, Nov 2025) treat double-waved yellows as FCY/Safety Car — [IMSA 2026 Sporting Regulations](https://www.imsa.com/wp-content/uploads/sites/32/2025/11/11/2026-IMSA-SPORTING-REGULATIONS-and-SSR-IWSC-Redline-111125.pdf) (not read in full)

**How caution probability is modelled (older: F1 2014–2019, paper 2020)**
- Number of SCs per race: 0 → 0.455, 1 → 0.413, 2 → 0.099, ≥3 → 0.033 — [Heilmeier et al. 2020](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Start timing: race split into six phases; **lap 1 alone carries 0.364** of SC-start probability, the rest 0.136, 0.136, 0.08, 0.193, 0.091, spread evenly over each phase's laps — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- SC duration 2–8 laps (3 laps 0.25, 4 laps 0.227); VSC 1–4 laps; P(VSC | failure) = 0.227 — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Under caution: VSC lap ≈ 1.4 × base, SC lap ≈ 1.6 × fastest lap; tyre and fuel effects reduced to 50% (VSC) / 25% (SC); pit-lane loss at Catalunya 19.04 s green vs 10.03 s VSC vs 7.88 s SC — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Accident and failure probabilities per driver/team estimated with a **Beta prior + Bernoulli likelihood** (posterior Beta(α+z, β+N−z)), only for drivers/teams with ≥30 races — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Validation: simulated SC-count fractions matched reality closely (0 SC 0.462 vs 0.455; 1 SC 0.416 vs 0.413) — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)

### Inferences
- For the official series, the app's caution features should be **local-yellow aware** rather than FCY-driven: e.g. detect a stopped/off-track car from `CarIdxTrackSurface` / near-zero lap-distance change and warn of a local yellow zone and its time cost. The app's existing "leave caution laps out of fuel average" logic remains useful for special events/leagues.
- For leagues or special events with FCYs, a Heilmeier-style model is buildable from iRacing data: per-lap `FlagsRaw`/`LapEvents` from `results.lap_data` or `lap_chart_data` of past subsessions can give caution count, phase and duration for that series/track. Sample sizes will be small for a single series/track; pooling across tracks with a Beta-Bernoulli prior (as Heilmeier does) is the natural fix.
- Strategic value of pitting under caution in iRacing is partly blunted by the minimum box time; the gain is the pit-lane loss difference (green vs caution speed), as the Heilmeier numbers show (≈19 s → ≈8 s in F1).
- Real IMSA's 2026 FCY counts (9–16 per long race) are far higher than F1's 0–1, so a real-IMSA-based prior would massively overstate caution likelihood for iRacing; do not borrow real-world priors.

### Gaps
- iRacing's own 2026/2027 IMSA Endurance Series rules document was not found/read; the "local cautions only" status rests on a third-party mirror and a Coach Dave guide. Verify in the series info panel.
- iRacing's exact full-course caution procedure (pits closed?, wave-around, lucky dog, quick-yellow) for road-course multi-class series was not confirmed beyond the Sporting Code's generic definition.
- No published per-season FCY statistics for IMSA or iRacing series were found; would require counting flag PDFs or Data API lap flags.

---

## 3. What the iRacing Data API provides historically; pre-race prep use; access/auth/terms (2026)

### Takeaway
The Data API gives post-race (never live) per-lap data for every driver/team in a subsession — lap times, per-lap incident flag, flags and lap events, lap-chart positions and intervals — plus season results, standings and series stats; this is enough to build a pre-race "field model" (expected pace distribution per car/driver, likely stint lengths and stop counts, finish position vs strength of field). Since **9 Dec 2025 OAuth is mandatory** (per a community doc), with a rate-limited password-limited grant for headless tools that requires an active subscription and a registered client.

### Cited Findings
**Endpoints and parameters**
- `results.get` (subsession_id), `results.lap_data` (subsession_id, simsession_number, cust_id, **team_id — required for team events**), `results.lap_chart_data` (subsession_id, simsession_number), `results.event_log`, `results.search_series` (official series; **max 90-day window**, chunked results, grouped splits), `results.search_hosted` (hosted/league, 90-day window), `results.season_results` (season_id, event_type, race_week_num), `series.seasons`, `series.past_seasons`, `series.stats_series`, `stats.season_driver_standings` (season_id, car_class_id, division), `stats.season_team_standings`, `stats.member_recent_races`, `stats.member_summary`, `season.race_guide` — [iRacing Garage endpoint list](https://dangkv.github.io/iracing_garage/data-endpoints/)
- `simsession_number`: 0 = main event, −1 = the preceding session (e.g. qualifying) — [Web search summary of wrapper docs; Results API docs](https://iracing-api.dyczkowski.dev/api/results.html)
- `lap_chart_data` reportedly does **not** work for league sessions; `lap_data` does — [simracingtools ir-data-api-client](https://github.com/simracingtools/ir-data-api-client)

**What the lap data contains**
- Per-driver per-lap: lap number, lap time, lap start/end session times, an `Incident` boolean, `FlagsRaw`, `LapEvents`; lap chart adds **interval to leader and lap position** for all drivers in one call; event log "may hold incident events" but is "not fully publicly documented" — [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)
- The `Incident` flag marks a lap with an incident somewhere on it, not the moment; per-incident point values are not exposed; **data is only available after the race ends and results are posted — no live access** — [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)

**Authentication and terms**
- Legacy username/password auth removed **9 Dec 2025**; OAuth mandatory; a registered OAuth client is needed ("not zero-friction for end users") — [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md) (not confirmed against an iRacing announcement)
- iRacing's auth service: the **Password Limited grant** is for headless clients, to be used **once at client start-up**; "strict rate limiting and lockouts on failure"; violations make the client temporarily unauthorized; over-limit returns HTTP 400 `unauthorized_client` with `Retry-After`; totals reported in a `RateLimit-Limit` header; requires an **active iRacing subscription**; client IDs come from **client registration**; use the Refresh Token grant rather than re-running the password grant — [iRacing Auth Service /token docs](https://oauth.iracing.com/oauth2/book/token_endpoint.html); [unauthorized_client docs](https://oauth.iracing.com/oauth2/book/error_unauthorized_client.html)
- Community guidance: Authorization Code (browser) flow is the default; password-limited only for eligible headless clients; don't retry failed/rate-limited auth in a loop — [racedirector/iracing-data-api issue #427](https://github.com/racedirector/iracing-data-api/issues/427)
- Several maintained clients support OAuth (Python `iracingdataapi`, TypeScript `racedirector/iracing-data-api` with OpenAPI/Zod schemas, Go `irdata`) — [JDCodes/iracingdataapi](https://github.com/JDCodes/iracingdataapi); [racedirector/iracing-data-api](https://github.com/racedirector/iracing-data-api); [popmonkey/irdata](https://github.com/popmonkey/irdata)

**Strength of field / iRating**
- iRacing: SOF is the average iRating of the field; championship points depend on SOF and field size — [iRacing support: championship points](https://support.iracing.com/support/solutions/articles/31000173795-championship-points)
- iRating is Elo-inspired; points exchanged depend on iRating difference and field size; exact formula not public — [BoxThisLap: how iRating works](https://boxthislap.org/how-irating-works/); [iRacing iRating gain calculator (estimator)](https://west-games.com/iracing-irating-gain-calculator/)

### Inferences
Pre-race prep analyses the Data API enables:
- **Expected pace of the field by car:** for the same series/track/week (`results.search_series` → `lap_chart_data`/`lap_data`), compute each GTP car model's median clean race lap and spread, by SOF bucket — shows which GTP car is genuinely fastest in iRacing's BoP, not just in hotlap tables (Coach Dave notes its Sebring times exclude the custom BoP).
- **Likely strategies:** from lap-by-lap data, detect pit laps (lap time spikes plus `LapEvents` "pitted"-type entries, if present) → stint length distribution and number of stops per car class, and whether top teams short-fill or double-stint tyres.
- **Expected finishing position vs SOF:** regress finish-in-class on team iRating (average/max of declared drivers) relative to split SOF; gives a "par" finish to judge a result against.
- **Incident risk profile:** per-lap `Incident` flags by race phase/lap of stint give a field-wide "when do incidents happen" curve (start, first stops, dusk, end-of-stint).
- **Rival scouting:** `stats.member_recent_races` and past `lap_data` for the specific opponents in your split (known at grid time from session info) — their consistency, incident rate and typical stint lengths.
- Value: High for race-week prep; the cost is OAuth client registration and respecting rate limits (cache aggressively; one subsession = several calls).

### Gaps
- iRacing's own developer terms of use (e.g. limits on redistributing other members' data, commercial use) were not found.
- Published numeric rate limits were not found (only header mechanics).
- Exact field names/values of `LapEvents` and `FlagsRaw` (e.g. whether "pitted" is an explicit event) not confirmed from a primary schema.
- Whether pit stop durations are exposed directly in any endpoint — not found; must be inferred from lap times.

---

## 4. Driver performance science: consistency, fatigue over stints, mistakes by time-in-seat, traffic reaction; metrics and recommended stint lengths

### Takeaway
There is little rigorous published evidence on fatigue-driven lap-time decline in sim racing; the practical metrics teams use are lap-time standard deviation (or robust spread) per stint, mistake/incident rate per hour, and pace drift across the stint after fuel/tyre correction. Real-world physiology shows sim racing is far less physically demanding than real racing (much lower heart rate), so in sim endurance the decline is mainly attentional, and it must be measured per driver rather than assumed.

### Cited Findings
- Heilmeier's F1 model gives a reference for "irreducible" race lap-time noise after modelling fuel/tyres: σ ≈ **0.46–0.47 s** for top drivers, **0.84 s** for a weaker one (older: 2019 data) — [Heilmeier et al. 2020](https://www.mdpi.com/2076-3417/10/12/4229/html)
- A practitioner guide suggests lap-time standard deviation across a stint as the consistency metric, with **0.3–0.5 s over a ten-lap stint** for a consistently fast driver (its own experience, Forza context; not a study) — [PaceFinder: lap time consistency](https://pacefinder.app/how-to-go-faster/lap-time-consistency)
- A 2026 peer-reviewed sim racing study (Entropy, MDPI) tracked drivers across **five stints** at Charlotte Roval and Summit Point; one driver's behavioural distance to the expert narrowed across stints while his lap-time gap **widened from +0.983 s to +1.283 s** — behavioural convergence and lap time don't always move together; fatigue was not isolated — [Entropy 2026, "Explaining Driver Behavior in Sim Racing with Shannon Entropy and LLM Feedback"](https://doi.org/10.3390/e28090960)
- Higher-skilled sim racers allocate significantly less attention to the track relative to display features than lower-skilled ones (eye-tracking) — [PMC: "Less Is More"](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11130932/)
- A simulator-vs-track study found heart rate in the final 50 min of **159 ± 23 bpm in real racing vs 112 ± 19 bpm in simulated racing**, with higher core temperature and physiological strain on track — reported via search summary; the specific paper link could not be pinned down among [Frontiers in Sports and Active Living 2025](https://frontiersin.org/journals/sports-and-active-living/articles/10.3389/fspor.2025.1498686/full) and [PMC9445110](https://pmc.ncbi.nlm.nih.gov/articles/PMC9445110) — **attribution unverified**
- A 2026 single-driver wearable-ECG study cautions that on-track peak heart rate should not be read as a stress-specific marker — [Frontiers in Physiology 2026](https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2026.1813317/full)
- Real endurance teams (Andretti, per MSU) see heart rates up to ~180 bpm and manage carbohydrate intake per stint to prevent fatigue (practitioner account, 2024) — [MSU Today, June 2024](https://msutoday.msu.edu/news/2024/06/ask-the-expert-are-race-car-drivers-athletes-david-ferguson)
- Coach Dave's Sebring 12 h guide suggests per-driver stints of roughly **2–2.5 h for two-driver teams** and 1.5–2 h for three-driver teams — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/)

### Inferences
Driver metrics the app could compute from its own telemetry plus all-car data:
- **Consistency:** σ and median absolute deviation of clean green laps per stint (exclude in/out laps, traffic-affected laps flagged via multi-class proximity, off-tracks via `PlayerTrackSurface`/`CarIdxTrackSurface`).
- **Pace drift / fatigue curve:** residual lap time (after fuel correction and tyre-age fit) vs minutes-in-seat, per driver, pooled over races; a positive slope late in long stints is the fatigue signal. Separating fatigue from tyre wear requires the tyre-age term to be fitted on the *other* driver's stints or on the same tyres across a driver change.
- **Mistake rate:** off-tracks, incident-count increments, and big-loss laps (> median + 2 s) per hour, binned by time-in-seat (0–30, 30–60, 60–90, 90+ min). Combined with the app's incident penalty projection, it can recommend stint lengths per driver.
- **Traffic reaction:** time lost per multi-class encounter (by sector) per driver; who loses least when lapping GT3s or being lapped is not in.
- **Benchmark vs field:** the same σ/drift metrics on rivals (from live laps or Data API), so "consistent" is judged relative to the split.
- Because sim racing carries much lower physical strain than real racing, attention-based decline is the main risk; the empirical per-driver curve is worth more than any published rule of thumb.

### Gaps
- No controlled study measuring lap-time or mistake-rate decline versus time-in-seat in sim endurance racing was found.
- No published esports-team metrics frameworks (e.g. what Team Redline / Williams Esports track) were found.
- Real WEC/IMSA maximum drive-time rules and recommended stint lengths were not researched in this pass (out of budget).
- Coaching claims of fatigue "from 60–90 minutes" surfaced in search but were not traceable to a specific source.

---

## 5. Track evolution and conditions: rubbering in, track temperature, night vs day; separating track evolution from driver improvement

### Takeaway
No source in this pass quantified iRacing track evolution or track-temperature effects on pace/fuel; the defensible method is statistical — use the whole field's lap times (available live for every car and historically via the Data API) as the control for track evolution, so that a driver's improvement is measured relative to the field trend at the same time.

### Cited Findings
- Coach Dave notes tyres last longer in cooler conditions, so double-stints are more likely in the evening, and advises caution double-stinting in hot daytime conditions (Sebring 12 h, 2026) — [Coach Dave Academy](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/)
- iRacing IMSA Endurance races list "Rain possible" for every round (2027 S1) — [iRacing Calendar mirror](https://iracing-calendar.girgetto.it/series/imsa-endurance-series)
- Heilmeier's simulator includes a base lap time per race plus driver/car ability terms; under caution, tyre and fuel effects are scaled down (50%/25%) — illustrating the additive-components approach into which a track-evolution term can be added — [Heilmeier et al. 2020](https://www.mdpi.com/2076-3417/10/12/4229/html)

### Inferences
- **Method to separate track evolution from driver improvement:** fit lap time = car/driver effect + fuel term + tyre-age term + **session-time (or lap-of-race) effect shared by all cars** + noise. The shared session-time effect is track evolution + ambient change; each driver's improvement is their residual trend after that shared effect is removed. Live all-car laps (`CarIdxLastLapTime`) make the field-median trend available in real time.
- Night vs day and track temperature can be added as covariates using the session's weather/track-temp telemetry for your own car; with the Data API's past races at the same track at different sim times, a per-track temperature sensitivity can be estimated.
- Value: Medium — mainly for interpreting whether a stint was genuinely good and for the fuel engine (fuel/lap vs track temp), which the app already partly covers via weather calls.

### Gaps
- No source on iRacing's rubber/track-state model (how fast rubbering in occurs, marbles) or measured pace/fuel sensitivity to track temperature was found.
- No source on how real WEC/IMSA teams model track evolution.

---

## 6. Predictive tools: finishing-position prediction, live win/podium probability, Monte Carlo race simulation

### Takeaway
The standard approach is a lap-by-lap race simulator with probabilistic inputs (lap-time noise, pit-stop duration distributions, incident and caution probabilities) run thousands of times; about 1,000 runs gives ±0.08 position precision and 10,000 gives ±0.03. Monte Carlo reveals outcomes a deterministic plan misses (e.g. a strategy change making P3 more likely while P5 stays the mode). The app's existing race simulation and optimiser could be extended into this with modest effort, seeded with live rival pace.

### Cited Findings
- Heilmeier et al. evaluate strategy robustness with **10,000 simulations** (≈250–300 s on 4 cores; one 20-car race ≈90–110 ms) — [Heilmeier et al. 2020](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Convergence of mean finishing position (95% CI): **100 runs ±0.309; 1,000 ±0.082; 10,000 ±0.029; 100,000 ±0.011** — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Monte Carlo showed effects invisible to a deterministic run: moving Verstappen's stop from lap 14 to 19 made 5th only the second most likely result and improved P3 odds; Hamilton was almost as likely to finish P2 as P1 — [Heilmeier et al.](https://www.mdpi.com/2076-3417/10/12/4229/html)
- Related work: TUM dissertation "Simulation of Circuit Races for the Objective Evaluation of Race Strategy Decisions" (2022), the "Virtual Strategy Engineer" neural-network paper (2020), and the 2018 base race simulation; open-source code available — [TUM mediaTUM](https://mediatum.ub.tum.de/doc/1647512/1647512.pdf); [Virtual Strategy Engineer, Applied Sciences 2020](https://mdpi.com/2076-3417/10/21/7805); [f1racesim on GitHub](https://github.com/coderask/f1racesim) (older material, 2018–2022)
- Competitor-aware stochastic lap strategy optimisation for hybrid race cars — [arXiv 2203.00084](https://pdf.arxiv.org/pdf/2203.00084)
- Pairwise win probability in Elo/Bradley–Terry form is e^(R_i)/(e^(R_i)+e^(R_j)); iRacing's own expected-finish formula is not public, so any iRating-based prediction is an approximation — [Generalizing Elo (York)](https://www-users.york.ac.uk/~bp787/Generalizing_Elo_arxiv.pdf); [iRating calculator note](https://west-games.com/iracing-irating-gain-calculator/)
- Large-scenario simulation is also used in public F1 analytics (e.g. "14,000,605 scenarios") — [TracingInsights Substack](https://tracinginsights.substack.com/p/ive-looked-at-14000605-scenarios)

### Inferences
- **Live win/podium probability for this team:** each tick, take the current race state (positions, gaps from `CarIdxLapDistPct`/`CarIdxF2Time`, laps since each car's last stop, inferred fuel), sample each rival's remaining lap times from their fitted pace+σ (section 1), sample pit-stop durations from a fitted distribution (log-logistic per Heilmeier, fitted on observed rival stops), add incident/slow-lap events at the per-driver rate, and play out the race ~1,000–5,000 times. Output P(class win), P(podium), and the distribution of finish position for the team's plan vs alternatives. 1,000 runs is enough for ±0.1 position precision.
- **Pre-race finishing prediction:** Data API–derived prior (car-model pace, SOF-relative iRating) → updated live as real lap times arrive (a simple Bayesian shrinkage of each rival's pace toward the car-model prior works well with few laps).
- Without full-course cautions (official series), variance is dominated by incidents, traffic and rival pit timing, so the incident model and the pit-stop distribution are the key inputs.
- Value: High as a decision aid for close strategy calls (undercut or not, double-stint or not), Medium as a display; risk is false precision if rival fuel/tyre states are mis-inferred.

### Gaps
- No public description found of the Monte Carlo tools WEC/IMSA strategists actually use (proprietary); no esports-team strategy simulator write-up found.
- No validated iRacing-specific finishing-position model found.

---

## 7. Which sim tools already do which of these (as of December 2026)

### Takeaway
Garage 61 (free live timing since May 2026, with stints panel and iRacePlan integration), iRacePlan (stint/driver/fuel planning, fair share) and irDashies (open source; all-car pit-stop "Gantry" with service inference, merged Nov 2026) cover live timing, rival pit tracking and stint planning; none found does fuel-corrected rival pace, degradation fitting, driver fatigue curves, caution models or Monte Carlo win probability — that is where the team's app can differentiate. No information was found on StintForge.

### Cited Findings
- **Garage 61 live timing**: free for everyone since late May 2026, reached via "Now racing"; standings, laps, track map and a **stints panel**; fully integrated with iRacePlan so strategy updates dynamically; teams can choose which teams' live sessions they see, hide live timing or share selectively; Pro costs ~€5/month on a yearly plan with perks mostly planning-related (real-time stint planner updates on iRacePlan) — [Garage 61 What's new](https://garage61.net/whatsnew); [Project GRS Garage 61 review](https://projectgrs.com/blog/garage-61-review-iracing-telemetry/); [Garage 61 on X](https://x.com/garage_61/status/2024911656589967426) (via search summary)
- iRacerHUB describes it as a real-time view of every car's position, gap and lap time with sector splits, filled automatically for active sessions — [iRacerHUB](https://iracerhub.com/garage-61-now-has-live-timing-what-it-does-and-why-endurance-racers-should-know/) (undated; some details conflict with other sources)
- **iRacePlan**: stint planner for endurance races with driver rotations, fuel strategies, pit stops, driver availability timeline and fair-share driver assignment; "Stint Preferences" for smarter driver assignment — [iRacePlan](https://iraceplan.com/); [iRacePlan blog: Stint Preferences](https://iraceplan.com/blog/introducing-stint-preferences-smarter-driver-assignment-for-endurance-racing)
- **irDashies** (MIT, Electron/TypeScript, Windows; iRacing plus beta Le Mans Ultimate): loads an iRacePlan plan (Stint Plan widget: stint progress, fuel targets, next driver; Strategy Timeline: planned vs projected stints, conflicts) — [irDashies PR #834](https://github.com/tariknz/irdashies/pull/834); [irDashies repo](https://github.com/tariknz/irdashies)
- irDashies Gantry pit-stops tab (merged 14 Nov 2026): every car's stops, pit-lane and stopped time, driver changes, per-team stop count, average stint, last/next stop, service estimate from stall time — [irDashies PR #914](https://github.com/tariknz/irdashies/pull/914)
- **RaceLab**: overlays with strong visuals; subscription is "quite high"; includes team fuel sharing; no evidence of its own strategy planner — [Project GRS overlays guide](https://projectgrs.com/blog/iracing-overlays-guide/)
- **iRacing native**: timing screen; Data API post-race only — [iRacerHUB](https://iracerhub.com/garage-61-now-has-live-timing-what-it-does-and-why-endurance-racers-should-know/); [simsteward docs](https://github.com/simsteward/simhub-plugin/blob/main/docs/IRACING-DATA-AVAILABILITY.md)
- **StintForge**: no search results.

### Inferences
Coverage matrix (✔ = documented, ~ = partial, — = not found):

| Analysis | Garage 61 | iRacePlan | irDashies | RaceLab | Team app (per brief) |
|---|---|---|---|---|---|
| Live all-car timing/gaps | ✔ | via G61 | ✔ (overlays) | ✔ | ✔ gap/catch calls |
| Rival pit-stop tracking | ~ (stints panel) | — | ✔ (Gantry, service estimate) | — | ✔ pit-cycle tracking |
| Stint/fuel/driver plan, fair share | ~ | ✔ | consumes iRacePlan | ~ fuel sharing | ✔ fuel engine, fair share |
| Fuel-corrected rival pace / degradation | — | — | — | — | gap → opportunity |
| Undercut/overcut calculator | — | — | — | — | gap → opportunity |
| Driver consistency/fatigue curves | — | — | — | — | partly (teammate laps) → opportunity |
| Caution probability / local-yellow cost | — | — | — | — | gap (FCY less relevant in official series) |
| Monte Carlo win/podium probability | — | — | — | — | gap → opportunity (extend race sim) |
| Pre-race field model from Data API | — | — | — | — | gap → opportunity |

- The app's differentiators would be the analytical layer (corrected pace, degradation, probability), which none of the documented tools offer; for plain live timing and rival pit logs, Garage 61 and irDashies are now free and good, so duplicating them has low marginal value.

### Gaps
- StintForge: no information found.
- Garage 61 and RaceLab feature details are from reviews/changelogs, not hands-on testing; exact contents of Garage 61's stints panel not confirmed.
- Whether iRacing added any native strategy/live-timing features in 2026 was not researched.
