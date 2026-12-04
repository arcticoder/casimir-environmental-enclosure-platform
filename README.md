# casimir-environmental-enclosure-platform

Research code for a digital-twin model of an environmental enclosure for precision experiments: vacuum-stability modelling, thermal compensation, vibration and angular-parallelism control, material property lookups, and uncertainty-quantification (UQ) scripts.

**Status: simulation and design-study code. No enclosure has been built or tested.** Figures for vacuum levels, temperature stability and vibration suppression in the older README are design targets or outputs of the author's models. They are not measured performance. Life-support, crew or mission-readiness statements from earlier drafts have been removed; the code does not cover them.

## Layout

| Area | Location | Notes |
|---|---|---|
| Digital twin | `src/digital_twin/` | `DigitalTwinCore` and its configuration and state classes; Kalman filtering, robust and predictive control, UQ and multi-physics coupling |
| Vacuum | `src/vacuum/` | Pumping and vacuum-engineering models |
| Thermal | `src/thermal/` | Thermal compensation and drift control |
| Vibration | `src/vibration/` | Vibration and angular-parallelism control |
| Materials | `src/materials/` | Material property database |
| Top-level scripts | `enhanced_vacuum_stability_uq.py`, `cross_domain_uncertainty_propagation.py`, `example_usage.py` | UQ and usage examples |
| Tests | `tests/test_comprehensive_validation.py` | Validation tests |

## Setup

```bash
pip install -r requirements.txt
```

## Running

```bash
# Usage example
python example_usage.py

# Vacuum-stability UQ
python enhanced_vacuum_stability_uq.py

# Cross-domain uncertainty propagation
python cross_domain_uncertainty_propagation.py

# Tests
python -m pytest tests/ -v
```

## Limitations

- Models use assumed coefficients and material values. Check each value in `src/materials/` before using the output for any design work.
- The control loops run against simulated plants.
- UQ results depend on the assumed input distributions, not on measurements from a real chamber.
- The `docs/` reports include summary tables from the author's runs. Re-run the scripts to check any figure you plan to cite.

## Licence

Released into the public domain under the [Unlicense](https://unlicense.org/). See [LICENSE](LICENSE) if present.
