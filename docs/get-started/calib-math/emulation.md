# Emulation for stochastic models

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