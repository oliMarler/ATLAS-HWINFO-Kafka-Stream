# Driving technique: Daytona road course (Rolex 24 layout) in a GTP/Hypercar, real and iRacing

*Scope note for the report writer: the best corner-level detail available comes from (a) two narrated Daytona Prototype laps from 2011 (Ryan Dalziel, Mark Patterson), which use the same 3.56-mile layout but an older, lower-downforce car; (b) 2025-26 IMSA driver quotes on the rebuilt Bus Stop; and (c) sim guides (iRacing, Coach Dave Academy, a Le Mans Ultimate guide, a FUSION Racing guide). TrackTitan's GTP braking-point pages returned HTTP 403 and could not be read. Two of the sim guides contain clear factual errors (flagged where used). Metric conversions in brackets are mine.*

**Correction to the brief:** the Aston Martin Valkyrie AMR-LMH is **not a hybrid**, in real life or in iRacing. It runs a 6.5 L naturally aspirated Cosworth V12 (500 kW) with no hybrid system ([Wikipedia](https://en.wikipedia.org/wiki/Aston_Martin_Valkyrie_AMR-LMH); [Coach Dave Academy Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/)). Hybrid deployment advice therefore does not apply to the reader's car (see section 5).

## 1. Corner by corner, in lap order

### Takeaway
Daytona's road course is anticlockwise, 12 turns, 3.56 mi, and splits into a slow, low-grip infield (T1 to T6, where lap time is made through braking, rotation and traction) and a flat-out oval with two huge braking zones (T1 from about 195-200 mph and the Bus Stop from about 185 mph). The sources agree that the exit of T6 onto the banking and the Bus Stop matter most for lap time; for prototypes, kerb strikes are the main risk because of low ride height, and since 2025 the real Bus Stop kerbs are raised and can damage the floor, while iRacing's Bus Stop dates from a 2021 scan.

### Cited Findings

**Layout and numbering**
- The layout is 3.56 mi, 12 turns, anticlockwise, with 31° oval banking; the approach to T1 is on the 18° tri-oval banking — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/). The FUSION Racing iRacing guide wrongly calls the track clockwise and T1 a right-hander, and labels the West Horseshoe "Turn 7" and the Bus Stop "Turns 9-10", so its corner numbers should not be trusted — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- iRacing's own article describes the road course as 12 turns over 3.65 mi (iRacing's figure; most sources give 3.56) — [iRacing, IMSA Reality Check: Daytona](https://www.iracing.com/imsa-reality-check-daytona/).
- **Naming conflict:** the brief calls T2 "the Kink". The 2011 driver guides call the fast left-hander T4 "the Kink" instead, and describe T2 as a short right-left direction change by the pit-exit wall — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel); [Mark Patterson, The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Brembo (the GTP brake supplier) rates Daytona as "moderate to lite braking", with six braking zones; T1 and the Bus Stop are the main ones — [The Brake Report](https://thebrakereport.com/brembo-stops-everything-at-daytona/).

**Turn 1 (left, off the tri-oval)**
- GTP cars brake from "almost 200 mph" to about 80 mph as they turn into the infield — [Brembo / The Brake Report](https://thebrakereport.com/brembo-stops-everything-at-daytona/).
- Dalziel (2011 Ford-Riley DP): the brake boards sit farther back than drivers expect, and on a hot lap he braked after the last board, at about 100 ft [about 30 m]. Coming off the banking he had to modulate pressure, because flat-spotting a tyre here is a major risk — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- Patterson (2011 DP): approach at 195-196 mph in 5th, let the car drift toward the outside wall, then brake very hard while the car points down off the banking. Downshift three times, ease off the brake to let the car settle mid-track, drop to 1st and turn left close to the tyre barrier — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- LMU guide: T1 is a wide-radius left, not a hairpin. Trail-brake deep, release gradually, and turn in at rolling speed rather than stabbing the car down. Tyre and brake temperatures can be lower than expected after the long run on the banking, so the first bite is weaker — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- Coach Dave: a tightening left; "brake as late as possible while keeping the car settled as you try to kiss the apex" — [Coach Dave Academy, Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/).
- iRacing article: heavy braking begins "only a few seconds after crossing the start/finish line", into a roughly 180° corner that needs strong trail braking — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- Common mistake: following the car ahead too closely and arriving with no control over overlap. Beginners draft too deep into T1 — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).

**Turn 2 (short right-left kink by the pit-exit wall)**
- Quick, taken flat or with a small lift. Concrete wall on the left, grass on the right, little room for two cars: run single file and keep the car settled — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/); [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- Dalziel: the most grip is found tight to the pit-exit wall, though drivers commonly drop wheels into the dirt here — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- Patterson: two sharp direction changes with progressive throttle. Justin Wilson lost a right-rear wheel here after dropping off the rumble strips — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).

**Turn 3 (International Horseshoe, tight right)**
- Patterson: climb through 2nd and 3rd, brake hard, and turn in earlier than it looks. Ride high on the kerbing and reapply power quickly, because the car slides left toward the off-camber. Dry minimum speed in T3 and T5 was about 50 mph [80 km/h] in 1st (2011 DP) — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Dalziel: the infield has low grip, and more lap time comes from car balance here than from the banking. Don't overshoot the braking zone; exit speed and early throttle are the priorities — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- LMU guide: the main overtaking spot. Brake late and committed, then trail-brake deep to a late apex. The entry is bumpy, and gets worse as tyres wear — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- iRacing: watch for cars merging from the pit exit on the left. Avoid the outside exit kerb "at all costs", because there is a drop behind it — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- Give up some entry speed for a straighter, earlier throttle application; running wide onto the outer kerb or drop-off hurts stability — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).

**Turn 4 (fast left; the 2011 drivers' "Kink")**
- Dalziel: taking it flat is not essential, but doing so is a sign of a good car. Shift just before the corner and keep the throttle down. A big mid-corner compression makes the front go light and the car feel like it will understeer; it then hooks up on exit — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- Patterson: 4th gear, nearly flat in the fastest cars, then brake heavily to settle the car before the second horseshoe — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Flat and fast; prioritise exit speed because the following straight is short — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/); "nearly flat out" — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).

