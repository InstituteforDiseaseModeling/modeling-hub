# The Mathematics of Modeling and Calibration

This section develops the principles of modeling and calibration from a statistical perspective. Core topics covered include problem formulation, loss functions, and a comparison of optimization and posterior sampling approaches.

## Problem formulation


### Model formalism

Disease models can be viewed as complex functions that map input parameters, $\theta$, to state trajectories, $X$, and observations $y$. While some models are deterministic, meaning they produce the same state trajectory and output for a given input every time, others are stochastic. Agent-based models, implemented using frameworks like Starsim, EMOD, and LASER, are fundamentally stochastic by design; each set of input parameters, $\theta$, can yield many different state trajectories and outputs, yet the outputs are reproducible given the seed of the random number generator.

The **parameters**, $\theta$, can include biological parameters (e.g., transmission rates, incubation periods), behavioral parameters (e.g., contact rates, intervention adherence), intervention parameters (e.g., vaccination coverage, treatment efficacy), and other factors that influence disease dynamics. Initial conditions could also be included in the parameters.

The **state trajectory**, $X$, represents the evolution of the disease over time. For an susceptible-infected-recovered (SIR) model, for example, the state trajectory would include the number of susceptible, infected, and recovered individuals at each time step. For an agent-based model, the state $X$ is very high dimensional as it includes every detail about every individual in the simulation.

Many models of health and disease assume Markov dynamics: the state at time $t+\Delta t$ depends only on the state at time $t$ and the parameters $\theta$. The state trajectory is a sequence over discrete time steps, $X=(X_0, X_{\Delta t}, \ldots, X_T)$, where $X_t$ is the state at time $t$ and $T$ is the final time. Formally, we write the state transition as:

$$X_{t+\Delta t} \sim p_\theta(\,\cdot\,\mid X_t).$$

The state $X$ is latent, meaning it cannot be directly observed.

The **observations**, $Y$, are random variables linked to the state by a **measurement** (observation) model and represent quantities we can measure in practice. Examples include daily or cumulative case counts, hospitalizations, deaths, seroprevalence, or other epidemiological metrics. Observation models should account for reporting rates, delays, and other biases. We write:

$$Y_t \sim p_\theta(\,\cdot\,\mid X_t).$$

As part of model calibration, we will be comparing realizations $\tilde y_t^{(r)}$ of $Y_t$ to real-world observations, denoted $y_t^{\text{obs}}$.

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

At times, we replace the single time index $t$ with a range. For example, $\tilde{x}_{0:T}^{(r)}$ denotes a simulated state trajectory for the $r^{th}$ realization from time $0$ to $T$ (similarly $\tilde{y}_{0:T}^{(r)}$ and $y_{0:T}^{\text{obs}}$). Other times, we drop the time index entirely to refer to the whole trajectory, e.g., $\tilde{x}^{(r)}$.

When discussing multiple realizations, we use $r=1,\ldots,N$ to index the different runs of the simulator. For example, $\tilde{y}_t^{(1)}, \ldots, \tilde{y}_t^{(N)}$ are $N$ independent realizations of the output at time $t$ for a fixed parameter set $\theta$. We often drop the superscript when referring to a single realization, e.g., $\tilde{y}_t$.


### Model fit for purpose

Models come in all shapes and sizes. Simple models can be built from scratch in a few lines of code, while complex agent-based models are best implemented using specialized frameworks like Starsim, EMOD, or LASER. Before starting a modeling analysis, ask yourself the following questions in relation to the research or policy question at hand:
* What scientific features are necessary to get the right answer?
* What type of model (statistical, compartmental, agent-based) is best suited to the question?
* What unknowns could affect the answer?
* How precise does the answer need to be?

In addition to building/adapting a model for each research question, we must also consider the epidemiological context in which the model will be applied. A model that works well for one setting may not be appropriate for another due to differences in demographics and mobility patterns, health infrastructure and delivery channels, social behavior, and other factors.

