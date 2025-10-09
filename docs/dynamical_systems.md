# A dynamical systems perspective on rates and transition probabilities in disease modeling

This guide explains key concepts at the interface between dynamics and statistics that form the foundation of disease modeling. It's designed for researchers, disease modelers, and students who want to understand how mathematical models translate biological processes into results that can be used to inform decision-making.

**Key Concepts Covered**:
- Rates as used in linear time-invariant systems
- Converting from continuous to discrete time, and back
- Extending from deterministic to stochastic dynamics
- Simulating state transitions in stochastic disease models
- Understanding dwell times and the memoryless property
- Estimating rates and probabilities from data
- Comparative measures like rate ratios, risk ratios, and odds ratios

### 1. Understanding rates via linear time-invariant systems

Don't be intimidated by the title of this section! Lots of big words, but the concepts are actually quite simple and important building blocks for understanding disease dynamics.

#### 1.1 What is a Rate?

A **rate** is a measure of how quickly something happens. In the context of disease modeling, rates can describe the speed at which individuals transition between different states (like from exposed to infectious). Rates can also characterize arrival frequencies.

Rates have units that have time in the denominator, like "per day" or "per year".

A **hazard rate**, or simply **hazard**, is a type of rate that describes how quickly individuals transition from one state to another. You’ll often encounter hazard rates in survival analysis, where they represent the risk of an event (like disease progression or death) occurring at any given time. Most of the rates discussed in this guide fall into this category.

An **intensity** is another type of rate, often used in the context of counting processes. It describes the expected number of events per unit time, like the number of new infections per day. Therefore, the units are "events per time", like "infections per day".


#### 1.2 What is a "linear time-invariant system"

In the world of dynamics, a **system** is a mathematical model that describes how the state changes over time. The system **state** is a scalar number or vector of numbers that fully defines the current configuration of the system. The evolution of the system state, how it changes over time, is described by one or more ordinary differential equations (ODEs).

Linear time-invariant systems are a special case that will help us to understand rates, transition probabilities, and much more. Let's break this down.

A **linear** system allows us to describe the rate of change in the state as a linear function of the current state. In differential equations, the rate of change of a variable is denoted by $\frac{dx}{dt}$, where $x$ is the state variable and $t$ is time. A linear system has the form:

$$\frac{dx}{dt} = -\lambda x$$

is linear because the rate of change of the state, $x$, denoted $\frac{dx}{dt}$, is linearly proportional to the current value, $x$.

The negative sign in the above equation is to allow us to work with rates $\lambda$ that are positive. With this convention, positive rates result in a system that will stabilize to zero over time.

We can also see that the units work out. The left side, $\frac{dx}{dt}$, has units of "state per time", like infections per day. The right side has $x$ with state units (infections) multiplied by the rate $\lambda$, which has "per time" units.

In contrast, a **nonlinear system** might instead have some nonlinear function to describe the rate of change of $x$ with respect to time. Most disease models are actually non-linear as the number of new infections depends on the non-linear product of the number of susceptible and infectious individuals. Nonlinear systems require special handling, but you don't need to worry about that for the purposes of this guide.

A **time-invariant** system does not change over time. In the example above, the rate $\lambda$ is just a constant number. In contrast, a time-varying system may have a rate that changes over time. We'll focus on time-invariant systems in this guide.

#### 1.3 So how does this help us understand rates?

In the examples above, $\lambda$ is a rate! It describes the "rate" at which the state $x$ changes over time. Intuitively, larger rates mean that the system state, $x$ here, changes more quickly.

<!-- If the right hand side of the equation is positive, then the state $x$ is increasing over time. If it is negative, then the state $x$ is decreasing over time. Here, we are assuming that the rate $\lambda$ is positive, so the the state will decrease if $x$ is positive and increase if $x$ is negative. Thus over time, the state will approach zero. -->

> The amazing thing about linear time-invariant systems is that they are mathematically tractable. We can write down the solution in closed form! This means we can directly calculate what the state will be at any future time $t$ if we know the initial state -- all without needing to actually run the simulation!

The solution to the equation $dx/dt = -\lambda x$ is:
$$x(t) = e^{-\lambda t} x(0)$$
where $x(0)$ is the value of the state $x$ at time $t=0$. This solution tells us that the state $x$ decays exponentially over time. The rate $\lambda$ determines the speed of this decay.

### 2. From continuous to discrete time (and back)

