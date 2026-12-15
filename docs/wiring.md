# uaEFI wiring and sensor reference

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

## November 23 configuration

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

[Ignition output troubleshooting](firmware.md)