The idealized research flow is:
1. Define the modeling question, decisions, success metrics, and validation plan. Think about what "good enough" means in terms of fidelity and uncertainty quantification.
2. Gather & preprocess data; create splits (temporal/spatial holdout) before peeking. Keep an untouched external/test set (or identify an external dataset) for the final check.
3. Select a modeling framework.
4. Implement candidate model(s) including a simple baseline model.
5. Calibrate (fit) on the training data using priors as needed.
6. Perform internal validation & report diagnostics; iterate. Use residual analysis and posterior predictive checks to diagnose in-sample misfit and guide improvements. Use time-respecting cross-validation (e.g., rolling-origin for time series) for out-of-sample evaluation.
7. Perform external validation on independent data (single shot). Do not use this data for tuning. If it fails here, go back to steps 3–6.
8. Use the model to inform decisions, report findings with uncertainty; then monitor and update as new data arrives.

Often we do not know a priori which dynamics and factors are most important to include in a contextualized model. Therefore, we may need to consider multiple candidate models and use data to help select between them. Each candidate structure may have many unknown parameters that must be considered for sound inference. These considerations lead us to the topic of model calibration, step 5 above.

### Model calibration

Model calibration is the process of fully contextualizing an analysis to a region and/or population of interest as part of addressing a modeling question. Calibration should not be seen as a one-time "push button" activity, but rather as an iterative process of model refinement and learning.

The joy of calibration is that we get to confront our models with real-world data. Conditioning on data allows us to learn. We can use data to select between candidate model structures, estimate model parameters, uncover the latent state of the world, determine if more information is needed, and ultimately provide robust support to decision-makers.

Therefore, a key aspect of model calibration is the **data**, here denoted $y_{0:T}^{\text{obs}}$. The data can come from a variety of sources, including surveillance systems, clinical studies, serological surveys, and more. The data may be noisy, incomplete, or biased; issues that must be considered when designing the model and calibration approach. The model should include an observation model intended to capture the data generation process, but residual imperfections in modeled dynamics or observation processes can be accounted for in calibration discrepancy terms.

> The **goal of calibration** is to make outputs from the model(s) look like data from the real world to support decision making. For deterministic models, calibration entails finding one or more sets of model input parameters $\theta^{(m)}$ for $m=1,\ldots,M$ such that simulation output $y(\theta^{(m)})$ is close to the observed data $y^{\text{obs}}$. For these models, the latent state trajectory $X$ is fully determined by the input parameters, so calibration focuses exclusively on parameter estimation.

> For stochastic models, calibration requires **jointly identifying pairs of input parameters _and_ latent state trajectories**. The result of calibration is a pair or set of pairs of the form $(\theta_m, X_{0:T}^{(m)})$ for $m=1,\ldots,M$ that yield model output realizations $\tilde y^{(m)}$ that are close to the observed data $y^{\text{obs}}$. The latent state trajectory is important because it captures the current state of the world, which is often not directly measured.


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
\mathcal L(X, \theta) \triangleq p(y^{\text{obs}} \, \mid \, X, \theta).
$$

The likelihood quantifies how well the model output matches the observed data for a given set of parameters and latent state trajectory.

For deterministic models, the main difference is that the latent state trajectory $X$ is fully determined by the input parameters $\theta$. Therefore, we can write $x = X(\theta)$ and simplify the likelihood function to depend only on $\theta$. A variety of methods exist to optimize or sample from the posterior distribution of $\theta$ given the data in this case.

### Obtaining posterior samples for stochastic models

For agent-based models, we do not have a closed form equation describing the transition density $p(X \mid \theta)$. However, what we can do is simulate trajectories $\tilde x$ and outputs $\tilde y$ given parameters $\theta$ by running the computer model. 

Sampling algorithms are often differentiated by their loss function and approach stages.

**Loss:** In computational epidemiology, we rarely know the true likelihood function, $p(y \, \mid \, X, \theta)$ exactly. Therefore, we either compose a **pseudo-likelihood function** based on the nature of the data (e.g., normal, binomial, Poisson) or take a **likelihood-free** approach that avoids explicit evaluation of the likelihood function. We will discuss each of these approaches in more detail in the next section.

**Stages:** The goal is to obtain samples from the posterior of the joint distribution $p(X, \theta \, \mid \, y^{\text{obs}})$. Some methods use a single stage to **jointly** sample pairs $(X, \theta)$ directly from the posterior. Other methods approach the problem in a two-stage **conditional** manner by first sampling parameters from the marginal posterior $p(\theta \, \mid \, y^{\text{obs}})$ and then sampling latent state trajectories from the "smoothing" distribution $p(X \, \mid \, y^{\text{obs}}, \theta)$.

