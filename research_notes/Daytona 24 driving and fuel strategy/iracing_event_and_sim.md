# iRacing Daytona 24 special event and sim mechanics for a GTP Aston Martin Valkyrie AMR-LMH team

Research date: 11 December 2026. Scope is iRacing only; the real Rolex 24 is covered elsewhere. Source quality is marked inline. "Official" means iracing.com or support.iracing.com. "Community" means a coaching site, tool vendor, fan site or forum. A figure from a search-result summary that I could not open is marked "(search summary only)".

**The most important framing fact:** the Valkyrie AMR-LMH was released in iRacing's **2026 Season 4 build (9 September 2026)**. It was **not** in the January 2026 Daytona 24, which had five GTP cars. **January 2027 will be the Valkyrie's first iRacing Daytona 24**, so there is no event-specific Valkyrie history, BoP or fuel data at Daytona. Its only special-event BoP so far is Petit Le Mans 2026.

---

## 1. The event: dates, classes, sessions, time of day, weather, team rules, incidents, repairs, cautions

### Takeaway
As of 11 Dec 2026, iRacing had **not announced the dates of the January 2027 Daytona 24**. The January 2026 running is the template: 16–18 Jan 2026, GTP/HYP + LMP2 + GT3 (IMSA), four GMT time slots, 30-minute warmup, 8-minute/2-lap qualifying, a 24-hour race with a rolling start, and a sim date of 24 Jan 2026 starting at 1:00 PM. It had dynamic weather, 2–16 drivers per team, a stop-and-go at 100 incidents and every 20 after, and **no DQ limit**. Teams must meet a fair-share rule, and driver swaps run a 30-second timer. I found no source on fast repairs for 2026. Nothing suggests full-course cautions; iRacing endurance special events run green with local yellows only (inferred, see below).

### Cited Findings

**Dates and calendar**
- The iRacing special events page still shows the **2026 calendar** (no 2027 entries). Daytona 24 is listed for **16–18 January 2026** as a team event, "the opening round of the IMSA Michelin Endurance Cup", with classes "GTP & HYP, LMP2, and GT3 (IMSA)" — [iRacing 2026 Special Events Calendar](https://www.iracing.com/specialevents/) (official)
- 2027 dates "had not been announced when we last checked (December 2026)" — [Endurance Manager Daytona 24 guide](https://endurancemanager.com/guides/iracing-daytona-24-strategy) (community/tool vendor; says it was checked Dec 2026)
- Coach Dave Academy (page updated 4 Dec 2026) says the event "traditionally" runs in the third week of January, **seven days before the real-life event** — [Coach Dave Academy Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/) (community)
- The real 2027 Rolex 24 is **28–31 January 2027**, and the Roar is 22–24 January 2027 — [IMSA announcement](https://www.imsa.com/news/2026/01/13/daytona-international-speedway-announces-2027-rolex-24-date/) (official IMSA)
- iRacing's 2026 Daytona 24 preview was posted 12 January 2026. It gave no rules detail and pointed to the special-events forum for time slots, car list and BoP — [iRacing "THIS WEEK: Daytona 24"](https://www.iracing.com/this-week-iracing-daytona-24-special-event-2026/) (official)

**Classes and cars (January 2026)**
- 2026 car list: Ferrari 499P, Cadillac V-Series.R, BMW M Hybrid V8, Porsche 963 GTP, Acura ARX-06 (GTP/HYP); Dallara P217 (LMP2); and in GT3, the Acura NSX GT3 Evo22, Aston Martin Vantage GT3 EVO, BMW M4 GT3, Corvette Z06 GT3.R, Ferrari 296 GT3, Ford Mustang GT3, Lamborghini Huracán GT3 EVO, McLaren 720S GT3 Evo, Mercedes-AMG GT3 2020 and Porsche 992 GT3 R. **No Valkyrie** — [iRacing 2026 Special Events Calendar](https://www.iracing.com/specialevents/) (official)
- Coach Dave lists 5 GTP cars, all hybrid. It says they have traction control but no ABS — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/) (community)
- The Valkyrie AMR-LMH arrived in the **2026 Season 4 initial build [2026.09.09.01]** — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- The Valkyrie **was** in the GTP/HY class at iRacing Petit Le Mans (25–27 Sep 2026), alongside the Acura ARX-06, BMW M Hybrid V8 (Evo), Cadillac V-Series.R, Ferrari 499P and Porsche 963 — [iRacing Petit Le Mans 2026 page](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/) (official)

**Time slots, sessions, splits (January 2026)**
- Time slots: **Fri 22:00 GMT; Sat 07:00, 12:00 and 16:00 GMT**. Field size 60, splits by iRating, top split broadcast on iRacing's YouTube — [Traxion.gg guide, 14 Jan 2026](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/) (community). The same slots appear in [simracer.es](https://simracer.es/iracing-24-horas-de-daytona-2026-horarios-clases-y-claves-del-gran-estreno-del-ano/) (community), which adds that registration opens 1 hour before each slot.
- Conflict: Coach Dave lists Saturday/Sunday slots at 8 AM, 12 PM and 4 PM GMT, and says the **12 PM slot hosts the pro split** — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/). Two other sources say 07:00, not 08:00.
- Sessions: **warmup 30 min; qualifying "attached and solo", 8 minutes, 2 laps; race 24 hours** — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/). [simracer.es](https://simracer.es/iracing-24-horas-de-daytona-2026-horarios-clases-y-claves-del-gran-estreno-del-ano/) gives "Race: 1,440 minutes".
- One driver per team must qualify the car, but a different driver may take the start. The race uses a **rolling start** — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/)
- Eligibility: D Road licence with SR 4.0 or above. Per Coach Dave, C licence or higher removes the SR requirement. Track $14.95, each car $11.95 — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/); [Coach Dave](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/)
- Petit Le Mans 2026, the most recent comparable event, had up to **60 teams per split**, splits by iRating, five slots with slot #3 (Sat 12:00 GMT) as the broadcast split, and an open setup — [iRacing Petit Le Mans 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/) (official)
- Scale: the 2025 edition drew **more than 23,000 drivers and 5,600 teams across nearly 100 splits** — [simracer.es](https://simracer.es/iracing-24-horas-de-daytona-2026-horarios-clases-y-claves-del-gran-estreno-del-ano/) (community)
- Top-split 2024 field: GTP 21, LMP2 17 and GT3 12 entries; 45 official races ran at once — [simracing.wiki 2024 iRacing 24h of Daytona](https://simracing.wiki/2024_iRacing_24h_of_Daytona) (community wiki)

**Time of day and time acceleration**
- 2026 settings: **sim date 24 January 2026, sim start time 1:00 PM**. The event is described as a "simulated 24-hour race with a dynamic day-to-night cycle" — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/) (community; the sim date matches the real 2026 Rolex 24 date)
- For comparison, Petit Le Mans 2026 was set to sim date 3 October, 10:55 AM — [iRacing Petit Le Mans 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/)

**Weather**
- **Dynamic weather.** Before the 2026 event the forecast showed "a 0% chance of rain, with a very high chance of overcast conditions" — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/)
- Grip changes with cloud cover and air temperature, and the racing line gets grippier as rubber builds up — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/)

