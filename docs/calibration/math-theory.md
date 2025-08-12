# Mathematical Theory

This section develops the principles of model calibration from a statistical perspective. Core topics covered include problem formulation, goodness-of-fit (likelihood) functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation

Disease models can be viewed as complex functions that map input parameters, $\theta$, to outputs, $y$. While some models are deterministic, meaning they produce the same output for a given input every time, others are stochastic. Agent-based models, like Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can give many different outputs, $y_1, y_2, ...$, depending on the seed of the random number generator.

We characterize the distribution of outputs for a given set of parameter inputs as $p(Y|\theta)$. For deterministic models, this distribution is compactly described by the Dirac delta function, all the mass is in one point. For stochastic models, we view each simulation as a sample from this distribution.

<!-- This docset will go over compartmental and statistic models too. How do we consider calibration with those types of models? -->

Model calibration seeks to identify set of input parameters $\Theta^\ast$ containing one or more points $\theta \in \Theta^\ast$ that yield outputs $p(Y|\theta)$ that closely match the real-world observed data $\hat{y}$. Approaches based on optimization typically seek the single best $\theta^\ast \in \Theta^\ast$ that maximizes the "goodness of fit" between $p(Y|\theta)$ and $\hat{y}$. Approaches based on posterior sampling seek to fully characterize $\Theta^\ast$.

## Likelihood functions 

From a statistical perspective, what we really want is model parameters, $\theta^\ast$, that are conditioned on the observed data, $\hat{y}$,

$$
\theta^\ast \sim p(\theta | \hat{y})
$$

However, we typically cannot sample from this distribution directly. Instead we use Bayes' rule to write:

$$
\theta^\ast \sim \frac{ p(\hat{y} | \theta) p(\theta) }{ p(\hat{y}) }
$$

In the above expansion, $p(\hat{y} | \theta)$ is the _likelihood function_. The likelihood is a conditional probability density, but we view it as a function of $\theta$ considering that $\hat y$ is known. The prior information on parameters can be captured in $p(\theta)$ and $p(\hat{y})$ can be viewed as a normalizing constant that is independent from $\theta$.

### Deterministic models
For deterministic models, we'll soon see how this Bayesian perspective can be used after appropriate design of the prior and likelihood.

### Stochastic models
The problem is more challenging for stochastic models. Recall that each input $\theta$ is a sample from a distribution, $p(Y | \theta)$. Therefore, we need some way to convert the likelihood function into a scalar. There are several options here, but we often just take the expected value,

$$
E[p(\hat{y} | \theta)] = \int p(\hat{y} | y, \theta) p(y|\theta)dy
$$

It turns out that we can't evaluate this expected likelihood analytically. But what we can do is to use our stochastic disease model "function" to sample outcomes$. We therefore approximate the expectation integral over simulation outcomes using Monte Carlo,

$$
\begin{align*}
E[p(\hat{y} | \theta)] \approx \frac{1}{N} \sum_{i=1}^{N} p(\hat{y} | y_i(\theta))
\end{align*}
$$

Here, $y_i(\theta)$ is the $i^{th}$ evaluation of the simulation (e.g. using the $i^{th}$ random seed) and parameters $\theta$.


## Pseudo-likelihood functions


The form of the likelihood function that we need to evaluate is 
$p(\hat{y} | y(\theta))$ for deterministic models and $p(\hat{y} | y_i(\theta))$ for $i=1, \ldots, N$ for stochastic models.  For notational brevity, we have collapsed the entire simulation into $y(\theta)$ and all data $\hat{y}$, but note that these variables have their own statistical properties to consider. With this in mind, what functional form should we use for the likelihood function? How can we quantify how well the simulation matches the data?

Because we we rarely know the true likelihood function, common practice is to use a _pseudo-likelihood function_, selecting the functional form appropriate to the nature of the data $\hat{y}$. In doing so, we often make the simplifying assumption that various different data sources and/or time points are independent. This assumption allows us to treat the likelihood function as a product of independent "components," each of which can be evaluated separately,

$$
p(\hat{y} | y(\theta)) \approx \prod_{j=1}^{M} \mathcal L_j(\hat{y}_j | y_j(\theta)).
$$

It's often easier to calculate the log of the (pseudo) likelihood function. In this case, the right hand side will be a sum of log likelihood terms.

