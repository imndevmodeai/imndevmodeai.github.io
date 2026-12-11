# 2011 Equinox 3.0L — revised ranked hypotheses and instrument plan

**Grounded now:** Friday, 2026-12-11 02:04 EST
**Why revised:** Keyholder added Tier A: last start was rabbited to about 2,000 RPM, held about 30 seconds, then dropped back. A lot of exhaust smoke came out.
**CSV:** Saved inbound exists. Parsed this turn. Dead PSI PIDs stay dead. No invented PSI.
**Dipstick already recorded:** FULL. Level alone does not kill H1.
**Pass bar for later gauge (GM LF1/LFW, hot):** 10 psi idle minimum, 20 psi at 2,000 RPM minimum, and pressure should rise with RPM. Older “25–30 psi hot idle” bar is retired.

---

## 3. Ranked hypotheses (with tiers)

| Rank | Hypothesis | Tier | Fits timeline | Expense-aware note |
|------|------------|------|---------------|--------------------|
| H1 | Real low oil pressure under load (level, viscosity, filter restriction, pickup screen, pump, bearing clearance, aeration) | B until mechanical gauge; light + metal under load is strong circumstantial A-adjacent; November 25 switch cleared after start in a cold Park log, which does not kill hot loaded pressure | Best fit for the earlier light + louder metal under load. The 2,000 RPM hold is extra load on the oiling path, but smoke itself is not a PSI reading | Measure first. Do not hard-drive. Cheapest durable fix depends on which sub-cause the gauge and oil/filter evidence show |
| H2 | Chronic SHLA / lifter oil-gallery restriction (aftermarket filter media / debris in the ~2 mm gallery — GM TSB 10-06-01-003C) | B platform prior | Excellent fit for the month-long tick; load worsens aeration. Smoke is a weaker fit unless oil is also being consumed | Often cheaper than “engine” if obstruction + correct PF64 filter + oil service |
| H7 | Oil entering the combustion chamber or intake: PCV orifice / baffle, valve-stem seals, rings, or oil left in the intake | B until smoke color, plug inspection, and PCV look | New 2,000 RPM hold with a lot of smoke fits oil burn (blue-gray), especially if the cloud is oily and lingers. ~200k miles makes seals and PCV realistic. Does not replace the pressure gate | PCV clean / updated cover path is cheaper than rings. Plug photos are free |
| H8 | Smoke color still unknown: cold condensation / cold-rich exhaust, or coolant (white, sweet), or rich fuel (black) | B observation fork | “A lot of smoke” on a cold start can be steam that clears. Coolant smoke stays white and sweet. Black smoke tracks rich mixture. November 25 cold log sat in open loop with STFT near −12% to −14%, which is primer for cold-rich look, not proof of the later start | Zero-dollar: next gentle idle, name the color and whether it clears in under a minute. Do not re-create the 30 s hold |
| H3 | Oil pressure switch / sender false low with separate valvetrain tick | B | Explains light without PSI loss; does not explain metal escalation or exhaust smoke alone | Cheap if switch only — only after mechanical PSI proves good |
| H5 | VVT solenoid / phaser oil control (sticky solenoid, wrong oil, varnish) | B | Tick + possible cam codes; less classic for OP light. Cold bay cam errors stayed small (max 2.0° / 2.2°) | Solenoid/screens often cheaper than chain kit |
| H4 | Timing chain / tensioner oiling wear (HFV6 stretch; bulletin 12-06-01-009 family) | B | Cold rattle / cam correlation codes more classic than “OP light”. Stretch can raise oil demand; smoke is not its classic sign | Mid–high cost if kit needed — confirm codes and noise pattern first |
| H6 | Limp from unrelated DTC (throttle, MAF, etc.) coincident with oil drama | C until scan | Possible for the earlier limp only. November 25 log showed ETC Reduced Power = No | Clear after codes are copied; do not let it distract from the pressure gate |

Lead today: H1 must still be killed or confirmed first (safety). H7 is now the smoke lead beside H2’s chronic-tick lead. H8 stays open until color is named. Do not lead with flash tune.

What the old list missed: ranked H1–H6 treated exhaust as silent. The last start puts combustion smoke on the board. H1 stays first because a pressure failure can starve rings, tensioners, and bearings; smoke does not retire that gate.

---

## 4. Instrument plan (cheapest owned tools first)

Catalog: HP Tuners MPVI + VCM Scanner; hand tools; CSV via Telegram → ArchE parse. Mechanical oil-pressure gauge is a shop loaner tool on the sender/switch path, not the dash.
Remote from this Linux Cursor host → vehicle: not possible.
Scanner logging needs no vehicle flash license. Do not flash.

