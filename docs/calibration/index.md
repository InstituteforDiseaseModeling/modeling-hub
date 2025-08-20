# Calibration

In model calibration, we want to find the input parameters and values that make the model outputs resemble the observed real-world data. Simple enough in concept, but often complex in practice! The mathematical theory underpinning calibration is described more in [Mathematical Theory](math-theory.md). The most appropriate calibration strategy for a given scenario will depend upon the type of model you use, data available to you, and the particular research question you are asking. 

This section describes some best practices for you to consider as you undertake calibration. These are organized by process considerations, which describe aspects of the calibration techniques themselves, and operational considerations, which describe aspects of your workflow. We recommend thinking about calibration throughout the modeling process, including when you are deciding which model and parameters to use, rather than thinking of it as something you save until the end of the modeling process. 

The topics in this section also contain links to real-world examples of model calibration that illustrate the considerations described. Note that some of the examples may not yet be public yet. 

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

