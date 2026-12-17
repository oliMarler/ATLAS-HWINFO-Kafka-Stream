# Real-world engineering of the Rolex 24 at Daytona: IMSA GTP and the Aston Martin Valkyrie (2023-2026)

Method note for the report writer. Many numbers below are my own computations from IMSA's official timing files (Al Kamel Systems), which are public at https://imsa.results.alkamelcloud.com/. The files I used are the lap-by-lap Time Cards CSV, the Weather CSV (one sample about every minute), the Flags Analysis report, the Best Sector Times PDF, the Results by Class PDF and the Drive Time PDF for the 2023, 2024, 2025 and 2026 races. Where a number is computed, I label it "(computed)" and give the method. "Clean green lap" means: a lap under green, not a pit-in or pit-out lap, not the first lap after a caution, and faster than 1:45. imsa.com, racer.com, dailysportscar.com and grassrootsmotorsports.com blocked direct fetching. Facts from those sites come from search-engine summaries and are labelled "(via search summary)". Treat them as one step less reliable than a fetched page.

Correction to the brief: the Valkyrie did **not** race the 2025 Rolex 24. Aston Martin withdrew it, and its IMSA debut was Sebring in March 2025. Its first Daytona race was the 2026 Rolex 24. In IMSA it is entered as "Aston Martin THOR Team" #23, run by The Heart of Racing. The Heart of Racing's own #27 entry is a Vantage GT3 in GTD.

Short links used below:
- 2026 race timing folder: https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/
- 2025: https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/
- 2024: https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/
- 2023: https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/

---

## 1. What Daytona demands of a GTP/Hypercar: drag vs downforce, top speed, lap and sector times, gearing, ride height, brakes

### Takeaway
Daytona is a top-speed and traction circuit with only 5 braking zones. GTP cars run about 1:35.6-1:36.0 at their best and about 1:38-1:39 on a typical race lap. They reach about 322 km/h (200 mph) at the trap on a typical lap, with peaks of 336 km/h (209 mph). Most lap time is decided by straight-line speed on the banking and by exits onto it. The Valkyrie had the best top-end BoP on paper (its BoP gives it the most power per kilogram above 240 km/h). Even so, it had the **lowest** median trap speed in the 2026 field and lost its time in the two sectors that hold the banking. That points to drag, not power, as its Daytona weakness.

