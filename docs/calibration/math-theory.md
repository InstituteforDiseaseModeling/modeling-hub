# The Mathematics of Modeling and Calibration

This section develops the principles of modeling and calibration from a statistical perspective. Core topics covered include problem formulation, loss functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation


### Model formalism

Disease models can be viewed as complex functions that map input parameters, $\theta$, to state trajectories, $X$, and observations $y$. While some models are deterministic, meaning they produce the same state trajectory and output for a given input every time, others are stochastic. Agent-based models, implemented using frameworks like Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can yield many different state trajectories and outputs, yet the outputs are reproducible given the seed of the random number generator.

The **parameters**, $\theta$, can include biological parameters (e.g., transmission rates, incubation periods), behavioral parameters (e.g., contact rates, intervention adherence), intervention parameters (e.g., vaccination coverage, treatment efficacy), and other factors that influence disease dynamics. Initial conditions could also be included in the parameters.

The **state trajectory**, $X$, represents the evolution of the disease over time. For a susceptible-infected-recovered (SIR) model, for example, the state trajectory would include the number of susceptible, infected, and recovered individuals at each time step. For an agent-based model, the state $X$ is very high dimensional as it includes every detail about every individual in the simulation.

Many models of health and disease assume Markov dynamics: the state at time $t+\Delta t$ depends only on the state at time $t$ and the parameters $\theta$. The state trajectory is a sequence over discrete time steps, $X=(X_0, X_{\Delta t}, \ldots, X_T)$, where $X_t$ is the state at time $t$ and $T$ is the final time. Formally, we write the state transition as:

$$X_{t+\Delta t} \sim p_\theta(\cdot\mid X_t).$$

The state $X$ is latent, meaning it cannot be directly observed.

The **observations**, $Y$, are random variables linked to the state by a **measurement** (observation) model and represent quantities we can measure in practice. Examples include daily or cumulative case counts, hospitalizations, deaths, seroprevalence, or other epidemiological metrics. Observation models should account for reporting rates, delays, and other biases. We write:

$$Y_t \sim p_\theta(\cdot\mid X_t).$$

As part of model calibration, we will be comparing model-based realizations $\tilde y_t^{(r)}$ of $Y_t$ to real-world observations, denoted $y_t^{\text{obs}}$.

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

At times, we replace the single time index $t$ with a range. For example, $\tilde x_{0:T}^{(r)}$ denotes a simulated state trajectory for the $r^{th}$ realization from time $0$ to $T$ (similarly $\tilde y_{0:T}^{(r)}$ and $y_{0:T}^{\text{obs}}$). Other times, we drop the time index entirely to refer to the whole trajectory, e.g., $\tilde{x}^{(r)}$.

When discussing multiple realizations, we use $r=1,\ldots,N$ to index the different runs of the simulator. For example, $\tilde{y}_t^{(1)}, \ldots, \tilde{y}_t^{(N)}$ are $N$ independent realizations of the output at time $t$. We often drop the superscript when referring to a single realization, e.g., $\tilde{y}_t$.


### Model fit for purpose

Models come in all shapes and sizes. Simple models can be built from scratch in a few lines of code, while complex agent-based models are best implemented using specialized frameworks like Starsim, EMOD, or LASER. Before starting a modeling analysis, ask yourself the following questions in relation to the research or policy question at hand:
* What scientific features are necessary to get the right answer?
* What type of model (statistical, compartmental, agent-based) is best suited to the question?
* What unknowns could affect the answer?
* How precise does the answer need to be?

In addition to building/adapting a model for each research question, we must also consider the epidemiological context in which the model will be applied. A model that works well for one setting may not be appropriate for another due to differences in demographics and mobility patterns, health infrastructure and delivery channels, social behavior, and other factors.

An idealized research flow is:
1. Define the modeling question, decisions, success metrics, and validation plan. Think about what "good enough" means in terms of fidelity and uncertainty quantification.
2. Gather & preprocess data; create splits (temporal/spatial holdout) before peeking. Keep an untouched external/test set (or identify an external dataset) for the final check.
3. Select a modeling framework that is fit for purpose.
4. Implement candidate model(s) including a simple baseline model.
5. Calibrate (fit) on the training data using priors as needed.
6. Perform internal validation & report diagnostics; iterate. Use residual analysis and posterior predictive checks to diagnose in-sample misfit and guide improvements. Use time-respecting cross-validation (e.g., rolling-origin for time series) for out-of-sample evaluation.
7. Perform external validation on independent data (single shot). Do not use this data for tuning. If it fails here, go back to steps 3–6.
8. Use the calibrated model to address the original modeling question, report findings with uncertainty, compute information value if needed.

