# Calibration

In model calibration, we want to find the input parameters and values that make the model outputs resemble the observed real-world data. Simple enough in concept, but often complex in practice! There are many different algorithms and methodologies for calibrating a model, and the most appropriate one for a given scenario will depend upon the type of model you use, data available to you, and the particular research question you are asking.

This topic describes some best practices for you to consider as you undertake calibration. We recommend thinking about calibration throughout the modeling process, including when you are deciding which model and parameters to use, rather than saving it until the end of the modeling process.

## Calibration process considerations

Calibrating a disease model can be frustrating. We have the following suggestions as you approach the process:

### Know your data in and out

Gather, clean, and fully understand the calibration data. Which model outputs will align with the data? (Derive new model outputs, if needed.) How was the data generated? Importantly, know the uncertainty in the data, not just the point estimate, and be prepared to feed that uncertainty into the calibration process downstream. Plot the data, including error bars for uncertainty.

<!-- include a link to the RSVsim vignette that works through parameter uncertainty, unclear if the typhoid example Dan refers to is the same as Kyra's -->

<!-- * Examples: [Typhoid example](typhoid.md) -->

### Visualize

Early and often, visually assess how well the predicted probabilities from the model align with observed frequency of events using diagnostic plots, also referred to as calibration curves. In a well-calibrated model, if a model predicts that an event has a 30% chance of occurring, this should align with the real-world observation of that event. There are a few different types of diagnostic plots, but generally they bin events by probability and graph predicted values against observed values to highlight deviations from an idea diagonal line. 

For example, if the curve is above the diagonal, the model overestimates probabilities; if the curve is below the diagonal, the model underestimates probabilities. For more information see the [tidyverse blog on calibration](https://www.tidyverse.org/blog/2022/11/model-calibration/#calibration-plots).

### Develop a likelihood function

Use the diagnostic plots to develop a likelihood function. Think carefully about what data you'd like the model to recapitulate. While it's sometimes sufficient to directly use survey data, other calibrations will call for the development of summary statistics. Yet other calibrations may benefit from derived statistics specifically designed to encourage the model to bend in the desired way. These can be developed over time as you learn what is working or not in given a calibration. 

<!-- Can we provide more info here about which approach is correct in each context?  -->

### Check coverage

Before formally calibrating the model, simulate the model at a number of random parameter sets and evaluate if the data is "covered." For example, do the high and low outputs from the model capture the highs and lows seen in the data?  

<!-- Need more explanation here. What's the solution if the model doesn't capture the highs and lows?-->

### Workflow engineering

Calibration is not the endpoint of most analyses! Develop a workflow in which the results of calibration are archived _while_ keeping sufficient version information to know where the results came from. You will likely need to run more simulations than is reasonable on a laptop. Aim to make the workflow as simple as possible, as complex workflows are often fragile. 

<!-- Vignettes: [Typhoid](typhoid/typhoid.md) -->

### Edge case handling

Watch out for edge cases. Simulations may burn out, resulting in zero cases or other such artifacts. Ensure that these edge cases are handled appropriately at an early stage or you'll end up wasting time later. In particular, look for parameter combinations within the search space that may cause problems. Reconsider burn-in and model seeding so as to mitigate issues.

### Re-identify known parameters

The first calibration should not use real data, but rather data from a simulation with known parameters. Is the algorithm able to "re-identify" known parameters? Start by calibrating just two parameters. Not only is 2D relatively easy for most algorithm, but you can/should also visualize simulation outputs over the two input parameters. (Note that if the model is stochastic, it's unlikely to perfectly match the original parameters, especially if simulation replicates are not employed.)

<!-- Vignettes: [Typhoid](typhoid.md) -->

 <!-- [SIR](SIR/sir.ipynb), possibly RSVsim? -->

### Parameter engineering

Think _very_ carefully about which parameters you will "open up" to the calibration. Note the distinction between _calibration_ parameters and _model_ parameters in the sense that each calibration parameter can modify one or possibly _many_ model parameters. You'll achieve better results if calibration parameters act orthogonally on the model, or at least are non-redundant.

### Small calibration

Try a small calibration with the real data. By small, we mean to allow the algorithm to adjust only a few input parameters. It won't work. Well, everything should run by this point, but it's unlikely that the output from the model will look like the data.

<!-- It's unclear to me what this section is promoting if you're saying the calibration won't work.-->

<!-- Vignettes: [Typhoid](typhoid.md) -->

<!-- [SIR](SIR/sir.ipynb), -->

### Iterate

Run a calibration and look at the results. Likely, the first calibration doesn't fit the data well yet. In that case, check the following:

* Did any of the parameters hit up against their maximum or minimum limits? If so, consider the biological plausibility of an expanded range. 
* Look at the parameter sensitivity plot and assess if there are any parameters that can be removed (fixed) for the next try. Think through which one or two more parameters to add next time. 
* Think about the model&mdash;does it have the flexibility to hit the data? Make changes and start again if not. 
* Revise feature weights and revisit feature engineering. 
* Assess if edge cases are a problem and fix if they are.

<!-- Vignettes: [Tuberculosis](Tuberculosis/tb.ipynb) -->
## Operational considerations

As part of developing a calibration workflow, there are some technical aspects that are important to get right. Ideally, these points can be determined by the [re-identify known parameters](#re-identify-known-parameters) step listed above. What gives the best results? Specific considerations here include the following.

### Version management

To be able to later reproduce your results, ensure your workflow stores or otherwise records versions of _everything_. We often prefer to store inputs (e.g. GitHub hashes and local deltas) as opposed to outputs (big files from simulations). Docker is typically not worth the effort in our experience, but is a worthwhile consideration. Consider an experiment tracking tool, like MLFlow.

### Initialization and burn-in

As related to [edge case handling](#edge-case-handling) above, when does the simulation start? How many and which (age/sex/factors) agents are initially infected? Do those initial infections clear quickly, risking burn-out? Have you initialized any immunity into the initial population? Is this an outbreak scenario?

### Number of agents

How many agents are included per simulation? Larger numbers of agents, $N$, results in reduced variance typically on order of $1/N$, but takes longer to evaluate. Consider how to balance the tradeoff between reduced variance and simulation time. 

### Replicates

How many replicates are included of each parameter configuration? More replicates takes time away from searching other parameter configurations, but too few replicates could result in noise that often confounds calibration algorithms.

### Performance

Is there anything you can do to make the simulations faster? Remove an analyzer? Truncate the run time to the last data point? Profile the code and look for "hot lines" that are frequently executed and good candidates for changes to improve performance.