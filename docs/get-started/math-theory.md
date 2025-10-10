# The Mathematics of Model Calibration

This section develops the principles of model calibration from a statistical perspective. Core topics covered include problem formulation, goodness-of-fit (likelihood) functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation

Disease models can be viewed as complex functions that map input parameters, $\theta$, to outputs, $y$. While some models are deterministic, meaning they produce the same output for a given input every time, others are stochastic. Agent-based models, such as Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can give many different outputs, $y_1, y_2, ...$, depending on the seed of the random number generator.

We characterize the distribution of outputs for a given set of parameter inputs as $p(Y|\theta)$. For deterministic models, this distribution is compactly described by the Dirac delta function, all the mass is in one point. For stochastic models, we view each simulation as a sample from this distribution.

<!-- This docset will go over compartmental and statistic models too. How do we consider calibration with those types of models? -->

Model calibration seeks to identify a set of input parameters $\Theta^\ast$ containing one or more points $\theta \in \Theta^\ast$ that yield model outputs $y(\theta)$ that closely match the real-world observed data $\hat{y}$. Approaches based on optimization typically seek the single best $\theta^\ast \in \Theta^\ast$ that maximizes the "goodness of fit" between model and data. Approaches based on posterior sampling seek to fully characterize $\Theta^\ast$.


<!-- TODO: Trajectory selection --> 
<!-- TODO: Emulation --> 

## Bayesian perspective on model calibration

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


### Deterministic models
For deterministic models, the Bayesian perspective can be used after appropriate design of the prior and likelihood. The content that follows is oriented towards a stochastic simulation model, but could equally apply to deterministic models with the main simplification being that Monte Carlo replicates are not required.

### Stochastic models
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

## Pseudo-likelihood functions

The form of the likelihood function that we need to evaluate is 
$\mathcal L(\theta)$ for deterministic models and $\mathcal L_i(\theta)$ for $i=1, \ldots, N$ for stochastic models.  For notational brevity, we have collapsed the entire simulation output into $y(\theta)$ and all data into $\hat{y}$, but note that these variables have their own statistical properties to consider. With this in mind, what functional form should we use for the likelihood function? How can we quantify how well the simulation matches the data?

Because we rarely know the true likelihood function, common practice in Bayesian analysis is to use a _pseudo-likelihood function_, selecting the functional form appropriate to the nature of the data $\hat{y}$. In doing so, we often make the simplifying assumption that various different data sources and/or time points are independent. This assumption allows us to treat the likelihood function for sample $i$ as a product of $j=1, \ldots, M$ independent "components," each of which can be evaluated separately,

$$
\mathcal L_i(\theta) \approx \prod_{j=1}^{M} \mathcal L_{i,j}(\theta).
$$

We will drop the subscript $j$ for notational brevity in the remainder of this document. Computationally, it's often more efficient to work with the log of the likelihood function, denoted $\ell_{i}(\theta)$.

Applied examples of model calibration introduced later in this tutorial require knowledge of a few important likelihood functional forms. Next, we formally introduce these components and explain typical use cases. For a more accessible explanation mapping applications to functional forms, refer to the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

----

### Normal

#### Use case
The Normal (Gaussian) distribution is a common choice for continuous data, especially when measurement errors are approximately symmetric and data represent averages of many independent events. By the Central Limit Theorem, means of repeated samples tend toward normality even if the underlying process is not normal.

#### Application
Let the observed data be a continuous value $\hat{y}$ (or vector of values). For each replicate $i$, the simulation produces an output $y_i(\theta)$. We center the normal distribution at the simulated output and set the variance to reflect the measurement uncertainty in the observed data:
$$
\mu_i(\theta) = y_i(\theta), \qquad \sigma^2 = \sigma^2_{\mathrm{obs}}.
$$
If a confidence interval is reported with the observed mean, $\sigma_{\mathrm{obs}}$ can be back-calculated.

#### Probability mass function (PMF) and kernel
$$
\mathcal{N}(x \mid \mu,\sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} 
\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),
$$

$$
\mathcal{L}_i(\theta) = \mathcal{N}\!\big(\hat{y} \,\big|\, \mu_i(\theta),\, \sigma^2_{\mathrm{obs}}\big).
$$

#### Notes