Applied examples of model calibration introduced later in this tutorial require knowledge of a few important likelihood functional forms. Next, we formally introduce these components and explain typical use cases. For a more accessible explanation mapping applications to functional forms, please refer to the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

### Normal

The normal distribution, also called Gaussian, is a common choice for continuous data. It is characterized by its mean and variance,

$$p(\hat{y} | y) = \mathcal{N}(\hat{y} | y, \sigma^2).$$

Notice that we center this distribution at each simulated result, $\mu=y(\theta)$. For the variance, we use the variance of the observed data. 


where $\sigma$ typically comes from uncertainty in the observed data. For example, if a 95% confidence interval is provided along with the mean estimate, the standard deviation can be back calculated.

For purposes of maximizing likelihood, to be described below, a normal component is equivalent to a traditional squared error pseudo-metric. To see this, first note that

$$
\begin{align*}
\mathcal{N}(\hat{Y} | \mu=y_i, \sigma^2) &= \frac{1}{\sqrt{2\pi\sigma^2}}\exp{\left(\frac{-(y_i - \hat{Y})^2}{2\sigma^2}\right)}.
\end{align*}
$$

Maximizing the likelihood is equivalent to maximizing the log likelihood, as log is a monotonic function, so we have 

$$
\begin{align*}
\max_\theta \ p(\hat{y} | \theta) &= \max_\theta \ \log\left( p(\hat{y} | \theta) \right)\\
&= \max_\theta \ \log\left( \frac{1}{\sqrt{2\pi\sigma^2}}\exp{\left(\frac{-(y_i - \hat{Y})^2}{2\sigma^2}\right)} \right)\\
&= \max_\theta \ \log\left( \frac{1}{\sqrt{2\pi\sigma^2}} \right) - \frac{(y_i - \hat{Y})^2}{2\sigma^2}\\
&= \max_\theta \ - \frac{(y_i - \hat{Y})^2}{2\sigma^2}\\
\end{align*},
$$

so the same as squared error.


### Binomial

$$
p(\hat{y} | y) = \text{Binomial}(x_{\hat{y}} | n=n_{\hat{y}}, p=p_y)
$$

### Beta binomial

<!-- This needs more plain language context -->

$$
p(\hat{y} | y) = \text{BetaBinomial}(x_{\hat{y}} | n=n_{\hat{y}}, \alpha=x_y, \beta=n_y-x_y)
$$

### Poisson

<!-- This needs more plain language context and review from Dan -->

$$
p(\hat{y} | y) = \text{Poisson}(x_{\hat{y}} | \lambda=\alpha=x_y)
$$

### Gamma Poisson

<!-- TODO, it's more complicated than this -->

$$
p(\hat{y} | y) = \text{GammaPoisson}(x_{\hat{y}} | \lambda=\alpha=x_y)
$$

<!-- Does this need another section heading, or is this a version of Gamma Poisson? -->
Several different pseudo-likelihood functions can be combined together to form a composite likelihood, with the key assumption being that the components are statistically independent. The workflow performs calculations in the log space, and offers each log likelihood component $\mathcal{L}_i$ a weight $w_i$. The composite likelihood is calculated as:

$$
\mathcal L(\theta) = \sum_{i=1}^N w_i \mathcal L_i(\theta)
$$

## Posterior sampling vs. maximizing 

Ideally, model calibration would result in a sample of parameters from the posterior distribution, $\theta^* \sim p(\theta | \hat{y})$. However, such a sample is challenging to obtain for agent-based models considering the models are relatively slow to evaluate, stochastic, and often have many uncertain inputs. While a true posterior sample is challenging to obtain, we have found success using a method called history matching.

<!-- I think all of these concepts need to be fleshed out a bit more -->


Depending on the nature of the analysis, it may not be necessary to capture and propagate parameter uncertainty. Instead, it is often sufficient to seek the single "best" input set $\theta$ by maximizing the likelihood function.

$$
\theta^* = \max_\theta \ p(\hat{y} | \theta).
$$

Likelihood optimization is non-trivial, again because the cost functional is stochastic and can only be evaluated at a limited number of points. However, we have had good success with a class of methods known as Bayesian optimization (BO). BO is a global optimization technique (as opposed to a local gradient method) that typically places each new simulation at the point of maximal expected improvement.