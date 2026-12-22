# Elegoo Rapid PETG — OrcaSlicer Filament Profile

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/goofoo)

A standalone, self-contained OrcaSlicer filament profile for **Elegoo Rapid PETG**, built for use on a **Snapmaker U1**.

Values are sourced directly from OrcaSlicer's own bundled profile chain (`fdm_filament_common` → `fdm_filament_pet` → `Elegoo PETG @base` → `Elegoo Rapid PETG @System`), flattened into one file with no dependency on the Elegoo vendor profile being installed — so it imports cleanly regardless of which printer vendors you have enabled.

## Settings

| Setting | Value |
|---|---|
| Nozzle temp | 250°C (range 230–270°C) |
| Bed temp | 70°C |
| Fan speed | 30–80% |
| Flow ratio | 0.99 |
| Max volumetric speed | 18 mm³/s |
| Pressure advance | 0.052 (enabled) |

> Pressure advance and max volumetric speed were tuned on Elegoo's own hardware. If you're printing on a different printer (e.g. Snapmaker U1), run OrcaSlicer's built-in Pressure Advance and Max Volumetric Speed calibration tests to dial these in for your toolhead.

## Import

In OrcaSlicer: **File → Import → Import Configs...** and select [`Elegoo Rapid PETG.json`](./Elegoo%20Rapid%20PETG.json).

It will appear in your filament list as "Elegoo Rapid PETG" under user presets, compatible with any printer profile.

## Sources

- [Elegoo Rapid PETG product page](https://us.elegoo.com/products/rapid-petg-filament-1-75mm-colored-1kg)
- [OrcaSlicer — Elegoo Rapid PETG @System](https://github.com/OrcaSlicer/OrcaSlicer/blob/main/resources/profiles/OrcaFilamentLibrary/filament/Elegoo/Elegoo%20Rapid%20PETG%20%40System.json)
