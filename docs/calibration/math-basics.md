# Mathematical Theory

Disease models can be viewed as complex functions that map parameters, $\theta$, to various outcomes $y$. Agent-based models, like Starsim, EMOD, and LASER, are fundamentally stochastic by design. Thus with these models, each set of input parameters $\theta$ can give many different outcomes, $y_1, y_2, ...$, depending on the seed of the random number generator. We can characterize the distribution of outcomes for a given set of parameter inputs as $p(Y|\theta)$.

<!-- This docset will go over compartmental and statistic models too. How do we consider calibration with those types of models? -->

The objective of model calibration is to find a set of parameters $\Theta^\ast$ such that model outputs $y^\ast \sim p(Y=y^\ast | \theta^\ast \in \Theta^\ast)$ that are a good statistical match to real observed data $\hat{y}$.

## Likelihood functions 

The "goodness of fit" is characterized statistically by a likelihood function. To see where this comes from, know that we like the posterior distribution of model parameters, $\theta$, after conditioning on the observed data, $\hat{y}$,

$$
\theta^\ast \sim p(\theta | \hat{y})
$$

But we can't sample from this distribution directly, so instead we use Bayes' rule to write:

$$\theta^\ast \sim \frac{ p(\hat{y} | \theta) p(\theta) }{ p(\hat{y}) }$$

In the above expansion, $p(\hat{y} | \theta)$ is called the _likelihood function_. It's a probability distribution for $\hat{y}$, but we view it as a function of $\theta$. The prior information on parameters can be captured in $p(\theta)$ and $p(\hat{y})$ can be viewed as a normalizing constant that is independent from $\theta$.

At this point, we have most of the pieces in place, but the likelihood function is not yet well-defined because $p(\hat{y} | \theta)$ is a distribution rather than a value with a stochastic model. We need some way to convert this function into a scalar. There are several options here, but we often implicitly just take the most straightforward and seek the expected value,

$$
E[p(\hat{y} | \theta)] = \int p(\hat{y} | y, \theta) p(y|\theta)dy
$$

It turns out that we can't directly evaluate the expected likelihood either. But what we can do is to use our complex disease model "function" to sample from $p(y|\theta)$. We approximate the expectation integral over simulation outcomes $y$ using Monte Carlo,

$$
\begin{align*}
E[p(\hat{y} | \theta)] \approx \frac{1}{N} \sum_{i=1}^{N} p(\hat{y} | y_i(\theta))
\end{align*}
$$

Here, $y_i(\theta)$ is the $i^{th}$ evaluation of the simulation (e.g. using random seed $i$) and parameters $\theta$.

The version of the likelihood function then that we need to evaluate for each simulation is $p(\hat{y} | y_i(\theta))$. This too, is not straightforward. For notational brevity, we have collapsed the entire simulation into $y_i(\theta)$ and the data $\hat{y}$, but these variables have their own statistical properties to consider. How can we evaluate if the simulation looks like the data?

## Pseudo-likelihood functions

Common practice is to use a _pseudo-likelihood function_, selecting the functional form appropriate to the nature of the data $\hat{y}$. In doing so, we often make the simplifying assumption that various different data sources and time points are independent. This assumption allows us to treat the likelihood function as a product of independent "components," each of which can be evaluated separately.

In subsequent calibration examples, we will leverage the following (pseudo)-likelihood functional forms. Here, we provide a brief technical equation describing the pseudo-likelihood function. A more accessible explanation mapping applications to functional forms is provided in the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

### Normal

The pseudo-likelihood is
$$p(\hat{y} | y_i) = \mathcal{N}(\hat{Y} | \mu=y_i, \sigma^2),$$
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