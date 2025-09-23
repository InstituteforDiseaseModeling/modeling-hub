# The Mathematics of Modeling and Calibration

This section develops the principles of modeling and calibration from a statistical perspective. Core topics covered include problem formulation, loss functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation


### Model formalism

Disease models can be viewed as complex statistical functions that map input parameters, $\theta$, to state trajectories, $X$, and observations $y$.  While some models are deterministic, meaning they produce the same state trajectory and output for a given input every time, others are stochastic. Agent-based models, such as Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can yield many different state trajectories and outputs, yet the results are reproducible given the seed of the random number generator.

The **parameters**, $\theta$, can include biological parameters (e.g., transmission rates, incubation periods), behavioral parameters (e.g., contact rates, intervention adherence), intervention parameters (e.g., vaccination coverage, treatment efficacy), and other factors that influence disease dynamics. Initial conditions could also be included in the parameters.

The **state trajectory**, $X$, represents the evolution of the disease over time. For an susceptible-infected-recovered (SIR) model, for example, the state trajectory would include the number of susceptible, infected, and recovered individuals at each time step. For an agent-based model, the state $X$ is very high dimensional as it includes every detail about every individual in the simulation.

Many models of health and disease assume Markov dynamics: the state at time $t+\Delta t$ depends only on the state at time $t$ and the parameters $\theta$. The state trajectory is a sequence over discrete time steps, $X=(X_0, X_{\Delta t}, \ldots, X_T)$, where $X_t$ is the state at time $t$. Formally, we write the state transition as:

$$X_{t+\Delta t} \sim p_\theta(\,\cdot\,\mid X_t).$$

The state $X$ is latent, meaning it cannot be directly observed.

The **observations**, $Y$, are random variables linked to the state by a **measurement** (observation) model and represent quantities we can measure in practice. Examples include daily or cumulative case counts, hospitalizations, deaths, seroprevalence, or other epidemiological metrics. Observation models should account for reporting rates, delays, and other biases. We write:

$$Y_t \sim q_\theta(\,\cdot\,\mid X_t).$$

As part of model calibration, we will be comparing realizations $y_t^{(r)}$ of $Y_t$ to real-world observations, denoted $y_t^{\text{obs}}$.

Finally, note that for deterministic models, the conditional probability distributions described in this section collapse to point masses.

### Notation

| Symbol              | Description                 | Type              |
|---------------------|-----------------------------|-------------------|
| $\theta$            | Model input parameters      | Fixed             |
| $X_t$               | Model state at time $t$     | Random variable   |
| $\tilde{x}_t^{(r)}$ | Model state at time $t$ for realization $r$ | Realization from simulator |
| $Y_t$               | Model output (observation) at time $t$ | Random variable   |
| $\tilde{y}_t^{(r)}$ | Simulated data at time $t$ for realization $r$ | Realization from simulator |
| $y_t^{\text{obs}}$         | Measured data at time $t$   | Real-world observation |

At times, we replace the single time index $t$ with a range. For example, $\tilde{x}_{0:T}^{(r)}$ denotes a simulated state trajectory for the $r^{th}$ realization from time $0$ to $T$ (similarly $\tilde{y}_{0:T}^{(r)}$ and $y_{0:T}^{\text{obs}}$).


### Model fit for purpose

Models come in all shapes and sizes. Simple models can be built from scratch in a few lines of code, while complex agent-based models are best implemented using specialized frameworks like Starsim, EMOD, or LASER. Before starting a modeling analysis, ask yourself the following questions in relation to the research or policy question at hand:
* What scientific features are necessary to get the right answer?
* What type of model (statistical, compartmental, agent-based) is best suited to the question?
* What unknowns could affect the answer?

In addition to adapting the model for each research question, we must also consider the epidemiological context in which the model will be applied. A model that works well for one population may not be appropriate for another due to differences in demographics and mobility patterns, health infrastructure and delivery channels, social behavior, and other factors.

The idealized research flow is:

1. Define the modeling question, decisions, success metrics, and validation plan. Think about what "good enough" means in terms of fidelity and uncertainty quantification.
2. Gather & preprocess data; create splits (temporal/spatial holdout) before peeking. Keep an untouched external/test set (or identify an external dataset) for the final check.
3. Select a modeling framework.
4. Implement candidate model(s) including a simple baseline model.
5. Calibrate (fit) on the training data using priors as needed.
6. Perform internal validation & report diagnostics; iterate. Use time-respecting cross-validation (e.g., rolling-origin for time series) for out-of-sample evaluation; use residual analysis and posterior predictive checks to diagnose in-sample misfit and guide improvements.
7. External validation on independent data (single shot). Do not use this data for tuning. If it fails here, go back to steps 3–6.
8. Use the model to inform decisions, report findings with uncertainty analysis; then monitor and update as new data arrives.