**Turn 5 (West Horseshoe, right)**
- Dalziel: the approach speed makes it easy to overshoot, so brake conservatively. Stay tight to the inside kerb and use it if the car allows. Then comes a brief burst of full throttle before braking again for T6 — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- Patterson: use as much kerbing as possible and be patient with the throttle. In the rain, avoid the bumpy, puddled kerbing on the left at the exit — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- iRacing: requires trail braking — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/). FUSION: build speed toward the oval merge rather than over-driving the entry — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).

**Turn 6 (left, onto the banking)**
- Patterson: two quick upshifts on the short infield straight, brake late from the right side, and use the kerbing for a strong exit. T6 and the exit onto the banking "largely determine lap speed". Minimum speed about 62 mph [100 km/h] (2011 DP). The car is unsettled on exit with cold tyres; point the nose correctly toward NASCAR T1-2, where many cars have hit the wall — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Dalziel: keep it tight, apply throttle progressively and build speed for the banking — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- iRacing: "deceptive". Full throttle at the apex can break the rear loose, so feed power in until the car is straight on the oval — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/). Greedy throttle in T6 causes wide exits — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- Rotate the car cleanly through each infield apex, because fighting understeer costs speed onto the banking — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/). (That guide's T5-T7 description, including "Turn 7: first-gear flat left", is internally inconsistent with the 12-turn layout.)

**Oval banking (NASCAR T1-2) and back straight**
- Flat out, letting the car run freely — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel). Upshift through four gears on a smooth surface — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/). See section 2 for line and drafting.

**Bus Stop / Le Mans chicane (left-right-left)**
- Braking from about 185 mph in 5th (2011 DP); "a single error here can cost the team the race". Sequence: brake, pause, two downshifts, turn in, then a final downshift to 2nd while bouncing over the first kerb. Bottom out at about 88-93 mph near the middle of the track; exit in 2nd — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Dalziel: the most crucial sequence for lap time. Brake no earlier than the 150 ft board [about 46 m], go from top gear to 3rd, pick up the throttle mid-chicane, then shift through 3rd-4th-5th — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- iRacing and LMU: brake shortly after the "2" board, in a straight-line stop. The fastest line touches all four kerbs and does not need a wide arc; a wide, sweeping line scrubs speed — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/); [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- Coach Dave: you arrive at "near terminal velocity"; "take as much of the inside kerb as possible to open up the exit" — [Coach Dave Academy, Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/).
- FUSION: keep the first direction change stable and use the kerb in a controlled way on the transition. Aggressive kerb cuts and unstable exits cause incidents quickly; overusing the Bus Stop kerbs on worn tyres is a common intermediate mistake — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- **Real track since the 2025 race:** after Ryan Preece's 2023 NASCAR flip, Daytona repaved the backstretch, removed the grass and reshaped and raised the kerbing, tightening the corner. Matt Campbell called it "a little bit of a parking lot". Mathieu Jaminet said it "slightly killed the flow towards the exit" and now "requires now a bit more skills from the driver"; he calls the Bus Stop the most important corner on the lap, since Rolex 24 finishes often hinge on it. Both say the car can jump off the new kerbs, so you must be more careful about how much kerb you take — [Motorsport.com](https://www.motorsport.com/imsa/news/daytona-bus-stop-chicane-changes-driver-feelings/10691207/) (article date not shown in fetch; content fits January 2025).
- NBC Sports (16 Jan 2025): Danny Formal (GT3 Lamborghini) says "it's a lot slower, but you brake deeper", where it used to be a light tap and a rolling release, and the first kerb is now off-limits for a GT. Dane Cameron: "It definitely is a bit slower", with large radii. Filipe Albuquerque (GTP Cadillac): the line "is just not fluid", with "weird kinks", and "we can really damage the inner floor if you go over the (curb)". Another driver warns of diffuser damage — [NBC Sports](https://www.nbcsports.com/motor-sports/news/rolex-24-drivers-curbing-changes-famous-backstretch-chicane-daytona-bus-stop-le-mans-filipe-albuquerque-louis-deletraz-danny-formal-dane-cameron).
- **iRacing's Bus Stop:** iRacing last updated the Bus Stop kerbing from 2021 laser-scan data and removed the exit sausage kerb. Later patches added tyre barriers in defensive positions, a bigger time penalty for cutting the chicane, and slowdown penalties for using the banked apron. No 2025-26 Daytona rescan was found, and the 2026 Season 4 notes do not list Daytona — [search summary of traxion.gg / iRacing release notes](https://traxion.gg/iracing-updates-its-rendition-of-daytona-international-speedway/); [traxion.gg apron penalty](https://traxion.gg/latest-iracing-hotfix-adds-daytona-apron-time-penalty/); [iRacing 2026 S4 release notes](https://support.iracing.com/support/solutions/articles/31000179517-2026-season-4-initial-release-notes-2026-09-09-01-).

**Oval T3-4 (T12) and tri-oval**
- Carry the chicane exit speed through NASCAR T3-4, then look for the T1 boards again — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel). Exit the chicane in 2nd and build to 5th. Traffic, especially GT cars, can disrupt the entry to T1 — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).

