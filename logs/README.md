# Road data

[Run 8](mtunex/run-08.csv) · [Run 9](mtunex/run-09.csv) · [Run 10](mtunex/run-10.csv) · [Run 11](mtunex/run-11.csv) · [Run 12](mtunex/run-12.csv)

Run numbers match the original MTuneX CSV filenames. Raw TunerStudio logs are stored separately because of their size and header ambiguity.

[Boost chart and pressure reference](../images/README.md)

### MTuneX captures

Each row is one actual sample at maximum recorded MAP for that file. Elapsed time is relative to the start of its own CSV. AFR is the exported display value. The files were grouped with the November 23 work, but their headers do not identify a tune revision.

| MTuneX Data Log | Seconds | RPM | TPS % | MAP kPa | AFR | Advance ° | Injector duty % |
|---|---:|---:|---:|---:|---:|---:|---:|
| (8).csv | 13.601 | 882 | 0.5 | 50.4 | 12.00 | 10.00 | 2.0 |
| (9).csv | 107.002 | 0 | 0.3 | 104.6 | 0.00 | 7.58 | 0.0 |
| (10).csv | 145.201 | 3,436 | 99.8 | 168.0 | 9.37 | 12.72 | 34.0 |
| (11).csv | 16.400 | 4,103 | 66.2 | 169.8 | 10.39 | 13.50 | 42.5 |
| (12).csv | 28.400 | 4,648 | 99.9 | 181.3 | 9.01 | 11.96 | 54.5 |

Log 9 peaked with the engine stopped. Exclude that AFR reading. Log 12 peaked just **1.7 kPa below** the November 23 cut setting. Proximity alone cannot establish a cut event. Earlier reviews reported near-stoichiometric lambda under boost, while these later samples display very rich AFR. Check wideband scaling, sensor status, exhaust leaks, time alignment and tune identity before using either observation to change fueling.

### TunerStudio captures

**Provisional channel interpretation.** The November 26 export inspected has 264 header fields and 1,097 unit fields. The following comparison uses one-based fields 33, 47 and 48 as RPM, MAP and barometric pressure based on units and behavior. Only numeric time rows with RPM above zero and below 9,000 were considered. Confirm the field assignments against the logger definition before relying on the results.

| File | Max RPM | Seconds at peak MAP | RPM there | Peak MAP kPa | Approx. psi gauge |
|---|---:|---:|---:|---:|---:|
| 2026-11-18_14.21.15.msl | 1,668 | 295.417 | 660 | 99.70 | −0.38 |
| 2026-11-26_15.00.04.msl | 4,228 | 145.472 | 3,524 | 124.77 | 3.43 |
| 2026-11-26_15.03.38.msl | 3,424 | 182.684 | 2,847 | 140.77 | 5.75 |
| 2026-11-26_15.08.18.msl | 1,714 | 1.129 | 1,595 | 82.80 | −2.66 |
| 2026-11-26_15.08.23.msl | 4,138 | 458.584 | 3,616 | 169.13 | 9.85 |

Gauge pressure uses (MAP − simultaneous barometric pressure) ÷ 6.89476. The largest November 26 value occurred at 3,616 rpm. Maximum engine speed occurred elsewhere in that file. No cut flag was verified.
