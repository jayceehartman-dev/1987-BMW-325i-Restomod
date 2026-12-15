# E30 project guide

1. [Mechanical history](build.md) follows the original idle miss through the turbo conversion.
2. [Wiring and sensors](wiring.md) separates the November configuration from earlier pin tests.
3. [Firmware and TunerStudio](firmware.md) explains why the ignition output menu was hidden.
4. [Parts and sourcing](../parts/README.md) includes a spreadsheet-ready ledger.
5. [Tune revisions](../tunes/README.md) compares the three November snapshots.
6. [Road data](../logs/README.md) links the measurements to the [boost plot](../images/README.md).

## Outstanding work
Before further high-load testing, resolve the reported misfire and smoke, confirm fuel pump shutdown and verify fuel pressure, wideband data and base timing. No later record here establishes that those checks passed.

- [ ] Photograph the harness ends and document the sensor returns and pull-up circuits. Record injector bank membership, coil towers, plug type, gap, tach circuit and actual timing.
- [ ] Verify head sealing, compression, turbo drain, manifold repairs, wastegate spring and final plumbing.
- [ ] Establish injector reference pressure, latency data and retention. Compare native lambda, fuel pressure and wideband status against each drive’s actual tune.
- [ ] Capture throttle tip-in, lift-off and hot restarts separately. Record final idle bypass position and log commanded fuel cut during rich deceleration.
- [ ] Document knock monitoring and resolve the 12 psi target versus cut threshold before electronic control testing.
- [ ] Future work includes sequential injection with phase sensing and individual injector channels, clutch and differential evaluation, and chassis repairs.