Often we do not know a priori which dynamics and factors are most important to include in a contextualized model. Therefore, we may need to consider multiple candidate models and use data to help select between them. Each candidate structure may have many unknown parameters that must be considered for sound inference. These considerations lead us to the topic of model calibration, step 5 above.

### Model calibration

Model calibration is the process of fully contextualizing an analysis to a region and/or population of interest as part of addressing a modeling question. Calibration should not be seen as a one-time "push button" activity, but rather as an iterative process of model refinement and learning.

The joy of calibration is that we get to confront our models with real-world data. Conditioning on data allows us to learn. We can use data to select between candidate model structures, estimate model parameters, uncover the latent model state, determine if more information is needed, and ultimately provide robust support to decision-makers.

Therefore, a key aspect of model calibration is the **data**, here denoted $y_{0:T}^{\text{obs}}$. The data can come from a variety of sources, including surveillance systems, clinical studies, serological surveys, and more. The data may be noisy, incomplete, or biased; issues that must be considered when designing the model and calibration approach. The model should include an observation model intended to capture the data generation process, but residual imperfections in modeled dynamics or observation processes can be accounted for in calibration discrepancy terms.

> The **goal of calibration** is to make outputs from the model(s) look like data from the real world to support decision making. For deterministic models, calibration entails finding one or more sets of model input parameters $\theta^{(m)}$ for $m=1,\ldots,M$ such that simulation output $y(\theta^{(m)})$ is close to the observed data $y^{\text{obs}}$. For these models, the latent state trajectory $X$ is fully determined by the input parameters, so calibration focuses exclusively on parameter estimation.

> For stochastic models, calibration requires **jointly identifying pairs of input parameters _and_ latent state trajectories**. The result of calibration is a pair or set of pairs of the form $(\theta_m, \tilde x_{0:T}^{(m)})$ for $m=1,\ldots,M$ that yield model output realizations $\tilde y^{(m)}$ that are close to the observed data $y^{\text{obs}}$. The latent state trajectory is important because it reflects the current state of the world, which is often not directly measured.


<!-- TODO: Optimization vs sampling --> 
<!-- TODO: Emulation --> 

## Bayesian perspective on model calibration

> This section focuses on stochastic models, but the principles also apply to deterministic models with simplifications.

From a statistical perspective, we are interested in the joint distribution of model parameters and latent states after seeing the observed data. In other words, the distribution we are interested in is:

$$
p(\theta, X  \mid  y^{\text{obs}}).
$$

We have dropped the $0:T$ subscript for notational brevity. As typical in Bayesian analyses, we cannot sample from this distribution directly. Instead, we use Bayes' rule to write:

$$
p(\theta, X  \mid  y^{\text{obs}}) = \frac{ p(y^{\text{obs}} \mid X, \theta)  p(X \mid \theta)  p(\theta)}{ p(y^{\text{obs}}) }.
$$

In the above expansion, $p(y^{\text{obs}} \mid X, \theta)$ is the **likelihood function**, $p(X \vert \theta)$ contains the model dynamics, and $p(\theta)$ is the **prior distribution** over parameters. The term $p(y^{\text{obs}})$ can be viewed as a normalizing constant that is independent from $X$ and $\theta$. The likelihood is a conditional probability density, but we view it as a function of $X$ and $\theta$ considering that $y^{\text{obs}}$ is known,

$$
\mathcal L(X, \theta) \triangleq p(y^{\text{obs}}  \mid  X, \theta).
$$

The likelihood quantifies how well the model output matches the observed data for a given set of parameters and latent state trajectory.

For deterministic models, the main difference is that the latent state trajectory $X$ is fully determined by the input parameters $\theta$. Therefore, we can write $x = X(\theta)$ and simplify the likelihood function to depend only on $\theta$. A variety of methods exist to optimize or sample from the posterior distribution of $\theta$ given the data in this case.