### Brief introduction to algorithms used in calibration

Many algorithms have been developed to obtain posterior samples. Here, we briefly introduce a few algorithms that are used frequently in epidemiological modeling applications.

- Markov Chain Monte Carlo: Sequentially propose parameters and accept or reject based on loss. Requires many sequential simulations following a "burn-in" period to ensure the accepted samples are distributed according to the target distribution. A possible speed-up, called delayed acceptance, is to train an emulator to predict the likelihood given input parameters and only run the real simulation if the acceptance probability is sufficiently high.


- Approximate Bayesian Computation (ABC): Instead of composing a pseudo-likelihood function, use a kernel (often the $L_2$ norm) to evaluate the distance between observed and simulated data. Keep samples that are within distance $\varepsilon$.

- Sampling with Importance Resampling: To sample from distribution $p$, draw samples from an "easy to sample" distribution $q$, weight each likelihood by the importance weight $p/q$, and keep samples with probability proportional to the weighted likelihood.

- Sequential Monte Carlo (SMC): Also called particle filtering. Similar to sampling with importance resampling, but offers a lower variance estimate of the likelihood in exchange for complexity. SMC^2 runs SMC in parameter space using random walk exploration while also running SMC to evaluate likelihood at each point.

<!-- - Particle Gibbs Sampling: Alternate sampling parameters and sampling a trajectory. -->

- History Matching: Iteratively remove implausible regions of parameter space using model output emulation. Can be used as a pre-processing step to other sampling methods.

- Simulation-Based Inference: Train a neural network to learn a mapping from observed data $y$ to parameters of a distribution describing the model input parameters. For example, the network might learn the mean and covariance parameters of a multi-variate normal distribution. Once the model has been trained, the real observation data can be fed in to reveal the parametric posterior distribution over model inputs.

- Bayesian Synthetic Likelihood: Assumes that the likelihood can be well approximated by a parametric distribution, often a multi-variate normal. Run many simulations for each input and use results to estimate the likelihood distribution parameters.


To understand the basic landscape of methodological approaches, we present the following 2x2 table:

|     | **Likelihood-based** | **Likelihood-free** |
| --- | --- | --- |
| **Joint** | Box A | Box B |
| **Conditional** | Box C | Box D |

Methods typically deployed within Boxes A–D are described below.

The horizontal axis of this table concerns the loss function. In computational epidemiology, we rarely know the true likelihood function, $p(y \, \mid \, X, \theta)$ exactly. Therefore, we either compose a **pseudo-likelihood function** based on the nature of the data (e.g., normal, binomial, Poisson) or take a **likelihood-free** approach that avoids explicit evaluation of the likelihood function. We will discuss each of these approaches in more detail in the next section.

The vertical axis of the table address how we go about the sampling. What we want is posterior samples from the joint distribution $p(X, \theta \, \mid \, y^{\text{obs}})$. Methods labeled as **joint** sample $(X, \theta)$ pairs directly from the joint posterior. Other methods approach the problem in a two-stage **conditional** manner by first sampling parameters from the marginal posterior $p(\theta \, \mid \, y^{\text{obs}})$ and then sampling latent state trajectories from the "smoothing" distribution $p(X \, \mid \, y^{\text{obs}}, \theta)$.

Each approach has its own advantages and disadvantages. Here, we list a few common algorithms of each class.

#### **Box A** (Likelihood-based + Joint inference)
Directly sample pairs $(X, \theta)$ from the joint posterior using the likelihood function. Methods include simple sampling with importance resampling and sequential Monte Carlo (SMC).

For sampling with importance resampling, we repeatedly draw parameters $\theta^{(i)}$ from the prior $p(\theta)$ and simulate realizations of the latent state trajectory $\tilde x^{(i)}$ and outputs $\tilde y^{(i)}$. Then give each $(\tilde x^{(i)}, \theta^{(i)})$ pair a weight proportional to the likelihood:

$$w_i \propto \mathcal L(y^{\text{obs}} \, \mid \, \tilde x^{(i)}, \theta^{(i)}).$$

Finally, resample pairs of parameters and trajectories proportional to the importance weights, $w$.

This approach is simple and "exact" if likelihood is known, but inefficient with lots of data.
 
