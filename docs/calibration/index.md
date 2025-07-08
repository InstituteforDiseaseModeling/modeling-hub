# Calibration

In model calibration, we want to find the input parameters and values that make the model outputs resemble the observed real-world data. Simple enough in concept, but often complex in practice! The mathematical theory underpinning calibration is described more in [Mathematical Theory](math-theory.md). The most appropriate calibration strategy for a given scenario will depend upon the type of model you use, data available to you, and the particular research question you are asking. 

This section describes some best practices for you to consider as you undertake calibration. These are organized by process considerations, which describe aspects of the calibration techniques themselves, and operational considerations, which describe aspects of your workflow. We recommend thinking about calibration throughout the modeling process, including when you are deciding which model and parameters to use, rather than thinking of it as something you save until the end of the modeling process. 

The topics in this section also contain links to real-world examples of model calibration that illustrate the considerations described. Note that some of the examples may not yet be public yet. 

## Process considerations

Calibrating a disease model can be frustrating. As you approach the process, consider the following suggestions: 

* [Know Your Data](process/data.md)
* [Visualize Early](process/visualize.md)
* [Develop a Likelihood Function](process/likelihood-function.md)
* [Check Coverage](process/coverage.md)
* [Develop Workflows](process/workflow.md)
* [Handle Edge Cases](process/edge-case.md)
* [Re-identify Known Parameters](process/known-parameters.md)
* [Define Parameters](process/parameter-eng.md)
* [Small Calibration](process/small.md)
* [Iterate](process/iterate.md)

## Operational considerations

As part of developing a calibration workflow, there are some technical aspects that are important to get right. Ideally, these points can be determined by the [re-identify known parameters](process/known-parameters.md) step listed above. What gives the best results? Specific considerations here include the following.

* [Version Management](ops/versions.md)
* [Initialization](ops/initialization.md)
* [Number of Agents](ops/agents.md)
* [Number of Replicates](ops/replicates.md)
* [Performance](ops/performance.md)

