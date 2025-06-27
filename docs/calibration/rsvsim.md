# RSVsim Parameter Selection

Annotated example


## Background

The motivation for this project was to provide guidance on maternal vaccination in order to best provide immunity to newborns for a multitude of pathogens, including Respiratory Syncytial Virus    (RSV), Klebsiella, and pneumonia. As RSV is a very data-rich area of study, RSVsim was chosen to leverage the knowledge and data available to help build a framework that will be more broadly applicable to lesser-studied pathogens.


### Project goal

To utilize RSVsim to validate RSV vaccination guidance and then to leverage existing knowledge of immune dynamics of maternally inherited antibodies to build a framework for vaccination guidance for less data-rich pathogens such as Klebsiella.

This vignette demonstrates a process for parameter selection, and provides tips for how to determine which parameters are most useful to calibrate to.


## Technical details

### Model

[RSVsim] (https://github.com/ctedijanto/RSVsim), a module built on the [Starsim] (https://starsim.org/) framework.

In brief, RSVsim is an agent-based model based on the model published by [Kinyanjui et al, 2015] (https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0138018). Building upon an S-I-R framework, RSVsim also includes a detailed network structure that includes households, schools, and community contacts. Household structures are built using DHS age and household size data, and new pppppppp;;;;;households form as individuals age. School networks provide age-specific contacts for children. Community networks provide age-assortative contacts from across the entire population. For more information on model structure, see the [RSVsim Readme] (https://github.com/ctedijanto/RSVsim/tree/cw-calibration).


### Resource requirements

Exploration of RSVsim can be run locally, however running full simulations and calibration of the model requires more resources such as a Kubernetes cluster or a VM with a high number of cores.

Note: Current calibration attempts at running 100 trials (with one replicate each) took about 35 minutes, which may be due to the inclusion of some of the analyzers (e.g., those that track maternal and fetal antibodies). Future iterations will remove this analyzer and remove antibody parameters from calibration targets to determine if the model can run more quickly).



## Project details

### Methodology

Calibration is an iterative process of running simulations, checking the fit of model output against data, modifying parameters, and repeating the process. The input parameters of interest for RSVsim were added to a [spreadsheet] (https://bmgf-my.sharepoint.com/:x:/g/personal/christine_wen_gatesfoundation_org/ETxM7BTpOudMklHC3z7mAUUB_b1DWhpPnUUs7Kb1-LGjag?e=Z1OhpM) in which value ranges were extracted from the literature, and confidence in these values was recorded.

Goals for this calibration are:
- Better matching of age patterns seen in hospitalization data, where hospitalizations are higher in young babies and taper as children age
- Determine the best target parameters for calibration
- Look for bugs in code by analyzing calibration output and mismatches between model and data

For a step-by-step guide to calibrate RSVsim, see the [Quarto document] (https://github.com/ctedijanto/RSVsim/blob/cw-calibration/scripts/calibration/rsv_simple_calib.qmd) which details the process.

In summary, the calibration script does the following:

1. Initial setup: installing the model, importing libraries, and setting working directories.
2. Initialize parameters:
    - Creating a results directory to store calibration outputs
    - Determine the number of workers for parallel processing
    - Set calibration parameters, such as the number of trials and specific parameter ranges for RSV dynamics
3. Set up the simulations.
    - Read in demographic data (e.g. age distributions, fertility rates, death rates)
    - Construct modules: RSV diesease module, pregnancy module, deaths module.
    - Calculate time vectors
4. Define a modify_sim function to adjust parameters dynamically during calibration.
5. Process population and epidemiological data, including:
    - Age distributions, using DHS data from Kilifi, Kenya
    - Weekly and cumulative RSV hospitalizations for children aged 0 - 11 months from 2010 - 2016 (from Brand et al)
    - Neutralizing antibody titer by age and distribution of levels at birth (from Simoes et al)
6. Define simulation components that extract and compare (using a statistical model) observed and simulated data on:
    - Weekly hospitalizations
    - Cumulative hospitalizations by age in months
    - Neutralizing antibody levels at birth (means and standard deviations)
7. Execute calibration using Starsim's Calibration class
8. Visualize results on:
    - Optimization history
    - Parameter importance
    - Parameter density distributions
    - Actual vs expected results for key metrics
9. "Sense check" where model outputs are compared to published data to look for congruency.

Maximum likelihood and mean squared error are used to compare calibration and model output with actual data.


### Current findings

The calibration process is working, but results are in need of tuning.

- Age patterns are still not matching, missing a peak in hospitalizations at one month of age.
- Antibody components of the model may have a bug, as output patterns are inaccurate (all titer levels show up as flat lines).
- Age bins may be removed and a functional form with (2) parameters used instead for probability of hospitalization by age; reduces number of age parameters needed and enables the addition of a diease severity parameter.  Additionally, probability of infection may be included in this upated age distribution, thereby removing the need to include history of exposures (due to lack of granularity in this data and the fact that it likely correlates strongly with age anyway).
- Antibody levels may be removed as a calibration target, instead used as a "sense check" on output.
- Currently working through some data issues: different data types are from different geographies, and much of the target geography (Kilifi, Kenya) does not have antibody data in the correct form for the model.

Current calibration has identified important parameters as well as those that may not need to be calibration targets. Additionally, calibration output has helped to identify model components that may contain bugs.


[Script] (https://github.com/ctedijanto/RSVsim/blob/cw-calibration/scripts/cw/extract_params.py) to extract parameters.  QUESTION: where does this extract params from, and what's it doing with them? EG, feeding into the model, capturing outputs from calbration runs, or..? (Creates the param_docs, which looks like a subset of params listed on the spreadsheet, but doesn't include values)



## Lessons learned and best practices

Document as you go!

Createing notebooks/Quarto docs to run processes helps ensure repeatability.

THE SPREADSHEET OF PARAMETERS https://bmgf-my.sharepoint.com/:x:/g/personal/christine_wen_gatesfoundation_org/ETxM7BTpOudMklHC3z7mAUUB_b1DWhpPnUUs7Kb1-LGjag?e=Z1OhpM

Utilize diagnostics prior to jumping fully into calibration (complex models can easily hide small bugs that have huge impacts)

Calibration processes can point out where the model needs to get tweaked - poor fits can illuminate problematic areas of the model, or show params that shouldn't be targets of calibration




#Note that the RSVsim repo I've got links to is private, so links may not work when we share this... the RSV model itself is not public (Jamie & Christine were ok with the work being shared, and none of the data is private)