Often we do not know a priori which dynamics and factors are most important to include in a contextualized model. Therefore, we may need to consider multiple candidate models and use data to help select between them. Each candidate structure may have many unknown parameters that must be considered for sound inference. These considerations lead us to the topic of model calibration.

### Model calibration

Model calibration is the process of fully contextualizing an analysis to a region and/or population of interest as part of addressing a modeling question. Calibration should not be seen as a one-time "push button" activity, but rather as an iterative process of model refinement and learning.

The joy of calibration is that we get to confront our models with real-world data. Conditioning on data allows us to learn. We can use data to select between candidate model structures, estimate model parameters, uncover the latent state of the world, determine if more information is needed, and ultimately provide robust support to decision-makers.

Therefore, a key aspect of model calibration is the **data**. Here, we denote the observed data from the real world as as $y_{0:T}^{\text{obs}}$ and often drop the subscript when referring to the whole series. The data can come from a variety of sources, including surveillance systems, clinical studies, serological surveys, and more. The data may be noisy, incomplete, or biased; issues that must be considered when designing the model and calibration approach. The model should include an observation model, $Y_t \sim p(\cdot \mid X_t)$, intended to capture the data generation process, but residual imperfections in modeled dynamics or observation processes can be accounted for in calibration discrepancy terms.

The **goal of calibration** is to make outputs from the model(s) look like data from the real world to support decision making. For deterministic models, this entails finding one or more sets of model input parameters $\theta^{(m)}$ for $m=1,\ldots,M$ such that the model output $y(\theta^{(m)})$ is close to the observed data $y^{\text{obs}}$. For these models, the latent state trajectory $X$ is fully determined by the input parameters, so calibration focuses exclusively on parameter estimation.

For stochastic models, calibration requires jointly identifying pairs of input parameters _and_ latent state trajectories. The result of calibration is a pair or set of pairs of the form $(\theta_m, X_{0:T}^{(m)})$ for $m=1,\ldots,M$ that yield model output realizations $\tilde y^{(m)}$ that are close to the observed data $y^{\text{obs}}$. The latent state trajectory is important because it captures the current state of the epidemic, which is often not directly observable.


<!-- Model calibration seeks to identify a set of input parameters $\Theta^\ast$ containing one or more points $\theta \in \Theta^\ast$ that yield model outputs $y(\theta)$ that closely match the real-world observed data $\hat{y}$. Approaches based on optimization typically seek the single best $\theta^\ast \in \Theta^\ast$ that maximizes the "goodness of fit" between model and data. Approaches based on posterior sampling seek to fully characterize $\Theta^\ast$. -->



<!-- TODO: Optimization vs sampling --> 
<!-- TODO: Emulation --> 

## Bayesian perspective on model calibration

> This section focuses on stochastic models, but the principles also apply to deterministic models with simplifications.

From a statistical perspective, we are interested in the joint distribution of model parameters and latent states after seeing the observed data. In other words, the distribution we are interested in is:

$$
p(\theta, X \, \mid \, y^{\text{obs}}).
$$

We have dropped the $0:T$ subscript for notational brevity. As typical in Bayesian analyses, we cannot sample from this distribution directly. Instead, we use Bayes' rule to write:

$$
p(\theta, X \, \mid \, y^{\text{obs}}) = \frac{ p(y^{\text{obs}} \mid X, \theta) \, p(X \mid \theta) \, p(\theta)}{ p(y^{\text{obs}}) }.
$$

In the above expansion, $p(y^{\text{obs}} \mid X, \theta)$ is the **likelihood function**, $p(X \vert \theta)$ contains the model dynamics, and $p(\theta)$ is the **prior distribution** over parameters. The term $p(y^{\text{obs}})$ can be viewed as a normalizing constant that is independent from $X$ and $\theta$. The likelihood is a conditional probability density, but we view it as a function of $X$ and $\theta$ considering that $y^{\text{obs}}$ is known,

$$
\mathcal L(X, \theta) \triangleq p(y^{\text{obs}} \, \mid \, X, \theta),
$$

The likelihood quantifies how well the model output matches the observed data for a given set of parameters and latent state trajectory.