- For stochastic models, variation across replicates $y_i(\theta)$ is integrated out via Monte Carlo, not added into $\sigma^2$.
- In log space:

    $$
    \ell_i(\theta) = -\tfrac{1}{2}\log(2\pi\sigma^2_{\mathrm{obs}})
    - \tfrac{(\hat{y}-y_i(\theta))^2}{2\sigma^2_{\mathrm{obs}}}.
    $$

- When performing calibration using optimization methods to find the best parameters, maximizing the normal likelihood is equivalent to minimizing squared error. To see this:

    $$
    \begin{align*}
    \ell_i(\theta) &= \log \mathcal{N}(\hat{y} \mid y_i(\theta), \sigma^2_{\mathrm{obs}}) \\
    &= -\tfrac{1}{2}\log(2\pi\sigma^2_{\mathrm{obs}}) 
    - \frac{(y_i(\theta) - \hat{y})^2}{2\sigma^2_{\mathrm{obs}}}.
    \end{align*}
    $$
    
Since the first term does not depend on $\theta$, maximizing $\ell_i(\theta)$ reduces to minimizing $(y_i(\theta)-\hat{y})^2$. Thus, normal likelihood maximization and least-squares fitting yield the same "best" parameter estimates.

---

### Binomial

#### Use case
The binomial distribution is appropriate when the data are “successes out of trials.” An example is the number of positive test results out of total tests conducted in a clinical trial or population survey. The distribution models the number of trials and the probability of success on each trial.

#### Application
Let the observed data be $\hat{x}$ successes out of $\hat{n}$ trials. For each simulation replicate $i$, the simulation provides $x_i(\theta)$ successes out of $n_i(\theta)$ trials, from which we form a probability, $p_i(\theta)$.

When forming $p_i(\theta)$ from counts, one can optionally apply smoothing to avoid problems when $x_i$ is $0$ or equal to $n_i$:

- **No smoothing:** $p_i(\theta) = \dfrac{x_i(\theta)}{n_i(\theta)}$
- **Laplace smoothing:** $p_i(\theta) = \dfrac{x_i(\theta)+1}{n_i(\theta)+2}$

#### PMF and kernel

$$
\mathrm{Binomial}(x \mid n, p) = \binom{n}{x}\, p^x (1-p)^{n-x},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{Binomial}\!\big(\hat{x} \,\big|\, \hat{n},\ p_i(\theta)\big).
$$

#### Notes

- $\hat{n}$ from observed data is always used in the PMF; simulated $n_i(\theta)$ is only used to compute $p_i(\theta)$.  
- In log space:

    $$
    \ell_i(\theta) = \log\binom{\hat{n}}{\hat{x}} + \hat{x} \log p_i(\theta) + (\hat{n} - \hat{x}) \log\!\big(1 - p_i(\theta)\big).
    $$

---

### Beta–binomial

#### Use case
The beta–binomial extends the binomial to allow over-dispersion (extra variability beyond what the binomial models, as is the case when the success probability varies between trials).

#### Application
Observed data are $\hat{x}$ successes out of $\hat{n}$ trials. For replicate $i$, the simulation produces $x_i(\theta)$ successes out of $n_i(\theta)$ trials. We place a beta-distributed prior on $p$ and update with the simulation counts:

$$
\alpha_i(\theta) = x_i(\theta) + \alpha_0, \qquad
\beta_i(\theta)  = n_i(\theta) - x_i(\theta) + \beta_0 ,
$$

where $(\alpha_0,\beta_0)$ are prior parameters that must be positive (most choose $\alpha_0=1,\ \beta_0=1$).

#### PMF and kernel

$$
\mathrm{BetaBinomial}(x \mid n, \alpha, \beta) =
\binom{n}{x}\, \frac{B(x+\alpha,\, n-x+\beta)}{B(\alpha,\beta)},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{BetaBinomial}\!\big(\hat{x} \,\big|\, \hat{n},\ \alpha_i(\theta),\ \beta_i(\theta)\big).
$$

#### Notes

- $(\alpha_0,\beta_0)$ should be chosen to reflect prior belief; the default $(1,1)$ is uniform over $p$.  
- The model assumes $p \sim \mathrm{Beta}(\alpha,\beta)$ and $x \mid p \sim \mathrm{Binomial}(n,p)$. Marginalizing over $p$ yields the beta–binomial probability mass function (PMF).

---

### Poisson

#### Use case
The Poisson distribution is appropriate for counts of events occurring independently at a constant rate over a fixed time, space, or exposure. It is characterized by a single rate (intensity) parameter $\lambda$, which equals both the mean and variance.