### Obtaining posterior samples for stochastic models

For agent-based models, we do not have a closed form equation describing the transition density $p(X \mid \theta)$. However, what we can do is simulate trajectories $\tilde x$ and outputs $\tilde y$ given parameters $\theta$ by running the computer model. 

Sampling algorithms are often differentiated by their loss function and approach stages.

**Loss:** In computational epidemiology, we rarely know the true likelihood function, $p(y  \mid  X, \theta)$ exactly. Therefore, we either compose a **pseudo-likelihood function** based on the nature of the data (e.g., normal, binomial, Poisson) or take a **likelihood-free** approach that avoids explicit evaluation of the likelihood function. We will discuss each of these approaches in more detail in the next section.

**Stages:** The goal is to obtain samples from the posterior of the joint distribution $p(X, \theta  \mid  y^{\text{obs}})$. Some methods use a single stage to **jointly** sample pairs $(X, \theta)$ directly from the posterior. Other methods approach the problem in a two-stage **conditional** manner by first sampling parameters from the marginal posterior $p(\theta  \mid  y^{\text{obs}})$ and then sampling latent state trajectories from the "smoothing" distribution $p(X  \mid  y^{\text{obs}}, \theta)$.

### Brief introduction to algorithms used in calibration

Many algorithms have been developed to obtain posterior samples. Here, we briefly introduce a few algorithms that are used frequently in epidemiological modeling applications.

- Markov Chain Monte Carlo (MCMC): Sequentially propose parameters and accept or reject based on loss. Requires many sequential simulations, including a "burn-in" period, to ensure the accepted samples are distributed according to the target distribution. A possible speed-up, called delayed acceptance, is to train an emulator to predict the likelihood given input parameters and only run the real simulation if the acceptance probability is sufficiently high.

- Approximate Bayesian Computation (ABC): Instead of composing a pseudo-likelihood function, use a kernel (often the $L_2$ norm) to evaluate the distance between observed and simulated data. Keep samples that are within distance $\varepsilon$.

- Sampling with Importance Resampling: To sample from distribution $p$, draw samples from an "easy to sample" distribution $q$, weight each likelihood by the importance weight $p/q$, and keep samples with probability proportional to the weighted likelihood.

- Sequential Monte Carlo (SMC): Also called particle filtering. Similar to sampling with importance resampling, but offers a lower variance estimate of the likelihood in exchange for complexity. SMC^2 runs SMC in parameter space using random walk exploration while also running SMC to evaluate likelihood at each point.

<!-- - Particle Gibbs Sampling: Alternate sampling parameters and sampling a trajectory. -->

- History Matching: Iteratively remove implausible regions of parameter space using model output emulation. Can be used as a pre-processing step to other sampling methods.

- Simulation-Based Inference: Train a neural network to learn a mapping from observed data $y$ to parameters of a distribution describing the model input parameters. For example, the network might learn the mean and covariance parameters of a multi-variate normal distribution. Once the model has been trained, the real observation data can be fed in to reveal the parametric posterior distribution over model inputs.

- Bayesian Synthetic Likelihood: Assumes that the likelihood can be well approximated by a parametric distribution, often a multi-variate normal. Run many simulations for each input and use results to estimate the likelihood distribution parameters.


## Composite pseudo-likelihood functions

For approaches that require a likelihood function, we must select a functional form appropriate to the data. Recall that the likelihood we seek to evaluate is $\mathcal L(X, \theta)$. This conditional probability, viewed as a function of $X$ and $\theta$ describes the loss; essentially, how well the simulation matches the data.

Because we rarely know the true likelihood function, common practice in Bayesian analysis is to use a **pseudo-likelihood** function, selecting the functional form appropriate to the nature of the observed data $y^{\text{obs}}$. In doing so, we often make the simplifying assumption that various different data sources are independent, resulting in a **composite** pseudo-likelihood composed of $J$ independent components,

$$
\mathcal L(X, \theta) = \prod_{j=1}^{J} \mathcal L_{j}(X, \theta).
$$

Applied examples of model calibration, available in other documents, require knowledge of a few common likelihood forms. After briefly describing how to compute likelihoods, we formally introduce these common forms, explaining use cases, applications, and notes for each. For a more accessible explanation mapping applications to functional forms, refer to the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