### 4.1 Zero-dollar / 60-second (before any further start heroics)

1. Do not rabbit to 2,000 RPM and hold 30 seconds again.
2. Park level. Engine off ≥5 min if already warm. Dipstick: confirm still FULL / BETWEEN / ADD. Photo if ambiguous. Oil at FULL makes overfill a weaker smoke cause, unless oil was added above FULL.
3. Note oil color / smell.
4. Next start: gentle idle only. Name smoke color (white/steam, blue-gray/oily, black), smell (sweet vs oily vs fuel), and whether it clears in under a minute. Photo or short video of the tailpipe if safe.
5. Look at spark-plug wells only if already accessible; oily plugs support H7. Do not pull plugs in the dark as a first move if the engine is hot.
6. Confirm last filter brand if known. Correct 3.0L spin-on is ACDelco PF64 / GM 12640445.
7. Read RPO for LF1/LFW if not already copied. VIN 8th: 5 suggests LFW; G/Y suggests LF1.

Pass/fail (level):
- FAIL (unsafe): Below ADD after recent add → find leak/consumption; do not hard-drive.
- PASS: At/near FULL → still proceed to pressure (level alone does not kill H1). FULL also means overfill is less likely as the smoke cause.

Pass/fail (smoke, next gentle idle):
- White and clears quickly, no sweet smell → H8 condensation more likely; keep H1 gate.
- White, thick, sweet, stays → coolant path; still keep H1 gate; do not hard-drive.
- Blue-gray, oily → H7 raised; plugs and PCV next after or beside pressure.
- Black → rich / misfire path; copy DTCs; keep H1 gate.

### 4.2 VCM Scanner — KOEO then idle (bay). Gentle, short.

Connect MPVI USB → VCM Scanner → channel list → Record → export CSV as Telegram Document.

Keep P0: Engine Oil Pressure (expect dead 0 on this definition — do not invent PSI), Oil Pressure Low / Light, Engine RPM, ECT, load.
Add for smoke: STFT/LTFT B1/B2, Fuel System Status, O2 B1S1/B2S1, MAF, MAP, misfire current/history 1–6 if listed, cam actual/desired/error.
KOEO: current + pending + history + freeze frame. Do not clear codes yet.

Procedure tonight alternate:
1. KOEO DTC copy.
2. Start gently. Idle. Do not hold 2,000 RPM for 30 seconds.
3. Optional short Park blip only if needed for tick listen — seconds, not a 30 s hold.
4. Export CSV + note smoke color.

### 4.3 Pass / fail that kills leads

| Measurement | Result | Kills / Confirms |
|-------------|--------|------------------|
| Mechanical gauge ≥ 10 psi hot idle and ≥ 20 psi at ~2,000 RPM, rising with RPM, light off | H1 killed as primary; opens H2/H7/H5/H4/H3 | |
| Gauge below either GM minimum, or falls as RPM rises | H1 confirmed; stop hard driving | |
| Gauge good, light/switch says low | H3 after PSI proven good | |
| Blue-gray smoke + oily plugs | Raises H7 | |
| White sweet smoke | Raises coolant fork inside H8 | |
| Codes P0008/P0009/P0016–P0019 | Raises H4/H5 after pressure map | |
| Codes P0011/P0014/P0021/P0024 | Raises H5 | |
| Spongy SHLA after later cover pull | Confirms H2 path | |

### 4.4 Mechanical oil pressure gauge (gold standard for H1)

On this engine the switch is behind the alternator. GM procedure removes the generator. Water pump is belt-driven, so belt-off running is a short window. Easier path when it fits: oil-filter sandwich adapter during oil service, belt and alternator still on. Shop pressure test is the honest fallback.

Read hot idle and about 2,000 RPM. Photograph gauge + RPM. The 2,000 RPM gauge hold is a measurement, seconds long, and is not the same act as the last rabbit-and-hold smoke start.

### 4.5 PCV / plugs (H7), after or beside the pressure plan

HFV6 3.0 uses a calibrated PCV orifice in the valve cover, not a LS-style push-in valve as the main control. Inspect hoses, orifice sludge, and baffle drains. Do not enlarge the orifice. Standing oil in the intake supports H7. The 2.4L Equinox PCV special coverage does not apply to this 3.0L.

### 4.6 Fuse / sensor electrical (only after gauge)

Inspect oil pressure switch connector only after mechanical PSI is known good if the light is the remaining question.
