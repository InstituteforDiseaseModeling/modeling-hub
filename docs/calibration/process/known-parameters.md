# Re-identify Known Parameters

The first calibration should not use real data, but rather data from a simulation with known parameters. Is the algorithm able to "re-identify" known parameters? Start by calibrating just two parameters. Not only is 2D relatively easy for most algorithm, but you can/should also visualize simulation outputs over the two input parameters. (Note that if the model is stochastic, it's unlikely to perfectly match the original parameters, especially if simulation replicates are not employed.)

## Examples

The following examples illustrate this concept further:

- [RSVsim Parameter Selection](../examples/rsvsim.md)
- [Fitting a Deterministic SIR Model using Optimization](../examples/sir.ipynb)
- [Fitting a Stochastic SIR Model using Bayesian Analysis](../examples/stochastic_sir.ipynb)
- [Typhoid Model with Intrahost Immunity](../examples/typhoidsim.md)