In practice, you may include weights $w_j>0$ in the composite log-likelihood $\ell(\theta)=\sum_j w_j\,\ell_j(\theta)$ to balance scales and credibility across data sources.

Note that composite likelihoods can underestimate uncertainty by ignoring cross-component dependence. An advanced technique to address this issue is to use sandwich/Godambe adjustments [^9].

### Computing likelihoods
A few different computational approaches are available to estimate pseudo-likelihoods.

The most straightforward approach is Monte Carlo sampling of a selected parameter configuration, $\theta^{(k)}$. Note, however, that doing so effectively integrates out the latent state trajectory $X$ by averaging over $N$ independent realizations of the simulator, $\tilde x^{(r)} \sim p(\cdot \mid \theta^{(k)})$ for $r=1,\ldots,N$. The result is an unbiased estimate of the **marginal likelihood** at $\theta^{(k)}$:

$$
\mathcal {\widehat L}(\theta^{(k)}) = \frac{1}{N}\sum_{r=1}^N \mathcal L(\tilde x^{(r)}, \theta^{(k)}).
$$

The hat over $\mathcal{\widehat L}$ indicates that this is an estimate to the marginal likelihood $\mathcal L(\theta^{(k)}) = p(y^{\text{obs}} \mid \theta)$. The estimate is unbiased, but subject to Monte Carlo error that diminishes as the number of simulation replicates increases.

When using Monte Carlo to estimate a composite likelihood, it is important to take the average _outside_ of the product:

$$
\mathcal {\widehat L}(\theta^{(k)}) = \frac{1}{N}\sum_{r=1}^N \prod_{j=1}^J \mathcal L_j(\tilde x^{(r)}, \theta^{(k)}).
$$

Alternatively, you can use a particle filter, an SMC method for state-space models. As with Monte Carlo (above), this approach requires running the model many ($N$) times. However, here, instead of running simulations to completion, we "resample" when the weights (partial likelihoods) have high variance. In doing so, some simulations will be terminated and others will be duplicated (with random seed perturbation or "rejuvenation"). The result is often a lower-variance estimate than Monte Carlo at the cost of increased complexity, "broken" paths due to resampling, and additional bookkeeping for reproducibility.

The broken-path problem of SMC can be rectified using particle Gibbs methods that always maintain one complete "reference" simulation.

Computationally, it's often more efficient to work with the log of the likelihood function, here denoted $\ell(X, \theta)$, in which case the composite is formed by summing logs. Please use `log-sum-exp` to to avoid incorrectly averaging log-likelihoods Monte Carlo replicates.

Common pseudo-likelihood forms are introduced at the bottom of this document.


## Model calibration using optimization?

Model calibration seeks to contextualize a model to a specific setting using data. The math and methods described above focus on obtaining samples from the posterior distribution of the joint distribution of parameters and latent states. However, an alternative approach is to use numerical optimization to find the single best-fit parameter set according to some loss function, $f$,

$$
\theta^* = \max_\theta \ f(y^{\text{obs}}, \tilde y(\theta)).
$$

The appeal of optimization-based approaches to calibration is that they are often simpler to implement and can be computationally cheaper than full posterior sampling. However, optimization yields only a point estimate of the best parameters, without a direct quantification of uncertainty.

Most often, we choose to maximize the (pseudo)-likelihood function, $f(y^{\text{obs}}, \tilde y(\theta)) = \mathcal L(\theta)$, but a common alternatives include absolute and squared error (result is the same as a normal likelihood).

#### Limitations of optimization-based calibration

Optimization-based approaches to calibration have several limitations. First, they typically provide only a point estimate of the best parameters, without a direct quantification of uncertainty. Other methods are required to assess local uncertainty around the optimum, such as the Fisher information or bootstrap. However, these methods require additional simulations to be run and often rely on assumptions that may not hold in practice.

Optimization-based approaches seek the "best" parameters without jointly estimating the latent state trajectory. Simulations using the best parameters do not necessarily yield latent state trajectories that are consistent with the observed data. Therefore, optimization-based calibration is particularly ill-suited to models with intrinsic stochasticity.