For deterministic models, the main difference is that the latent state trajectory $X$ is fully determined by the input parameters $\theta$. Therefore, we can write $X = X(\theta)$ and simplify the likelihood function to depend only on $\theta$. A variety of methods exist to optimize or sample from the posterior distribution of $\theta$ given the data.

### Obtaining posterior samples for stochastic models

For agent-based models, we do not have a closed form for the transition density $p(X \mid \theta)$. However, what we can do is simulate trajectories $\tilde x_{0:T}$ and outputs $\tilde y_{0:T}$ given parameters $\theta$ by running the simulation. 

To understand the basic landscape of methodological approaches, we present the following 2x2 table:

|     | **Likelihood-based** | **Likelihood-free** |
| --- | --- | --- |
| **Joint** | Case A | Case B |
| **Conditional** | Case C | Case D |

The horizontal axis of this table concerns the likelihood function. In computational epidemiology, we rarely know the true likelihood function, $p(y \, \mid \, X, \theta)$ exactly. Therefore, we either compose a **pseudo-likelihood function** based on the nature of the data (e.g., normal, binomial, Poisson) or take a **likelihood-free** approach that avoids explicit evaluation of the likelihood function. We will discuss each of these approaches in more detail in the next section.

The vertical axis of the table address how we go about the sampling. What we want is posterior samples from the joint distribution $p(X, \theta \, \mid \, y^{\text{obs}})$. Methods labeled as **joint** sample $(X, \theta)$ pairs directly from the joint posterior. Other methods approach the problem in a two-stage **conditional** manner by first sampling parameters from the marginal posterior $p(\theta \, \mid \, y^{\text{obs}})$ and then sampling latent state trajectories from the "smoothing" distribution $p(X \, \mid \, y^{\text{obs}}, \theta)$.

Each approach has its own advantages and disadvantages. Here, we list a few common algorithms of each class.

#### **Case A** (Likelihood-based + Joint inference)
Directly sample pairs $(X, \theta)$ from the joint posterior using the likelihood function. Methods include simple importance sampling and sequential Monte Carlo (SMC).

For importance sampling, propose $\theta \sim p(\theta)$ from the prior and simulate realizations of the latent state trajectory $\tilde x$ and outputs $\tilde y$. Then give each $(\tilde x, \theta)$ pair a weight equal to the likelihood:

$$w_i \propto \mathcal L(y^{\text{obs}} \, \mid \, \tilde x^{(i)}, \theta^{(i)})$$

Finally, resample parameters and trajectories proportional to the importance weights, $w$.

This approach is simple and "exact" if likelihood is known, but inefficient with lots of data.
 
#### **Case B** (Likelihood-free + Joint inference)
Jointly sample without needing a likelihood function. Similar to Case A, but exchanges the (pseudo)-likelihood for an approximate Bayesian computation (ABC) kernel or synthetic likelihood. <!--Methods include ABC-SMC, BSL-SMC, and neural posterior estimation (NPE) with joint inputs.-->

This case works without a likelihood function, but is approximate and simulation-heavy.

#### **Case C** (Likelihood-based + Conditional)
Sample θ | y, then X | y, θ using PMMH or SMC^2 + smoothing; Particle Gibbs. Estimate p(y | θ) via PF/IS, sample θ | y; then draw X | y, θ by particle ancestry/backward sampling or blocked-tail refresh. (+ efficient; exact up to MC error) 
 
#### **Case D** (Likelihood-free + Conditional)
Two-stage ABC/BSL/SNPE + paths: first θ | y; then posterior-predictive paths X ~ p(X | θ) or ABC-style conditional reweighting at fixed θ. (+ flexible; − paths approximate unless joint ABC)








At this point, there are branching paths leading to different methodological approaches. Two branching dimensions to be aware of are:
1. **Joint vs conditional sampling:** Sample $(X, \theta)$ jointly or sample $\theta$ first and then $X$ conditional on $\theta$ and $y^{\text{obs}}$.
1. **Likelihood formulation:** Use a parametric pseudo-likelihood function or take a likelihood-free approach.

A simple starting point is batch importance sampling from the joint posterior using a pseudo-likelihood function.
* Propose a set of parameters $\theta$ from the prior $p(\theta)$.
* Run the simulation one time for each proposed parameter set to obtain a realization of the latent state trajectory $\tilde x_{0:T}$ and output $\tilde y_{0:T}$.
* Evaluate the likelihood $\mathcal L(\tilde x_{0:T}, \theta \, \mid \, y^{\text{obs}})$.








<!-- HERE -->





Even with this Bayesian viewpoint, obtaining samples from the 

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