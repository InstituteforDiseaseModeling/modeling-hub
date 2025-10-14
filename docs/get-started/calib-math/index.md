# The mathematics of model calibration

This section develops the principles of model calibration from a statistical perspective. Core topics covered include problem formulation, goodness-of-fit (likelihood) functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation

Disease models can be viewed as complex functions that map input parameters, $\theta$, to outputs, $y$. While some models are deterministic, meaning they produce the same output for a given input every time, others are stochastic. Agent-based models, such as Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can give many different outputs, $y_1, y_2, ...$, depending on the seed of the random number generator.

We characterize the distribution of outputs for a given set of parameter inputs as $p(Y|\theta)$. For deterministic models, this distribution is compactly described by the Dirac delta function, all the mass is in one point. For stochastic models, we view each simulation as a sample from this distribution.

<!-- This docset will go over compartmental and statistic models too. How do we consider calibration with those types of models? -->

Model calibration seeks to identify a set of input parameters $\Theta^\ast$ containing one or more points $\theta \in \Theta^\ast$ that yield model outputs $y(\theta)$ that closely match the real-world observed data $\hat{y}$. Approaches based on optimization typically seek the single best $\theta^\ast \in \Theta^\ast$ that maximizes the "goodness of fit" between model and data. Approaches based on posterior sampling seek to fully characterize $\Theta^\ast$.


<!-- TODO: Trajectory selection -->