The closed form solution of linear time-invariant systems allows us to gracefully transition from continuous time to discrete time and back. This is important because many disease models are implemented in discrete time, meaning that the state is updated at regular time intervals (e.g., daily, weekly) instead of continuously. But often the input parameters are defined in continuous time, like the rate $\lambda$.

Whereas a continuous time system is described by a differential equation, a discrete time system is described by a difference equation. Something like this:

$$x_{t+dt} = \gamma x_t$$

For this trivial example, the state at time $t$, denoted $x_t$, is multiplied by a constant factor of $\gamma$ at each time step of duration $dt$.

There is a strong connection between continuous time and discrete time systems. In fact, we can derive the discrete time system from the continuous time system! Recalling the solution to the continuous time system, we can set $x(0)=x_t$ and $t=dt$ to get:

$$x_{t+dt} = e^{-\lambda dt} x_t$$

Thus, if we set

$$\gamma = e^{-\lambda dt}$$

we have a discrete time system that is equivalent to the continuous time system with rate $\lambda$.

Notice that if $\lambda$ is positive, then $\gamma$ will be less than 1.0, meaning that the state $x$ will decrease over time.

To convert from discrete time back to continuous time, we can invert the relationship to get:

$$\lambda = -\frac{1}{dt} \ln(\gamma)$$

Here $\ln(\cdot)$ is the base $e$ "natural" logarithm, the inverse of the exponential function.

These relationships allow us to convert from continuous time to discrete time, or even from discrete time with one step size $dt_1$ to discrete time with a different step size $dt_2$. This discrete-to-discrete conversion is done by first converting discrete to continuous time to identify the underlying rate, and then using that rate with the new $dt_2$ to get the new discrete time system.

### 3. Example: Disease Recovery

Consider a closed population of a large number of individuals that have just been infected with a disease. The state of this system at any point in time is two numbers representing 1. the number of individuals that are still infectious and 2. the number of individuals that have recovered, denoted by $I$ and $R$, respectively. The system can be described by the following ordinary differential equations (ODEs):

$$
\begin{align}
\frac{dI}{dt} &= -\lambda I \\
\frac{dR}{dt} &= \lambda I
\end{align}
$$

The solution to this differential equation is:

$$I(t) = e^{-\lambda t} I(0) $$
$$R(t) = \left(1 - e^{-\lambda t}\right) I(0) $$

assuming that no individuals were recovered at time $t=0$.

We can use this solution to write a discrete time difference equation for this system denoting by $dt$ the time step:

$$I_{t+dt} = \left(1 - p\right) I_t $$
$$R_{t+dt} = p I_t$$

Importantly,

$$p=1-e^{-\lambda dt}$$

is fraction of individuals that recover during the time step of length $dt$.

Finally, note these equations treat both $I$ and $R$ as continuous variables, meaning we might have fractional numbers of individuals in each state. In the next section, we will see how to extend these dynamics to states that are discrete in the number of individuals.

### 4. From deterministic to stochastic dynamics

Up to this point, we have been discussing deterministic systems. In a deterministic system, the future state of the system is completely determined by its current state and the parameters of the system. However, in many real-world scenarios, we want to incorporate randomness into our models to account for biological variability and uncertainty.

This transition to stochastic dynamics will also allow us to model systems where the states are discrete numbers rather than continuous. So instead of the "fraction" of the population that is infectious, we can model the actual number of individuals in each state.

Turns out, once we have a discrete time system, we can easily incorporate randomness into the model. We do this by introducing a **transition probability** that determines the likelihood of an individual transitioning from one state to another during a time step.

Here's how it works. In the example above, we saw that $$p = 1 - e^{-\lambda dt}$$ is the fixed fraction of individuals that transition over a step of length $dt$. This is deterministic, it's always the same.

To make it stochastic, we can think of $p$ as a **transition probability**. Each individual that is currently "at risk" of transitioning has a probability $p$ of switching states during the time step $dt$.

Formally, $p$ is the parameter of a Bernoulli distribution, which is a discrete probability distribution that describes the outcome of a single trial with two possible outcomes (success or failure). In this case, "success" is transitioning to the new state.

This conversion from deterministic to stochastic discrete dynamics works because the expected value of a Bernoulli random variable is equal to the probability of success, $p$. On each time step, the number of individuals that transition, on average, is what we would get from the deterministic model.

The sum of $n$ independent Bernoulli random variables with probability $p$ is a Binomial random variable. This means that if we have $n$ individuals at risk of transitioning, the number of individuals that actually transition during the time step $dt$ follows a Binomial distribution with parameters $n$ (the number of individuals at risk) and $p$ (the transition probability).

### 5. Dwell times and the memoryless property

