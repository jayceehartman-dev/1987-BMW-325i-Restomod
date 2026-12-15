[E30_Turbo_README (1).md](https://github.com/user-attachments/files/36397313/E30_Turbo_README.1.md)
# 1987-BMW-325i-Restomod
1987 BMW 325i Restomod
# 1987 BMW E30 325i Convertible | M20B25 turbo on rusEFI uaEFI

The original Bosch Motronic car developed a persistent idle miss. The conversion now runs a turbocharged M20B25 on standalone speed-density management, two banks of three injectors and wasted spark. The build notes report working crank sync, CAN wideband communication and a functioning Motometer tachometer.

| Project goal | Status |
|---|---|
| Around 300 hp and 400 lb-ft | Design targets. No dyno result recorded. |
| 6–8 psi baseline | Mechanical wastegate control reported with the T-valve removed. Actual pressure varies in the logs. |
| Up to 12 psi with electronic control | Planned. At 101.3 kPa ambient, 12 psi corresponds to 184.0 kPa absolute, already above the saved 183 kPa cut. |
| Driveability | Tip-in response, rich deceleration and hot restart recovery remain under review. |

**Last tune reviewed** · November 23, 2026  
**Last drive data reviewed** · November 26, 2026  
**Documentation date** · December 15, 2026

> This is a build record. The calibration is experimental. Misfire, smoke under boost and wideband readings still need verification. No knock sensor was reported. There is no verified power figure or established safe boost ceiling.

[Build history](#build-history) · [Harness and sensors](#harness-and-sensors) · [Parts ledger](#parts-ledger) · [ECU configuration](#ecu-configuration) · [Calibration history](#calibration-history) · [Road logs](#road-logs) · [Open questions](#open-questions) · [Table archive](#table-archive)

## Build history

### Starting point

The build record identifies a US-market 1987 convertible with an October 1987 door label, Bosch 153 DME and Motronic 1.1 chassis wiring. Some early notes use 1988. Verify the model year and harness revision before selecting factory diagrams.

| Area | Observations and work |
|---|---|
| Running quality | Strong exhaust odor with a modified exhaust and no catalyst. Slight idle miss improved with A/C on. A replacement narrowband O₂ sensor often read at or below 0.45 V. Odor alone could not establish mixture, especially with a miss. |
| Intake | Heavy deposits and a blocked PCV port. Smoke visible at the blocked port, throttle shaft near the return spring and AFM flap shaft inside the electronics cover. Loosening the AFM spring improved idle by ear. No calibrated final position recorded. |
| Spark plugs | Under 200 miles on the plugs. Cylinders 1–3 looked similar, 4 and 6 looked lean and 5 appeared to burn inconsistently. Deposits were visible near the insulators and ground straps. These were visual impressions before wideband testing. |
| Fuel pump | Relay passed a bench check. Grounding the brown/green control circuit ran the pump. DME pin 3 switching was suspected. Final fault and pump shutdown wiring remain undocumented. |
| Temperature and cooling | New coolant sensor. About 1.1 kΩ measured between DME pins 19 and 45 with the engine described as cool. Repeated flushing after water pump replacement produced gold-colored grit of unknown origin. |

### Turbo and fuel system

- **Long block** — 2.5 L inline-six with stock compression and ARP head studs per build notes. The parts list includes a Corteco gasket and an Isky O-ring cutter without purchase marks. Head sealing details remain open.
- **Air path** — Wansmoke T3/T4 journal-bearing kit, low-profile front-mount intercooler, 2.5-inch aluminum charge pipes and cable throttle. The ledger lists a 3-inch joiner and reducer for the 2.75-inch throttle body. The original bulkhead IAT fitting drew a fitment complaint. A 3/8-inch NPT weld bung was purchased.
- **Hot side** — Thin-wall manifold with heavy flange, Ireland Engineering studs and copper nuts per build notes, 2.5-inch stainless downpipe and straight exhaust. Earlier reports describe two thick gaskets and white smoke near the actuator under boost. A warped flange was suspected. Repair status is unknown.
- **Lubrication** — Braided block feed with a reported restriction around 1/16 inch or slightly larger. The ledger lists an M12×1.5 to −4 AN adapter. A separate front-mounted 19-row cooler uses −10 AN PTFE lines. Turbo drain routing is undocumented.
- **Fuel delivery** — In-tank Walbro 255 L/h, stock 5/16-inch lines, KL80 filter, stock rail and adjustable SPA Turbo regulator. The ledger includes a LowDoller pressure sensor and a takeoff tee.
- **Injectors** — High-impedance Bosch EV14 units from 22RPD, 60 lb/hr, 48.5 mm O-ring spacing. The build notes describe 12 mm top hats. A Fore Innovations 40-002 spacer and 3 mm lower rings were purchased. Upper clip retention remains unverified. The quoted 650 cc/min and configured 610 cc/min need comparison at the same differential pressure and fuel density.
- **Fuel** — The owner confirmed Exxon 93 AKI labeled up to 10% ethanol after initially assuming 91. Actual ethanol content was unmeasured. The ECU uses 14.1 as its primary stoichiometric reference. That value does not specify the target at every load.
- **Idle air** — By November 23 a fixed ball valve replaced the moving idle valve. Bypass hoses were roughly three inches longer than stock. The ledger calls the 3/4-inch valve a diagnostic bypass. The merged notes also mention throttle-stop adjustment and a possible single-solenoid replacement. The final air path needs a photo.

### Ignition and instruments

The owner reported a Saab coil pack (Bosch 0 221 503 002, OE 4770046) driven by three channels of a Bosch 0 227 100 211 four-channel igniter. Early resistance measurements varied enough that they could not establish a reliable connector pinout. Plug leads had come loose during troubleshooting. Tachometer operation was reported restored by November 12.

The firing order pairs cylinders **1/6, 5/2 and 3/4** at companion TDC. These pairs describe engine geometry. Physical coil towers and harness continuity still need to be mapped. An earlier wiring plan mentioned sequential injection. The November tune files show two injector outputs and batch operation.

### Chassis and interior

The manual gearbox retains the factory clutch disc per build notes. An E36 clutch and a newer BMW differential in the 2.56–2.93 range are under consideration for highway driving. The reported current ratio is 3.75, pending tag verification.

E36 upper mounts and one cut front spring coil reportedly lowered the front about half an inch. Another half inch was under consideration. Ball joints and tie rod ends needed attention. E36 or Z3 front suspension, spherical joints, five-lug conversion and quicker steering were research options. Clutch replacement, trailing arm rebuild and front control arm work were also discussed. Installation dates are unconfirmed. The interior concept paired brown suede with black floor carpet.

## Harness and sensors

The project uses a uaEFI board identified as type 18 with multiple Molex connectors. The ECU and relays sit under the dash in the glovebox area. The harness uses crimped Molex pins and Deutsch disconnects. The coil has a dedicated relay. Coil and injector supplies are separately fused, with the injector fuse ahead of the Deutsch connector on the red/white feed. The Bosch igniter sits on an aluminum bracket with a direct engine-block ground.

The build notes report successful USB and switched-power checks, stable crank sync after shielding and edge work, and CAN communication with the AEM 30-0300 at 500 kbps with a reported 120 Ω terminator. The brake booster uses a single hose with an Evil Energy check valve. The second throttle-body port feeds a vacuum manifold identified as PQY in the notes. The ledger records a Summit SUM-221050 purchase. Verify the installed manifold and booster valve suitability.

### Current ECU pin assignments

The owner reports no recent pin changes and recalls that earlier moves were likely diagnostic. The November 23 MSQ is the current reference for ECU assignments. Harness details come from build notes and have not been independently continuity-tested.

| Circuit | Current assignment | Harness notes |
|---|---|---|
| Crank | C17 VR2−, 60-2 | Factory shielded VR pair reported at C16/C17, shield at C8. |
| Tach | B7 | Motometer cluster operation reported restored. |
| Relays | B9 main, B16 fuel pump | B9 agrees. Verify pump shutdown on loss of RPM. |
| TPS | D13 | E36 variable TPS on adapter. Reported pin 1 to C11 sensor ground, 2 to D13, 3 to C1 shared 5 V. |
| MAP | D9, GM 3 Bar, low/high fields 40/304 kPa | Clean Injection MS003B nominal 0–300 kPa. Confirm transfer curve against known pressures. |
| Air and coolant | D15 IAT, D16 CLT | D15 is the configured intake temperature signal. |
| Oil | C3 temperature, D6 pressure | LowDoller 899403 combo sensor, 100 psi / 500 °F. |
| Ignition | B12, B11, B10, default pin mode | Notes mention D3 as a pull-up node. Function unverified. Identify the coil by Bosch 0221503002. The tutorial calls it VW, the purchase link lists Saab. |

**Diagnostic history.** Earlier notes mention B8 with a 1 kΩ tach pull-up and C12 as an IAT junction. The tutorial describes VR1 on C18/C19. These references are retained only to explain earlier troubleshooting and tutorial differences.

### Calibration discrepancies

- **Crank reference** — The build summary gives 80° plus a 4° adjustment. The tutorial and MSQ both give 84°. Fourteen tooth pitches on a 60-position wheel equal 84°. This arithmetic does not verify the reference edge or actual spark timing. Record the cylinder 1 timing-light result at fixed advance and restore normal timing afterward.
- **Dwell** — The tutorial proposes 4.0 ms cranking and 2.5–2.8 ms running with active-high logic. The MSQ uses 3.5 ms cranking, an RPM table and voltage correction. Verify polarity and coil current before adopting tutorial values.
- **Oil temperature** — Both records agree on 100 Ω at 32 °F, 115.5 Ω at 104 °F and 138.5 Ω at 212 °F. The notes specify a 2,700 Ω pull-up while the MSQ bias field reads 254.6 Ω. Check the effective circuit resistance and compare against an independent thermometer before relying on the gauge.

## ECU configuration

Source file `CurrentTune(20261123-194553).msq`, written November 23 at 12:45:33 EST according to the XML. The filename timestamp differs. These are saved settings, with no guarantee that the same revision was flashed for each log.

| Function | Saved value |
|---|---|
| Controller | rusEFI uaEFI · master.2026.10.28.uaefi.721391972 · TunerStudio MS 3.3.01 |
| Load model | Speed density · 2.5 L · firing order 1-5-3-6-2-4 |
| Crank input | 60-2 · C17 VR2−/Hall · global offset 84° BTDC |
| Fuel | Batch during cranking and running · B6 and B5 · 610 cc/min configured |
| Ignition | Wasted spark · ignition slots 1, 3 and 5 assigned B12, B11 and B10 respectively |
| Wideband | AEM X-Series · CAN1 · ID6, 0x185 |
| RPM limit | 6,250 rpm · 50 rpm hysteresis · hard limit cuts fuel, spark cut off |
| Boost cut | 183 kPa absolute · 20 kPa hysteresis · about 11.85 psi gauge at 101.3 kPa ambient |
| Boost output | Disabled · no pin assigned |

The 84° offset is a trigger reference. Actual ignition advance comes from the timing calculation. A timing-light check is still needed to document agreement between commanded and crank timing.

### October 27–28 · Unlocking Open Collector in TunerStudio

During ignition troubleshooting, output assignments appeared to revert and the **Ignition Output Mode** selector was missing. Two separate checks explained why the setting was difficult to find.

1. **Match the project definition to the ECU.** The diagnostic notes identify a March 12 TunerStudio `.ini` paired with newer October firmware. A March 18 firmware rollback was part of testing. The later uaEFI build was `master.2026.10.28.uaefi.721391972`, also recorded in the November tune. Check the project definition against the running firmware signature before interpreting saved settings.
2. **Check whether the board definition exposes the field.** The October notes trace the hidden selector to `ts_show_ignitionPinMode = false`. Enabling that flag and regenerating the matching definition was the documented route to expose the field. The TunerStudio dialog entry was `field = "Ignition Output Mode", ignitionPinMode`. Search by field name because line numbers vary by build.

The unlocked menu offered Default, Default Inverted, Open Collector and Open Collector Inverted. This selector controls output drive mode, separate from the Wasted Spark firing strategy.

**Result** — The menu became accessible. Exposing the field alone does not change ECU behavior or establish hardware support. The November 23 MSQ stores `ignitionPinMode` as `"default"`. Open Collector was available for diagnosis, with no evidence it remained selected in that tune.

## Calibration history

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

## Road logs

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

## Open questions

Before further high-load testing, resolve the reported misfire and smoke, confirm fuel pump shutdown and verify fuel pressure, wideband data and base timing. No later record here establishes that those checks passed.

- [ ] Photograph the harness ends and document the sensor returns and pull-up circuits. Record injector bank membership, coil towers, plug type, gap, tach circuit and actual timing.
- [ ] Verify head sealing, compression, turbo drain, manifold repairs, wastegate spring and final plumbing.
- [ ] Establish injector reference pressure, latency data and retention. Compare native lambda, fuel pressure and wideband status against each drive’s actual tune.
- [ ] Capture throttle tip-in, lift-off and hot restarts separately. Record final idle bypass position and log commanded fuel cut during rich deceleration.
- [ ] Document knock monitoring and resolve the 12 psi target versus cut threshold before electronic control testing.
- [ ] Future work includes sequential injection with phase sensing and individual injector channels, clutch and differential evaluation, and chassis repairs.

## Parts ledger

**$2,855.17** across priced rows marked purchased, including fabrication supplies and tools. 3 marked items lack prices. Already-owned equipment and unmarked estimates are excluded. A purchase mark records acquisition only. The sheet does not establish installation, final cost or current availability.

<details>
<summary>All 55 parts, tools and planning entries</summary>

| System | Item | Purchase | USD | Vendor | Sheet notes |
|---|---|---|---:|---|---|
| Electrical | RusEFI UA | Marked | 271 | — | — |
| Electrical | TPS adapter | Marked | 57 | [garagistic.com](https://www.garagistic.com/products/bmw-m20-to-m50-tps-adapter?variant=42008276795491) | — |
| Electrical | E36 TPS (20% discount!) | Marked | 143 | [parts.bmwofsouthatlanta.com](https://parts.bmwofsouthatlanta.com/oem-parts/bmw-throttle-position-sensor-13631721456) | — |
| Electrical | MAP Sensor | Marked | 40 | [cleaninjection.com](https://www.cleaninjection.com/product-page/clean-injection-performance-3-bar-gm-style-map-sensor-with-connector) | — |
| Electrical | IAT Sensor | Marked | 28 | [openlogicefi.com](https://openlogicefi.com/shop/p/gm-intake-air-temperature-sensor-iat) | — |
| Electrical | IAT Bulkhead Fitting 3/8 NPT inner | Marked | 16 | amazon | bad idea. Should go weld in |
| Electrical | IAT bulkhead teflon washers | Unmarked | — | — | Ridiculous pricing |
| Ignition | Bosch® 0221503002 - Ignition Coil | Unmarked | 140 | [fcpeuro.com](https://www.fcpeuro.com/products/saab-ignition-coil-900-9000-bosch-00098) | — |
| Ignition | Bosche Igniter unit 0 227 100 211 | Unmarked | 70 | [fcpeuro.com](https://www.fcpeuro.com/products/audi-volkswagen-vw-ignition-control-module-bosch-0227100211) | — |
| Ignition | Taylor Cable 77284 - Taylor Spiro-Pro Spark Plug Wire Sets | Marked | 93 | [summitracing.com](https://www.summitracing.com/parts/tay-77284) | — |
| Ignition | 8 PCS 3500Degree Spark Plug Wire Heat Shield Sleeves Spark Plug Wire Boots Protectors for LS SBC BBC 350 454 V8 6 Inch, Red | Marked | — | Amazon | — |
| Turbo and Piping | WANSMOKE Turbo Kits w/SS Manifold for BMW M3 323 325 328 E30 I6 SOHC T3 M20 2.5L/2.7L | Marked | 822.17 | [ebay.com](https://www.ebay.com/itm/375478782444) | — |
| Turbo and Piping | 3" OD Aluminum Tube Hose Connector 6061 T6 Aluminum Joiner Tubing with Bead Roll, 16 Gauge, 3" Length | Marked | 15 | [amazon.com](https://www.amazon.com/dp/B07TJ2L2FC) | To fit over 2.75" throttle body, needs to be 16gauge, cut and heat the pipe to stretch over the throttle body |
| Turbo and Piping | 90 Degree Elbow 2.5 to 3 inch Silicone Reducer Coupler Hose 63-76mm 4-Ply Wall Thickness 5mm Length 4inch, for Turbo Tube/Intake Exhaust/Intercooler Coolant Pipe, with 2 T-Bolt Clamps | Marked | 21 | [amazon.com](https://www.amazon.com/dp/B09F2PLHXT) | — |
| Turbo and Piping | Exhaust Gasket | Marked | 43 | [7speedshop.com](https://www.7speedshop.com/products/bmw-m20-hd-exhaust-gasket-set-turbo?variant=43689005908221) | — |
| Turbo and Piping | Exhaust Studs and nuts | Marked | 55 | [racegerman.com](https://racegerman.com/products/bmw-exhaust-manifold-stud-kit?variant=44343357145242) | — |
| Turbo and Piping | Summit Racing™ Vacuum Manifolds SUM-221050 | Marked | 43 | [summitracing.com](https://www.summitracing.com/parts/sum-221050) | — |
| Turbo and Piping | TuoLauthon 90 Degree Elbow ID 2 to 2.5 inch Silicone Coupler Reducer Hose | Marked | 22 | amazon.com/dp/B09F2798N5?ref=ppx_yo2ov_dt_b_fed_asin_title | — |
| Oil Control | M22 x 1.5 Male to -10AN Male Adapters (Pair): | Marked | 14 | amazon. Evil Energy | — |
| Oil Control | -10AN Inline Adapter 1/8npt | Marked | 14 | Amazon. Evil Energy | — |
| Oil Control | EVIL ENERGY Conductive 10AN PTFE Fuel Line Kit, Antistatic E85 Compatible PTFE Fuel Hose Kit 10FT, AN10 Nylon Braided Fuel Line Hose Black | Marked | 41 | [amazon.com](https://www.amazon.com/dp/B0F7X8HJW8) | — |
| Oil Control | Oil Pressure & Temperature Combo 100 PSI / 500*F PN: 899403 | Marked | 93 | [lowdoller-motorsports.com](https://lowdoller-motorsports.com/products/oil-pressure-temperature-combo-100-psi-500-f) | — |
| Oil Control | 19 row Oil cooler | Marked | 66 | [ebay.com](https://www.ebay.com/itm/257550869582) | — |
| Oil Control | Turbo Feed block fitting MMWFABS M12-1.5 to 4AN Steel adapter | Marked | 34 | [ebay.com](https://www.ebay.com/itm/353156120419) | — |
| Fuel | Need pump (easiest install) | Unmarked | — | — | — |
| Fuel | 5/16 Barb to 5/16" Hose Barb Fuel Pressure Take Off Adapter with 1/8" NPT Sensor Gauge Port Tube Fitting Tee Aluminum Black | Marked | 12 | Amazon | — |
| Fuel | 22RPD 60# injectors | Marked | 330 | 60# Bosch Ev14 injector 48.5mm | — |
| Fuel | 12mm Fuel Injector Spacer, 14mm top | Marked | 34 | [foreinnovations.com](https://www.foreinnovations.com/productdetails.php?ProductCode=40-002) | — |
| Fuel | 3mm Lower Injector Ring | Marked | 25 | [foreinnovations.com](https://www.foreinnovations.com/productdetails.php?ProductCode=40-021) | — |
| Fuel | Walbro 255 fuel pump | Marked | — | — | — |
| Fuel | fuel pump install kit | Marked | — | — | — |
| Fuel | ECS Tuning - SPA Turbo Adjustable FPR | Marked | 83 | — | — |
| Fuel | LowDoller Fuel pressure sensor | Marked | 46 | [lowdoller-motorsports.com](https://lowdoller-motorsports.com/products/7-16-20-female-100-psi-pressure-sensor?variant=37274007044254) | — |
| Head Gasket | ISky tooling O-ring cutter | Unmarked | — | — | — |
| Head Gasket | corteco Head Gasket | Unmarked | — | — | — |
| Head | Valve stem seals | Marked | 10 | — | — |
| Head | Rocker arms | Unmarked | — | — | — |
| Head | rocker arm shafts | Unmarked | — | — | — |
| Head | rocker arm clips | Unmarked | — | — | — |
| Head | valves | Unmarked | — | — | — |
| Head | cam | Unmarked | — | — | — |
| Exhaust | 2.5 Inch T304 Stainless Steel Exhaust Pipe Kit, 2.5'' OD, 8PCS 16-Gauge Tubing, T304 Stainless Steel, 47.3" Straight Pipes, 180 Degree U-Bends, 45 and 90 Degree Mandrel Bends | Marked | 95 | [amazon.com](https://www.amazon.com/dp/B0BCSKWMKW) | — |
| Brake Booster | EVIL ENERGY 1/2" Fuel Check Valve One Way Inline Non Return Diesel Gasoline Silver (12mm OD,2PCS) | Unmarked | — | [amazon.com](https://www.amazon.com/EVIL-ENERGY-Return-Petrol-Aluminium/dp/B085G3C7W9/ref=sr_1_2) | — |
| MISC Fittings | CNRAQR Aluminum 1/2" NPT Female Weld on Bung Weldable Fitting 4PCS | Marked | 13 | amazon | ICV hose adapter |
| MISC Fittings | SUNGATOR Hose Barb Fittings, 1/2" NPT to 3/4" Barb Air Hose Fitting, 2-Pack | Marked | 13 | amazon | Icv hose adapter |
| MISC Fittings | 3/4 brass ball valve | Marked | 35 | HD | ICV Delete (for diag) |
| MISC Fittings | CNRAQR Aluminum 3/8" NPT Female Weld on Bung Weldable Fitting 4PCS | Marked | 13 | amazon | IAT adapter |
| MISC Fittings | everlast 220 combo tig machine | Owned | — | — | Welding |
| MISC Fittings | zirconiated tungsten | Owned | — | — | — |
| MISC Fittings | dremel with carbide burrs | Marked | 25 | amazon | — |
| MISC Fittings | red scotch brite | Marked | 10 | HF | — |
| MISC Fittings | cut off wheels on 4" grinder (not ideal, a carbide miter saw would have been best) | Marked | 10 | HF | — |
| MISC Fittings | argon | Marked | $100 | Strate Welding Supply | — |
| MISC Fittings | 309L tig rod for staino and steel exhaust components | Marked | $30 | Strate Welding Supply | — |
| MISC Fittings | 5356 tig rod for intercooler piping | Marked | $40 | Strate Welding Supply | — |

</details>

## Table archive

The following tables come directly from the November 23 MSQ. Load runs high to low. Columns are engine rpm. The axes extend beyond the configured limits. A populated cell does not mean the engine was tested there. The filenames above identify source material kept separately from this document.

<details>
<summary>Volumetric efficiency (%)</summary>

| kPa / rpm |600|1100|1500|1900|2400|2800|3200|3600|4100|4500|4900|5300|5700|6200|6600|7000|
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|225|76.6|77.6|105.6|113.7|113.5|125.0|132.5|138.0|142.0|144.0|144.5|144.0|141.5|136.0|130.0|124.0|
|212|76.6|77.6|101.8|110.0|110.0|120.0|126.5|132.0|135.5|137.0|137.5|137.0|134.5|129.0|123.5|118.0|
|198|76.7|77.6|97.9|105.3|106.5|115.5|121.0|125.5|129.0|130.5|131.0|130.5|128.0|123.0|118.0|113.0|
|186|76.7|77.6|94.6|101.5|103.5|111.5|116.5|121.0|124.0|125.5|126.0|125.5|123.0|118.5|113.5|109.0|
|172|76.7|77.6|92.5|98.4|100.5|108.0|112.5|116.0|118.5|120.0|120.5|120.0|118.0|113.5|109.0|104.5|
|158|76.8|77.6|90.4|95.4|98.0|104.5|108.5|111.5|113.5|115.0|115.5|115.0|113.0|109.0|105.0|101.0|
|146|76.8|77.6|88.7|90.7|95.7|100.5|104.5|107.0|109.0|110.0|110.5|110.0|108.0|104.5|101.0|97.5|
|132|76.8|77.6|86.7|88.0|93.2|96.0|100.5|102.5|104.0|105.0|105.5|105.0|103.0|100.0|96.5|93.5|
|118|76.9|87.3|86.4|86.5|92.5|94.4|97.0|98.5|99.5|100.5|101.0|100.5|98.5|95.5|92.5|89.5|
|106|77.3|87.8|89.1|87.6|88.4|91.8|93.5|94.5|95.0|95.5|96.0|95.5|93.5|91.0|88.0|85.5|
|92|85.0|88.0|89.1|89.9|86.2|89.2|91.0|91.5|92.0|92.0|92.0|91.5|89.5|87.0|84.5|82.0|
|78|90.0|88.1|84.9|82.5|84.9|88.8|88.8|84.5|84.2|83.2|82.3|81.4|82.1|78.3|75.7|71.8|
|66|84.8|87.4|82.2|81.6|83.6|84.8|85.0|79.2|77.4|77.7|77.7|76.8|76.4|72.6|69.8|66.0|
|52|87.4|86.1|83.9|83.3|95.9|87.7|87.6|87.8|79.6|72.2|72.2|70.3|70.7|67.8|65.0|62.1|
|38|85.3|84.2|84.3|85.3|102.2|95.8|90.4|91.7|78.4|68.2|67.4|66.5|64.9|62.1|60.1|57.2|
|25|77.5|88.4|93.9|96.3|104.1|101.0|89.6|91.7|75.3|62.7|62.7|61.8|60.2|57.3|55.3|52.4|

</details>

<details>
<summary>Base ignition advance (degrees)</summary>

| kPa / rpm |600|1100|1500|1900|2400|2800|3200|3600|4100|4500|4900|5300|5700|6200|6600|7000|
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|225|5.0|5.8|6.5|7.2|8.0|8.0|8.0|8.0|8.0|8.0|9.0|9.0|9.0|10.0|10.0|10.0|
|212|5.0|9.1|9.5|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|10.0|
|198|5.0|9.6|11.0|11.5|10.0|10.0|10.0|10.0|12.0|12.0|12.0|12.0|12.0|12.0|12.0|12.0|
|186|5.0|10.2|12.0|13.0|10.0|10.0|10.0|10.5|10.5|11.0|11.0|11.5|12.0|12.0|12.5|12.5|
|172|5.0|10.7|13.0|14.5|11.5|11.5|12.0|12.0|12.5|12.5|13.0|13.5|14.0|14.0|14.5|14.5|
|158|5.0|11.3|14.3|15.5|13.5|14.0|14.0|14.5|14.5|15.0|15.5|15.5|16.0|16.5|16.5|16.5|
|146|5.0|11.8|15.4|16.4|16.0|16.5|17.0|17.5|17.5|18.0|18.0|18.5|18.5|19.0|19.0|19.0|
|132|5.0|12.3|16.1|19.0|19.0|19.5|20.0|20.5|20.5|21.0|21.0|21.0|21.0|21.0|21.0|21.0|
|118|5.0|12.9|16.9|21.0|21.5|22.0|22.5|23.0|23.5|24.0|24.0|24.0|24.0|24.0|24.0|24.0|
|106|5.0|13.4|17.5|21.8|24.5|25.5|26.0|26.5|27.0|27.0|27.0|27.0|27.0|27.0|27.0|27.0|
|92|5.0|14.0|18.3|22.7|27.5|28.5|29.5|30.5|31.5|32.0|32.0|32.0|32.0|32.0|32.0|32.0|
|78|14.0|14.5|19.1|23.6|28.0|29.4|30.9|32.4|34.5|36.2|36.2|36.2|36.2|36.2|36.2|36.2|
|66|13.3|14.0|19.7|25.8|27.9|29.7|31.4|33.1|35.5|37.4|37.4|37.4|37.4|37.4|37.4|37.4|
|52|10.0|10.0|20.5|25.4|27.9|29.9|32.0|34.0|36.7|38.9|38.9|38.9|38.9|38.9|38.9|38.9|
|38|10.0|10.0|21.2|26.3|28.6|30.4|32.2|34.0|37.5|40.3|40.3|40.3|40.3|40.3|40.3|40.3|
|25|13.0|16.7|21.9|27.2|29.2|30.8|32.4|34.0|38.2|41.6|41.6|41.6|41.6|41.6|41.6|41.6|

</details>

<details>
<summary>Target mixture (AFR as stored)</summary>

| kPa / rpm |600|1100|1500|1900|2400|2800|3200|3600|4100|4500|4900|5300|5700|6200|6600|7000|
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|225|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.5|11.5|11.5|11.3|11.3|11.3|11.3|
|212|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.5|11.5|11.5|11.3|11.3|11.3|11.3|
|198|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.6|11.5|11.5|11.5|11.3|11.3|11.3|11.3|
|186|11.7|11.7|11.7|11.7|11.7|11.7|11.7|11.7|11.7|11.5|11.5|11.5|11.4|11.4|11.4|11.4|
|172|11.8|11.8|11.8|11.8|11.8|11.8|11.8|11.8|11.8|11.7|11.7|11.7|11.6|11.5|11.5|11.5|
|158|12.0|12.0|12.0|12.0|12.0|12.0|12.0|12.0|12.0|11.9|11.9|11.9|11.7|11.7|11.7|11.7|
|146|12.2|12.2|12.2|12.2|12.2|12.2|12.2|12.2|12.2|12.1|12.1|12.1|12.0|11.9|11.9|11.9|
|132|12.5|12.5|12.5|12.5|12.5|12.5|12.5|12.5|12.5|12.3|12.3|12.3|12.2|12.2|12.2|12.2|
|118|12.9|12.9|12.9|12.9|12.9|12.9|12.9|12.9|12.9|12.8|12.8|12.8|12.6|12.6|12.6|12.6|
|106|13.4|13.5|13.6|13.6|13.5|13.4|13.4|13.4|13.4|13.3|13.3|13.3|13.3|13.3|13.3|13.3|
|92|13.9|14.0|14.2|14.2|14.1|14.0|14.0|14.0|14.0|14.0|14.0|14.0|14.0|14.0|14.0|14.0|
|78|14.2|14.3|14.6|14.6|14.5|14.5|14.5|14.5|14.5|14.5|14.5|14.5|14.5|14.5|14.5|14.5|
|66|14.9|14.4|14.8|14.9|14.9|14.8|14.8|14.8|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|
|52|14.7|14.7|14.9|15.2|15.2|15.1|15.0|14.9|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|
|38|14.7|14.7|14.9|15.1|15.1|15.0|14.9|14.8|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|
|25|14.7|14.1|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|14.7|

</details>