### Cited Findings
**Lap and sector times (official timing)**
- Official timing implies a 3.56-mile lap: 1:35.826 is listed as 133.742 mph — [2026 Results by Class](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
- Fastest GTP race laps by year: 2023 1:35.616 (#60 Acura); 2024 1:35.554 (#31 Cadillac); 2025 1:35.868 (#25 BMW); 2026 1:35.826 (#6 Porsche, Matt Campbell, lap 491) — Results by Class PDFs for [2023](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2024](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2025](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2026](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
- 2026 qualifying: Jack Aitken (#31 Cadillac) set a GTP pole lap of 1:33.939, 0.102 s ahead of the #93 Acura — [Motorsport Week (via search summary)](https://www.motorsportweek.com/2026/01/22/imsa-2026-rolex-24-at-dayonta-gtp-qualifying-results/). The Cadillac was later stripped of pole and the Acura was promoted — [Hagerty (via search summary)](https://www.hagerty.com/media/motorsports/cadillac-disqualification-at-rolex-24-puts-acura-on-the-pole/); [Motorsport.com analysis](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
- 2026 best GTP race sectors: S1 23.100 s (Campbell, #6), S2 44.679 s (Campbell), S3 27.622 s (Vesti, #31). The best "ideal lap" (sum of a car's best sectors) was 1:35.621 (#6). The Valkyrie's best sectors were S1 23.608 (Riberas), S2 45.518 (De Angelis) and S3 28.205 (Gunn), for an ideal lap of 1:37.331 against a best actual lap of 1:37.785 — [2026 Best Sector Times](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/13_Best%20Sector%20Times_Race.PDF)
- Typical race pace (computed, 2026, median of clean green laps per car): #7 Porsche 1:38.254, #31 Cadillac 1:38.431, #24 BMW 1:38.464, #6 Porsche 1:38.487, #93 Acura 1:38.533, #23 Valkyrie 1:39.528. The class range excluding the Valkyrie was 1:38.25-1:38.86 — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Motorsport.com's own analysis of the same race:
  - Fastest-60%-of-laps average: #7 1:38.104, #6 1:38.265, #31 1:38.283 ... #85 1:38.706, #23 Valkyrie 1:39.432 (+1.328 s).
  - Fastest-10% average: #6 1:37.272, #23 1:38.322 (about +1.05 s).
  - [Motorsport.com](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
- Where the Valkyrie lost time (computed, 2026, median sector times on clean laps):

  | Sector | #23 Valkyrie | Rest of the GTP field | Valkyrie deficit |
  |---|---|---|---|
  | S1 | 24.35 s | 24.14-24.38 s | none (on par) |
  | S2 | 46.34 s | 45.80-45.93 s | about 0.4-0.5 s |
  | S3 | 28.78 s | 28.22-28.50 s | about 0.3-0.5 s |

  [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)

**Top speed (official timing TOP_SPEED field, 2026; the field is empty in the 2023-2025 CSVs)**
- Computed GTP top speeds:
  - Fastest single trap reading: 336.7 km/h (209.2 mph), by #6 Porsche and #60 Acura.
  - Median on green laps: 321.9 km/h (200.0 mph). 90th percentile: 326.7 km/h.
  - Valkyrie #23: fastest reading 333.3 km/h, but the lowest median of the class at 317.2 km/h. Every other GTP car had a median of 321-323 km/h.
  - Hour by hour, the Valkyrie's median trap speed sat 4-6 km/h below the rest of the field (for example 316 vs 322 km/h in hours 6-11), and 310 vs 319 km/h in hour 24.
  - [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Other classes, 2026 (computed, median green-lap trap speed): LMP2 294.5 km/h (183 mph); GTD Pro 278.3 km/h; GTD 277.7 km/h (about 173 mph). Median green lap times: GTP 1:38.7, LMP2 1:42.9, GTD Pro 1:48.5, GTD 1:48.9 — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)

**BoP for the 2026 Roar and Rolex 24 (the Valkyrie's numbers)**
- Valkyrie settings:
  - Minimum weight 1,030 kg, the lightest car (Cadillac 1,033, BMW 1,038, Porsche 1,035, Acura 1,041).
  - Power 513.76 kW below 230 km/h and 520 kW above 240 km/h.
  - Maximum 8,400 rpm.
  - 913 MJ of energy per stint, the highest of the class (others 896-903 MJ).
  - Refuelling flow 22.825 MJ/s.
- Power-to-weight, Valkyrie vs the class:
  - Above 240 km/h: 1.981 kg/kW, the best (Porsche 1.998, BMW 2.035, Cadillac 2.046, Acura 2.057).
  - Below 230 km/h: 2.005 kg/kW, fourth of five (Cadillac 1.987 was best).
- The article says Le Mans had already shown the V12 Hypercar to be "draggy", and that it relies on a favourable top-end BoP. IMSA also added a sporting rule (Art. 2.2.3) that bars teams from commenting on BoP in public.
- Source for all of the above: [Motorsport.com BoP analysis](https://www.motorsport.com/imsa/news/2026-daytona-24-hours-bop-analysis-imsa-also-silences-teams/10789089/)
- Post-race verdict: the Valkyrie "seems not to like high-speed tracks", and its pace was "equally disappointing" — [Motorsport.com analysis](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
- Later 2026 BoP moves: the Valkyrie got the biggest boost for Sebring. For Watkins Glen its minimum weight dropped to 1,020 kg, below the usual 1,030 kg floor — [Motorsport.com Watkins Glen BoP (via search summary)](https://au.motorsport.com/imsa/news/imsa-bop-update-for-watkins-glen-who-has-an-advantage/10832536/)
- Car basics: 6.5-litre V12 that revs to 11,000 rpm in road form, capped at 500 kW (680 bhp) under Hypercar/GTP rules. It is the only V12 and only road-derived hypercar in the field — [Aston Martin](https://www.astonmartin.com/en-us/our-world/news/2026/1/19/aston-martin-valkyrie-begins-second-season-of-racing-with-historic-rolex-24-at-daytona-quest)

**Brakes**
- Daytona has 5 braking zones per lap and rates 3 on Brembo's 1-5 difficulty scale.
- The hardest stop is Turn 1: 320 → 130 km/h at about 3 g in a GTP car (about 2 g in GTD).
- GTP carbon discs reached about 900 °C at times, against a normal operating range of 200-700 °C. Turns 1, 3 and the chicane (Turn 9, the Bus Stop) are where discs glow.
- The 2025 winner made "nearly 4,000" brake applications over 781 laps.
- Source: [Brembo](https://www.brembo.com/en/motorsport/wec/imsa)
- A Brembo manager estimated that a GTP car on carbon/carbon brakes "might use 50% of the pad" over 24 hours at Daytona. Brembo-equipped GT teams usually finish on two sets of pads — [Grassroots Motorsports (via search summary)](https://grassrootsmotorsports.com/articles/imsa-gtp-brakes/)

**Gearbox**
- LMDh cars share the spec Xtrac P1359 seven-speed transverse gearbox with the MGU (the hybrid motor-generator unit) integrated, rated to 585 kW. Each manufacturer homologates its gear ratios — [Autosport (via search summary)](https://www.autosport.com/imsa/news/inside-the-spec-hybrid-spine-of-lmdh-cars/10412541/)
- The Valkyrie is an LMH car, so it is not bound by the LMDh spec gearbox. I found no source on its gearbox or ratios.

### Inferences
- The Valkyrie's 2026 deficit was entirely in S2 and S3; it matched the field in S1. Note that Al Kamel does not publish where the sector lines are. Judging by sector durations and pit-lane effects:
  - S3 contains the pit entry (in-laps show S3 of about 1:25).
  - S1 contains the pit exit (out-laps show S1 of about 47 s).
  - S2 and S3 therefore most likely hold the NASCAR-banking runs, the back straight and the Bus Stop.

  Together with the lowest median trap speed despite the best top-end power-to-weight, this indicates a drag problem, not a power problem (inference). [SIM] In iRacing the BoP is different, but the same physics argument applies: at Daytona, minimum-drag trim on the banking is worth more than infield downforce for an LMH car that is already draggy.
- GTP cars run about 44 km/h faster than GTD at the trap, and about 27 km/h faster than LMP2 (computed medians). The "about 200 mph GTP vs over 170 mph GTD on the banking" figure in race reports matches the timing data.
- [SIM] With 5 braking zones and one 3 g stop at T1, brake wear should not be a real constraint over 24 hours (Brembo's roughly 50%-of-pad estimate). Brake cooling matters for temperature control, not for wear life. Turn 1 at the end of the tri-oval is where lock-ups and cold-brake errors happen, especially after a caution or a stop.

### Gaps
- No public source gives GTP ride heights, banking compression loads, spring/damper settings or rake for Daytona. The only setup guidance found is NASCAR-oriented: run the softest springs and lowest ride height that do not bottom on the banking, because bottoming adds drag — [Virtual Race Car Engineer (via search summary)](https://www.virtualracecarengineer.com/daytona-superspeedway-setup-guide/). It is not GTP-specific.
- No public gear-ratio data for any GTP car at Daytona.
- No Daytona-specific aero/drag figures for the Valkyrie beyond the "draggy" characterisation and the trap-speed evidence above.
- The location of the speed trap is not stated in the timing CSV.

---

## 2. Conditions: January temperatures, the night, dew and fog, tyre pressures and compounds, how lap times evolve

### Takeaway
Conditions vary hugely between years. The 2025 race had an air temperature of 46 °F and a track of 47 °F at dawn, with air below 50 °F for about 11 hours. The 2024 race never dropped below about 69 °F. Every year, the track falls 25-45 °F from the start to dawn and then climbs 30-40 °F between about 08:00 and 13:40 Sunday. The race therefore finishes on the hottest track of the event. In 2026, overnight humidity of about 90% produced fog and a record 6 h 33 min caution. Lap times tend to be quickest in the final hours on a warm, rubbered track, except when the end is very hot. Several cars faded in the heat at the end of 2026.

### Cited Findings
**Official weather, race window, computed from the IMSA Weather CSVs**

| Year | Air low | Air high | Track low | Track high |
|---|---|---|---|---|
| 2025 (cold) | 46.4 °F, Sun 04:12 | 64.6 °F | 46.8 °F, Sun 06:23 | 94.3 °F, Sun 13:35 |
| 2026 (warm, humid) | 59.9 °F, Sun 06:25 | 83.5 °F, Sun 13:23 | 62.2 °F, Sun 06:17 | 95.2 °F, Sat 14:19 |
| 2024 (warm) | 68.8 °F | 83.7 °F | 69.3 °F, Sun 07:01 | 103.3 °F, Sun 13:38 |
| 2023 (mild) | 62.8 °F | 79.3 °F | 64.8 °F, Sun 06:15 | 97.7 °F, Sun 13:33 |

- 2025 details: air was below 50 °F from Sat 21:10 to Sun 08:28. Hourly track temperature ran 88 °F at 13h, 67 °F at 17h, 56 °F at 20h, 51 °F at 00h, 47-48 °F from 03h to 07h, 53 °F at 08h, 78 °F at 10h and 91 °F at 12h — [2025 Weather CSV](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/26_Weather_Race.CSV)
- 2026 details: overnight humidity was 87-91% from 20h to 08h. Hourly track temperature ran 92 °F at 13h, 73 °F at 18h, 66 °F at 00h, 62-63 °F from 05h to 07h, 64 °F at 08h, 76 °F at 10h and 90 °F at 12h — [2026 Weather CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/26_Weather_Race.CSV)
- 2024 details: track 85-92 °F in the opening hours, 70 °F at 03h-07h, 85 °F at 11h, 96 °F at 12h, 102 °F at 13h — [2024 Weather CSV](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/26_Weather_Race.CSV)
- 2023 details: [2023 Weather CSV](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/26_Weather_Race.CSV)
- IMSA's 2025 race report noted track temperature fell "more than 35 degrees" from the start to the night stint — [IMSA (via search summary)](https://www.imsa.com/news/2025/01/25/competitive-frantic-and-fast-six-hours-in-the-books-at-63rd-rolex-24/)
- Ambient and track temperatures at Daytona can range from the low-to-mid 30s °F up to the 70s ambient and the 80s on track — [Racer, "Solving GTP's cold tire conundrum" (2023, via search summary)](https://racer.com/2023/09/16/solving-gtps-cold-tire-conundrum/)
- An older example of the cold: the 2022 race started at 46 °F on Florida's coldest day in four years — [Pittsburgh Post-Gazette via PressReader (via search summary)](https://www.pressreader.com/usa/pittsburgh-post-gazette/20220130/282243783987441)

**Fog, 2026**
- The full-course yellow (FCY) for fog ran from 00:45:32 to 07:18:58 local, 6:33:25.7 long. Lap 369 to lap 488 (leader) ran under yellow — [2026 Flags CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV)
- It was the longest caution in Rolex 24 history — [NBC Sports](https://www.nbcsports.com/motor-sports/news/2026-rolex-24-results-porsche-roger-penske-motorsport-three-peat-felipe-nasr-win-imsa-daytona-international-speedway)
- Fog hung around until after 9 a.m. — [Sportskeeda (via search summary)](https://www.sportskeeda.com/nascar/news-how-2026-rolex-24-daytona-end-longest-caution-race-history)
- The 2026 race was described as one of the warmest in recent memory, and one of the most humid — [Frontstretch (via search summary)](https://frontstretch.com/2026/01/25/2026-rolex-24-at-daytona-update-the-soup-enters-in-hour-12/)

**Tyre compounds by temperature and time of day**
- 2023 (first GTP year):
  - Two Michelin compounds: SHT (soft high-temperature) and SLT (soft low-temperature).
  - SLT was allowed only between 7 p.m. and 8 a.m., and 9 of the 21 race sets had to be SLT.
  - Michelin's Hans Emmel: "Once you get to the SLT, they're not going to worry about using those up because you can't finish the race on those."
  - [Sportscar365, Jan 2023](https://sportscar365.com/imsa/iwsc/double-stinting-tires-adds-variable-to-gtp-race-strategy/)
- Nick Tandy (2023): the race ends on the hot soft, with teams switching to the cold-spec tyre at night. There is "a balance shift between the two tyres." Cars that struggle to get energy into the fronts may struggle on the colds, and cars hard on rear tyres may struggle on the hots. Pace could change "quite dramatically depending on the tyres we're on." Filipe Albuquerque called the tyres "very slippery getting out of the pits." Helio Castroneves spun in the pit lane in Friday practice — [Autosport, Jan 2023](https://www.autosport.com/imsa/news/tandy-night-pace-could-fluctuate-dramatically-in-daytona-24-hours/10425510/)
- 2024: teams chose between two compounds, usually called medium and soft. Many found the medium worked better in the cool overnight temperatures — [Racer, Jan 2024 (via search summary)](https://racer.com/2024/01/27/tire-limits-force-rethinks-on-rolex-24-strategy)
- 2025: Michelin offered a medium for warmer conditions and a soft for cooler phases — [Porsche Newsroom 2025 preview (via search summary)](https://newsroom.porsche.com/en_US/2025/motorsport/porsche-imsa-weathertech-sportscar-championship-24-hours-of-daytona-preparation-38457.html). The soft was available until 10 a.m. — [IMSA (via search summary)](https://www.imsa.com/news/2025/01/25/competitive-frantic-and-fast-six-hours-in-the-books-at-63rd-rolex-24/)
- 2026: Michelin's new Pilot Sport Endurance range (Soft, Medium and Hard) made its competitive debut at the Rolex 24.
  - Aims: better warm-up, because tyre warmers are banned in both WEC and IMSA, plus improved wear and consistency. Michelin estimates a 3-5 s gain on the first lap versus the old tyre.
  - Matthieu Bonardel (Michelin): Hypercars have gained "a second per lap each year by optimizing tire usage."
  - [Sportscar365](https://sportscar365.com/lemans/wec/michelin-unveils-2026-hypercar-gtp-tire/)
- Drivers said the new tyre was "noticeably easier to get up to temperature" and robust enough to double-stint — [Sportscar365/IMSA (via search summary)](https://sportscar365.com/lemans/wec/michelin-unveils-2026-hypercar-gtp-tire/). Teams also tested a softer compound for the colder night — [IMSA (via search summary)](https://www.imsa.com/news/2026/01/15/sustainability-range-set-to-highlight-michelins-new-gtp-tire/)

**Cold-tyre out-laps (computed)**
- Method: for each GTP out-lap under green, I compared that lap's S2+S3 time (S1 is skipped because it contains the pit exit) with the same car's median S2+S3 on clean laps in the same race hour. The result is the time the out-lap lost in those two sectors.
  - 2025, coldest hours (H16-H20, about 05:40-10:40 local, track 47-60 °F): out-laps lost about **10-12 s** in S2+S3, and the second lap was still 1.2-2.0 s slow.
  - Warm hours of every year: out-laps lost about 3-6 s, and the second lap 0.3-0.8 s.
  - 2026 nights (track about 63-66 °F): losses of 4-7 s.
- This mixes stops with and without tyre changes, so it understates the new-tyre effect — [2025 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV); [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Earl Bamber (2023): "Our out-lap performance is really slow, so it's a bit of a catch-22 of how much you gain on the out-lap versus how much you lose" — [Sportscar365](https://sportscar365.com/imsa/iwsc/double-stinting-tires-adds-variable-to-gtp-race-strategy/)
- Earlier GTP cars were described as "an absolute handful on cold tires" — [Racer 2023 (via search summary)](https://racer.com/2023/09/16/solving-gtps-cold-tire-conundrum/)

**Lap-time evolution by race hour (computed, median clean green GTP lap)**
- 2024 (warm night):
  - H1 1:37.56; H2-H12 1:38.2-1:38.9; H13-H19 1:37.8-1:38.3.
  - Fastest at the end: H20-H24 1:37.25-1:37.50 (H24 1:37.25), even with the track at 96-103 °F — [2024 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- 2023: H1 1:37.95; mid-race 1:38.4-1:39.3; final three hours 1:37.19-1:37.41 — [2023 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- 2025 (cold night):
  - H1 1:38.96; H2-H10 1:38.8-1:39.2.
  - Cold night H13-H18 1:38.37-1:39.05: no big gain from the cold.
  - H23 1:38.22, H24 1:37.98 — [2025 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- 2026:
  - H1 1:38.40; H2-H12 1:38.7-1:39.7.
  - First green hour after the fog (H18, track about 63-69 °F): 1:37.87.
  - Then slower as the track heated: H19-H21 1:38.07-1:38.21, H22-H24 1:38.40-1:38.56 (track 84-93 °F) — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- 2026 manufacturer trends:
  - Acura's ARX-06 was strong at night but faded as temperatures rose.
  - The #7 Porsche gained only 0.202 s per lap in the final 2 h 15 min sprint, against its full-race average. The #31 Cadillac gained 0.399 s and the BMWs about 0.37 s.
  - [Motorsport.com](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
- Jack Aitken on the end of the 2026 race: "both Felipe and I were struggling with tires and the heat" — [Yahoo/Motorsport.com (via search summary)](https://ca.sports.yahoo.com/news/another-close-rolex-24-defeat-221339872.html)
- In GTD, Mattia Drudi said the #27 Heart of Racing Vantage lost pace when the track warmed up in the final hour — [Aston Martin](https://www.astonmartin.com/en/our-world/news/2026/1/25/vantage-begins-imsa-season-with-brilliant-double-podium-finish-in-rolex-24-at-daytona)

### Inferences
- [SIM] Plan for three regimes:
  1. Hot start: track about 85-95 °F for the first 3 hours.
  2. A falling, then cold, night: the track bottoms out at about 06:00-07:00.
  3. A rapidly heating finish: about +30-40 °F between 08:00 and 12:00.

  The final 4-5 hours, where the race is decided, run on a warming-to-hot track. The finishing setup and compound should suit heat and rear-tyre preservation, not the night. Out-laps on the coldest track cost about 10 s; on a warm track about 3-6 s.
- [SIM] When the race ends hot, the best laps of the race tend to come in the last few hours (more rubber laid down, and the drivers pushing). Pace gained in the final stints is a weak indicator of balance, because the leaders often hold back.
- Fog and dew are a real-world risk at Daytona when overnight humidity is about 90%. In 2026 the fog cancelled about 6.5 hours of racing. iRacing does not simulate that.

### Gaps
- No public source on GTP tyre pressures: starting pressures, minimum-pressure rules or hot targets at Daytona. Tyre pressure management overnight is undocumented.
- I could not confirm the exact 2026 compound rules (which compounds were allowed at which hours) or whether a time window applied in 2026.
- No source specifically on morning dew/damp patches in a dry year.

---

## 3. Tyres: how many stints per set, degradation, what limits tyre life

### Takeaway
Tyre allocation forces double-stinting. A GTP car makes about 25-37 stops (roughly 30 full-fuel stints), but has only about 20-25 race sets. Drivers say degradation at Daytona is "pretty tough". It is worst in the heat of the day, so teams save fresh sets (by double- or triple-stinting) in the cool, under cautions and at night, then aim to single-stint the hot finish.

### Cited Findings
- 2023: 21 race sets, out of 33 for the Roar and the race combined (down from 48 in 2022). Up to 30 full-fuel stops were expected, and teams were expected to "regularly double stint". Approaches included alternating left and right sides, or setting aside a used set. Emmel expected teams to save fresh SHT sets under cautions so they could single-stint at the end, which he called the fastest approach. Nick Tandy said tyre wear is worst in the heat of the day, so teams want to "double or triple stint in the coolest conditions". Earl Bamber said degradation is "pretty tough" at Daytona — [Sportscar365, Jan 2023](https://sportscar365.com/imsa/iwsc/double-stinting-tires-adds-variable-to-gtp-race-strategy/)
- 2023: 33 sets for the weekend and 21 for the race; teams "will have to double-stint" — [Autosport/Tandy](https://www.autosport.com/imsa/news/tandy-night-pace-could-fluctuate-dramatically-in-daytona-24-hours/10425510/)
- 2024: 21 sets for qualifying and the race. Stints of about 50 minutes leave teams about eight stints short. Rain tyres don't count. Michelin told **GT** teams not to double-stint right-side tyres because of the load on the banking — [Racer, Jan 2024 (via search summary)](https://racer.com/2024/01/27/tire-limits-force-rethinks-on-rolex-24-strategy)
- 2025: the IMSA GTP tyre bulletin lists 33 soft/medium sets for the event — [IMSA bulletin (via search summary)](https://www.imsa.com/wp-content/uploads/sites/32/2024/12/04/MMTB_IWSC_2025_04_Tire_Specifications_and_Allocations_GTP.pdf)
- 2026 allocation figures **conflict**. The search summary of the IMSA supplementary regulations gave 33 sets for the Roar and Rolex 24 combined and 25 for the Rolex 24 event, split as "GTP Soft - 12 sets, GTP Medium - 23 sets". Another 2026 report gives a race maximum of 20 sets — [IMSA 2026 SR (via search summary)](https://www.imsa.com/wp-content/uploads/sites/32/2026/01/15/2026-IMSA-Official-Schedule-and-SR-Daytona-24H-011426.pdf). Unverified.
- 2026, the Valkyrie: Ross Gunn expected "a lot of double stints early on in the race". He called understanding the new tyre's degradation "critical", and listed tyre degradation, kerb compliance (how the car rides the kerbs) and software as known weak areas — [Racer, Jan 2026 (via search summary)](https://racer.com/2026/01/16/Aston-Martin-Valkyrie-gearing-up-to-face-Daytona-competition-for-the-first-time)
- 2026 race: Motorsport.com linked the #93 Acura's stronger fastest-10% pace (versus its fastest-60% pace) to tyre-wear concerns — [Motorsport.com](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/). Aitken's late charge faded partly through tyre wear — [Yahoo (via search summary)](https://ca.sports.yahoo.com/news/another-close-rolex-24-defeat-221339872.html)

**Stint data (computed from official timing)**
- Full green fuel stints (a full stint between two stops with no caution laps) were remarkably consistent in every year:

  | Year | Median laps | Median minutes | Longest |
  |---|---|---|---|
  | 2023 | 29-31 | about 48-52 | 31 laps / 53 min |
  | 2024 | 28-29 | about 47-49 | 31 laps / 52 min |
  | 2025 | 28-30 | about 48-51 | 30 laps / 51.6 min |
  | 2026 | 29-31 | about 49-52 | 32 laps / 54.5 min (#6 and #7 Porsche) |

  [2026](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2025](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2024](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2023](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- With cautions in a stint, stints stretched to 33-55 laps. The 2026 maximum was 55 laps (#7 and #24), across the fog caution.
- Stops per car: 25-37. The 2026 winner #7 made 25 stops; the #60 Acura made 37.
- The median time in the pit lane for a stop was 1:28-1:31. The fastest pass through the pit lane (a drive-through with no stop) was about 0:45. A typical stop therefore had about 43-46 s stationary (inference).
- In-lap plus out-lap cost about 80 s against two racing laps. Example: #7 2026, in-lap 2:35.4 plus out-lap 2:01.7, against two laps of about 1:38.3 — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Stint length grew from the DPi era to GTP: GTP stints of 50 minutes to an hour, against 35-40 minutes for DPi — [Autosport](https://www.autosport.com/imsa/news/tandy-night-pace-could-fluctuate-dramatically-in-daytona-24-hours/10425510/)

### Inferences
- [SIM] About 30 laps per fuel stint is the real-world baseline. It is a useful check against iRacing's fuel model for the GTP cars. The Valkyrie's 913 MJ energy allowance was the largest of the class in 2026, though the extra range in a stint depends on consumption, which is not public.
- [SIM] Double-stinting is the norm. Triple-stinting appears only in cool conditions or across cautions. The real-world logic is:
  - Spend used sets during the cool night and under FCYs.
  - Keep fresh sets for the last 3-4 stints in the heat.
  - Expect the right-side tyres (loaded on the banking) to limit double stints. This is Michelin's stated GT concern, and it plausibly applies to GTP too.
- What limits tyre life at Daytona, from the sources: heat (Tandy), rear-tyre wear on the hot compound (Tandy), and banking load on the right side (Michelin, GT guidance). Cold graining or warm-up problems limit the cold out-laps.

### Gaps
- No public per-stint tyre-change logs. The timing data does not say which stops took tyres. Exact double/triple-stint counts for any GTP car, including the Valkyrie, are not public.
- No public numeric degradation figures (s/lap per stint) for the 2026 Michelin tyre at Daytona.
- No public data on tyre pressure strategy.

---

## 4. Multi-class traffic: how GTP drivers handle GTD and LMP2 at Daytona

### Takeaway
A GTP car laps any given GTD Pro or GTD car about every 11 laps (about 10 s per lap slower), and any given LMP2 car about every 24 laps (about 4 s per lap slower). With 36 GT cars and 13 LMP2 cars in 2026, that works out to roughly 3-4 overtakes per lap for a GTP car. Speed differences are largest on the banking: about 44 km/h over GTD and about 27 km/h over LMP2 at the trap. Race reports say passes happen mostly on the banking and on corner exits. The risk points are Turn 1 and the Bus Stop.

### Cited Findings
- 2026 field (computed): 11 GTP, 13 LMP2, 15 GTD Pro and 21 GTD (60 cars). The 2025 field had 12, 12, 15 and 22 — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Median green lap times (computed, 2026): GTP 1:38.7, LMP2 1:42.9, GTD Pro and GTD about 1:48.5-1:48.9. Median trap speeds: GTP 321.9 km/h, LMP2 294.5 km/h, GTD 277.7-278.3 km/h — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- GTP cars passed GTD trains on the banking at close to 200 mph, with GTD over 170 mph — [Rush Magazine 2025 race report (via search summary)](https://www.rushmagazine.co.uk/post/daytona-24-hours-2025-race-report)
- A spectator observed GTP cars catching GTD cars on the banking, sweeping past on the exit and cutting across toward pit entry, sometimes with less than a car length between them. This is a forum anecdote, not expert analysis — [Grassroots Motorsports forum (via search summary)](https://grassrootsmotorsports.com/forum/grm/live-thread-2024-rolex-24-at/261691/page7/)
- A low-reliability site claims GTP-to-GTD closing speeds of 30-40 mph and names Turn 1 and the Bus Stop as risk points — [Edvigo (via search summary; untraceable source, low confidence)](https://edvigo.com/autos-and-vehicles/porsche-sets-pace-rolex-24/). The timing data supports a gap of about 27 mph (44 km/h) at the trap on a typical lap.
- 2026 deciding battle: Nasr defended against Aitken through traffic in the final hour. Aitken tried an inside move with 21 minutes to go that did not stick. At the final stops (Nasr in with about 45 min to go, Aitken a lap later), they rejoined within 0.3 s while "battling through traffic" — [Racer Hour 24 (via search summary)](https://racer.com/2026/01/25/rolex-24-hour-24-nasr-and-porsche-penske-pull-off-a-three-peat)
- 2026 race control incident logs show where cars went off. Spins and off-courses clustered at Turn 1, Turn 3, Turn 5, Turn 6 and Turn 7, plus "Speedway 1/3/4" (the banked oval turns). Examples: "CAR 62 SPUN AT TURN...", "INCIDENT AT TURN 5", "CAR 18 SPUN AT SPW 1", "Penalty - Short Cut - Turn 7" — [2026 Flags/RC CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV)
- 2025: the #24 BMW ran in the top three for most of the race until the final hour. Contact with a Porsche then caused front bumper damage and a race-ending tyre rub — [NBC Sports (via search summary)](https://www.nbcsports.com/motor-sports/news/rolex-24-results-recap-porsche-penske-motorsport-roger-repeats-win-1-2-finish-felipe-nasr-campbell)
- 2026: the #6 Porsche had early contact with an LMP2 car. Kevin Estre: "we'll never know just how strong our 963 could have been without that incident." Porsche denied post-race that it had hurt the car — [Motorsport.com](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
- IMSA's FCY restart procedure, from the 2026 race control log:
  1. "All cars pack up."
  2. Pass-around (cars a lap down are allowed past the safety car).
  3. "Pits open prototype", then "pits open GT", then "pits open all cars".
  4. Final wave-by.
  5. Category split, then class splits "until T7", then green.
  - A typical caution lasted 15-25 minutes — [2026 Flags/RC CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV)
- An older Racer piece explains that "the equation changes radically" depending on which class pair is involved (written in the DPi/GTLM era, so only partly relevant) — [Racer 2022 (via search summary)](https://racer.com/2022/01/29/insight-the-art-and-science-of-handling-rolex-24-traffic)

### Inferences
- [SIM] Daytona is built for passing on the banking and on the exits of the infield onto the banking. A GTP car's speed advantage is so large there that a clean pass needs only a predictable line from the slower car.
- [SIM] The dangerous moments are:
  - Turn 1 braking at the end of the tri-oval: 320 → 130 km/h at 3 g. GTD cars brake much earlier, and a late dive is easy to misjudge.
  - The Bus Stop: a slow chicane after a long flat-out run, where cars stack up.
  - The infield hairpins (T3, T5, T6), where most 2026 spins were logged.
  - Pit entry and exit, which sit on the banked tri-oval and Turn 1.
- About 3-4 passes per lap is a useful figure for briefing drivers on concentration load (computed from class lap-time gaps and car counts).

### Gaps
- No engineer or driver interview found that names specific Daytona passing techniques (line through the Bus Stop, using the draft on the banking) for the current GTP era.
- The incident-location breakdown is from 2026 race control messages only and was not counted systematically.

---

## 5. The Heart of Racing / Valkyrie at Daytona 2025 and 2026, and how the other GTP teams won or lost

### Takeaway
2025: the Valkyrie did not race. 2026: on its Daytona debut the #23 finished 10th of 11 in GTP, 44 laps down. It lost about 20 minutes early with a trip behind the wall after three off-courses, and about 43 minutes in the final hour with a steering (or electrical) problem. Its race pace was about 1.0-1.3 s per lap off the leaders. Porsche Penske's #7 won in 2024, 2025 and 2026, each time by 1.3-2.1 s after a sprint at the end. In 2023 an Acura won.

### Cited Findings
**Valkyrie 2025**
- Aston Martin withdrew its single Heart of Racing Valkyrie entry from the 2025 Rolex 24 — [AOL/Autoweek (via search summary)](https://www.aol.com/finance/one-season-aston-martin-valkyrie-200400910.html)
- The IMSA debut was at Sebring in March 2025 (a top-ten finish) — [Aston Martin](https://www.astonmartin.com/en/our-world/news/2025/3/17/aston-martin-valkyrie-makes-solid-start-to-campaign-with-top-ten-finish-in-the-imsa-weathertech-sportscar-championship)
- 2025 season: seven top-tens from eight IMSA starts, and second overall at the 2025 Petit Le Mans — [Aston Martin](https://www.astonmartin.com/en-us/our-world/news/2026/1/19/aston-martin-valkyrie-begins-second-season-of-racing-with-historic-rolex-24-at-daytona-quest)
- Gunn, De Angelis, Riberas and Sørensen raced together at the 2025 Rolex 24 in GTD Pro (a Vantage) and retired early with a mechanical issue — [IMSA (via search summary)](https://www.imsa.com/news/2025/12/02/the-heart-of-racing-announces-2026-rolex-24-at-daytona-driver-lineup/)

**Valkyrie 2026**
- Line-up: Ross Gunn, Roman De Angelis, Alex Riberas, Marco Sørensen. All four made their GTP debut at Daytona. Team principal Ian James: "We've tested the car comprehensively around Daytona." Gunn: "we have our eyes on a finish and on trying to understand a bit more how the race flows in GTP on this track." James: "In IMSA, the name of the game is staying in the fight to the end" — [Aston Martin](https://www.astonmartin.com/en-us/our-world/news/2026/1/19/aston-martin-valkyrie-begins-second-season-of-racing-with-historic-rolex-24-at-daytona-quest)
- Before the race, the Valkyrie was the only GTP car without a winter performance update. Gunn flagged software, kerb compliance and tyre degradation — [Racer (via search summary)](https://racer.com/2026/01/16/Aston-Martin-Valkyrie-gearing-up-to-face-Daytona-competition-for-the-first-time)
- Result: 10th in GTP, 661 laps (winner 705), 44 laps down. Best lap 1:37.785, set on lap 15 — [2026 Results by Class](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
- After 18 hours it was 11th in GTP, 487 laps, 15 laps down — [NBC/IMSA hour-18 results PDF](https://nbcsports.brightspotcdn.com/2d/3b/8d8ad01d4040992e25e808df9a0c/2026-rolex-24-h18-05-results-by-hour-class-race-unofficial.PDF)
- Timeline from race control (local time):
  - 16:44: "Failure to adhere to the Controlled Powertrain Parameters - Warning" (a breach of IMSA's powertrain limits; a warning only).
  - 18:08 to 18:21: off course at T6, T3, then T6 again.
  - 18:22: behind the wall; returned 18:43. The pit time was 22:05 on lap 148.
  - 01:48: stopped on course at T7, under the fog caution, then continued.
  - 11:24: stopped at T6 and continued.
  - 12:32: "continuing slowly" from Speedway Turn 3; behind the wall 12:33; returned 13:16. The pit time was 46:54.
  - [2026 Flags/RC CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV); [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- The cause of the garage time is **disputed**:
  - Live reports cite a steering problem in the final hour — [Daily Sportscar Hour 23 (via search summary)](https://www.dailysportscar.com/2026/01/25/rolex-24-hour-23-will-the-whelen-cadillac-spring-a-late-surprise.html); [Racer (via search summary)](https://racer.com/2026/01/25/persistence-pays-off-for-george-kurtz-and-crowdstrike-racing-by-apr-in-lmp2-andlauer-heinrich-celebrate-first-gtp-wins)
  - IMSA's post-race piece cites garage time for an electrical issue, and calls the finish "a healthy achievement" — its second 24-hour finish in seven months — [IMSA (via search summary)](https://www.imsa.com/news/2026/02/12/strong-podium-vantage-point-for-aston-martin-in-daytona/)
  - These may be two separate stops.
- Pace (computed): the Valkyrie's clean-lap median was within 0.2 s of the field in hours 1-2. It was then 0.5-1.5 s slower for most of the race, and 2.5 s slower in hour 24.
- Stints and drive time (computed):
  - Full green stints: 29 laps median (31 maximum), about 51 min median.
  - 29 stops and 14 driver stints. The longest driver stint was 38 laps / 2.19 h (Sørensen).
  - Approximate drive time: Gunn 7.49 h, De Angelis 6.17 h, Sørensen 5.24 h, Riberas 5.15 h.
  - [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Later in 2026, the #23 finished fifth at Petit Le Mans — [search summary of IMSA coverage](https://speedsport.com/sports-cars/imsa/imsa-gtp-lamborghini-aston-martin-coming-on-strong/) (low confidence on attribution)
- December 2026 IMSA test at Daytona (the first event of the 2027 season), best GTP times per session:
  - Session 2: #23 was 8th of 9 with 1:37.474, +0.614 s to #40 Cadillac's 1:36.860.
  - Session 3 (night): #23 was 3rd with 1:37.423, +0.189 s to #24 BMW's 1:37.234.
  - Test BoP, fuel and run plans are unknown, so these times are not predictive.
  - [Al Kamel 2027 season, Daytona test Session 2](https://imsa.results.alkamelcloud.com/Results/27_2027/00_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202612101330_Session%202/05_Results%20by%20Class_Session%202.PDF); [Session 3](https://imsa.results.alkamelcloud.com/Results/27_2027/00_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202612101900_Session%203/05_Results%20by%20Class_Session%203.PDF)

**Other GTP teams**
- **2026**:
  - Result: #7 Porsche Penske (Nasr, Andlauer, Heinrich) won by 1.569 s from #31 Cadillac Whelen/Action Express (Aitken, Bamber, Vesti, Zilisch). #24 BMW WRT third (+21.386 s). #6 Porsche fourth. Nine GTP cars finished on the lead lap (705 laps). #10 WTR Cadillac was the only GTP retirement (629 laps, not running) — [2026 Results by Class](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
  - The #31: stripped of pole; Aitken given a drive-through for a jump start; lost the lead lap when Zilisch left the pits under a red light; regained it at the eighth of nine cautions with about 4 h to go. Motorsport.com argues Porsche's dominance partly reflects the #31 being out of position. BMW needed late setup changes after balance problems in testing — [Motorsport.com](https://www.motorsport.com/imsa/news/2026-rolex-24-analysis-was-porsche-really-that-superior/10793597/)
  - The #7 ran three drivers: Nasr 9.63 h, Andlauer 9.14 h, Heinrich 5.24 h (computed). It made the fewest stops of the leaders (25) — [2026 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
  - The win completed a Porsche Penske hat trick of Rolex 24 victories — [NBC Sports](https://www.nbcsports.com/motor-sports/news/2026-rolex-24-results-porsche-roger-penske-motorsport-three-peat-felipe-nasr-win-imsa-daytona-international-speedway)
- **2025**:
  - Result: #7 Porsche (Vanthoor, Tandy, Nasr) beat #60 MSR Acura by 1.335 s. #6 Porsche third (+4.423 s). 781 laps. Retirements: Lamborghini SC63 (34 laps), #40 WTR Cadillac (245 laps), #5 Proton Porsche (352 laps). #93 Acura lost 40 laps and #31 Cadillac 50 laps — [2025 Results by Class](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
  - The #24 BMW was in the top three until final-hour contact with a Porsche — [NBC Sports (via search summary)](https://www.nbcsports.com/motor-sports/news/rolex-24-results-recap-porsche-penske-motorsport-roger-repeats-win-1-2-finish-felipe-nasr-campbell)
- **2024**: #7 Porsche (Cameron, Nasr, Campbell, Newgarden) beat #31 Cadillac by 2.112 s. Five GTP cars on the lead lap (791 laps). #01 Cadillac out at 423 laps; #10 WTR Acura out at 601 laps — [2024 Results by Class](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
- **2023** (the GTP debut): #60 MSR Acura (Blomqvist, Braun, Castroneves, Pagenaud) beat #10 WTR Acura by 4.190 s. #01 Cadillac third. The new hybrid cars had long stops:
  - #7 Porsche: 34 laps down after stops of 32 and 29 minutes.
  - #6 Porsche: not running at the finish.
  - #25 BMW: a 1 h 08 min stop.
  - #31 Cadillac: a 27-minute stop.
  - (Stop lengths computed from timing; causes not sourced here.) — [2023 Results by Class](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF); [2023 Time Cards CSV](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)

### Inferences
- The Valkyrie's real 2026 Daytona story had three parts:
  1. A clear straight-line deficit on the banking, from drag, despite favourable top-end BoP.
  2. An early cluster of off-course moments at dusk (18:08-18:21, track falling through about 73-80 °F), before a 20-minute garage visit. This fits the balance and kerb-compliance issues Gunn had flagged (inference; the cause is not published).
  3. A late mechanical failure.

  [SIM] For an iRacing Valkyrie, the lesson is to prioritise drag reduction and stability over kerbs in the infield, and to be cautious at dusk, when the track cools quickly.
- Winners in the GTP era ran clean races (computed). None of the 2023-2026 winners had a pit or garage stop longer than about 3.5 minutes. The #7's two 3:03-3:11 stops in 2026 came under the fog caution, and the #60 had one 3:31 stop in 2023. They had the fastest or near-fastest average pace, and they won the final sprint by track position at the last stops. The margin was 1.3-2.1 s in 2024-2026.

### Gaps
- No direct post-race quotes from Gunn, De Angelis, Riberas, Sørensen or Heart of Racing engineers about the 2026 race were retrievable.
- I could not confirm the exact Valkyrie failure (steering vs electrical) or what caused the dusk off-course moments.
- The causes of the 2024-2026 GTP retirements (#10 WTR 2026, #40 and #5 in 2025, #01 and #10 in 2024) were not found.

---

## 6. Race shape: how often full-course yellows happen, how races are decided, common reliability failures

### Takeaway
A normal GTP-era Rolex 24 has 14-15 full-course yellows, about 4-5 hours under yellow (17-20% of the race) and roughly 20 minutes per caution. Three of four races (2023-2025) had a caution in the final hour, which reset the field for a 27-39 minute sprint. 2026 was the outlier: 9 cautions, including the 6 h 33 min fog caution (8 h 49 min under yellow in total, 37%), and a 2 h 17 min green run to the flag with no late caution. Margins of victory were 1.3-4.2 s.

### Cited Findings
**Caution statistics (from the official Flags Analysis reports)**

| Year | Cautions | Time under caution | Laps | Final green run | Winning margin |
|---|---|---|---|---|---|
| 2023 | 14 | 4:20:24 (18.1%) | 783 | 27.4 min, from 13:14:56 | 4.190 s |
| 2024 | 15 | 4:09:29 (17.3%) | 791 | 30.5 min, from 13:09:41 | 2.112 s |
| 2025 | 14 | 4:45:44 (19.8%) | 781 | 39.2 min, from 13:01:55 | 1.335 s |
| 2026 | 9 | 8:49:21 (36.7%) | 705 | 2 h 17 min, from 11:24:41 | 1.569 s |

- 2023: the 03:51/03:52 entries are one period. There were five cautions in the final 3.5 hours (10:02, 10:54, 11:45, 12:10, 12:49 and 13:07) — [2023 Flags Analysis](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/25_FlagsAnalysis_Race.PDF)
- 2024: the last caution ran 12:50-13:09 — [2024 Flags Analysis](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/25_FlagsAnalysis_Race.PDF)
- 2025: the last caution ran 12:41-13:01 — [2025 Flags Analysis](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/25_FlagsAnalysis_Race.PDF)
- 2026: the fog caution alone ran 00:45-07:18 (6:33:26). The last caution ran 11:06-11:24 — [2026 Flags CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV)
- Caution length: most cautions in all four years lasted 15-25 minutes. Some short ones lasted 6-7 minutes (2023 12:10, 6:41; 2024 01:28, 6:35; 2025 02:13, 7:17). There are frequent back-to-back cautions with green runs of under 5 minutes in between (2024 18:41, 1:08 green; 2025 21:10, 0:28 green; 2025 08:18, 1:29 green) — Flags Analysis PDFs above.
- 2026 caution causes (race control):
  - Two lap-1/2 cautions.
  - #62 Ferrari spin and debris at T3/T5 (15:46).
  - An incident at T5 (16:36).
  - A caution after #81 went off at T3 (18:48).
  - #73 flat tyre and debris at T1 (22:04).
  - Fog (00:45).
  - #18 LMP2 spun and stopped at Speedway T1 (08:57).
  - 11:06, cause not shown.
  - [2026 Flags/RC CSV](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/25_FlagsAnalysisWithRCMessages_Race.CSV)
- Nick Tandy (2023): being fast at the end of the race is the priority, because frequent cautions allow catch-up — [Autosport](https://www.autosport.com/imsa/news/tandy-night-pace-could-fluctuate-dramatically-in-daytona-24-hours/10425510/)
- Final hour 2026: the final pit cycle came with about 45 minutes to go, and the winner held track position through traffic — [Racer (via search summary)](https://racer.com/2026/01/25/rolex-24-hour-24-nasr-and-porsche-penske-pull-off-a-three-peat)
- 2025: a series of overnight cautions broke up the rhythm of the race. Porsche Penske held the top two places at three-quarter distance — [NBC Sports (via search summary)](https://www.nbcsports.com/motor-sports/news/rolex-24-results-recap-porsche-penske-motorsport-roger-repeats-win-1-2-finish-felipe-nasr-campbell)

**Reliability (from results and timing)**
- GTP retirements: 2023 #6 Porsche; 2024 #01 Cadillac and #10 Acura; 2025 Lamborghini SC63, #40 Cadillac and #5 Porsche; 2026 #10 Cadillac.
- Cars that lost 30 or more laps in the garage but finished: 2023 #7 Porsche, #25 BMW and #31 Cadillac; 2025 #93 Acura and #31 Cadillac; 2026 #23 Valkyrie.
- Sources: Results by Class PDFs for [2023](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2024](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2025](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF), [2026](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/05_Results%20by%20Class_Race_Official.PDF)
- No Daytona-specific failure causes were found in accessible sources.

### Inferences
- [SIM] Expect about 14 cautions in a normal Daytona 24 (iRacing's caution rules differ). The real-world strategic rule: a caution about every 1.5-2 hours, each about 20 minutes long. Pitting under yellow saves about 60-80 s against a green stop, so teams time fuel windows around likely cautions, and the race is effectively reset several times. The winner needs to be on the lead lap, have tyres and fuel for a 30-40 minute sprint, and be fast in the heat at the end.
- In a long green run to the finish (2026), the final pit cycle (about 45 min to go) decides track position. Fresh-tyre pace in the heat and traffic management then decide the result.
- Reliability, not pace, decides most non-winners: in every GTP-era race, at least two GTP cars lost 30+ laps or retired.

### Gaps
- Root causes of most GTP reliability failures at Daytona 2023-2026 (hybrid systems, gearbox, suspension) were not found in accessible sources.
- I did not reconcile the IMSA "caution" count with media totals. Media may count differently, for example counting the 2023 03:51/03:52 double entry as two.

---

## 7. Driver stint limits, rotation and fatigue management

### Takeaway
IMSA's Rolex 24 drive-time rules (latest version found: 2024) are:
- a minimum drive time per driver (two hours for GTP, per a 2024 source);
- a maximum of 13 hours per driver in total;
- a maximum of 4 hours in any 6-hour period.

Drive time follows the driver, not the car. Real teams usually triple- or quadruple-stint drivers: driver stints of 60-110 laps, about 2-3.5 hours of racing including cautions. Porsche Penske won 2025 and 2026 with only three drivers, two of whom drove about 9-9.6 hours each.

### Cited Findings
- 2024 pre-race notes: minimum drive time for GTP and GTD Pro is two hours. No driver may drive more than 13 hours in total, or more than four hours in any six-hour period — [Racer, Jan 2024 (via search summary)](https://racer.com/2024/01/27/rolex-24-at-daytona-pre-race-news-and-notes/)
- Hours follow the driver, not the car. A driver in two cars who misses the minimum in one car gets the other car disqualified — [search summary citing IMSA/Motorsport coverage (via search summary)](https://au.motorsport.com/imsa/news/fri-rolex-my-24-lexus-driver-kyle-kirkwood-is-always-prepared-to-run-24-hours-even-twice/10690640/)
- The cap was described as 14 hours in an earlier era (2016) — [Frontstretch 2016 (via search summary)](https://frontstretch.com/2016/12/16/imsa-unveils-new-drive-time-rules)
- 2026 drive-time changes applied to Bronze-rated (amateur) drivers in GTD Pro (3.5 h minimum for the Rolex 24 only), not to GTP — [Racer, Jan 2026 (via search summary)](https://racer.com/2026/01/22/imsa-tweaks-drive-time-requirements-for-gtp-pro-bronze-drivers-at-rolex-24); [Sportscar365 (via search summary)](https://sportscar365.com/imsa/iwsc/bronze-gtd-pro-drive-time-reduced-for-rolex-24/)
- IMSA has penalised Rolex 24 drive-time breaches after the race in the past (the details and year were not verified) — [Speedway Digest (via search summary)](https://speedwaydigest.com/index.php/news/racing-news/47962-imsa-announces-drive-time-penalties-from-rolex-24)

**Actual drive time of winners and of the Valkyrie (computed by summing each driver's lap times, so it includes caution laps and in/out-lap pit time; official track time is about 5% lower)**

| Car | Year | Drivers | Approximate hours |
|---|---|---|---|
| #7 Porsche | 2026 | 3 | Nasr 9.63, Andlauer 9.14, Heinrich 5.24 |
| #7 Porsche | 2025 | 3 | Nasr 8.90, Tandy 8.75, L. Vanthoor 6.35 |
| #7 Porsche | 2024 | 4 | Nasr 9.33, Campbell 7.26, Cameron 4.07, Newgarden 3.32 |
| #60 Acura | 2023 | 4 | Blomqvist 7.30, Pagenaud 6.67, Braun 6.20, Castroneves 3.86 |
| #23 Valkyrie | 2026 | 4 | Gunn 7.49, De Angelis 6.17, Sørensen 5.24, Riberas 5.15 |

- Driver stints per car were 9-16 over 24 hours. Longest single driver stints by year:
  - 2025: about 2.0-2.95 h (for example Tandy 83 laps / 2.67 h; Dixon 96 laps / 2.95 h).
  - 2024: up to about 3.3 h (Derani 109 laps).
  - 2026: up to about 4.2 h, inflated by the fog caution (for example Ohta 88 laps / 4.04 h; Dixon 77 laps / 4.23 h).
- The Valkyrie made 14 driver changes; its longest driver stint was only 2.19 h.
- Source for the table and stint figures: Time Cards CSVs for [2026](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2025](https://imsa.results.alkamelcloud.com/Results/25_2025/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202501251340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2024](https://imsa.results.alkamelcloud.com/Results/24_2024/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202401271340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV), [2023](https://imsa.results.alkamelcloud.com/Results/23_2023/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202301281340_Race/24_Hour%2024/23_Time%20Cards_Race.CSV)
- Official 2026 Drive Time report example: Scott Dixon (#60) logged 7:54:11 of track time plus 22:52 in the pits over 34 stints. During the fog caution the #60 made many short pit visits (01:02-03:12) before a 2 h 02 min stint from 03:12 to 05:14 — [2026 Drive Time PDF](https://imsa.results.alkamelcloud.com/Results/26_2026/02_Daytona%20International%20Speedway/01_IMSA%20WeatherTech%20SportsCar%20Championship/202601241340_Race/24_Hour%2024/20_Drive%20Time_Race.PDF)
- NBC covered Nasr and Porsche Penske's three-driver "ironman" challenge at Daytona — [NBC Sports (via search summary)](https://www.nbcsports.com/motor-sports/news/rolex-24-ironman-felipe-nasr-porsche-penske-motorsport-three-driver-challenge-at-daytona-imsa)

### Inferences
- [SIM] The real-world template for a four-driver Valkyrie line-up:
  - Each driver does two to three fuel stints at a time (about 1.6-2.6 h).
  - Rotate so no one exceeds 4 h in any 6 h. Under IMSA rules this is binding when one driver triple-stints, then gets back in.
  - Give the two strongest drivers the final 4-5 hours (the heat and the sprint). Porsche's #7 put Nasr in for the finish in both 2025 and 2026.
- Real teams treat night stints as normal-length (double/triple) stints. The fatigue lever is the gap between a driver's stints, not shorter stints. Porsche's three-driver wins show that two drivers can each handle about 9-10 h.
- iRacing has its own fair-share and driver-swap rules. IMSA's 4-in-6 rule is a useful fatigue guide even where the sim does not enforce it.

### Gaps
- No 2025 or 2026 IMSA source text for the GTP minimum and maximum drive times was retrievable: imsa.com supplementary regulations PDFs were blocked. The two-hour minimum / 13-hour maximum / 4-in-6 figures are from a 2024 report and may have changed.
- No public detail on rest protocols (sleep scheduling, physio, nutrition) from GTP teams at Daytona.
