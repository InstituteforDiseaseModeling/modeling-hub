# Pseudo-likelihood functions

The form of the likelihood function that we need to evaluate is
$\mathcal L(\theta)$ for deterministic models and $\mathcal L_i(\theta)$ for $i=1, \ldots, N$ for stochastic models.  For notational brevity, we have collapsed the entire simulation output into $y(\theta)$ and all data into $\hat{y}$, but note that these variables have their own statistical properties to consider. With this in mind, what functional form should we use for the likelihood function? How can we quantify how well the simulation matches the data?

Because we rarely know the true likelihood function, common practice in Bayesian analysis is to use a _pseudo-likelihood function_, selecting the functional form appropriate to the nature of the data $\hat{y}$. In doing so, we often make the simplifying assumption that various different data sources and/or time points are independent. This assumption allows us to treat the likelihood function for sample $i$ as a product of $j=1, \ldots, M$ independent "components," each of which can be evaluated separately,

$$
\mathcal L_i(\theta) \approx \prod_{j=1}^{M} \mathcal L_{i,j}(\theta).
$$

We will drop the subscript $j$ for notational brevity in the remainder of this document. Computationally, it's often more efficient to work with the log of the likelihood function, denoted $\ell_{i}(\theta)$.

Applied examples of model calibration introduced later in this tutorial require knowledge of a few important likelihood functional forms. Next, we formally introduce these components and explain typical use cases. For a more accessible explanation mapping applications to functional forms, refer to the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

----

## Normal

### Use case
The Normal (Gaussian) distribution is a common choice for continuous data, especially when measurement errors are approximately symmetric and data represent averages of many independent events. By the Central Limit Theorem, means of repeated samples tend toward normality even if the underlying process is not normal.

### Application
Let the observed data be a continuous value $\hat{y}$ (or vector of values). For each replicate $i$, the simulation produces an output $y_i(\theta)$. We center the normal distribution at the simulated output and set the variance to reflect the measurement uncertainty in the observed data:
$$
\mu_i(\theta) = y_i(\theta), \qquad \sigma^2 = \sigma^2_{\mathrm{obs}}.
$$
If a confidence interval is reported with the observed mean, $\sigma_{\mathrm{obs}}$ can be back-calculated.

### Probability mass function (PMF) and kernel
$$
\mathcal{N}(x \mid \mu,\sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}}
\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),
$$

$$
\mathcal{L}_i(\theta) = \mathcal{N}\!\big(\hat{y} \,\big|\, \mu_i(\theta),\, \sigma^2_{\mathrm{obs}}\big).
$$

### Notes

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

## Binomial

### Use case
The binomial distribution is appropriate when the data are “successes out of trials.” An example is the number of positive test results out of total tests conducted in a clinical trial or population survey. The distribution models the number of trials and the probability of success on each trial.

### Application
Let the observed data be $\hat{x}$ successes out of $\hat{n}$ trials. For each simulation replicate $i$, the simulation provides $x_i(\theta)$ successes out of $n_i(\theta)$ trials, from which we form a probability, $p_i(\theta)$.

When forming $p_i(\theta)$ from counts, one can optionally apply smoothing to avoid problems when $x_i$ is $0$ or equal to $n_i$:

- **No smoothing:** $p_i(\theta) = \dfrac{x_i(\theta)}{n_i(\theta)}$
- **Laplace smoothing:** $p_i(\theta) = \dfrac{x_i(\theta)+1}{n_i(\theta)+2}$

### PMF and kernel

$$
\mathrm{Binomial}(x \mid n, p) = \binom{n}{x}\, p^x (1-p)^{n-x},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{Binomial}\!\big(\hat{x} \,\big|\, \hat{n},\ p_i(\theta)\big).
$$

### Notes

- $\hat{n}$ from observed data is always used in the PMF; simulated $n_i(\theta)$ is only used to compute $p_i(\theta)$.
- In log space:

    $$
    \ell_i(\theta) = \log\binom{\hat{n}}{\hat{x}} + \hat{x} \log p_i(\theta) + (\hat{n} - \hat{x}) \log\!\big(1 - p_i(\theta)\big).
    $$

---

## Beta–binomial

### Use case
The beta–binomial extends the binomial to allow over-dispersion (extra variability beyond what the binomial models, as is the case when the success probability varies between trials).

### Application
Observed data are $\hat{x}$ successes out of $\hat{n}$ trials. For replicate $i$, the simulation produces $x_i(\theta)$ successes out of $n_i(\theta)$ trials. We place a beta-distributed prior on $p$ and update with the simulation counts:

$$
\alpha_i(\theta) = x_i(\theta) + \alpha_0, \qquad
\beta_i(\theta)  = n_i(\theta) - x_i(\theta) + \beta_0 ,
$$

where $(\alpha_0,\beta_0)$ are prior parameters that must be positive (most choose $\alpha_0=1,\ \beta_0=1$).

### PMF and kernel

