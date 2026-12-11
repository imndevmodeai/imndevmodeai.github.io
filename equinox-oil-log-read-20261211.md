# Equinox 3.0 oil-pressure log read — 2026-12-11 smoke revision

**Grounded now:** Friday, 2026-12-11 **02:04 EST**
**Preamble:** COMPLETE preamble, Keyholder 2026-11-25 ~19:33 EST, executed this turn.
**Tier A file:** `shoots/garage_2011_equinox/inbox/2011equinox112526.csv`
**Saved inbound twin:** `memory/telegram_inbound/20261125T190448Z_chat7544021828_msg18065_scanner_doc_2011equinox112526.csv`
**Bytes:** 1,612,034 on both paths. Byte-identical. sha256 `6632f84b10c53ef96f8a3dec147bd0ac47b65b868958af796bb09867a5136a7e`
**Inbound message:** 18065, chat 7544021828. Saved 2026-11-25. This turn received no newer Document.
**CSV creation stamp:** 11/25/2026 5:32:18 PM (recorder clock).
**Rows:** 4,115. Running (RPM > 400): 3,972. Offset span 0.194 s to 120.345 s.
**New Tier A this turn (Keyholder words):** last start was a rabbit to about 2,000 RPM, held about 30 seconds, then dropped back down. A lot of smoke came out of the exhaust. Color, smell, and whether the cloud cleared were not stated.

Claim gate: a file is forwarded only when this Saved path exists. It exists. Continuous PSI channels remain dead. Do not invent PSI.

---

## Oil PSI vs RPM

| Channel | Running min / median / max | Against RPM 488.5 to 2252.25 |
|---------|----------------------------|------------------------------|
| Engine Oil Pressure, both columns | 0.0 / 0.0 / 0.0 psi, 3,972 samples, one unique value, zero nonzero | No rise. |
| Predicted Eng Oil Press | 0.0 entire running set | No motion |
| Engine Oil Pressure Sensor | 0.098 V stuck | No live analog |

Do not read 0 psi as gallery pressure. A real zero at 800–2252 rpm would hold the low-pressure switch on. The switch cleared.

## Oil Pressure Low / Light

| Flag | Result |
|------|--------|
| Oil Pressure Low Light | Off on all 4,115 rows, including 2252 rpm |
| Oil Pressure Low | Yes on 169 rows: key-on, crank, and the fill window through offset 5.087 s and 1521.5 rpm. Then No. Zero Yes after 5.12 s. |
| Yes while RPM > 800 | 20 samples, all inside that fill window. None after it. |
| Oil Level Low / Light | Not low / light off for the whole file |
| ETC Reduced Power / Forced Idle | No on all 4,115 rows |

## Envelope

| Metric | Value |
|--------|-------|
| RPM running | 488.5 to 2252.25, median 932.39 |
| Absolute load | 14.5% to 70.6%, median 32.9% |
| Coolant | 33.8 °F to 77.0 °F. Not hot. |
| Oil temp calc | 37.4 °F to 51.8 °F |
| VSS | 0 mph entire log |
| Fuel system | OL - Not Ready on 3,963 rows (cold open loop) |
| STFT B1 running | min −18.75%, median −11.72%, max +0.78% |
| STFT B2 running | min −17.19%, median −11.72%, max +1.56% |
| LTFT B1/B2 running | median −3.125% |
| Intake cam error, absolute max while running | 2.0° and 2.2° |

## Near 2,000 RPM inside this cold log (not the smoke start)

The November 25 file already contains a Park sweep through ~2,000 RPM. That sweep is **not** a recording of the later rabbit-and-hold start.

| Slice | n | Load median | ECT | STFT B1 median | STFT B2 median |
|-------|---|-------------|-----|----------------|----------------|
| 1900–2100 rpm | 184 | 30.6% | 37.4–44.6 °F | −14.06% | −14.06% |
| 2000–2500 rpm | 145 | 31.0% | cold | −14.06% | −14.06% |
| Offset of 1900–2100 samples | 26.997 s to 37.951 s | about 11 s of sweep, not a 30 s hold | | | |

Fuel trim pulling about 14% while cold and open-loop is consistent with extra fuel. Extra fuel plus a cold converter can make exhaust look smoky. It does not prove oil burning, and it does not prove coolant. The later start is a separate Tier A event.

## Verdict

ON DISK. PARSED. Same November 25 log. Continuous PSI unsupported. Switch and light say pressure came up after about five seconds and the light never latched in this park bay. H1 stays open. The new smoke-at-2,000-RPM fact opens an oil-consumption / PCV / seal / ring path and a cold-rich / coolant-color fork. Do not hard-drive. Do not repeat a 30-second 2,000 RPM hold to “see the smoke again.” Mechanical gauge remains the H1 kill instrument when the tool is in hand. Tonight alternate remains oil-light observation plus a short Scanner idle log, plus smoke color on a gentle idle only.
