# Visualize Early

Early and often, visually assess how well the predicted probabilities from the model align with observed frequency of events using diagnostic plots, also referred to as calibration curves. In a well-calibrated model, if a model predicts that an event has a 30% chance of occurring, this should align with the real-world observation of that event. There are a few different types of diagnostic plots, but generally they bin events by probability and graph predicted values against observed values to highlight deviations from an idea diagonal line. 

For example, if the curve is above the diagonal, the model overestimates probabilities; if the curve is below the diagonal, the model underestimates probabilities. For more information see the [tidyverse blog on calibration](https://www.tidyverse.org/blog/2022/11/model-calibration/#calibration-plots).


## Examples

The following examples illustrate this concept further:

- [RSVsim Parameter Selection](../examples/rsvsim.md)
- [Starsim's Calibration Class](../examples/starsim.md)
- [Fitting Simple SIR Models to Synthetic Data](../examples/sir.ipynb)
- [Typhoid Model with Intrahost Immunity](../examples/typhoidsim.md)