**Team size, declared drivers, fair share, driver swaps**
- 2026: **min 2, max 16 drivers** per team — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/); [Coach Dave](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/). Only drivers declared at registration can race, and most teams run 3–6 drivers — [Endurance Manager](https://endurancemanager.com/guides/iracing-daytona-24-strategy) (community)
- Petit Le Mans 2026 stated fair share **enabled**: every declared driver must reach a lap threshold measured against the team's total laps — [iRacing Petit Le Mans 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/) (official)
- Fair-share rule (official): "A fair share is calculated as 1/4 of an equal share of the laps completed," with fractions rounded up. Example: a 2-driver team running about 200 laps has an equal share of 100 and a fair share of 25. Driver A on 20 laps fails, and **the team is disqualified**. "The Driver Fair Share Rule applies to all drivers that are declared", so a declared driver who never drives can DQ the team — [iRacing support: Team Driving](https://support.iracing.com/support/solutions/articles/31000133594-team-driving) (official)
- A second official article phrases it as "25% of an equal share of the laps of the race, rounded up to the next highest number" — [iRacing support: Team Racing](https://support.iracing.com/support/solutions/articles/31000173707-team-racing) (official)
- **The 30-second rule:** "A driver change can only occur while the team's car is sitting still in the team's pit stall," and "a substitute driver may not drive away until a 30-second 'driver-swap' timer has expired." The timer starts when the car stops in the stall, so there is no need to rush the swap. It **does not count down while the car is being towed to the stall or while a penalty is served** — [iRacing support: Team Driving](https://support.iracing.com/support/solutions/articles/31000133594-team-driving) (official)
- Swap mechanics: the outgoing driver presses Escape, or the incoming driver uses "Remove Driver"; then the incoming driver presses "Drive" — [iRacing support: Team Racing](https://support.iracing.com/support/solutions/articles/31000173707-team-racing) (official)
- Community guides say the 30 s timer runs alongside fuelling, tyres and repairs, so a swap usually costs no extra time — [simgasm](https://simgasm.com/blogs/articles/iracing-endurance-racing-guide-team-driving-driver-swaps); [goodfellassimracing](https://www.goodfellassimracing.nl/en/how-to-plan-iracing-endurance-stints.html) (community; search summary only)
- 2026 S4 changes: the message for failing driver-change requirements was updated, and a team-registration verification step now lists the drivers being registered. A bug where a second driver could be stuck on wet TC settings after a wet-to-dry tyre change was fixed — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)

**Incidents and penalties**
- 2026 Daytona 24: "**Stop and Go limit: 100 incidents, then every 20 after**. DQ limit: none" — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/) (community, citing the event info)
- Petit Le Mans 2026, which included the Valkyrie: **DQ at 150x per team**; stop-and-go at **50x, then every 20x** — [iRacing Petit Le Mans 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/) (official). This is stricter than Daytona 2026, so the 2027 Daytona limits may differ.
- Older precedent (about 2019): 100x stop-and-go, then every 20, no DQ, and **no fast repairs** — [Revolution Sim Racing forum thread](https://revolutionsimracing.com/threads/24-hours-of-daytona.2385/) (community, outdated; search summary only)
- 2024 top-split GTP winners finished on **92–96 incident points** over 920 laps — [simracing.wiki 2024](https://simracing.wiki/2024_iRacing_24h_of_Daytona)

**Tows, repairs, disconnections**
- If the car stops on track, teammates' [Drive] buttons become [Return To Pit] or [Tow Car]. The car must be stopped **at least 5 seconds** before teammates can use tow or remove-driver. Pressing ESC on track either resets the car to the stall as "new" or tows it there in its current condition — [iRacing support: Team Driving](https://support.iracing.com/support/solutions/articles/31000133594-team-driving) (official)
- 2026 S4 added a **Pit Summary widget** showing stall position, **tow time**, repairs, tyres, fuel and time in pits, with pit controls editable from it — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-). In S4 Patch 1, the widget shows the time left on partially completed optional repairs when exiting pit lane — [S4 Patch 1](https://support.iracing.com/support/solutions/articles/31000179767-2026-season-4-patch-1-release-notes-2026-10-01-01-). Patch 2 added pit-error display ("Too Far Left!", "Too Much Damage!") — [S4 Patch 2](https://support.iracing.com/support/solutions/articles/31000179983-2026-season-4-patch-2-release-notes-2026-11-02-01-) (all official)

**Cautions**
- For iRacing's Sebring 12 Hours special event, Coach Dave says that, "unlike the real IMSA Sebring 12 Hours, there are no full-course yellow flag periods", so the field never bunches back up — [Coach Dave Sebring 12h guide](https://coachdaveacademy.com/tutorials/iracing-guide-the-sebring-12-hours/) (community; search summary only, page timed out). No Daytona-specific statement found.

**Results (for benchmarking)**
- 2026 winners: GTP **#2 Drago Racing** (Dries Van Langendonck, Nicolas Mateo, Michael Romanidis); LMP2 #003 Grid-and-Go.com eSports; GTD #6 Williams F1 Team Gaming — [Simulation Daily, 18 Jan 2026](https://simulationdaily.com/news/iracing-daytona-24h-winners/) (community). Car models and laps were not in the text.
- 2024 top split: GTP winner #6 Williams Esports, Acura ARX-06, **920 laps**, with the top 4 all on the lead lap (P2 +6.4 s). LMP2 winner 888 laps; GT3 winner 818 laps. Pole **1:30.209** (Acura); fastest race lap **1:30.568** (Porsche 963) — [simracing.wiki 2024](https://simracing.wiki/2024_iRacing_24h_of_Daytona) (community)

### Inferences
- **Likely 2027 dates:** the "third week of January, seven days before the real race" pattern plus the real race on 28–31 Jan 2027 points to a weekend of about **22–24 January 2027**. That clashes with the real Roar weekend, so iRacing could pick 15–17 Jan instead. **Unconfirmed**: check iracing.com/specialevents when the 2027 calendar is published, usually mid-December.
- **Time acceleration:** no source says the Daytona 24 is accelerated. The race is a 1,440-minute session described as a 24-hour day-to-night cycle from 1:00 PM, so it almost certainly runs at **1x real time**, ending around 1:00 PM sim time the next day. If it does, about half the race is in darkness: late-January sunset at Daytona Beach is around 6 pm and sunrise around 7:15 am, so roughly **13 hours from sunset to sunrise**. Those times are general astronomical knowledge, not checked in this research; verify against a sunrise table for the sim date.
- **Cautions:** iRacing road-course special events appear to run without full-course yellows or safety cars (see the Sebring statement). Plan a 24 h race with no FCY "free" stops and no field compression. This is consistent with the 2024 result, where the top 4 GTPs finished on the lead lap through pace alone.
- **Fair share at 920 laps:** 2 drivers give an equal share of 460, so a fair share of 115 laps each. 3 drivers give 307, so 77 each. 4 drivers give 230, so 58 each. Fair share is a floor, not a cap: one driver can do most of the race as long as every declared driver clears it.
- The incident regime has tightened over 2026: PLM 2026 had a 150x DQ and a stop-and-go from 50x. A 2027 Daytona with a DQ limit is plausible. Treat incidents as a hard resource across 6–10+ driver stints.

### Gaps
- No official 2027 dates, time slots, BoP or rules (not announced as of 11 Dec 2026).
- Not found: an official iRacing statement of time acceleration or the exact sim start time for 2026. The 1:00 PM figure is from Traxion, a community source.
- Fast repairs for 2026 and 2027: no source. The only data point is a community post from around 2019 saying "no fast repairs".
- Tow-time duration, behaviour on network disconnection (whether the car stays on track or is retired), and any maximum consecutive or total driving time per driver: not documented in the sources found.
- Whether 2026 used fair share explicitly at Daytona: implied by declared drivers but not quoted from an official Daytona page.
- Explicit confirmation that the Daytona 24 has no full-course cautions: none found specific to Daytona.
- Whether the forecast is regenerated per split or session: not found.

---

## 2. Pit stops under iRacing's IMSA rule set: sequencing, fuel rate, tyre time, pit lane, 2026 changes

### Takeaway
iRacing added **car rule sets** in **2026 Season 3 (June 2026)**. Under the **IMSA rule set, fuel and tyres are serviced simultaneously**. Under the default "Global" rules, fuel finishes first and then tyres are changed (sequential). The January 2026 Daytona 24 came before rule sets existed. Petit Le Mans 2026 used the IMSA rule set, so January 2027 Daytona is likely to as well, though that is not confirmed. I found **no official GTP refuel rate, GTP tyre-change time, Daytona pit-lane loss or Daytona pit speed limit**. Test them in a practice session using the new Pit Summary widget.

### Cited Findings
- 2026 S3 initial notes [2026.06.09.01]: "Each event can have one set of regulations applied." The default "None (Global / Default)" set uses fuel completed **before** tyre service begins. Under **IMSA**, fuel and tyres are serviced **at the same time**. The IMSA set applies to the IMSA Endurance Series, IMSA iRacing Series (and Fixed), Michelin Pilot Challenge and Sportscar Endurance Challenge. Special events Watkins Glen 6h, 6h Road America and "**Petit LeMans (2026 Season 4)**" also use IMSA — [iRacing 2026 S3 initial release notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official)
- GTP class in the same notes: "For the default regulations, tires and fuel will be performed sequentially"; the IMSA rules are needed for simultaneous service. **NEC** rules give simultaneous service but much slower refuelling. NoTC/NoABS/NoABSTC rule sets disable those aids and use default pit stops — [iRacing 2026 S3 initial release notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official)
- To check which rule set is active: open the session "Rules" tab, then the "vehicle" tab. The fuel and tyre black boxes show a marker and tooltip. If nothing is shown, default rules apply — [S3 initial notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official)
- 2026 S4 extended rule sets ("Car Rule Sets are now supported on 81 vehicles") and moved many classes to **2 wheel guns, any pair of tyres in 10 s, 4 tyres in 20 s** ("unchanged for all rulesets"). Under default rules, repairs cannot be done during fuelling. These pit-time lines are written for LMP1, GT3, GTE, Nissan GTP ZXT and other legacy prototypes. **No GTP/Valkyrie tyre-time line was found** — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- Fill-rate examples from S4 for other classes, to show how fill times are now specified per car: GTE "34 seconds to fill the tank, 20 seconds to change all 4 tires" (default); GT4 and Cadillac CTS-V under NEC take 120 s to fill. S4 Patch 1 lists a Kia Optima full tank at 48 s (NEC 120 s) — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-); [S4 Patch 1](https://support.iracing.com/support/solutions/articles/31000179767-2026-season-4-patch-1-release-notes-2026-10-01-01-) (official). None of these is a GTP figure.
- A community summary of release notes says that in **2026 Season 3, "all GTP cars get new tire and refueling rules"** but gives no car-specific numbers — [Endurance Manager BoP guide](https://endurancemanager.com/guides/iracing-bop) (community)
- Pit speed changes (S3 2026): limiter now uses "an improved speed-based PID controller". "Pit speed rules have been updated to be slightly more strict": speeding distance is tracked and precision improved. The display shows one decimal place, and the red slowdown colour starts "at exactly the pit speed limit" — [S3 initial notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official)
- Valkyrie (S4 Patch 1, Oct 2026): "Adjusted the pit speed overspeed warning triggers to prevent excessive flashing of the dash screen". The same entry appears for the Ferrari 499P and Porsche 963 — [S4 Patch 1](https://support.iracing.com/support/solutions/articles/31000179767-2026-season-4-patch-1-release-notes-2026-10-01-01-) (official)
- **Daytona pit-out quirk:** S3 2026 fixed an issue where users would "receive a drive-through penalty when bypassing the infield on their pit-out lap", which shows the pit-exit route at Daytona is policed — [S3 initial notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official). S4 added "Start Zones" to the Daytona road course — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- 2026 S4: "Improved how changes in fuel mass impact the center of gravity of vehicles." The Fuel Calculator widget was "tuned with new data" and now works for non-driver teammates, which helps a crew chief or engineer seat — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- **Old, non-GTP pit-loss data point** (about 2019, Ferrari GTE era, before rule sets): an iRacing staff forum post measured a "total loss of 50s with refueling from ~2l to 90l in the Ferrari", rising to about **1:18 with tyres**, including the drive through the pit lane. Another user put the tyre change at about 28 s — [Revolution Sim Racing thread, page 16](https://revolutionsimracing.com/threads/24-hours-of-daytona.2385/page-16) (community; search summary only; **outdated, do not use for GTP planning**)

### Inferences
- Under the IMSA rule set, a stop costs pit-lane transit plus **the longer of** refuel time and tyre time, with the 30 s driver-swap timer running in parallel. Under default rules it costs refuel **plus** tyres. A driver swap is free as long as the service lasts 30 s or more. Under IMSA rules a fuel-only GTP stop may finish in under 30 s, in which case **the swap adds time**. Measure this.
- Because tyres are "free" while fuelling under IMSA rules (if the fill takes longer than the tyre change), the IMSA ruleset weakens the case for double-stinting tyres compared with the default ruleset. Whether a full fill takes longer than a 4-tyre change for GTP cars is unmeasured.
- The default ruleset blocks repairs during fuelling. If Daytona 2027 runs default rules, a damage stop costs fuel plus repair time in sequence.

### Gaps
- **Official GTP or Valkyrie fuel fill rate** (seconds for a full tank) and **GTP tyre-change time**: not found in any release note or support article.
- **Daytona road-course pit speed limit in iRacing**, pit-lane length and current GTP pit-lane loss: not found. Measure in test, using the Pit Summary widget's "time in pits".
- Confirmation that the **January 2027 Daytona 24 will use the IMSA rule set**: not announced. PLM 2026 did, per the S3 notes.
- Whether fuel-only stops are allowed (they are in iRacing generally), whether any minimum pit time applies, and whether there is a refuelling-rate BoP for GTP cars like real IMSA's: not documented.

---

## 3. The Valkyrie in iRacing: tank, fuel use, stint length, hybrid, tyres, setup, BoP

### Takeaway
The iRacing Valkyrie is a **6.5 L naturally aspirated V12, 670 hp, with no hybrid**. It has dry and wet tyre compounds and handles like a "GTE car with extra power and downforce": stable at high speed, cumbersome in slow corners. I found **no verified tank capacity or Daytona fuel-per-lap figure** for it. One unverified fan-wiki figure gives 96.2 L. Its only event BoP so far is **Petit Le Mans 2026: 98% fuel, 0 kg, 0% power**. For reference, other GTPs at Daytona in iRacing burned about **3.10–3.13 L/lap from an 89 L tank, about 27–28 laps per stint** (2024–25 builds).

### Cited Findings
**Car facts**
- "A new Sports Car": 6.5-litre naturally aspirated V12, 670 hp. It "forgoes a hybrid system" and "comes ready for rain racing, with both dry and wet tire compounds" — [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official); also [iRacing car page](https://www.iracing.com/cars/aston-martin-valkyrie-amr-lmh/) (official)
- Sixth GTP car in iRacing, $11.95. About 670 hp to the rear wheels through a **seven-speed semi-automatic**. Built to LMH (not LMDh) rules on a bespoke chassis derived from the road car — [Coach Dave Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/) (community)
- Handling per Coach Dave: "like a GTE car with extra power and downforce". It "can feel cumbersome in slow, tight sections". Its bespoke chassis and lack of a rear-mounted hybrid make it "more stable at high speed than its LMDh rivals". It runs in the IMSA Endurance Series (160 min), the Global Endurance Tour (1,440 min) and others. The page gives no weight, tank, fuel use, tyre, setup or BoP figures — [Coach Dave Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/) (community)
- Fuel capacity "**96.2 liters (25.4 gallons)**" — [iRacing Fandom wiki](https://iracing.fandom.com/wiki/Aston_Martin_Valkyrie_AMR-LMH) (fan wiki; search summary only, page returned 402; **unverified**)
- S4 Patch 1 Valkyrie entries cover only the cockpit camera angle, a garage label rename ("ID light color") and dash pit-overspeed warning triggers. S4 Patch 2 has **no Valkyrie entries** — [S4 Patch 1](https://support.iracing.com/support/solutions/articles/31000179767-2026-season-4-patch-1-release-notes-2026-10-01-01-); [S4 Patch 2](https://support.iracing.com/support/solutions/articles/31000179983-2026-season-4-patch-2-release-notes-2026-11-02-01-) (official)

**BoP**
- Valkyrie at **Petit Le Mans 2026: 98% fuel, 0 kg ballast, 0% power** (forum post dated 18 Sep 2026). Not in any Daytona table — [Endurance Manager BoP guide](https://endurancemanager.com/guides/iracing-bop) (community, compiled from iRacing forum posts)
- **Daytona 24 2026 GTP BoP** (posted 5 Jan 2026), as fuel % / ballast / power: Acura ARX-06 99% / +10 kg / 0; BMW M Hybrid V8 99% / 0 / −0.75%; Cadillac V-Series.R 98% / 0 / 0; Ferrari 499P 100% / 0 / −1.75%; Porsche 963 98% / +2 kg / −2%. **Daytona 2025** (posted 2 Jan 2025): Acura 97% / 0 / −2%; BMW 100% / 0 / 0; Cadillac 100% / 0 / −0.25%; Ferrari 99% / 0 / −1%; Porsche 99% / 0 / −0.75% — [Endurance Manager BoP guide](https://endurancemanager.com/guides/iracing-bop) (community; it says the Daytona 2026 numbers matched its telemetry)
- Event BoP is announced about a week before the event, and the final BoP may be adjusted on the Wednesday before the race — [BoxThisLap 2026 Daytona guide](https://boxthislap.org/iracing-special-event-the-24-hours-of-daytona-2026/) (community; search summary only). PLM 2026 likewise: "Every car is adjusted in fuel, weight, or power", and numbers could be updated the Wednesday before — [iRacing PLM 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/) (official)
- GTP base-car changes in 2026 builds: S1 Patch 2 (2 Jan 2026) made the Acura 5 kg lighter, the Ferrari 10 kg lighter with fuel burn changed, and gave the BMW slightly higher fuel burn. S2 Patch 3 (21 Apr 2026) gave the BMW, Ferrari and Porsche slightly more mass and less power, and fine-tuned Ferrari and Cadillac fuel economy. S3 (Jun 2026) brought new tyre and refuelling rules for all GTPs. S4 (Sep 2026) adjusted the Acura's BoP. All qualitative — [Endurance Manager BoP guide](https://endurancemanager.com/guides/iracing-bop) (community). The S4 Acura BoP line is confirmed in the [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official).

**Fuel per lap and stint length (other GTPs, Daytona)**
- **Ferrari 499P: 89 L tank, 3.10 L/lap, about 28 laps per tank** (201 laps measured, 18 Jan 2025, build 2025.01.08.01). **Porsche 963: 89 L tank (87.2 L loadable at 98% BoP), 3.13 L/lap, about 27 laps** (31 laps, 17 Dec 2024, build 2024.12.16.02). The source warns that fuel per lap changes with each season's BoP and should be re-measured — [Endurance Manager BoP guide](https://endurancemanager.com/guides/iracing-bop) (community, single source)
- Real-life note (not the sim): Coach Dave says real WEC/IMSA virtual-energy balancing means the lack of a hybrid doesn't cost the Valkyrie range — [Coach Dave Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/). iRacing does **not** model virtual energy for its GTPs; the 499P "would just have a fuel tank" — [Traxion.gg on the 499P](https://traxion.gg/iracings-ferrari-499p-lacks-one-crucial-feature/) (community; search summary only)

**Setup advice (general GTP at Daytona; nothing Valkyrie-specific found)**
- Coach Dave (Oriol) for Daytona: start with **low downforce** for top speed; use **low rake**, **low toe**, a good spring rate for infield entry, and the **anti-roll bars** for agility in the final (bus-stop) chicane. Adjust tyre pressures as the track changes — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/) (community)
- Paid Valkyrie setup packs exist: Coach Dave (weekly IMSA/special-event updates), Simracingsetup and Setup IQ/Delta — [Coach Dave product page](https://coachdaveacademy.com/product/iracing-imsa-setups-for-the-aston-martin-valkyrie-amr-lmh-season-4-2026/); [Simracingsetup bundle](https://simracingsetup.com/product/iracing/iracing-setup-bundle-aston-martin-valkyrie-lmh/) (commercial)
- PLM 2026 was an **open setup** event — [iRacing PLM 2026](https://www.iracing.com/this-week-iracing-petit-le-mans-powered-by-vco-special-event/)

### Inferences
- **Do not import the 89 L tank figure for the Valkyrie.** iRacing balances GTPs by fuel-load % and car fuel burn, so even if the 96.2 L fan figure is right, laps per stint cannot be predicted from it. Valkyrie laps per stint at Daytona must be measured in test, at the published BoP fuel %.
- A planning baseline from the other GTPs: about 87–89 L usable at about 3.1 L/lap gives **about 27–28 laps per stint**. At a race-average lap of about 1:34 (see Q4), a stint is roughly **42–44 minutes**. Over a 920-lap race that is about 33–34 stints, so **about 32–33 stops**. This is derived, not measured for the Valkyrie.
- With no hybrid in the Valkyrie, there are no deploy or regen modes to manage. Fuel saving comes only from lift-and-coast and short-shifting (and any fuel-map control the car has; not found). Rivals have hybrid deployment, which affects relative straight-line speed on the Daytona banking. **I found no Daytona-specific straight-line comparison.**
- The Valkyrie's high-speed stability and weakness in slow corners suggest it suits Daytona's banking and long flat-out sections, with time lost in the infield and bus stop. That is an inference from Coach Dave's general characterisation, not a Daytona test.

### Gaps
- **Valkyrie tank capacity (verified), Daytona fuel per lap, any fuel-map settings, laps per stint**: not found. The car postdates every published Daytona dataset.
- **Valkyrie BoP for Daytona 2027**: not yet published.
- **Valkyrie TC/ABS availability, brake-bias defaults, gear ratios, wing range, ride-height guidance**: no free source found. Paid setup packs only.
- Whether rival GTPs' hybrid modes still change fuel use in iRacing (one search result claimed "the hybrid simply reduces fuel usage" and changes top speed, but I could not open the source).

---

## 4. Tyre model and track: wear, sets per stint, dynamic track, day/night, dew/rain, night lap times

### Takeaway
iRacing models a **dynamic track**: rubber build-up, marbles that passing cars' aero now clears, dust off-line, and shadow and sun-angle effects on track temperature. It also has dynamic weather with rain and a wet compound for the Valkyrie. Coaching advice is that track temperature drives tyre wear and balance shifts significantly through the day and night. **I found no published numbers** for GTP tyre wear per stint at Daytona, how many fuel stints a set lasts in iRacing, night lap-time gains, or dew. Benchmarks: top-split GTP pace is about 1:30.2–1:30.6 on a single lap, and 920 laps in 24 h works out to about 1:34 average including stops.

### Cited Findings
- Dynamic weather; "grip changes with cloud cover and air temperature, and the racing line gets grippier as rubber builds up". Coach Dave advises practising in varied conditions, adjusting tyre pressures as the track changes ("balance can shift significantly") and monitoring temperature, "as it greatly affects tyre wear" — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/) (community)
- 2026 S3 track and weather model changes: shadow effects on track temperature tuned by sun angle; less solar energy in *static* weather; dust levels scaled down; asphalt cleaning crews less effective, so dust remains off the racing line; **aero from passing cars helps clear marbles**, and cleaning improves "when running through marbles"; track temperature no longer changes on session restart; water drainage adjusted — [iRacing 2026 S3 initial release notes](https://support.iracing.com/support/solutions/articles/31000179016-2026-season-3-initial-release-notes-2026-06-09-01-) (official)
- 2026 S4: rain particle and mist visuals updated, wind sampling for particles improved, and a fix for track-side objects appearing too bright at night. S4 Patch 1 fixed "floating lights ... in the sky at night during rain" — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-); [S4 Patch 1](https://support.iracing.com/support/solutions/articles/31000179767-2026-season-4-patch-1-release-notes-2026-10-01-01-) (official)
- Valkyrie has **dry and wet compounds** — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- 2026 Daytona 24 pre-event forecast: 0% rain, very likely overcast — [Traxion.gg](https://traxion.gg/your-guide-to-iracings-24-hours-of-daytona-special-event/)
- For iRacing GTPs at Sebring (not Daytona), high track temperatures increase wear, and doing a second stint on a set at decent pace "takes a special driver" — [Overtake.gg GTP tyre guide](https://www.overtake.gg/news/video-how-to-master-iracings-new-gtp-tyres.3022/) (community; search summary only, page 403)
- Lap-time benchmarks (2024 top split): pole 1:30.209 (Acura ARX-06), fastest race lap 1:30.568 (Porsche 963), winner 920 laps — [simracing.wiki 2024](https://simracing.wiki/2024_iRacing_24h_of_Daytona). A Porsche 963 reference lap of **1:30.313** appears in a Track Titan guide — [Track Titan](https://app.tracktitan.io/track-guides/fr/porsche_963-daytona_2011_road-iRacing-Track-Guide/3) (search summary only). An Overtake comparison says top-split runners "averaged in the high-1:33 to the low-1:34 range" in the race — [Overtake.gg sim vs real lap times](https://overtake.gg/news/comments/76409) (search summary only; year not confirmed)

### Inferences
- 920 laps in 86,400 s is a **93.9 s mean lap including all stops**, consistent with green race laps in the low 1:30s to low 1:33s plus about 32 stops. Use about 1:31–1:33 green-flag pace for GTP stint planning until the 2027 BoP and Valkyrie data exist.
- Under the IMSA rule set, tyres change during fuelling. If a GTP full fill takes longer than the 4-tyre change, fresh tyres every stop may cost **no time**, removing the main reason to double-stint. If the fill takes less time, double-stinting saves the difference. This is the key number to measure in test.
- Expect the fastest laps overnight and early morning (cooler track, rubbered line), and the most wear in the afternoon heat. That is the general iRacing tyre and track-temperature behaviour Coach Dave describes; no Daytona night delta has been published.

### Gaps
- **GTP or Valkyrie tyre wear % per stint at Daytona, and stints per set**: no source.
- **Day vs night lap-time delta in iRacing at Daytona**: no source.
- **Dew**: no evidence iRacing models dew. Not mentioned in any 2026 release note found.
- Track-temperature range over 24 h in the 2026 event: not found.
- Whether iRacing GTPs have more than one dry compound (real IMSA has soft and medium): only "dry and wet" found for the Valkyrie.

---

## 5. What top teams and coaches recommend: strategy, stints, rotation, night driving, multi-class traffic

### Takeaway
Advice for this event is general rather than numeric. Use 3–6 drivers. Put the freshest drivers on night stints, with a backup for each, and leave real rest between stints. Give the most consistent drivers double stints in traffic. Plan around fair share so a declared driver cannot DQ the team. In traffic, pass GTs on the straights, since the GTPs have the acceleration, and don't force moves in the infield. Treat incidents as a budget. I found no detailed public stint plan from a top team (VRS, Garage 61 or Apex material was not found or not accessible).

### Cited Findings
- Driver rotation: put the **freshest drivers on night stints**, leave **real breaks** between a driver's turns, have a **backup for every night stint**, use **double stints for the most consistent drivers in traffic**, and check fair share for every declared driver because the team can be disqualified otherwise. Most teams run 3–6 drivers — [Endurance Manager Daytona 24 guide](https://endurancemanager.com/guides/iracing-daytona-24-strategy) (community, tool vendor)
- Endurance Manager's worked example (calculator output for a **GT3** car on 2026 BoP, not GTP): 30 laps per tank, 53-minute stints, 27 stops, 817 laps, 2,598 L of fuel. It recommends measuring your own average lap, pit-lap time and fuel per lap in practice — [Endurance Manager](https://endurancemanager.com/guides/iracing-daytona-24-strategy)
- Suggested driver stint length: **80–120 minutes**. Plan fuel and stops with spreadsheets, have one spotter per driver change, keep a stable voice channel, and practise multi-class traffic and crossing points — [simracer.es](https://simracer.es/iracing-24-horas-de-daytona-2026-horarios-clases-y-claves-del-gran-estreno-del-ano/) (community)
- Traffic: "Leave passing moves until the straights." "Prototypes have enough acceleration to pass GTs without rushing." "Stay calm and decisive in multi-class traffic." Prioritise consistency to protect tyres and rhythm — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/) (community)
- Team roles: any team member can take the car to the garage and change setup. A team member can become crew chief and make black-box changes applied during stops. In declared sessions "Any member of the crew may take the spotter seat" — [iRacing support: Team Driving](https://support.iracing.com/support/solutions/articles/31000133594-team-driving) (official). The S4 2026 Fuel Calculator works for non-driving teammates — [S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-) (official)
- Choosing a slot: the 12 PM GMT slot is the most populated and hosts the pro split, so less experienced teams may want to avoid it — [Coach Dave Daytona guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/). Endurance Manager says to choose a slot that suits the drivers' time zones — [Endurance Manager](https://endurancemanager.com/guides/iracing-daytona-24-strategy)
- Competitive reality: the 2024 top split ended with **the top four GTPs on the same lap (920), P2 6.4 s behind**, so pit efficiency and avoiding incidents decided it rather than outright pace — [simracing.wiki 2024](https://simracing.wiki/2024_iRacing_24h_of_Daytona)

### Inferences
- With 80–120-minute driver stints and fuel stints of about 42–44 minutes (Q3), a driver turn is about **2–3 fuel stints**, so swaps happen every 2nd or 3rd stop. The 30 s swap timer only costs time when the stop's service is shorter than 30 s.
- Night is about 13 h (Q1 inference), so a 3-driver team will have every driver doing at least one night turn. 4+ drivers allow a dedicated night pair with backups, matching the "freshest at night, backup for each" advice.
- With no FCY, no free stops and no field resets, gaps built in the night hold. The lead-lap finish in 2024 suggests a 24 h race won on consistency, pit time and incident avoidance.
- With incident limits (100x stop-and-go in 2026; 50x/150x DQ at PLM 2026), a team of 4 averaging about 25x per driver over 24 h hits the first stop-and-go under the 2026 Daytona rules. Brief every driver on the team's running total.

### Gaps
- No public stint plan, driver rotation or post-race write-up from VRS, Garage 61, Apex Racing Academy, Track Titan or a top-split winner for the 2026 event was found or accessible. Several pages returned 403 or timed out.
- Reddit r/iRacing threads with GTP fuel and stint numbers: none surfaced in searches.
- No Valkyrie-specific race-craft advice for Daytona (the car has never raced there in iRacing).
