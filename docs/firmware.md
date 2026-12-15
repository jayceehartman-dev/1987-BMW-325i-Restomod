# October 27–28· Unlocking Open Collector in TunerStudio

During ignition troubleshooting, output assignments appeared to revert and the **Ignition Output Mode** selector was missing. Two separate checks explained why the setting was difficult to find.

1. **Match the project definition to the ECU.** The diagnostic notes identify a March 12 TunerStudio `.ini` paired with newer October firmware. A March 18 firmware rollback was part of testing. The later uaEFI build was `master.2026.10.28.uaefi.721391972`, also recorded in the November tune. Check the project definition against the running firmware signature before interpreting saved settings.
2. **Check whether the board definition exposes the field.** The October notes trace the hidden selector to `ts_show_ignitionPinMode = false`. Enabling that flag and regenerating the matching definition was the documented route to expose the field. The TunerStudio dialog entry was `field = "Ignition Output Mode", ignitionPinMode`. Search by field name because line numbers vary by build.

The unlocked menu offered Default, Default Inverted, Open Collector and Open Collector Inverted. This selector controls output drive mode, separate from the Wasted Spark firing strategy.

**Result** — The menu became accessible. Exposing the field alone does not change ECU behavior or establish hardware support. The November 23 MSQ stores `ignitionPinMode` as `"default"`. Open Collector was available for diagnosis, with no evidence it remained selected in that tune.

[Connector reference](wiring.md)