#### **Box B** (Likelihood-free + Joint inference)
Jointly sample without needing a likelihood function. Similar to Box A, but exchanges the (pseudo)-likelihood for an approximate Bayesian computation (ABC) kernel or synthetic likelihood. ABC methods typically replace the likelihood with a simple distance function that measures how close simulated outputs are to observed data. Synthetic likelihood methods assume a parametric form (e.g., multivariate normal) for the distribution of summary statistics and estimate the parameters of this distribution from simulations.

<!--Methods include ABC-SMC, BSL-SMC, and neural posterior estimation (NPE) with joint inputs.-->

This case works without a likelihood function, but is approximate and simulation-heavy.

#### **Box C** (Likelihood-based + Conditional)
First sample parameters $\theta^{(i)}$ from $p(\cdot \, \mid \, y^{\text{obs}})$. This first step often requires marginalization over realizations. Then, for each parameter sample $\theta^{(i)}$, sample a latent state trajectory $\tilde x^{(i)}$ from the "smoothing distribution" $p(X \, \mid \, y^{\text{obs}}, \theta^{(i)})$.

Methods include particle Markov chain Monte Carlo (PMMH), SMC^2, and Particle Gibbs.

Numerical approaches in this box are efficient and exact up to Monte Carlo error, but require a likelihood function and are more complex to implement than Box A.
 
#### **Box D** (Likelihood-free + Conditional)

Take a two-step approach as in Box C, but without a likelihood function. Methods are also similar to those used for Box C.

The results are approximate and may require additional simulations in place of the likelihood, but the approach is flexible.

**Note about History Matching:**
History matching is a powerful technique that iteratively rules out regions of parameter space using model output emulation. The technique does not require a likelihood function, and can therefore be used as a pre-processing step in advance of any of the methods described above. Simulations inputs marked as implausible by history matching need not be evaluated. The resulting posterior sample is an approximation, as regions with low likelihood are effectively mapped to zero likelihood, but the efficiency gains are often needed with computationally expensive models.


## Composite pseudo-likelihood functions

For approaches that require a likelihood function (Boxes A and C above), we must select a functional form appropriate to the data. Recall that the likelihood we seek to evaluate is $\mathcal L(y^{\text{obs}} \,\vert\, X, \theta)$. This conditional probability, viewed as a function of $X$ and $\theta$ describes the loss; essentially, how well the simulation matches the data.

Because we rarely know the true likelihood function, common practice in Bayesian analysis is to use a **pseudo-likelihood** function, selecting the functional form appropriate to the nature of the observed data $y^{\text{obs}}$. In doing so, we often make the simplifying assumption that various different data sources independent, resulting in a **composite** pseudo-likelihood composed of $J$ independent components,

$$
\mathcal L(X, \theta) = \prod_{j=1}^{J} \mathcal L_{j}(X, \theta).
$$

Applied examples of model calibration introduced later require knowledge of a few common likelihood forms. After briefly describing how to compute likelihoods, we formally introduce these common forms, explaining use cases, applications, and notes for each. For a more accessible explanation mapping applications to functional forms, refer to the [Starsim calibration tutorial](https://docs.idmod.org/projects/starsim/en/latest/tutorials/tut_calibration.html).

### Computing likelihoods
A few different computational approaches are available to estimate a value for each pseudo-likelihood component $\mathcal L_j$.

The most straighforward approach is Monte Carlo sampling of a selected parameter configuration, $\theta^{(i)}$:

$$
\mathcal L_j(y_{\text{obs}} \, \mid \, X, \theta^{(i)}) = \frac{1}{N}\sum_{i=1}^N \mathcal L_j(y_{\text{obs}} \, \mid \, \tilde x^{(i)}, \theta^{(i)}).
$$

Alternatively, you can use a particle filter, also called sequential Monte Carlo (SMC). As with Monte Carlo (above), this approach requires running the model many ($N$) times. However, here, instead of running simulations to completion, we "resample" when the weights (partial likelihoods) have high variance. In doing so, some simulations will be terminated and others will be duplicated (with random seed perturbation or "rejuvenation"). The result is a lower-variance estimate than Monte Carlo at the cost of increased complexity, "broken" paths due to resampling, and additional bookkeeping for reproducbility.

The broken-path problem of SMC can be rectified using particle Gibbs methods that always maintain one complete "reference" simulation.

Computationally, it's often more efficient to work with the log of the likelihood function, here denoted $\ell(X, \theta)$, in which case the composite is formed by summing log components.


----

### Normal

#### Use case
The Normal (Gaussian) distribution is a common choice for continuous data, especially when measurement errors are approximately symmetric and data represent averages of many independent events. By the Central Limit Theorem, means of repeated samples tend toward normality even if the underlying process is not normal.

#### Application
Let the observed data $y^{\text{obs}}$ be a continuous value (or vector of values). For each replicate $i$ at input $\theta^{(i)}$, the simulation produces latent trajectory $\tilde x^{(i)}$ and output $\tilde y^{(i)}$. We center the normal distribution at the simulated output and set the variance to reflect the measurement uncertainty in the observed data:
$$
\mu_i = \tilde y^{(i)}, \qquad \sigma^2 = \sigma^2_{\mathrm{obs}}.
$$
If a confidence interval is reported with the observed mean, $\sigma_{\mathrm{obs}}$ can be back-calculated.

#### Probability mass function (PMF) and kernel
$$
\mathcal{N}(x \mid \mu,\sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} 
\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),
$$