Further, this class of methods finds only one solution. While optimization users will often keep the best $K$ parameters and latent trajectories found during the search, these are not samples from the posterior distribution and do not have any statistical meaning. 

Finally, the loss function used in optimization may not have a well-defined maximum. For example, if the likelihood function is flat or multi-modal, optimization will arbitrarily select one point. As a diagnostic, optimization users should visualize the loss surface in the neighborhood of the optimum using techniques like gradient checks and profiles to assess if the solution is well-defined. To be clear, the issue is that other parameters may equally well explain the data, yet produce different answers to the underlying modeling question.

> Moreover, an optimization-based approach to the calibration problem should be viewed as _exploratory_. Optimization results should not be used to make statistical inferences about the model parameters and do not provide a basis for quantifying uncertainty in model outputs without additional analysis.

#### Numerical methods
We have had good success with a class of methods known as Bayesian optimization, using [Optuna](https://optuna.org) specifically. Bayesian optimization is a global optimization technique (as opposed to a local gradient method) that typically places each new simulation at the point of maximal expected improvement. Numerous algorithm tweaks are often required to consistently produce reliable results.


### Posterior sampling

Instead, we recommend using methods that seek to find a collection of joint parameter and latent state trajectory samples from the posterior distribution, following the Bayesian formulation described above.

While a full Bayesian analysis is typical for statistical and deterministic epi models using techniques like Markov Chain Monte Carlo (MCMC), it is less common in agent-based models due to their high-dimensional input spaces, stochasticity, and computational intensity. Nonetheless, posterior sampling is the "gold standard" for model calibration, providing a robust quantification of uncertainty.

Traditional single-chain MCMC is often inefficient for stochastic models such as agent-based models. Each likelihood evaluation may require multiple expensive simulator runs and the many serial evaluations needed for burn-in and mixing can make computation prohibitive. While Metropolis–Hastings acceptance rules still apply if you can compute an unbiased likelihood estimate, high-variance estimates lead to poor mixing, often requiring advanced methods.

A promising alternative for capturing parametric uncertainty is History Matching [^Vernon, I., Goldstein, M., & Bower, R. G. (2010)]. This algorithm starts with a set of parameters and iteratively rules out parameter regions that are implausible given the data. On each wave (iteration), one or more outputs are emulated. We describe emulation, as used in history matching and Bayesian optimization, in the next section.

## Emulation for stochastic models

Stochastic models are often computationally extensive, thereby limiting the number of simulations that can be run as part of a calibration exercise considering realistic computational budgets. Therefore, we may seek to learn as much as possible from each simulation run. Emulation is one approach to achieve this goal.

An emulator is a statistical model that approximates the relationship between model inputs and outputs. Emulators are often used to speed up calibration by providing a fast approximation of the model outputs or likelihood function, thereby allowing for more efficient exploration of the parameter space.

These methods work by "learning" from a set of training simulations and then predicting outputs or likelihoods at new parameter settings. Often, emulators borrow information from nearby simulations in parameter space to make predictions, thereby leveraging the smoothness of the underlying function being approximated.

Most emulators have parameters that must be learned, these are called hyperparameters.

There are two main approaches that are commonly used in practice:

1. Directly emulate the loss (e.g. likelihood or log-likelihood).
1. Emulate individual model outputs, and then use those to calculate the loss.

> **Warning:** Because emulators borrow information from nearby simulations, they often introduce bias into the calibration process. If used directly in algorithms such as MCMC, this bias can lead to incorrect posterior distributions. The result is that the posterior samples will not be distributed perfectly according to the true loss, a guarantee that comes from unbiased estimation. Instead, what you’ll get is the "posterior" under the approximate loss surface defined by the emulator. In practice, however, a well-trained emulator can still provide such dramatic performance improvements that the bias in posterior samples may be acceptable. If you're worried about bias, avoid emulation or perform some tests to assess if the bias is acceptable.

Bias-avoiding techniques have been developed as well. Once such technique is delayed acceptance MCMC [^2; ^3], which uses the emulator to screen out poor proposals before running the full simulation.

There are many techniques for emulation including artificial neural networks, Bayes linear regression, and Gaussian processes (GPs). GPs are particularly popular due to their flexibility and ability to quantify uncertainty.

But please note that emulators make assumptions about the shape of the function being evaluated. Careful selection of hyperparameters and rigorous out-of-sample validation are essential to ensure that the emulator generalizes well to unseen parameter settings.

## Common pseudo-likelihood forms

### Normal

#### Use case
The Normal (Gaussian) distribution is a common choice for continuous data, especially when measurement errors are approximately symmetric and data represent averages of many independent events. By the Central Limit Theorem, means of repeated samples tend toward normality even if the underlying process is not normal.

#### Application
Let the observed data $y^{\text{obs}}$ be a continuous value (or vector of values). For each replicate $i$ at input $\theta^{(i)}$, the simulation produces latent trajectory $\tilde x^{(i)}$ and output $\tilde y^{(i)}$. We center the normal distribution at the simulated output and set the variance to reflect the measurement uncertainty in the observed data:

$$
\mu = \tilde y^{(i)}, \qquad \sigma^2 = \sigma^2_{\mathrm{obs}}.
$$

If a confidence interval is reported with the observed mean, $\sigma_{\mathrm{obs}}$ can be back-calculated.

#### PDF and kernel

$$
\begin{align}
\mathcal{N}(x\mid \mu,\sigma^2) &= \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),\\
\mathcal{L}(\tilde x^{(i)},\theta^{(i)}) &= \mathcal{N}\!\big(y^{\text{obs}} \mid \tilde y^{(i)}, \sigma^2\big).
\end{align}
$$

