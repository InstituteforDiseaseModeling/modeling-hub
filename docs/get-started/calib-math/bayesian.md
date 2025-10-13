# Bayesian perspective on model calibration

From a statistical perspective, what we really want is model parameters, $\theta^\ast$, that are conditioned on the observed data, $\hat{y}$,

$$
\theta^\ast \sim p(\theta | \hat{y})
$$

However, we typically cannot sample from this distribution directly. Instead we use Bayes' rule to write:

$$
\theta^\ast \sim \frac{ p(\hat{y} | \theta) p(\theta) }{ p(\hat{y}) }
$$

In the above expansion, $p(\hat{y} | \theta)$ is the _likelihood function_, $p(\theta)$ contains prior information on parameters, and $p(\hat{y})$ can be viewed as a normalizing constant that is independent from $\theta$. The likelihood is a conditional probability density, but we view it as a function of $\theta$ considering that $\hat y$ is known,

$$
\mathcal L(\theta) \triangleq p(\hat{y} | \theta).
$$


## Deterministic models
For deterministic models, the Bayesian perspective can be used after appropriate design of the prior and likelihood. The content that follows is oriented towards a stochastic simulation model, but could equally apply to deterministic models with the main simplification being that Monte Carlo replicates are not required.

## Stochastic models
For stochastic models, the problem is more challenging. Recall that each simulation of input parameters $\theta$ produces an output that is distributed according to $p(Y | \theta)$. We therefore introduce this distribution into the likelihood function and marginalize over outcomes,

$$
p(\hat{y} | \theta) = \int p(\hat{y} | y, \theta) p(y|\theta)dy.
$$

This form of the likelihood is analytically intractable in general, but what we can do is to use our stochastic model as a "function" to repeatedly sample outcomes. We therefore approximate the expectation integral over simulation outcomes using Monte Carlo sampling,

$$
\begin{align*}
p(\hat{y} | \theta) \approx \frac{1}{N} \sum_{i=1}^{N} p(\hat{y} | y_i(\theta))
\end{align*}
$$

Here, $y_i(\theta)$ is the model output using parameters $\theta$ and the $i^{th}$ seed to the random number generator. We denote by

$$\mathcal L_i(\theta) \triangleq p(\hat{y} | y_i(\theta))$$

the "sample likelihood function," or simply "kernel," with the understanding that simulation variance will be captured via Monte Carlo because the sample mean,

$$
\bar{\mathcal{L}}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \mathcal{L}_i(\theta),
$$

is an unbiased estimator of the true likelihood. Note that we could also compute the sample variance and confidence intervals based on the $T$-distribution.

<!-- emulation -->