$$
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathcal{N}\!\big(y^{obs} \,\big|\, \tilde y^{(i)},\, \sigma^2_{\mathrm{obs}}\big).
$$

#### Notes

- For stochastic models, variation across replicates is integrated out via Monte Carlo, particle filtering, or other methods, not added into the variance, $\sigma^2$.
- In log space:

$$
\ell_i(\tilde x^{(i)}, \theta^{(i)}) = -\tfrac{1}{2}\log(2\pi\sigma^2_{\mathrm{obs}})
- \tfrac{(\tilde y^{\text{obs}}-\tilde y^{(i)})^2}{2\sigma^2_{\mathrm{obs}}}.
$$

- When performing calibration using optimization methods to find the best parameters, maximizing the normal likelihood is equivalent to minimizing squared error. To see this:

$$
\begin{align*}
\ell_i(\tilde x^{(i)}, \theta^{(i)}) &= \log \mathcal{N}(\hat{y} \mid y_i(\theta), \sigma^2_{\mathrm{obs}}) \\
&= -\tfrac{1}{2}\log(2\pi\sigma^2_{\mathrm{obs}}) 
- \frac{(y_i(\theta) - \hat{y})^2}{2\sigma^2_{\mathrm{obs}}}.
\end{align*}
$$

Since the first term does not depend on $\theta$, maximizing $\ell_i(\tilde x^{(i)}, \theta^{(i)})$ is equivalent to minimizing $(y^{(i)}-y^{\text{obs}})^2$. Thus, normal likelihood maximization and least-squares fitting yield the same "best" parameter estimates.

---

### Binomial

#### Use case
The binomial distribution is appropriate when the data are “successes out of trials.” An example is the number of positive test results out of total tests conducted in a clinical trial or population survey. The distribution models the number of trials and the probability of success on each trial.

#### Application
Let the observed data be $y^{\text{obs}} = (s,n)^{\text{obs}}$ representing $s^{\text{obs}}$ successes out of $n$^{\text{obs}} trials. For each simulation replicate $i$, the simulation provides $\tilde s^{(i)}$ successes out of $\tilde n^{(i)}$ trials, from which we form a probability, $\tilde p^{(i)}$.

When forming $\tilde p^{(i)}$ from simulated counts, one can optionally apply smoothing to avoid problems when $\tilde s^{(i)}$ is $0$ or equal to $\tilde n^{(i)}$:

- **No smoothing:** $\tilde p^{(i)} = \dfrac{\tilde s^{(i)}}{\tilde n^{(i)}}$
- **Laplace smoothing:** $\tilde p^{(i)} = \dfrac{\tilde s^{(i)}+1}{\tilde n^{(i)}+2}$

#### PMF and kernel

$$
\mathrm{Binomial}(x \mid n, p) = \binom{n}{x}\, p^x (1-p)^{n-x},
$$

$$
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathrm{Binomial}\!\big(s^{\text{obs}} \,\big|\, n^{\text{obs}},\ \tilde p^{(i)}\big).
$$

#### Notes

- $n^{\text{obs}}$ from observed data is always used in the PMF; simulated $n^{(i)}$ is only used to compute $p^{(i)}$.
- In log space:

$$
\ell_i(\tilde x^{(i)}, \theta^{(i)}) = \log\binom{n^{\text{obs}}}{x^{\text{obs}}} + x^{\text{obs}} \log \tilde p^{(i)} + (n^{\text{obs}} - x^{\text{obs}}) \log\!\big(1 - \tilde p^{(i)}\big).
$$

---

### Beta–binomial

#### Use case
The beta–binomial extends the binomial to allow for over-dispersion. Over-dispersion is extra variability beyond what the binomial model allows, for example when the success probability varies between trials.

#### Application
Like the binomial, observed data are $y^{\text{obs}} = (s^{\text{obs}}, n^{\text{obs}})$ representing $s^{\text{obs}}$ successes out of $n^{(i)}$ trials. For replicate $i$ at input $\theta^{(i)}$, the simulation produces $\tilde y^{(i)} = (\tilde s^{(i)}, \tilde n^{(i)})$, representing $\tilde s^{(i)}$ successes out of $\tilde n^{(i)}$ trials. We place a beta-distributed prior on the success probability $\tilde p^{(i)}$ and update with the simulation counts:

$$
\alpha_i = \tilde s^{(i)} + \alpha_0, \quad
\beta_i  = \tilde n^{(i)} - \tilde s^{(i)} + \beta_0 ,
$$

where $(\alpha_0,\beta_0)$ are prior parameters that must be positive (most choose $\alpha_0=1,\ \beta_0=1$).

#### PMF and kernel

$$
\mathrm{BetaBinomial}(x \mid n, \alpha, \beta) =
\binom{n}{x}\, \frac{B(x+\alpha,\, n-x+\beta)}{B(\alpha,\beta)},
$$

$$
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathrm{BetaBinomial}\!\big(s^{\text{obs}} \,\big|\, n^{\text{obs}},\ \alpha_i,\ \beta_i\big).
$$

#### Notes

- $(\alpha_0,\beta_0)$ should be chosen to reflect prior belief; the default $(1,1)$ is uniform over the success probability $p$.  
- The beta-binomial assumes $p \sim \mathrm{Beta}(\alpha,\beta)$ and $s \mid p \sim \mathrm{Binomial}(n,p)$. Marginalizing over $p$ yields the beta–binomial probability mass function (PMF).

---

### Poisson

#### Use case
The Poisson distribution is appropriate for counts of events occurring independently at a constant rate over a fixed time, space, or exposure. It is characterized by a single rate (intensity) parameter $\lambda$, which equals both the mean and variance.

#### Application
Let $c^{\text{obs}}$ be the observed count over exposure $e^{\text{obs}}$. For replicate $i$ at parameters $\theta^{(i)}$, the simulation produces $\tilde x^{(i)}$ and $\tilde y^{(i)}$ from which $\tilde c^{(i)}$ counts over exposure $\tilde e^{(i)}$ can be derived.

Convert the simulated count to a rate and scale to the observed exposure:

$$
\tilde r^{(i)} = \frac{\tilde c^{(i)}}{\tilde e^{(i)}}, \qquad
\tilde \lambda^{(i)} = \tilde r^{(i)} \times e^{\text{obs}}.
$$

#### PMF and kernel

$$
\mathrm{Poisson}(x \mid \lambda) = \frac{\lambda^x e^{-\lambda}}{x!},
$$

$$
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathrm{Poisson}\!\big(c^{\text{obs}} \,\big|\, \tilde \lambda^{(i)}\big).
$$

#### Notes

- Poisson assumes $\mathrm{Var}(X)=\mathbb{E}[X]=\lambda$. Over-dispersion suggests using the gamma–Poisson (see below).
- In log space:

$$
\ell_i(\tilde x^{(i)}, \theta^{(i)}) = c^{\text{obs}} \log \tilde \lambda^{(i)} - \tilde\lambda^{(i)} - \log(c^{\text{obs}}!).
$$

---

### Gamma–Poisson (negative binomial)

#### Use case
The gamma–Poisson (negative binomial) models counts that are over-dispersed relative to the Poisson. The variance exceeds the mean, common in clustered or heterogeneous event data. It arises when the Poisson rate $\lambda$ has a gamma-distributed prior.

#### Application
From the data, we observe count $c^{\text{obs}}$ over "exposure" $e^\text{obs}$ that could represent person-time. For each replicate $i$, the simulation produces $\tilde c^{(i)}$ events over exposure $\tilde e^{(i)}$.

