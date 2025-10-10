# Introduction to model calibration

In health and disease modeling, we seek to inform decision making through scenario analyses, projections, and other insights that are accurate and robust to uncertainties. To achieve this aim, we leverage models that include dynamics relevant to the decisions under consideration and produce outputs that sufficiently recapitulate the observed real-world data. Calibration is the process of building and iteratively refining models to ensure they meet these criteria.

The concept is simple, but calibration is often the most challenging aspect of the modeling process. In the narrow view of calibration, we adjust input parameters of an established model until the outputs align closely with observed data. However, model-based guidance often benefits from a broader view of calibration that touches on all aspects of modeling: 

* Model design in light key questions and diverse scientific hypotheses
* Data assimilation and feature engineering
* Parameter and prior selection
* Output modeling and pseudo-likelihood development
* Model diagnostics and visualization

Small exploratory calibrations can be done by hand on a personal computer. However, most analyses require iterative workflows that run sophisticated algorithms on scaled computing platforms. While more resource intensive, these workflows are essential for robustly quantifying uncertainty surrounding key decisions.

The [Mathematical Theory](../get-started/math-theory.md) of model calibration rests upon core principles from statistics. This theory provides a framework on which we can cast the calibration problem as optimization, posterior sampling, model selection / ensemble building, or other formulations. The appropriate computational methodology will depend on the analysis endpoints, data availability, operational context, and resource budget of the overall effort.

Model calibration is an expansive topic that touches on all aspects of health and disease modeling. Therefore, we have organized content into two main groups:

* **Process principles** cover aspects of the calibration techniques themselves.
* **Operational principles** address best practices for your workflow.

The best practices described in each group take up-front time to implement. However, we have found that these investments are time-saving in the long run and lead to more robust and reliable results. While there is no one "right" way to calibrate a model, this guidance is built on decades of experience across dozens of projects.


As you review the content, you'll notice that we've included links to real-world examples of model calibration to illustrate these best practices. We are working to make all of the examples public, but please note that some examples may still be private at this time.

## Process principles

Calibrating a disease model can be frustrating. As you approach the process, consider the following suggestions: 

* [Know your data](process/data.md)
* [Visualize early](process/visualize.md)
* [Develop a likelihood function](process/likelihood-function.md)
* [Check coverage](process/coverage.md)
* [Develop workflows](process/workflow.md)
* [Handle edge cases](process/edge-case.md)
* [Re-identify known parameters](process/known-parameters.md)
* [Define parameters](process/parameter-eng.md)
* [Small calibration](process/small.md)
* [Iterate](process/iterate.md)

## Operational principles

As part of developing a calibration workflow, there are some technical aspects that are important to get right. Ideally, these points can be determined by the [re-identify known parameters](process/known-parameters.md) step listed above. What gives the best results? Specific considerations here include the following.

* [Version management](ops/versions.md)
* [Initialization](ops/initialization.md)
* [Number of agents](ops/agents.md)
* [Number of replicates](ops/replicates.md)
* [Performance](ops/performance.md)
