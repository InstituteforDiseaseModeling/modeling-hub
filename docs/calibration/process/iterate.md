# Iterate

Run a calibration and look at the results. Likely, the first calibration doesn't fit the data well yet. In that case, check the following:

* Did any of the parameters hit up against their maximum or minimum limits? If so, consider the biological plausibility of an expanded range. 
* Look at the parameter sensitivity plot and assess if there are any parameters that can be removed (fixed) for the next try. Think through which one or two more parameters to add next time. 
* Think about the model&mdash;does it have the flexibility to hit the data? Make changes and start again if not. 
* Revise feature weights and revisit feature engineering. 
* Assess if edge cases are a problem and fix if they are.

<!-- Vignettes: [Tuberculosis](Tuberculosis/tb.ipynb) -->

## Examples

The following examples illustrate this concept further:

-  [RSVsim Parameter Selection](../examples/rsvsim.md)
-  [Fitting a Deterministic SIR Model using Optimization](../examples/sir.ipynb)
-  [Fitting a Stochastic SIR Model using Bayesian Analysis](../examples/stochastic_sir.ipynb)