**Prototype vs GT specifics**
- Daytona Prototypes had about an inch of ground clearance and often damaged the splitter, radiator and undertray over kerbs; GT cars could usually clear the final kerbs and keep going — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- iRacing GTP cars have no ABS, so brake pressure needs care to avoid locking the fronts. Their strong downforce helps in fast corners but makes them "cumbersome" in slow ones — [Coach Dave Academy, Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/).
- The Valkyrie "handles like a GTE racer with extra power and downforce", "can feel quite cumbersome in slower and tighter sections", and is "a little more stable at high speed" than the LMDh cars — [Coach Dave Academy Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/).
- Recommended gears by class (a GT3-oriented guide with errors, so low confidence). LMP2: T1 2nd-3rd, International Horseshoe 2nd, infield link T4-T6 4th-5th, West Horseshoe 2nd, Bus Stop 3rd-4th. GT3: T1 2nd, both horseshoes 2nd, Bus Stop 2nd-3rd — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php). For comparison, Patterson's 2011 DP used 1st at T1, T3 and T5, and 2nd at the Bus Stop exit — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).

### Inferences
- Lap time sits in three places: T1 braking (the biggest stop on the lap), the T3/T5/T6 traction exits (especially T6, which sets speed for about 1.5 mi of flat-out running), and the Bus Stop. T2 and T4 are "don't lose time" corners: a high-downforce car like the Valkyrie should take them flat or nearly so, and the risk there is a wheel dropped off at T2 or a mid-corner compression at T4.
- In real life since 2025, prototypes should treat the Bus Stop kerbs as something to brush, not ride, because of floor and diffuser damage. In iRacing, the 2021-scan Bus Stop still rewards the "touch all four kerbs" line, so iRacing kerb use will be more aggressive than real-world advice from 2025 on.
- With no ABS (iRacing GTP), and cold brakes and tyres after the banking, the first application at T1 and the Bus Stop is the most likely place for a lock-up and flat spot. A firm initial hit followed by a deliberate bleed-off, as Dalziel and Patterson describe, is the safest pattern over 24 hours.
- Gears: no GTP- or Valkyrie-specific gear map was found. With a 7-speed box and an 80 mph T1 minimum (Brembo GTP figure), the Valkyrie probably runs 2nd at T1, low gears in the horseshoes and 2nd-3rd at the Bus Stop. Verify this in iRacing practice.

### Gaps
- No GTP/LMH-specific braking distances or gears per corner were found. TrackTitan's GTP pages (for example the Porsche 963 Daytona guide) returned 403, and the search snippet's "brake at 157 m … in first gear" could not be tied to a corner.
- No IMSA/team-produced narrated GTP onboard lap was readable as text. The Earl Bamber Cadillac lap on Grassroots Motorsports returned 403.
- The exact markers in the 2021-scan iRacing Bus Stop versus the 2025 real chicane were not compared corner for corner.
- Corner names and numbers vary between sources (T2 versus T4 as "the Kink"); the report should state which convention it uses.

## 2. The banking: line, loading, drafting, passing and defending

### Takeaway
Run the banking flat. The standard line is low, with high used only to set up an exit or draft; in iRacing, slower cars are expected to hold the low line and faster cars pass on the right (high). Drafting on the banking is how cars set up late moves into T1 and the Bus Stop, but no source puts a number on the tow gain for a GTP at Daytona.