#### Application
Let $\hat{x}$ be the observed count over exposure $\hat{E}$. For replicate $i$, the simulation produces $x_i(\theta)$ over exposure $E_i(\theta)$.

Convert the simulated count to a rate and scale to the observed exposure:

$$
r_i(\theta) = \frac{x_i(\theta)}{E_i(\theta)}, \qquad
\lambda_i(\theta) = r_i(\theta) \times \hat{E}.
$$

#### PMF and kernel

$$
\mathrm{Poisson}(x \mid \lambda) = \frac{\lambda^x e^{-\lambda}}{x!},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{Poisson}\!\big(\hat{x} \,\big|\, \lambda_i(\theta)\big).
$$

#### Notes

- Assumes $\mathrm{Var}(X)=\mathbb{E}[X]=\lambda$. Over-dispersion suggests using the gamma–Poisson.  
- In log space:

  $$
  \ell_i(\theta) = \hat{x} \log \lambda_i(\theta) - \lambda_i(\theta) - \log(\hat{x}!).
  $$

---

### Gamma–Poisson (negative binomial)

#### Use case
The gamma–Poisson (negative binomial) models over-dispersed counts where variance exceeds the mean, common in clustered or heterogeneous event data. It arises when the Poisson rate $\lambda$ has a gamma prior.

#### Application
From the data, we observe count $\hat{x}$ over "exposure" $\hat{E}$ that could represent person-time. For each replicate $i$, the simulation produces $x_i(\theta)$ events over exposure $n_i(\theta)$.

Rate model with prior and posterior:

$$
\lambda \sim \mathrm{Gamma}(1,1), \quad
x_i(\theta) \mid \lambda, n_i(\theta) \sim \mathrm{Poisson}(\lambda\, n_i(\theta)),
$$

$$
\lambda \mid x_i, n_i \sim \mathrm{Gamma}\!\big(\alpha_i, \beta_i\big),\quad
\alpha_i=1+x_i(\theta),\ \beta_i=1+n_i(\theta).
$$

#### Predictive negative binomial parameters

$$
n = \alpha_i, \quad
p = \frac{\beta_i}{\beta_i + \hat{E}} = \frac{1 + n_i(\theta)}{1 + n_i(\theta) + \hat{E}}.
$$

#### PMF and kernel

$$
\mathrm{NegBin}(x \mid n,p) = \binom{x+n-1}{x} (1-p)^x\, p^n,
$$

$$
\mathcal{L}_i(\theta) = \mathrm{NegBin}\!\big(\hat{x} \,\big|\, n=\alpha_i,\ p=\tfrac{\beta_i}{\beta_i+\hat{E}}\big).
$$

#### Notes

- When $\alpha_i \to \infty$ with fixed mean, the gamma–Poisson reduces to the Poisson kernel defined earlier.
- Mean and variance:

    $$
    \mathbb{E}[\hat{X}] = n\frac{1-p}{p}, \quad
    \mathrm{Var}(\hat{X}) = \mathbb{E}[\hat{X}] + \frac{\mathbb{E}[\hat{X}]^2}{n}.
    $$

- Evaluate $\ell_i(\theta)$ in log space using log-gamma (`lgamma`) functions to avoid overflow.
- For prior $\mathrm{Gamma}(\alpha_0,\beta_0)$ instead of $\mathrm{Gamma}(1,1)$, replace $1$ with $\alpha_0$ and $\beta_0$ above.

---

### Dirichlet–multinomial

#### Use case
Compositional counts across $K$ categories with over-dispersion relative to the multinomial.For example, cases by strain, age group, or region.

#### Hierarchical model

$$
\boldsymbol{\pi} \sim \mathrm{Dirichlet}(\mathbf{1}), \quad
\mathbf{X} \mid \boldsymbol{\pi} \sim \mathrm{Multinomial}(n, \boldsymbol{\pi}),
$$

with symmetric prior $\mathbf{1}=(1,\dots,1)$.

#### Application
Observed counts $\hat{\mathbf{x}}=(\hat{x}_1,\dots,\hat{x}_K)$ with $\hat{n}=\sum_j \hat{x}_j$. For replicate $i$, simulated counts $\mathbf{s}_x=(s_{x,1},\dots,s_{x,K})$.

Set concentration parameters:

$$
\boldsymbol{\alpha}_i(\theta) = \mathbf{s}_x + \mathbf{1} = (s_{x,1}+1,\dots,s_{x,K}+1).
$$

#### PMF and kernel

$$
\mathrm{DirMult}(\mathbf{x}\mid n,\boldsymbol{\alpha}) =
\binom{n}{x_1,\dots,x_K} \frac{B(\mathbf{x}+\boldsymbol{\alpha})}{B(\boldsymbol{\alpha})},
$$

$$
B(\boldsymbol{\alpha})=\frac{\prod_j \Gamma(\alpha_j)}{\Gamma(\sum_j \alpha_j)},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{DirMult}\!\big(\hat{\mathbf{x}} \,\big|\, \hat{n},\ \boldsymbol{\alpha}_i(\theta)\big).
$$

#### Notes

- Simulated total $n_i=\sum_j s_{x,j}$ not used in the PMF directly; it only informs $\boldsymbol{\alpha}_i$.  
- $\mathbb{E}[\pi_j] = \alpha_j / \sum_m \alpha_m$. Larger $\sum_j \alpha_j$ reduces over-dispersion; in the fixed-ratio limit, converges to multinomial.  
- Evaluate in log space with `lgamma` for stability.

## Optimization vs. posterior sampling

There are two main approaches to model calibration. The right choice depends on the specific goals of the analysis and the characteristics of the model.

### Optimization

With an optimization-based approach, we seek to find the best parameters according to some objective function, $f$,

$$
\theta^* = \max_\theta \ f(\hat y, y(\theta)).
$$

Most often, we choose to maximize the (pseudo)-likelihood function, $f(\hat y, y(\theta)) = \mathcal L(\theta)$, but a common alternatives include absolute and squared error (result is the same as a normal likelihood).

For stochastic models, the added challenge is that each parameter set $\theta$ produces a distribution of possible objective values rather than a single result. Therefore, we often seek to maximize the expected value of the objective function,

$$
\mathbb{E}[f] = \int f(\hat y, y) p(y | \theta) dy,
$$

and again can make progress using Monte Carlo sampling,

$$
\mathbb{E}[f] \approx \frac{1}{N} \sum_{i=1}^N f(\hat y, y_i(\theta)).
$$

#### Uniqueness
From a theory perspective, the best parameters can be uniquely determined in some cases. A sufficient condition for uniqueness is that 1) the model must be identifiable, meaning that no two parameter sets give the same likelihood for all data, and 2) the log-likelihood must be strictly concave over the feasible parameter space (or at least strictly concave in a neighborhood containing the optimum). Again, these conditions are sufficient but not necessary; other combinations of conditions can also yield a unique optimum.

But these criteria are rarely met with complex epidemiological models. Additionally, the model is stochastic and we rarely perform enough replicates to accurately estimate the objective surface. Nonetheless, optimization still provides a useful point estimate.