Rate model with prior and posterior:

$$
\lambda \sim \mathrm{Gamma}(1,1), \quad
\tilde c^{(i)} \mid \lambda, \tilde e^{(i)} \sim \mathrm{Poisson}(\lambda\, \tilde e^{(i)}),
$$

$$
\lambda \mid \tilde c^{(i)}, \tilde e^{(i)} \sim \mathrm{Gamma}\!\big(\alpha^{(i)}, \beta^{(i)}\big),\quad
\alpha^{(i)}=1+\tilde c^{(i)},\ \beta^{(i)}=1+\tilde e^{(i)}.
$$

#### Predictive negative binomial parameters

$$
n^{(i)} = \alpha^{(i)}, \quad
p^{(i)} = \frac{\beta^{(i)}}{\beta^{(i)} + e^{\text{obs}}} = \frac{1 + \tilde e^{(i)}}{1 + \tilde e^{(i)} + e^{\text{obs}}}.
$$

#### PMF and kernel

$$
\mathrm{NegBin}(x \mid n,p) = \binom{x+n-1}{x} (1-p)^x\, p^n,
$$

$$
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathrm{NegBin}\!\big(c^{\text{obs}} \,\big|\, n=n^{(i)},\ p=p^{(i)}\big).
$$

#### Notes

- When $\alpha^{(i)} \to \infty$ with fixed mean, the gamma–Poisson reduces to the Poisson kernel defined earlier.
- Mean and variance:

$$
\mathbb{E}[c^{\text{obs}}] = n^{(i)}\frac{1-p^{(i)}}{p^{(i)}}, \quad
\mathrm{Var}(c^{\text{obs}}) = \mathbb{E}[c^{\text{obs}}] + \frac{\mathbb{E}[c^{\text{obs}}]^2}{n^{(i)}}.
$$

- Evaluate $\ell_i(\tilde x^{(i)}, \theta^{(i)})$ in log space using log-gamma (`lgamma`) functions to avoid overflow.
- For prior $\mathrm{Gamma}(\alpha_0,\beta_0)$ instead of $\mathrm{Gamma}(1,1)$, replace $1$ with $\alpha_0$ and $\beta_0$ above.

---

### Dirichlet–multinomial

#### Use case
The Dirichlet-multinomial models counts across $K$ categories with over-dispersion relative to the multinomial distribution. For example, it could be used to model event counts by strain, age, week/month/year, or region.

#### Hierarchical model

$$
\boldsymbol{\pi} \sim \mathrm{Dirichlet}(\mathbf{1}), \quad
\mathbf{X} \mid \boldsymbol{\pi} \sim \mathrm{Multinomial}(n, \boldsymbol{\pi}),
$$

with symmetric prior $\mathbf{1}=(1,\dots,1)$.

#### Application
Observed counts $\mathbf{c}^{\text{obs}}=(c^{\text{obs}}_1,\dots,c^{\text{obs}}_K)$ with $n^{\text{obs}}=\sum_j c^{\text{obs}}_j$. For replicate $i$, the computer model produces simulated counts $\mathbf{\tilde c}^{(i)}=(\tilde c^{(i)}_1, \dots, \tilde c^{(i)}_K)$ across the $K$ groups.

Set concentration parameters:

$$
\boldsymbol{\alpha}^{(i)} = \mathbf{\tilde c}^{(i)} + \mathbf{1} = (\tilde c^{(i)}_1+1, \dots, \tilde c^{(i)}_K+1).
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
\mathcal{L}_i(\tilde x^{(i)}, \theta^{(i)}) = \mathrm{DirMult}\!\big(\mathbf{c}^{\text{obs}} \,\big|\, n^{\text{obs}},\ \boldsymbol{\alpha}^{(i)}\big).
$$

#### Notes

- The simulated count total $n^{(i)}=\sum_j c^{(i)}_j$ is not used in the PMF directly; it only informs $\boldsymbol{\alpha}^{(i)}$.

- $\mathbb{E}[\pi_j] = \alpha_j / \sum_m \alpha_m$. Larger $\sum_j \alpha_j$ reduces over-dispersion; in the limit the Dirichlet-multinomial converges to a standard multinomial distribution.

- Evaluate in log space with `lgamma` for stability.

# DAN STOPPED HERE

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