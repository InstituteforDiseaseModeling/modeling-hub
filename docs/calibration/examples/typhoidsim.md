# Typhoid model with intrahost immunity

Notable features of this example include:

- [Visualization of data](../process.md#visualize-early) to view how typhoid incidence varies by dose.
- [Re-identification of known parameters](../process.md#re-identify-known-parameters) to validate the model.

## Background

The motivation for this project was develop improved methodology for modeling immunity that better reflects biological processes. Generally, immunity is modeled as a binary in which infection or vaccination results in sterilizing immunity, which may wane exponentially over time. However, true immune dynamics for acute infectious disease are more complex:

- Immunity to what? Infection, transmission, severe disease, death?
- The degree of projection is a continuum, not a binary, and is always a function of correlates of protection.
- Immunity is leaky and large enough infectious doses can overcome immune protection.
- Waning of immunity is never exponential.
- Priming and boosting can influence level of vaccine efficacy.

### Project goal

To develop an agent-based typhoid model (ABM) that includes a continuous variable for immunity to better reflect the dynamics of immune protection.

This example demonstrates how typhoid incidence varies by dose across different age groups and validates the model output by comparing against the "true" incidence histogram.

## Technical details

### Model

[IDR Model](https://github.com/InstituteforDiseaseModeling/idr_model), an immune dose-response model built on the [Starsim](https://starsim.org/) framework. The model is a Starsim-based implementation of Mike Famulare's intrahost immunity model, with dose-response dynamics and waning/boosting of a correlate of protection. Additionally, a Python implementation of his cohort model is provided for replicate/validation.

!!! note

    The IDR Model has not been publicly released yet, so links to the model may not work for external users. However, the Starsim framework is available for current use, and the IDR Model will be released to the public after further development has been completed.


### Resource requirements

TBA

## Project details

See the [Starsim Simplified Immunological Dose-Response Model notebook](https://github.com/InstituteforDiseaseModeling/idr_model/blob/main/starsim_model.ipynb).

