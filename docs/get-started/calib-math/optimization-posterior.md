# Optimization vs. posterior sampling

There are two main approaches to model calibration. The right choice depends on the specific goals of the analysis and the characteristics of the model.

## Optimization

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

### Uniqueness
From a theory perspective, the best parameters can be uniquely determined in some cases. A sufficient condition for uniqueness is that 1) the model must be identifiable, meaning that no two parameter sets give the same likelihood for all data, and 2) the log-likelihood must be strictly concave over the feasible parameter space (or at least strictly concave in a neighborhood containing the optimum). Again, these conditions are sufficient but not necessary; other combinations of conditions can also yield a unique optimum.

But these criteria are rarely met with complex epidemiological models. Additionally, the model is stochastic and we rarely perform enough replicates to accurately estimate the objective surface. Nonetheless, optimization still provides a useful point estimate.

### Numerical methods
Likelihood optimization is non-trivial methodologically; again because the objective functional is stochastic and can only be evaluated at a limited number of points. However, we have had good success with a class of methods known as Bayesian optimization, using [Optuna](https://optuna.org) specifically. Bayesian optimization is a global optimization technique (as opposed to a local gradient method) that typically places each new simulation at the point of maximal expected improvement.

### Limitations
The main limitation of an optimization-based calibration — especially when the objective is not a likelihood function — is that it produces only a single best-fit parameter vector. Without a likelihood, there is no direct statistical framework (such as the Fisher information or Cramér–Rao bound) to quantify parameter uncertainty. While resampling methods like the bootstrap can provide approximate confidence intervals, these require additional computation and still rely on assumptions about the stability of the fitted model. In contrast, a full Bayesian approach naturally yields the entire posterior distribution, providing a richer picture of parameter uncertainty.

## Posterior sampling

Instead, we can turn to methods that seek to find a collection of parameter samples from the posterior distribution, following the Bayesian formulation described above.

While a full Bayesian analysis is typical for statistical and deterministic epi models using techniques like Markov Chain Monte Carlo (MCMC), it is less common in agent-based models due to their high-dimensional input spaces, stochasticity, and computational intensity.

Traditional single-chain MCMC is often inefficient for stochastic models such as agent-based models. Each likelihood evaluation may require multiple expensive simulator runs to reduce Monte Carlo noise in $\bar{\mathcal L}(\theta)$, and the many serial evaluations needed for burn-in and mixing can make computation prohibitive. While Metropolis–Hastings acceptance rules still apply if you can compute an unbiased likelihood estimate, high-variance estimates lead to poor mixing, often requiring advanced methods such as pseudo-marginal MCMC[^2], particle MCMC[^3], or likelihood-free approaches like approximate Bayesian computation (ABC)[^4][^7].

A promising alternative for capturing parametric uncertainty is History Matching [^Vernon, I., Goldstein, M., & Bower, R. G. (2010)]. This algorithm starts with a set of parameters and iteratively rules out parameter regions that are implausible given the data. On each wave (iteration), one or more outputs are emulated. We describe emulation, as used in history matching and Bayesian optimization, in the next section.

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