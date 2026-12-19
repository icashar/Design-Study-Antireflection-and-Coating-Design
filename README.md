# Antireflection Coating Design for Silicon Solar Cells

**Does zero reflection mean maximum solar power? Not quite.**

Bare silicon reflects about 31% of incoming sunlight. This design study models two- and three-layer antireflection coatings in Python and finds the layer design that lets the most sunlight into the cell.

![Reflectivity of the analytic and optimized double-layer designs, with the solar spectrum behind](images/double_layer_spectra.png)

**[Read the full report (PDF)](report.pdf)**

## Key result

The textbook quarter-wave design removes reflection at one wavelength (650 nm). Accepting a little reflection there widens the low-reflection band and lets in more power overall.

| Design | Transmitted power (W/m²) | Light reflected |
|---|---|---|
| No coating | 691 | 31% |
| Two layers, textbook design | 929.6 | 7.0% |
| Two layers, optimized | 943.4 | 5.6% |
| Three layers, textbook design | 950.5 | 4.9% |
| **Three layers, optimized** | **955.9** | **4.4%** |

Values cover 200–2200 nm with about 1000 W/m² of incoming light. They are the light power entering the cell, not electrical output.

## How it works

1. **Model:** the transfer matrix method tracks the forward and backward waves through every layer, including multiple reflections.
2. **Evaluate:** reflectivity is calculated from 200 to 2200 nm in 1 nm steps.
3. **Integrate:** transmission is weighted by a model of the solar spectrum to get total power.
4. **Optimize:** layer index and design wavelength are swept to find the maximum.

![Transmitted power for each layer index and design wavelength](images/power_map.png)

## Best designs

| | Layer indices | Design wavelength |
|---|---|---|
| Two layers | 1.40 / 2.28 | 565 nm |
| Three layers | 1.40 / 2.15 / 3.15 | 650 nm |

For three layers, only the middle index was varied.

![Reflectivity of the textbook and optimized triple-layer designs](images/triple_layer_spectra.png)

## Limits and next steps

The model assumes light arriving straight on and ideal materials that absorb nothing. Next steps:

- Account for the sun's changing angle through the day
- Use measured material data, including absorption
- Check the best designs against materials that can actually be deposited

## About

Individual design study project for ELG 3106 (Electromagnetic Engineering), University of Ottawa, Fall 2026.

By Ica Ishimwe · [LinkedIn](https://www.linkedin.com/in/ica-ishimwe)