The math and examples above describe **memoryless** processes. This means that the probability of an individual transitioning to a new state does not depend on how long they have already been in their current state.

The dynamical systems perspective allows us to see that the duration of time individuals spend in each state, called the **dwell time**, follows an exponential distribution characterized by the rate $\lambda$. The mean dwell time is 

$$\mu=1/\lambda$$

Therefore, you may see these transitions characterized by the mean dwell time instead of the rate.

While some epidemiological processes are well characterized by exponentially-distributed dwell times, others are not. For example, the latent stage of a disease may be better described by a log-normal, gamma, or Weibull distribution. Non-exponential dwell times are due to underlying bio-physical processes that are not memoryless.

Agent-based models can easily accommodate non-exponential dwell times by allowing the time each agent spends in a state to be drawn directly from non-exponential distributions. Here, we typically move away from describing the process in terms of rates and transition probabilities to instead describe the parameters of the (non-exponential) dwell time distributions. Compartment models can also accommodate non-exponential dwell times by using a more complex set of equations, but this is beyond the scope of this guide.

### 6. Simulating state transitions

So far, we've covered the underlying mathematical principles that allow us to convert between continuous and discrete time, deterministic and stochastic dynamics, and how to interpret rates and probabilities in disease models. Now, let's see how we can simulate these processes in practice.

#### 6.1 Linear approximation of transition probabilities

To perfectly simulate a linear time-invariant system, characterized by a transition rate $\lambda$, we now know that each at-risk individual should have a transition probability over a step of length $dt$ of

$$p = 1 - e^{-\lambda dt}$$

Calculating this probability requires an exponential function, which is computationally expensive. However, it is sometimes appropriate to use a more computationally efficient linear approximation.

To understand this, we can use the Taylor series expansion of the exponential function:

$$1-e^{-\lambda dt} \approx \lambda dt - \frac{(\lambda dt)^2}{2} + \frac{(\lambda dt)^3}{6} + \ldots$$

Thus, if $\lambda dt$ is sufficiently small, so that ($\lambda dt)^2$ and higher order terms are negligible, we can approximate the transition probability as:

$$p \approx \lambda dt$$

In the next section, we will see how to choose the time step $dt$ to ensure that this approximation is valid and that the transition probability never exceeds 1.0.

#### 6.2 Choosing the time step

Above, we see that the transition probability $p$ depends on the product of the rate $\lambda$ and the time step $dt$. This means that when we are implementing a discrete time model, we need to choose a time step that is sensitive to the rates.

If we select a time step that is too large, the transition probability $p$ may be close to 1.0 (or exceed 1.0 if inappropriately using the linear approximation). Choosing a time step that is too large will lead to inaccurate results.

However, choosing a time step that is too small will lead to unnecessarily long computation times. So how do we choose an appropriate time step?

To avoid inaccuracies, start by identifying the largest (fastest) rate in your model, call it $\lambda_{max}$. This rate can be identified mathematically for simple systems, but in practice you can think through the model piece by piece to identify the part that changes the fastest.

Intuitively, we will choose a time step that is inversely proportional to this max rate because the rate is multiplied by the time step to determine the transition probability. Thus we want to choose:

$$dt = \frac{\epsilon}{\lambda_{max}}$$

where $\epsilon \ll 1$ is a small number that ensures that the transition probability remains sufficiently small. A reasonable rule of thumb that balances accuracy and computation time is to choose $\epsilon = 0.1$. In other words, the time step should be an order of magnitude slower than the fastest rate in the system.

Notice that we're choosing the time step based on the fastest rate in the system. A system is called **stiff** if it has a wide range of rates. In this case, the fastest rate will determine the time step, which may be unnecessarily small for the slower rates. Stiff systems are challenging to simulate accurately and efficiently. If your system is stiff, consider updating different parts of the system at different frequencies or even using an event-based simulation approach.

Finally, there's no reason that the time step has to be constant. If properly adjusting rates into transition probabilities as a function of the time step, $dt$, you can change the step duration throughout the simulation as needed to balance accuracy and computation time.

### 7. From data to model

Epidemiological data takes many forms. Here, we focus on two common types of data that can be used to estimate rates and probabilities for disease models.

A **crude rate** is an estimate of the exponential rate $\lambda$, assuming the process is memoryless.

Rates from data should be calculated as the number of events during a time period divided by the total person-time at risk during that period. While events like new infections or births are relatively easy to count, the total person-time at risk is often not directly observed and must be estimated.