$$
\mathrm{BetaBinomial}(x \mid n, \alpha, \beta) =
\binom{n}{x}\, \frac{B(x+\alpha,\, n-x+\beta)}{B(\alpha,\beta)},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{BetaBinomial}\!\big(\hat{x} \,\big|\, \hat{n},\ \alpha_i(\theta),\ \beta_i(\theta)\big).
$$

### Notes

- $(\alpha_0,\beta_0)$ should be chosen to reflect prior belief; the default $(1,1)$ is uniform over $p$.
- The model assumes $p \sim \mathrm{Beta}(\alpha,\beta)$ and $x \mid p \sim \mathrm{Binomial}(n,p)$. Marginalizing over $p$ yields the beta–binomial probability mass function (PMF).

---

## Poisson

### Use case
The Poisson distribution is appropriate for counts of events occurring independently at a constant rate over a fixed time, space, or exposure. It is characterized by a single rate (intensity) parameter $\lambda$, which equals both the mean and variance.

### Application
Let $\hat{x}$ be the observed count over exposure $\hat{E}$. For replicate $i$, the simulation produces $x_i(\theta)$ over exposure $E_i(\theta)$.

Convert the simulated count to a rate and scale to the observed exposure:

$$
r_i(\theta) = \frac{x_i(\theta)}{E_i(\theta)}, \qquad
\lambda_i(\theta) = r_i(\theta) \times \hat{E}.
$$

### PMF and kernel

$$
\mathrm{Poisson}(x \mid \lambda) = \frac{\lambda^x e^{-\lambda}}{x!},
$$

$$
\mathcal{L}_i(\theta) = \mathrm{Poisson}\!\big(\hat{x} \,\big|\, \lambda_i(\theta)\big).
$$

### Notes

- Assumes $\mathrm{Var}(X)=\mathbb{E}[X]=\lambda$. Over-dispersion suggests using the gamma–Poisson.
- In log space:

  $$
  \ell_i(\theta) = \hat{x} \log \lambda_i(\theta) - \lambda_i(\theta) - \log(\hat{x}!).
  $$

---

## Gamma–Poisson (negative binomial)

### Use case
The gamma–Poisson (negative binomial) models over-dispersed counts where variance exceeds the mean, common in clustered or heterogeneous event data. It arises when the Poisson rate $\lambda$ has a gamma prior.

### Application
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

### Predictive negative binomial parameters

$$
n = \alpha_i, \quad
p = \frac{\beta_i}{\beta_i + \hat{E}} = \frac{1 + n_i(\theta)}{1 + n_i(\theta) + \hat{E}}.
$$

### PMF and kernel

$$
\mathrm{NegBin}(x \mid n,p) = \binom{x+n-1}{x} (1-p)^x\, p^n,
$$

$$
\mathcal{L}_i(\theta) = \mathrm{NegBin}\!\big(\hat{x} \,\big|\, n=\alpha_i,\ p=\tfrac{\beta_i}{\beta_i+\hat{E}}\big).
$$

### Notes

- When $\alpha_i \to \infty$ with fixed mean, the gamma–Poisson reduces to the Poisson kernel defined earlier.
- Mean and variance:

    $$
    \mathbb{E}[\hat{X}] = n\frac{1-p}{p}, \quad
    \mathrm{Var}(\hat{X}) = \mathbb{E}[\hat{X}] + \frac{\mathbb{E}[\hat{X}]^2}{n}.
    $$

- Evaluate $\ell_i(\theta)$ in log space using log-gamma (`lgamma`) functions to avoid overflow.
- For prior $\mathrm{Gamma}(\alpha_0,\beta_0)$ instead of $\mathrm{Gamma}(1,1)$, replace $1$ with $\alpha_0$ and $\beta_0$ above.

---

## Dirichlet–multinomial

### Use case
Compositional counts across $K$ categories with over-dispersion relative to the multinomial.For example, cases by strain, age group, or region.

### Hierarchical model

$$
\boldsymbol{\pi} \sim \mathrm{Dirichlet}(\mathbf{1}), \quad
\mathbf{X} \mid \boldsymbol{\pi} \sim \mathrm{Multinomial}(n, \boldsymbol{\pi}),
$$

with symmetric prior $\mathbf{1}=(1,\dots,1)$.

### Application
Observed counts $\hat{\mathbf{x}}=(\hat{x}_1,\dots,\hat{x}_K)$ with $\hat{n}=\sum_j \hat{x}_j$. For replicate $i$, simulated counts $\mathbf{s}_x=(s_{x,1},\dots,s_{x,K})$.

Set concentration parameters:

$$
\boldsymbol{\alpha}_i(\theta) = \mathbf{s}_x + \mathbf{1} = (s_{x,1}+1,\dots,s_{x,K}+1).
$$

### PMF and kernel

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

### Notes

- Simulated total $n_i=\sum_j s_{x,j}$ not used in the PMF directly; it only informs $\boldsymbol{\alpha}_i$.
- $\mathbb{E}[\pi_j] = \alpha_j / \sum_m \alpha_m$. Larger $\sum_j \alpha_j$ reduces over-dispersion; in the fixed-ratio limit, converges to multinomial.
- Evaluate in log space with `lgamma` for stability.