### Cited Findings
- NASCAR T1-2 and T3-4 are flat out — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel). Oval banking is 31°, tri-oval 18° — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- The oval is the easiest place to pass. Slower cars typically hold the low line and faster cars overtake on the right — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- Forum advice (low confidence): the usual Rolex 24 approach is to run low on the banking, and go high mainly for a better exit or to tow — [GTPlanet forum](https://www.gtplanet.net/forum/threads/daytona-road-optimal-banking-line.436355/).
- iRacing now applies slowdown penalties for using the banked apron — [traxion.gg](https://traxion.gg/latest-iracing-hotfix-adds-daytona-apron-time-penalty/).
- Cars that are slow in the corners can be flat out and drafting on the banking. Slipstream battles and late dives into T1 are typical; "be patient and precise in the infield, then bold on the banking" — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- Nico Varrone (Corvette, 2024): "The racing will be very close with the draft and using of slipstreams along the banking" — [Speedway Media](https://speedwaymedia.com/2024/01/25/corvette-racing-at-daytona-the-rolex-24-challenge/).
- 2025 Rolex 24 example: a BMW GTP used a strong slipstream to pass a Cadillac near the start line, then gained by braking later — [Rush Magazine](https://www.rushmagazine.co.uk/post/daytona-24-hours-2025-race-report).
- Don't make late, reactive dives from a draft. If overlap isn't established before you commit to braking, lift, reset and attack on the next straight. Avoid defending late in braking zones — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- The banking loads the right-side tyres, and infield braking heats the fronts — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- Coming off T6 onto the banking with cold tyres, the car is unsettled, and many cars have hit the wall at NASCAR T1-2 — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Setup context (GT4/TCR Roar guide): start with low downforce, low rake and low toe for top speed and low tyre wear on the banking — [Coach Dave Academy, Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/).
- General figure, not Daytona-specific: a tow is worth roughly 10-20 km/h on a long straight in GT and formula cars — [SimRacing Pro](https://simracing-pro.com/what-is-drafting-slipstream/).

### Inferences
- Valkyrie-specific: Coach Dave says the car is stable at high speed but a high-downforce design. At a drag-sensitive track that probably means it is draft-dependent on the banking against lower-drag LMDh cars, so defending on the banking (the attacker's tow plus right-side space) is hard. Defending is better done by a strong T6 or Bus Stop exit than by blocking on the banking. This is inference, not sourced.
- Passing into the Bus Stop is now riskier in real life (one lane, raised kerbs; see section 3), so the main draft-pass target in real life is T1. In iRacing, both T1 and the Bus Stop remain viable, provided overlap is established before the braking zone.
- Because the right-side tyres take the load on the banking, keeping the car flat and smooth there (no sawing at the wheel in the draft) protects the tyres that also carry the T1 brake.

### Gaps
- No quantified GTP tow gain (km/h or tenths) at Daytona was found, real or iRacing.
- No source explains, for a prototype, whether the draft is stronger behind GT3 cars (high drag, big hole) or behind other GTPs.
- No source gives a specific defending technique for the banking in GTP; the advice above is general.

## 3. Multi-class traffic management

### Takeaway
Sources agree that prototypes should do their passing on the oval straights and banking, and avoid forcing moves in the infield or into braking zones. They should clear the slower car before T1 or the Bus Stop braking, or wait and pass on the exit. Since 2025 the real Bus Stop is effectively one lane. GT3 cars (with ABS) can outbrake a GTP when it is cold, so don't plan to outbrake a GT3. Turn 1, pit exit/T3 and the Bus Stop are the recurring accident zones.

### Cited Findings
- "Try to leave as many moves as possible until the straights, which mitigates risk." "Prototype vehicles easily have enough acceleration to dispatch GTs without issue, so there's no need to rush." The slow infield corners mean time lost behind traffic is small — [Coach Dave Academy, Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/); [Coach Dave Academy, Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/).
- The oval is the easiest place to pass. Passing is possible into T3, T5 and T6, but infield passes are more dangerous, so communication matters — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- Faster class: clear slower cars before braking zones where possible; if not, delay the move and attack on the exit. Slower class: hold predictable lines and avoid sudden lane changes before T1 and the Bus Stop. Avoid side-by-side Bus Stop entries without clear lane ownership — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- Real Bus Stop since 2025: Albuquerque (GTP) says passing there will be nearly impossible; previously two cars could squeeze through with one on the kerb's edge, now only one can go over the kerb and it will "fly". He notes that this hits prototypes passing GT cars. Cameron says the section will be "one-lane" — [NBC Sports](https://www.nbcsports.com/motor-sports/news/rolex-24-drivers-curbing-changes-famous-backstretch-chicane-daytona-bus-stop-le-mans-filipe-albuquerque-louis-deletraz-danny-formal-dane-cameron). Jaminet warns the wider run-off may encourage riskier passes and big crashes — [Motorsport.com](https://www.motorsport.com/imsa/news/daytona-bus-stop-chicane-changes-driver-feelings/10691207/).
- Charlie Eastwood (GT, 2024): "Especially when it's cold, we are braking later than the prototypes", because GT3 cars have ABS. He adds that LMP2s are not as fast on the straights, so passes depend on timing. Tommy Milner: "We will mostly likely spend the majority of 24 hours racing a GT car" — [Speedway Media](https://speedwaymedia.com/2024/01/25/corvette-racing-at-daytona-the-rolex-24-challenge/).
- The iRacing LMP2 (Dallara P217) has no hybrid, so it accelerates more slowly than the GTPs; plan exits accordingly — [Coach Dave Academy, Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/).
- Quickest drivers "lose the least time in traffic"; "Win the stint first" — [iRacerHUB](https://iracerhub.com/iracing-multiclass-guide/).
- Unverified blog claim: GTP-to-GTD closing speed can swing 30-40 mph, and headlight glare floods mirrors — [edvigo.com](https://edvigo.com/autos-and-vehicles/porsche-sets-pace-rolex-24/) (low-quality source, not corroborated).
- Pit exit merges on the left at T3 — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/); pit-exit collisions are common in multi-class races — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- Varrone: stay on the lead lap early, because "you can gain position during caution periods" — [Speedway Media](https://speedwaymedia.com/2024/01/25/corvette-racing-at-daytona-the-rolex-24-challenge/).

**Accident zones in recent real Rolex 24s**
- 2026: a four-car LMP2 crash at T1 on the opening lap (Kurtz, Lutke, Rao, Fayer); Fayer avoided the T1 run-off, then hit Lutke while rejoining. At about 14 minutes, GTD #28 RS1 Porsche (Zitza) hit the pit wall — [GT Report](https://www.gt-report.com/2026/01/24/imsa-rolex-24-at-daytona-hour-1-porsche-leads-with-calamity-behind/). The Fourth Turn says Zitza clipped the grass under braking and hit the tyre barrier at pit exit — [search summary, The Fourth Turn](http://thefourthturn.com/2026/01/2026-rolex-24-hour-6-update/).
- 2024: the #78 Forte Lamborghini went into the tyre barrier entering the Bus Stop — [Yahoo Sports, via search summary](https://sports.yahoo.com/rolex-24-daytona-sees-3-213338039.html).
- 2022: two tangles involving GTD cars at the Bus Stop exit — [RACER, via search summary](https://racer.com/2022/01/29/rolex-24-hour-4-big-crash-cleanup-occupies-majority-of-the-hour).
- 2021: T1 contact between a prototype (DPi era) and a GTD car caused a spin — [Infield Scoop, via search summary](https://www.infieldscoop.com/2021/01/31/rolex-24-recap-hours-7-12/).
- Historical: NASCAR T1-2 wall after T6 on cold tyres; the Bus Stop exit in the rain, where many drivers have hit the wall — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).

### Inferences
- Practical GTP rule set: (1) Do the pass on the banking or tri-oval, using the draft, and be fully clear before the T1 or Bus Stop boards. (2) If you can't be clear, stay behind through the braking zone and pass on the exit; a GTP's exit advantage over GT3 is large, especially at T3, T5 and T6. (3) Never plan to outbrake a cold GT3 with ABS when you have none. (4) Treat pit exit at T2-T3 as a live merge point every lap.
- The Valkyrie has no hybrid, so its low-speed exit punch from the horseshoes is probably weaker than an LMDh's front-end-assisted launch. Exit-passing GT3s in the infield may take longer than in an LMDh, which strengthens the "pass on the banking" rule. Inference only.
- The recurring real-world pattern is opening-lap and early-race chaos at T1, and incidents at pit exit and the Bus Stop. These match where the sim guides say multi-class closing speeds cause trouble.

### Gaps
- No iRacing-specific incident statistics (where the incident points accumulate in the iRacing Daytona 24) were found.
- No reliable closing-speed figures (GTP versus GT3 or LMP2) by track section.
- No advice from recent iRacing Daytona 24 winners was found.

## 4. Night and changing conditions

### Takeaway
The main night-specific problem is the rebuilt real-world Bus Stop: without the grass it is hard to find, and drivers use a flashing light panel at top right as their reference. Early-morning cold and fog are serious hazards at the real race (in 2026, a record caution of 6 h 33 m). Cold tyres and brakes after the banking, cold-tyre exits from T6, and out-laps are the recurring traps. No reliable source covered sunrise or sunset glare.

### Cited Findings
- Louis Deletraz (GTP Cadillac): at night the flashing light panel at top right of the Bus Stop is the main reference point, but the wider, larger layout makes position harder to judge. Catching a kerb under the car can lift a wheel — [NBC Sports](https://www.nbcsports.com/motor-sports/news/rolex-24-drivers-curbing-changes-famous-backstretch-chicane-daytona-bus-stop-le-mans-filipe-albuquerque-louis-deletraz-danny-formal-dane-cameron).
- Jaminet: at night drivers struggle to find the Bus Stop because the green grass that used to mark it is gone — [Motorsport.com](https://www.motorsport.com/imsa/news/daytona-bus-stop-chicane-changes-driver-feelings/10691207/).
- 2011 Grand-Am used a bright yellow flashing arrow at the Bus Stop at night to show the direction — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- iRacing's day-night cycle takes your visual reference points away, and braking off the headlight throw at 3 a.m. is hard — [SimRacer Central, via search summary](https://simracercentral.com/iracing-endurance-racing-guide/).
- Put the freshest drivers on night stints, leave real rest between turns, and have a backup for each night stint. A tired driver in multi-class traffic costs more than a slightly slower one — [Endurance Manager](https://endurancemanager.com/guides/iracing-daytona-24-strategy); [search summary](https://endurancemanager.com/guides/iracing-daytona-24-strategy).
- 2026 Rolex 24: fog brought a record full-course caution of 6 h 33 m 25 s, starting shortly before half distance; racing resumed at 7:19 a.m., just after sunrise. A driver said "We couldn't see anything" — [IMSA](https://www.imsa.com/news/2026/01/25/fog-rolls-into-the-darkness-halfway-through-64th-rolex-24-at-daytona/); [Frontstretch](https://frontstretch.com/2026/01/25/2026-rolex-24-at-daytona-update-the-soup-enters-in-hour-12/). The 2013 race also had a 105-minute fog caution near dawn — [Frontstretch](https://frontstretch.com/2026/01/25/2026-rolex-24-at-daytona-update-the-soup-enters-in-hour-12/).
- 2022 start temperature: 46 °F [8 °C], and the track could freeze overnight — [Pittsburgh Post-Gazette via PressReader, search summary](https://www.pressreader.com/usa/pittsburgh-post-gazette/20220130/282243783987441). A 2017 piece describes a "teflon-slick" night surface — [The Drive](https://www.thedrive.com/accelerator/7205/2017-rolex-24-at-daytona-was-soggy-and-satisfying).
- After the long banking run, tyre and brake temperatures into T1 can be lower than expected — [RaceControl LMU guide](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/). The car is unsettled on cold tyres when exiting T6 onto the banking — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- In the cold, GT3s with ABS outbrake the prototypes — [Speedway Media](https://speedwaymedia.com/2024/01/25/corvette-racing-at-daytona-the-rolex-24-challenge/).
- iRacing GTP and hypercar cars are downforce-dependent and need a few laps before they take a real push — [search summary of iRacing fuel/strategy guides](https://simracingmanual.com/iracing/race-strategy/) (attribution within the search result unclear).
- Track temperature changes greatly affect tyre wear; adjust pressures as the circuit changes — [Coach Dave Academy, Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/).
- In the rain, avoid the puddled kerbing on the left at the T5 exit, and take care accelerating out of the Bus Stop — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).

### Inferences
- Night references: in real life, brake for the Bus Stop off the boards and the flashing panel, not the chicane outline. In iRacing (2021 scan, grass edges still modelled), use the "2" board and lit trackside objects, and learn them in night practice, because headlight throw does not reach the braking point at 185+ mph.
- Out-laps and restarts: the riskiest moments are the first T1 stop on cold brakes and tyres (lock-up and flat spot without ABS), and the T6 exit onto the banking on cold rears. Brake earlier and softer on lap 1 of a stint and short-shift the T6 exit.
- In the cold early-morning hours, GT3s brake later and tyres take longer to come in. Expect more T1 contact risk in hours 14-20 and leave margin.

### Gaps
- No reliable source on sunrise or sunset glare at specific Daytona corners. The direction of the low sun relative to T1, the Bus Stop or the banking was not found.
- No source on how iRacing models night at Daytona (lighting, which panels are lit) or on track-temperature evolution in the iRacing event.
- The cold-tyre out-lap advice above is general; no GTP-specific warm-up procedure for Daytona was found.

## 5. Consistency and preservation: brakes, tyres, kerbs, fuel, hybrid

### Takeaway
Daytona is a light-to-moderate braking track, but T1 and the Bus Stop stops from about 185-200 mph are where brakes and flat spots are at risk. Real GTP teams double- and triple-stint tyres and run fuel stints of about 50 minutes. Kerb strikes (floor, diffuser and splitter damage) are the most avoidable 24-hour risk for a prototype. No source quantifies Daytona-specific lift-and-coast, and hybrid management does not apply because the Valkyrie has no hybrid.

### Cited Findings
- Brembo rates Daytona as "moderate to lite braking"; T1 and the Bus Stop are the main zones — [The Brake Report](https://thebrakereport.com/brembo-stops-everything-at-daytona/).
- Flat-spotting tyres under braking off the banking into T1 is a major risk; modulate brake pressure — [Ryan Dalziel](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel). iRacing GTP has no ABS, so take care not to lock the fronts — [Coach Dave Academy, Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/).
- Kerb damage: Albuquerque says the new kerbs can "damage the inner floor" and "damage the car a lot" — [NBC Sports](https://www.nbcsports.com/motor-sports/news/rolex-24-drivers-curbing-changes-famous-backstretch-chicane-daytona-bus-stop-le-mans-filipe-albuquerque-louis-deletraz-danny-formal-dane-cameron). Prototypes with about an inch of clearance damaged splitters, radiators and undertrays — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/). A dropped wheel off the T2 rumble strips cost Justin Wilson a wheel — [same](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- Tyre care: wheelspin out of the horseshoes and the Bus Stop accelerates tyre drop-off; smooth steering and measured kerb use reduce temperature spikes. Tune brake bias for consistent entries across a stint, not for one lap — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- Rhythm: "Getting into a solid rhythm will help to mitigate mistakes"; smooth driving over a stint avoids overdriving and wrecking the tyres — [Coach Dave Academy, Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/); [Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/).
- Real GTP stints: about 50 minutes per fuel stint at Daytona (versus 38-40 in the DPi era). Stint length is measured in energy. GTP teams get only 33 tyre sets for the Roar and Rolex 24 combined, so they double- or triple-stint tyres — [Sportscar365](https://sportscar365.com/imsa/iwsc/double-stinting-tires-adds-variable-to-gtp-race-strategy/) (via search summary). Rush Magazine's "about two hours, some push toward three" refers to driver stints spanning several fuel stints — [Rush Magazine](https://www.rushmagazine.co.uk/post/daytona-24-hours-2025-race-report). The figures look contradictory but measure different things.
- IMSA BoP controls fuel capacity and flow so stint lengths stay similar within a class, "allowing teams to make the difference based on their choices to run full-rich or save fuel" — [search summary of IMSA BoP article](https://www.midenginecorvetteforum.com/forum/corvette-racing-info-news/99691-imsa-bop-explained).
- General lift-and-coast technique: lift at the end of a long straight before the normal braking point, about 50-100 m early or "a car-length or two", and coast in. Short-shift 500-1,000 rpm early on acceleration — [search summary of FUSION Racing fuel guide and others](https://www.fusion-racing.org/iracing/iracing-guides/iracing-fuel-saving-techniques.php) (general, not Daytona- or GTP-specific).
- A dated YouTube benchmark of 3.1 L/lap and 24 laps per tank with lift-and-coast at Daytona, car unspecified — [YouTube, via search summary](https://www.youtube.com/watch?v=f2Yj_E5FT9U). Low confidence.
- iRacing Daytona 24 planning example (GT3 Porsche, 2026 BoP, 102 green laps on 17 Jan 2026): 30 laps per tank, 53-minute stints, 27 stops, 817 laps. No GTP figures are given, and the 2027 dates had not been announced as of December 2026. The last edition ran 16-18 January 2026, with three classes (GTP & Hypercar, LMP2, GT3) and teams of 2-16 drivers — [Endurance Manager](https://endurancemanager.com/guides/iracing-daytona-24-strategy).
- Fuel to the tyre window where you can, and practise fuel-saving laps beforehand so you know the saving per lap and its lap-time cost — [search summary of iRacing strategy guides](https://coachdaveacademy.com/tutorials/guide-to-strategy-in-iracing/).
- **Hybrid:** the Valkyrie AMR-LMH is non-hybrid in real life and in iRacing (6.5 L NA V12, 500 kW, 7-speed Xtrac) — [Wikipedia](https://en.wikipedia.org/wiki/Aston_Martin_Valkyrie_AMR-LMH); [Coach Dave Academy Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/). Coach Dave says "the lack of a hybrid doesn't have an effect on the total distance the car can run", which it attributes to virtual energy balancing — [same](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/). The car arrived in iRacing with the 2026 Season 4 build (9 Sept 2026) — [search summary of iRacing news](https://www.iracing.com/tag/aston-martin-valkyrie-amr-lmh/). In real life it skipped the 2025 Rolex 24 and finished 10th (#23) in 2026 — [Wikipedia](https://en.wikipedia.org/wiki/Aston_Martin_Valkyrie_AMR-LMH) (results table; class versus overall position not stated in fetch).

### Inferences
- Where to lift at Daytona (inference, no Daytona-specific source): the two long full-throttle runs end at T1 (off the tri-oval) and the Bus Stop (end of the back straight), and both are approached at about 185-200 mph, where aero drag decelerates the car fastest when coasting. Lifting about 50-100 m before the normal board at those two zones is likely to save the most fuel per tenth lost. Lifting on the banking itself costs speed over a long distance and is likely the worst trade. Lifting before T3 or T5 saves little, since those approaches are short. Measure the actual cost per lap in iRacing practice.
- A gentler first application at T1 and the Bus Stop, which is what lift-and-coast produces anyway, also lowers brake energy and flat-spot risk. So lift-and-coast at these two zones serves fuel, brakes and tyres at once.
- For the Valkyrie, the relevant 24-hour preservation levers are brakes (no ABS), tyres (right-side load on the banking, traction wheelspin) and the floor (kerbs). There is no battery or deployment to manage. If the reader's team includes LMDh drivers, their hybrid-deployment habits do not carry over.

### Gaps
- No source quantifies Daytona-specific lift-and-coast (where exactly, litres saved per lap, lap-time cost) for any prototype, real or iRacing.
- No iRacing GTP or Valkyrie fuel-per-lap, tank size, stint length or 2027 BoP figures were found.
- Whether the iRacing Valkyrie has ABS or traction control was not confirmed; the Coach Dave Valkyrie guide does not say.
- No brake-temperature or brake-wear data for Daytona in GTP was found.

## 6. Known track guides and coaching sources

### Takeaway
There is no single authoritative, text-accessible GTP corner-by-corner guide for Daytona. The most specific driver-narrated material is two 2011 Daytona Prototype laps (Dalziel, Patterson). Current real-world insight comes from 2025-26 IMSA driver quotes about the Bus Stop. Sim coaching content (Coach Dave, iRacing, TrackTitan) is either general, GT-focused or behind access walls.

### Cited Findings
- **Ryan Dalziel, "A Lap Around Daytona"** (Jan 2011, Ford-Riley DP, 2010 Rolex 24 winner; unofficial fastest DP-era lap 1:39.9): corner-by-corner with T1 and Bus Stop board references — [ryandalziel.com](https://www.ryandalziel.com/latest-news/84-a-lap-around-daytona-with-ryan-dalziel).
- **Mark Patterson lap** (2011, #23 United Autosports/Michael Shank Ford-Riley): gears, speeds, kerbs and night aids — [The Checkered Flag](https://www.thecheckeredflag.co.uk/2011/01/rolex-24-at-daytona-a-lap-with-mark-patterson/).
- **IMSA driver commentary on the 2025 Bus Stop rebuild:** Campbell and Jaminet — [Motorsport.com](https://www.motorsport.com/imsa/news/daytona-bus-stop-chicane-changes-driver-feelings/10691207/); Albuquerque, Deletraz, Formal and Cameron — [NBC Sports](https://www.nbcsports.com/motor-sports/news/rolex-24-drivers-curbing-changes-famous-backstretch-chicane-daytona-bus-stop-le-mans-filipe-albuquerque-louis-deletraz-danny-formal-dane-cameron).
- **iRacing "IMSA Reality Check: Daytona"** by Jared DePouw (an iRacer, not an IMSA driver; DP/GT3 era): corner notes, Bus Stop "2" board, oval passing etiquette — [iRacing](https://www.iracing.com/imsa-reality-check-daytona/).
- **Coach Dave Academy:** a Daytona 24 guide (GT3/GTP/LMP2 class notes, traffic) and a Roar guide (corners, setup). Both say pro-driver lap guides and setups are released through Coach Dave Delta, but those are paywalled and not read here. A snippet says entry needs at least a D road licence and SR 4.0 (single source; may be outdated) — [Daytona 24 guide](https://coachdaveacademy.com/tutorials/iracing-guide-daytona-24-hours/); [Roar guide](https://coachdaveacademy.com/tutorials/iracing-guide-roar-before-the-24/); [Valkyrie guide](https://coachdaveacademy.com/tutorials/aston-martin-valkyrie-amr-lmh-iracing-guide/).
- **TrackTitan** publishes per-car Daytona braking-point/gear guides for iRacing, including Porsche 963, HPD ARX-01c and Audi R18 pages, but they returned HTTP 403 — [TrackTitan Porsche 963 page](https://app.tracktitan.io/track-guides/fr/porsche_963-daytona_2011_road-iRacing-Track-Guide/3).
- **Le Mans Ultimate Daytona guide** (RaceControl) — useful for general technique, but contains numbering inconsistencies — [RaceControl](https://news.racecontrol.gg/tracks/daytona-international-speedway-road-course-track-guide-for-lmu/).
- **FUSION Racing iRacing Daytona guide** — useful traffic rules, but wrong direction and corner numbering — [FUSION Racing](https://www.fusion-racing.org/iracing/track-guides/iracing-daytona-road-guide.php).
- **Brembo braking preview** (GTP T1 200→80 mph) — [The Brake Report](https://thebrakereport.com/brembo-stops-everything-at-daytona/).
- An Earl Bamber narrated fast lap in the #31 Cadillac GTP exists on Grassroots Motorsports (video; page returned 403) — [Grassroots Motorsports](https://grassrootsmotorsports.com/video/video-take-a-fast-lap-in-the-no-31-cadillac-whelen-gtp-with-earl-bamber/).

### Inferences
- For prototype markers and gears, the reader is better served by a live onboard (IMSA YouTube GTP pole laps or the Bamber Cadillac video) and their own iRacing telemetry than by any written guide found. The 2011 DP guides remain valid for lines and priorities, not for brake points, given GTP's higher downforce and roughly 80 mph T1 minimum (per Brembo).

### Gaps
- Could not access VRS, Apex Racing Academy, Suellio or Dave Cam Daytona content, Reddit r/iRacing threads, or Racecar Engineering/RACER technique features. None surfaced in searches as readable text.
- No interview or write-up with advice from an iRacing Daytona 24 overall or GTP-class winner was found.
- No IMSA "track guide" video transcript was found.