There are different ways to go about estimating person-time, but a common approach is to use the at-risk population size at the midpoint of the observation period multiplied by the length of the observation period. Again, crude rates estimate rates and should be used as rates in disease models.

Alternatively, data may report the fraction of individuals that transitioned from one state to another during a specified time period. This data represents a transition probability over the specified time period, not a rate. However, we can easily convert this probability to a rate using the formulas derived above:

$$\hat{\lambda} = -\frac{1}{T} \ln(1 - q)$$

where $q = n/N \in [0, 1)$ is the proportion of individuals that transitioned, $n$ out of $N$ initially at risk, during the time period $T$. Note that if all individuals transitioned, $q=1$, then the rate $\hat{\lambda}$ is undefined over $T$.

### 8. Rates used in counting processes

Some processes are naturally described by counting the number of events that occur in a fixed time interval, without regard for the number at risk. These processes are often modeled using **Poisson processes**. The "rate" parameter of a Poisson process is often called an **intensity** or **arrival rate**, but sometimes just "rate". Here, the term refers to the expected number of events per unit time, not a state-dependent transition rate like above.

Counting processes described by rates are used in epidemiological models. For example, in a simulation of a sexually transmitted disease, each relationship may have a "coital act rate" describing the frequency of acts between partners. The expected number of acts is the coital rate multiplied by the length of the time interval, $\lambda dt$.

The formula for the expected number of events, $\lambda dt$, is equivalent to the linear approximation of the transition probability we discussed above. However, in this case, it is not an approximation and often can/should exceed 1.0 (it's an expected number of events, not a probability).


### 9. Comparative Measures

In epidemiology, we frequently compare rates and probabilities between different groups or individuals. For example, individuals with a latent TB infection might experience a higher rate of transition to active TB disease if they have poor nutrition.

**Rate Ratio**: Compares rates between two groups:

$$\text{Rate Ratio} = \frac{\lambda_1}{\lambda_2}$$

A rate ratio greater than 1.0 indicates that group 1 has a higher rate than group 2. Epidemiological models may have rate ratios as input parameters that modify baseline rates for different groups, like the TB + nutrition example above.

**Hazard Ratio**: Another name for a rate ratio, but specifically in the context of survival analysis. It compares hazard rates between two groups at a specific time instant $t$. It is defined as:

$$\text{Hazard Ratio} = \frac{\lambda_1(t)}{\lambda_2(t)}$$

where $\lambda_1(t)$ and $\lambda_2(t)$ are the hazard rates for groups 1 and 2, respectively, at time instant $t$. Again, the rates could be time-invariant or time-varying, as denoted above. A specific type of hazard ratio that you may encounter is a **proportional hazards ratio**, which assumes that two groups have hazard functions that are proportional over time.

**Risk Ratio**: Compares probabilities between two groups for the same time period:

$$\text{Risk Ratio} = \frac{p_1}{p_2}$$

But care must be taken when interpreting risk ratios considering the dependence on the time period $dt$ and the ease of applying a risk ratio that result in probabilities greater than 1.0.

> When probabilities are small (good timescale separation), risk ratio ≈ rate ratio. As probabilities increase, risk ratio becomes smaller than the rate ratio.

**Odds Ratio**: You might also see odds ratios in epidemiological literature. The odds ratio compares the odds of an event occurring in two groups. The odds of an event is the probability of the event occurring divided by the probability of it not occurring. The odds ratio is defined as:

$$\text{Odds Ratio} = \frac{p_1/(1-p_1)}{p_2/(1-p_2)}$$

Odds ratios are related to risk ratios. Let $r$ represent the risk ratio between two groups or individuals, so that $p_1 = r p_2$. Then the odds ratio can be written as:

$$
\begin{align*}
\text{Odds Ratio} &= \frac{r p_2/(1-r p_2)}{p_2/(1-p_2)} \\
&= r \frac{(1-p_2)}{(1-r p_2)}
\end{align*}
$$

This relationship shows two key properties of the odds ratio:
1. A risk ratio $r$ can be determined from an odds ratio if the baseline probability $p_2$ is known.
2. When the baseline probability, $p_2$ in this example, is small, the odds ratio is approximately equal to the risk ratio, $r$.

### Conclusion

This guide has covered the foundational concepts that will enable you to understand and use rates, transition probabilities, and dwell times in your disease modeling applications. We have explored the mathematical principles that underlie these concepts, how to convert between continuous and discrete time representations, and how to simulate state transitions in disease models.

There's much more that a dynamical systems perspective can teach us, and we encourage you to reach out if anything was unclear or if you'd like to learn more.