#### Notes
- In log space,

$$
\ell(\tilde x^{(i)},\theta^{(i)}) = -\tfrac{1}{2}\log(2\pi\sigma^2) - \tfrac{(y^{\text{obs}}-\tilde y^{(i)})^2}{2\sigma^2}.
$$

- For stochastic models, variation across replicates is integrated out via Monte Carlo, particle filtering, or other methods, not added into the variance, $\sigma^2$.

- When performing parameter calibration using optimization methods to find the best parameters, maximizing the normal likelihood is equivalent to minimizing squared error. To see this:

$$
\begin{align*}
\ell(\tilde x^{(i)}, \theta^{(i)}) &= \log \mathcal{N}(y^{\text{obs}} \mid \tilde y^{(i)}, \sigma^2_{\mathrm{obs}}) \\
&= -\tfrac{1}{2}\log(2\pi\sigma^2_{\mathrm{obs}}) 
- \frac{(\tilde y^{(i)} - y^{\text{obs}})^2}{2\sigma^2_{\mathrm{obs}}}.
\end{align*}
$$

Since the first term does not depend on $\theta$, maximizing $\ell(\tilde x^{(i)}, \theta^{(i)})$ is equivalent to minimizing $(\tilde y^{(i)}-y^{\text{obs}})^2$. Thus, normal likelihood maximization and least-squares fitting yield the same "best" parameter estimates.

---

### Beta–binomial

#### Use case
Extends the binomial to allow for over-dispersion (e.g., cluster or survey heterogeneity). The beta binomial distribution is appropriate when the data are “successes out of trials.” An example is the number of positive test results out of total tests conducted in a clinical trial or population survey.

#### Application
Let the observed data be $y^{\text{obs}} = (s,n)^{\text{obs}}$ representing $s^{\text{obs}}$ successes out of $n^{\text{obs}}$ trials. For each simulation replicate $i$, the simulation provides $\tilde s^{(i)}$ successes out of $\tilde n^{(i)}$ trials, from which we form a probability, $\tilde p^{(i)}$.


- No smoothing: $\tilde p^{(i)} = \tilde s^{(i)}/\tilde n^{(i)}$
- Laplace smoothing: $\tilde p^{(i)} = (\tilde s^{(i)}+1)/(\tilde n^{(i)}+2)$

Let $\kappa>0$ be a per-observation concentration (e.g., derived from reported CIs); then

$$
a_i = \kappa\,\tilde p^{(i)}, \qquad b_i = \kappa\,(1-\tilde p^{(i)}).
$$

#### PMF and kernel

$$
\begin{align}
s^{\text{obs}} &\sim \mathrm{BetaBinomial}\!\big(n^{\text{obs}}, a_i, b_i\big)\\
\mathcal{L}(\tilde x^{(i)},\theta^{(i)}) &= \mathrm{BetaBinomial}\!\big(s^{\text{obs}} \mid n^{\text{obs}}, a_i, b_i\big).
\end{align}
$$