#### Numerical methods
Likelihood optimization is non-trivial methodologically; again because the objective functional is stochastic and can only be evaluated at a limited number of points. However, we have had good success with a class of methods known as Bayesian optimization, using [Optuna](https://optuna.org) specifically. Bayesian optimization is a global optimization technique (as opposed to a local gradient method) that typically places each new simulation at the point of maximal expected improvement.

#### Limitations
The main limitation of an optimization-based calibration — especially when the objective is not a likelihood function — is that it produces only a single best-fit parameter vector. Without a likelihood, there is no direct statistical framework (such as the Fisher information or Cramér–Rao bound) to quantify parameter uncertainty. While resampling methods like the bootstrap can provide approximate confidence intervals, these require additional computation and still rely on assumptions about the stability of the fitted model. In contrast, a full Bayesian approach naturally yields the entire posterior distribution, providing a richer picture of parameter uncertainty.

### Posterior sampling

Instead, we can turn to methods that seek to find a collection of parameter samples from the posterior distribution, following the Bayesian formulation described above.

While a full Bayesian analysis is typical for statistical and deterministic epi models using techniques like Markov Chain Monte Carlo (MCMC), it is less common in agent-based models due to their high-dimensional input spaces, stochasticity, and computational intensity.

Traditional single-chain MCMC is often inefficient for stochastic models such as agent-based models. Each likelihood evaluation may require multiple expensive simulator runs to reduce Monte Carlo noise in $\bar{\mathcal L}(\theta)$, and the many serial evaluations needed for burn-in and mixing can make computation prohibitive. While Metropolis–Hastings acceptance rules still apply if you can compute an unbiased likelihood estimate, high-variance estimates lead to poor mixing, often requiring advanced methods such as pseudo-marginal MCMC[^2], particle MCMC[^3], or likelihood-free approaches like approximate Bayesian computation (ABC)[^4][^7].

A promising alternative for capturing parametric uncertainty is History Matching [^Vernon, I., Goldstein, M., & Bower, R. G. (2010)]. This algorithm starts with a set of parameters and iteratively rules out parameter regions that are implausible given the data. On each wave (iteration), one or more outputs are emulated. We describe emulation, as used in history matching and Bayesian optimization, in the next section.

## Emulation for stochastic models

A challenge we face with stochastic models lies in producing unbiased estimates of the likelihood. In the methods above, we described an approach based on Monte Carlo,

$$
\bar{\mathcal L}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \mathcal L_i(\theta),
$$

But this approach requires simulating the model $N$ times for each likelihood evaluation, which could be very computationally expensive in practice.

Emulation provides an alternative way to approximate the likelihood by borrowing information from simulation outputs that are nearby in parameter space. An "emulator" is just a quick-to-evaluate statistical function that guesses the likelihood at a point $\theta$ based on the outputs of nearby simulations (training data). Most emulators have parameters that must be learned, these are called hyperparameters.

There are two main approaches that are commonly used in practice:

1. Directly emulate the likelihood (or log-likelihood).
1. Emulate model outputs, and then use those to calculate the likelihood.

!!! note "Warning"

    Emulated likelihoods are usually biased. The result is that the posterior samples will not be distributed perfectly according to the true likelihood, a guarantee that comes from unbiased estimation. Instead, what you’ll get the “posterior” under the approximate likelihood surface defined by the emulator. In practice, however, a well-trained emulator can still provide such dramatic performance improvements that the small bias in posterior samples may be acceptable. If you're worried about bias, avoid emulation or perform some tests to assess if the bias is acceptable.

There are many techniques for emulation including artificial neural networks, Bayes linear regression, and Gaussian processes (GPs). GPs are particularly popular due to their flexibility and ability to quantify uncertainty. 

But please note that emulators make assumptions about the shape of the function being evaluated. Careful selection of hyperparameters and rigorous out-of-sample validation are essential to ensure that the emulator generalizes well to unseen parameter settings.


## References

[^1]: 
    Akiba, T., Sano, S., Yanase, T., Ohta, T., & Koyama, M. (2019). Optuna: A next-generation hyperparameter optimization framework. In Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining (pp. 2623–2631). https://doi.org/10.1145/3292500.3330701

[^2]: 
    Andrieu, C., & Roberts, G. O. (2009). The pseudo-marginal approach for efficient Monte Carlo computations. Annals of Statistics, 37(2), 697–725. https://doi.org/10.1214/07-AOS574

[^3]: 
    Andrieu, C., Doucet, A., & Holenstein, R. (2010). Particle Markov chain Monte Carlo methods. Journal of the Royal Statistical Society: Series B (Statistical Methodology), 72(3), 269–342. https://doi.org/10.1111/j.1467-9868.2009.00736.x

[^4]: 
    Beaumont, M. A., Zhang, W., & Balding, D. J. (2002). Approximate Bayesian computation in population genetics. Genetics, 162(4), 2025–2035.

[^5]: 
    Kennedy, M. C., & O’Hagan, A. (2001). Bayesian calibration of computer models. *J. Royal Statistical Society: Series B*, 63(3), 425–464.  

[^6]: 
    Conrad, P. R., Marzouk, Y. M., Pillai, N. S., & Smith, A. (2016). Accelerating asymptotically exact MCMC for computationally intensive models via local approximations. *JASA*, 111(516), 1591–1607.

[^7]: 
    Sisson, S. A., Fan, Y., & Tanaka, M. M. (2007). Sequential Monte Carlo without likelihoods. Proceedings of the National Academy of Sciences, 104(6), 1760–1765. https://doi.org/10.1073/pnas.0607208104

[^8]: 
    Vernon, I., Goldstein, M., & Bower, R. G. (2010). Galaxy formation: a Bayesian uncertainty analysis. Bayesian Analysis, 5(4), 619–670. https://doi.org/10.1214/10-BA524