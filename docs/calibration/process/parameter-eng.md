# Define Parameters

Think _very_ carefully about which parameters you will "open up" to the calibration. Note the distinction between _calibration_ parameters and _model_ parameters in the sense that each calibration parameter can modify one or possibly _many_ model parameters. You'll achieve better results if calibration parameters act orthogonally on the model, or at least are non-redundant.


## Examples

The following examples illustrate this concept further:

- [RSVsim Parameter Selection](../examples/rsvsim.md)
- [Starsim's Calibration Class](../examples/starsim.md)
- [Fitting a Deterministic SIR Model using Optimization](../examples/sir.ipynb)
- [Fitting a Stochastic SIR Model using Bayesian Analysis](../examples/stochastic_sir.ipynb)