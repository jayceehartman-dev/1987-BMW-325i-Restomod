# Historical calibration snapshots

> Experimental records for comparison. None is a validated base map. The filename timestamps identify exports, not flash dates. The project CC license excludes these MSQ files.

[CurrentTune 20261113-213429.msq](snapshots/20261113-213429.msq) · [CurrentTune 20261118-212329.msq](snapshots/20261118-212329.msq) · [CurrentTune 20261123-194553.msq](snapshots/20261123-194553.msq)

| Snapshot | Changes from preceding snapshot |
|---|---|
| `CurrentTune(20261113-213429).msq` | Baseline for this comparison. Earlier October discussions describe higher boost peaks under a different calibration. |
| `CurrentTune(20261118-212329).msq` | 42 VE cells, one ignition cell and two target AFR cells changed. Idle RPM PID output bounds narrowed from ±50 to ±3. Idle timing PID limits changed from 8/8 to 3/5. AFR filter alpha went from 1.00 to 0.98. |
| `CurrentTune(20261123-194553).msq` | Six VE cells changed. Main ignition and target tables stayed identical. MAP filter alpha fell from 1.00 to 0.85. Decel fuel cut high/low thresholds moved from 2,500/2,500 to 1,600/1,500 rpm. Delay dropped from 1.0 to 0.8 s and retard ramp-in rose from 0 to 0.3 s. |

### What changed on November 23

Every main VE edit was below 1,500 rpm. Values are VE percent, shown as November 18 → November 23.

| Load | 600 rpm | 1,100 rpm |
|---|---:|---:|
| 38 kPa | 86.0 → 85.3 | 86.0 → 84.2 |
| 52 kPa | 86.0 → 87.4 | 86.0 → 86.1 |
| 66 kPa | 86.0 → 84.8 | 86.0 → 87.4 |

The separate worksheet `E30_Nov23_VE_Test_Paste.tsv` differs from the saved map in 168 of 256 cells with high load displayed first. Treat it as a test proposal. Its presence does not establish that those values ran on the car.

Hot restarts and idle recovery were recurring concerns. Earlier reviews described 700–750 rpm against a 900 rpm request. The owner later ruled out decel fuel cut for the symptom under discussion. The saved tune still enables that function. A useful comparison would put coolant temperature, throttle closure, RPM, MAP, timing and enrichment on the same time axis during a hot restart and return to idle.

[November 23 tables](tables.md) · [Wiring](../docs/wiring.md)