#### Notes
- Larger $\kappa$ means less over-dispersion; as $\kappa\to\infty$, this approaches the binomial with probability $\tilde p^{(i)}$.
- If $\kappa$ is unavailable, use the **Binomial** kernel.

---

### Gamma–Poisson (Negative-Binomial)

#### Use case
The gamma–Poisson (negative binomial) models counts that are over-dispersed relative to the Poisson. The variance exceeds the mean, common in clustered or heterogeneous event data. It arises when the Poisson rate $\lambda$ has a gamma-distributed prior.

#### Application
From the data, we observe count $c^{\text{obs}}$ over "exposure" $e^\text{obs}$ that could represent person-time. For each replicate $i$, the simulation produces $\tilde c^{(i)}$ events over exposure $\tilde e^{(i)}$. Then compute,

$$
\tilde r^{(i)} = \frac{\tilde c^{(i)}}{\tilde e^{(i)}}, \qquad
\mu_i = e^{\text{obs}}_i\,\tilde r^{(i)}.
$$

Let $k>0$ be a per-observation size (concentration). Use the negative-binomial parameterization with mean $\mu_i$ and variance $\mu_i + \mu_i^2/k$. In the $(n,p)$ form,

$$
p_i = \frac{k}{k + \mu_i}
$$

#### PMF and kernel

$$
\begin{align}
c^{\text{obs}}_i &\sim \mathrm{NegBin}(n=k, p=p_i)\\
\mathcal{L}(\tilde x^{(i)},\theta^{(i)}) &= \mathrm{NegBin}\!\big(c^{\text{obs}}_i \mid n=k, p=p_i\big).
\end{align}
$$

#### Notes
- As $k\to\infty$, this converges to the **Poisson** with mean $\mu_i$.
- If $k$ is unavailable, use the **Poisson** kernel.

---

### Dirichlet–multinomial

#### Use case
Counts across $K$ categories with over-dispersion relative to the multinomial.

#### Application
Observed $\mathbf{c}^{\text{obs}} = (c^{\text{obs}}_1,\ldots,c^{\text{obs}}_K)$ with $n^{\text{obs}}=\sum_j c^{\text{obs}}_j$. For replicate $i$, from simulated counts $\tilde{\mathbf c}^{(i)}$ form smoothed proportions to avoid zero cells:

$$
\hat{\boldsymbol{\pi}}^{(i)} = \frac{\tilde{\mathbf c}^{(i)} + \alpha_s\,\mathbf 1}{\sum_j \tilde c^{(i)}_j + K\alpha_s}, \quad \alpha_s>0.
$$

Let $\kappa>0$ be a per-observation concentration and set

$$
\boldsymbol{\alpha}^{(i)} = \kappa\,\hat{\boldsymbol{\pi}}^{(i)}.
$$

#### PMF and kernel

$$
\begin{align}
\mathbf{c}^{\text{obs}} &\sim \mathrm{DirMult}\!\big(n^{\text{obs}},\,\boldsymbol{\alpha}^{(i)}\big)\\
\mathcal{L}(\tilde x^{(i)},\theta^{(i)}) &= \mathrm{DirMult}\!\big(\mathbf{c}^{\text{obs}} \mid n^{\text{obs}}, \boldsymbol{\alpha}^{(i)}\big).
\end{align}
$$

#### Notes
- Larger $\kappa$ reduces over-dispersion; as $\kappa\to\infty$ this approaches the **multinomial** with probabilities $\hat{\boldsymbol{\pi}}^{(i)}$.
- If $\kappa$ is unavailable, use the **multinomial** kernel:

$$
\mathbf{c}^{\text{obs}} \sim \mathrm{Multinomial}\!\big(n^{\text{obs}},\,\hat{\boldsymbol{\pi}}^{(i)}\big).
$$

- Evaluate in log space with `lgamma` for stability.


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

[^9]: 
    Godambe, V. P. (1964). A unified theory of estimating equations. *Biometrika*, 50(1-2), 177–185. https://doi.org/10.1093/biomet/50.1-2.177
