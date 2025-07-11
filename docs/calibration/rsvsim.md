# RSVsim Parameter Selection

Notable features of this example include:

- Parameter selection, including [re-identifying known parameters](process/known-parameters.md) and [defining parameters](process/parameter-eng.md)
- Documentation practices for [developing reusable workflows](process/workflow.md)
- [Iteration](process/iterate.md) and [visualization](process/visualize.md)

## Background

The motivation for this project was to provide guidance on maternal vaccination in order to best provide immunity to newborns for a multitude of pathogens, including Respiratory Syncytial Virus (RSV), Klebsiella, and pneumonia. As RSV is a very data-rich area of study, RSVsim was chosen to leverage the knowledge and data available to help build a framework that will be more broadly applicable to lesser-studied pathogens.


### Project goal

To utilize RSVsim to validate RSV vaccination guidance and then to leverage existing knowledge of immune dynamics of maternally inherited antibodies to build a framework for vaccination guidance for less data-rich pathogens such as Klebsiella.

This example demonstrates a process for parameter selection, and provides tips for how to determine which parameters are most useful to calibrate to.


## Technical details

### Model

[RSVsim](https://github.com/ctedijanto/RSVsim), a module built on the [Starsim](https://starsim.org/) framework.

In brief, RSVsim is an agent-based model based on the model published by [Kinyanjui et al, 2015](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0138018). Building upon an S-I-R framework, RSVsim also includes a detailed network structure that includes households, schools, and community contacts. Household structures are built using DHS age and household size data, and new households form as individuals age. School networks provide age-specific contacts for children. Community networks provide age-assortative contacts from across the entire population. For more information on model structure, see the [RSVsim Readme](https://github.com/ctedijanto/RSVsim/tree/cw-calibration).

!!! note

    RSVsim has not been publicly released yet, so links to the model may not work for external users. However, the Starsim framework is available for current use, and RSVsim will be released to the public after further development has been completed.


### Resource requirements

Exploration of RSVsim can be run locally, however running full simulations and calibration of the model requires more resources such as a Kubernetes cluster or a VM with a high number of cores.

!!! note

    Current calibration attempts at running 100 trials (with one replicate each) took about 35 minutes, which may be due to the inclusion of some of the analyzers (e.g., those that track maternal and fetal antibodies). Future iterations will remove this analyzer and remove antibody parameters from calibration targets to determine if the model can run more quickly).



## Project details

### Methodology

Calibration is an iterative process of running simulations, checking the fit of model output against data, modifying parameters, and repeating the process. A notable feature of this specific workflow is the attention paid to parameter selection. All parameters of interest for RSVsim were added to a [spreadsheet](https://bmgf-my.sharepoint.com/:x:/g/personal/christine_wen_gatesfoundation_org/ETxM7BTpOudMklHC3z7mAUUB_b1DWhpPnUUs7Kb1-LGjag?e=Z1OhpM) in which value ranges were extracted from the literature, and confidence in these values was recorded. This resulting database of parameter information provides transparency into the dynamics of the model as well as a foundation for tuning parameters (e.g., how much can a given value be changed, how confident are we in those values, and where do those value ranges come from?). This is incredibly valuable for accurate model fit, confidence in model output, and for selecting which parameters best work for calibration targets.

Goals for this calibration are:

- Better matching of age patterns seen in hospitalization data, where hospitalizations are higher in young babies and taper as children age
- Determining the best target parameters for calibration
- Looking for bugs in code by analyzing calibration output and mismatches between model and data

To calibrate RSVsim yourself, the interactive [Quarto document](https://github.com/ctedijanto/RSVsim/blob/cw-calibration/scripts/calibration/rsv_simple_calib.qmd) guides the process.

!!! note

    This Quarto document is not publicly hosted, and is only accessible to users with access to the private GitHub repository. Relevant code examples have been shared below, but as this workflow is still in progress, they may not be up to date.

In summary, the calibration workflow does the following:

1. Initial setup: Installing the model, importing libraries, and setting working directories.

    /// details | Code example: initial setup

        ```py
        # | label: setup
        # Import modules
        import os
        import starsim as ss
        import re

        # import rsvsim
        import pandas as pd
        import numpy as np
        import sciris as sc
        import debugpy
        from scipy.stats import norm
        from collections import defaultdict
        import glob
        import warnings

        # Set root folder to find rsvsim module
        import sys
        from pathlib import Path

        # Visualization
        import matplotlib.pyplot as plt
        import seaborn as sns

        # set working directory to access rsvsim module
        os.chdir("../../")
        import rsvsim

        # start timer
        sc.tic()
        ```
    ///

2. Initialize parameters:
    - Creating a results directory to store calibration outputs
    - Determine the number of workers for parallel processing
    - Set calibration parameters, such as the number of trials and specific parameter ranges for RSV dynamics

    /// details | Code example: initialize parameters

        ```py
        # | label: set-parameters
        # results directory
        filestem = "20250624"
        resdir = os.path.join("calibration", filestem)

        # if path exists, then warn with existing files
        if os.path.exists(resdir):
            existing_files = [
                f for f in os.listdir(resdir) if os.path.isfile(os.path.join(resdir, f))
            ]
            if existing_files:
                warnings.warn(
                    f"Directory '{resdir}' already exists with {len(existing_files)} files: {existing_files}"
                )

        os.makedirs(resdir, exist_ok=True)
        print(f"results directory: {resdir}")

        # number of workers
        if os.name == "nt":
            w = 1  # use only 1 worker on Windows machine
        else:
            w = 4
        num_workers = np.min([w, os.cpu_count() - 1])
        print(f"number of workers: {num_workers}")

        # number of trials
        calib_params = dict({"n_trials": 10})

        calib_params
        ```
    ///

3. Set up the simulations:
    - Read in demographic data (e.g. age distributions, fertility rates, death rates)
    - Construct modules: RSV disease module, pregnancy module, deaths module.
    - Calculate time vectors

    /// details |Code example: set up the simulation

        ```py
        rsv = rsvsim.RSV(unit="week", dt=1, pars={"max_exposure": 0.25})
        an = [
            # rsvsim.IndividualIgGTracker(disease=rsv, uids=ss.uids(np.arange(0, 1000))),
            rsvsim.MeanIgGTracker(disease=rsv),
            rsvsim.PregnantIgGTracker(disease="rsv"),
            rsvsim.SusceptibleByAgeTracker(disease="rsv"),
        ]

        # Make pregnancy module
        fertility_data = pd.read_csv(os.path.join(rsvsim.root, "test", "kenya_asfr.csv"))
        pregnancy = rsvsim.Pregnancy(fertility_rate=fertility_data, unit="week", dt=1)

        # Make deaths module
        death_data = pd.read_csv(os.path.join(rsvsim.root, "test", "kenya_deaths.csv"))
        death = ss.Deaths(death_rate=death_data, rate_units=1)

        # Run identical simulation to extract the weekly timevec dates
        temp_sim = ss.Sim(
            start=sc.date("2005-01-01"),
            stop=sc.date("2017-01-01"),
            total_pop=total_pop,
            unit="week",
            dt=1,
            diseases=rsv,
            people=people,
            analyzers=an,
            demographics=[pregnancy, death],
        )

        temp_sim.run()

        # Simulation to be modified (not initialized)
        sim = ss.Sim(
            start=sc.date("2005-01-01"),
            stop=sc.date("2017-01-01"),
            total_pop=total_pop,
            unit="week",
            dt=1,
            diseases=rsv,
            people=people,
            analyzers=an,
            demographics=[pregnancy, death],
        )
        ```
    ///

4. Define a `modify_sim` function to adjust parameters dynamically during calibration.

    /// details | Code example: define `modify-sim` function

        ```py
        # Modify given simulation with calibration parameters and random seed
        def modify_sim(sim, calib_pars, rand_seed=0):

            diseases = ss.ndict(sim.pars.diseases)

            for k, pars in calib_pars.items():
                v = pars["value"]

                mod = k.split("_")[0]  # Get the module name from the key
                if mod in diseases:
                    rsv_mod = diseases[mod]  # Get the disease object

                    # Set hospital
                    if "hosp_prob" in k:
                        index_arr = np.where(
                            rsv_mod.pars["prognoses_age"]["age_cutoffs"]
                            == (int(k.split("_")[-1]) / 12)
                        )[0]

                        # Raise error if hosp_prob parameter is incorrectly defined
                        if len(index_arr) == 0:
                            raise ValueError(
                                f"Age bin {k.split('_')[-1]}/12 does not exist in prognoses_age parameter."
                            )

                        index = index_arr[0]
                        rsv_mod.pars["prognoses_age"]["hosp_probs"][index] = v
                    else:
                        k = k.replace(f"{mod}_", "")  # As above
                        rsv_mod.pars[k] = v

                else:
                    raise ValueError(f"Unknown module {mod} for parameter {k}.")

            sim.pars["rand_seed"] = rand_seed

            return sim
        ```
    ///

5. Process population and epidemiological data, including:
    - Age distributions, using DHS data from Kilifi, Kenya
    - Weekly and cumulative RSV hospitalizations for children aged 0 - 11 months from 2010 - 2016 (from Brand et al)
    - Neutralizing antibody titer by age and distribution of levels at birth (from Simoes et al)

    /// details | Code example: process population and epidemiological data

        ```py
        # | label: dhs-denominator
        dhs_kenya_data = pd.read_csv(os.path.join(rsvsim.root, "data", "dhs_kenya_2022.csv"))

        # Filter for data from Kilifi
        dhs_kilifi_data = dhs_kenya_data[dhs_kenya_data["district"] == "kilifi"]

        # Flatten the list of ages into a single Series
        kilifi_age_list = dhs_kilifi_data["ages"].dropna().str.split(",").explode().astype(int)

        # Count frequency of each age
        kilifi_age_year_counts = kilifi_age_list.value_counts().sort_index()

        # Scale up to total population size
        dhs_total = sum(kilifi_age_year_counts.values)
        kilifi_age_year_counts = np.round(
            kilifi_age_year_counts * total_pop / dhs_total
        ).astype(int)

        # Change age in years to age in months
        kilifi_age_month_counts = defaultdict(float)
        for age_year, count in kilifi_age_year_counts.items():
            for i in range(12):
                age_month = age_year * 12 + i
                kilifi_age_month_counts[age_month] = count / 12  # Use float first

        # Convert to Pandas Series and round
        kilifi_age_month_counts = (
            pd.Series(kilifi_age_month_counts)
            .round()  # Round to nearest integer
            .astype(int)  # Convert to integer
            .sort_index()  # Sort by age in months
        )

        assert np.isclose(
            sum(kilifi_age_month_counts), total_pop, rtol=0.05  # allow for rounding error
        ), f"Mismatch between monthly counts by age and total population: {sum(kilifi_age_month_counts)} vs {total_pop}"

        print(kilifi_age_month_counts)
        ```

        **Weekly hospitalizations 2010-2016 among children 0-11m**

        Daily hospitalizations for RSV in Kilifi from 2000-2016 were sourced from [Brand, et al. 2020](https://elifesciences.org/articles/47003) ([Github repo](https://github.com/SamuelBrand1/RSVHouseholdModel/blob/master/daily_RSV_hosp.jld)). Hospitalizations after 2010 were used to allow burn-in time for the model. For smoothing, we aggregated the data to weekly hospitalizations in <1yo (directly below) and cumulative hospitalizations by age in months for <1yo (next chunk).

        ```py
        # | label: year_week_hosp_data
        daily_hosp_data = pd.read_csv(os.path.join(rsvsim.root, "test", "daily_RSV_hosp.csv"))
        daily_hosp_data = daily_hosp_data[
            daily_hosp_data["year"] >= 2010
        ]  # filter for data from 2010-2016

        cols_0to11m = [
            col for col in daily_hosp_data.columns if col.isdigit() and 0 <= int(col) <= 11
        ]

        # Get total daily hospitalizations for 0-11m olds
        daily_hosp_data["hosp_0to11m"] = daily_hosp_data[cols_0to11m].sum(axis=1)

        # Calculate week of year for each day
        daily_hosp_data = daily_hosp_data.astype(
            {"year": int, "month": int, "day": int}
        )  # ensure correct typing
        daily_hosp_data["date"] = pd.to_datetime(daily_hosp_data[["year", "month", "day"]])

        # daily_hosp_data["woy"] = daily_hosp_data["date"].dt.isocalendar().week
        # daily_hosp_data_filt = daily_hosp_data[
        #     ~((daily_hosp_data["day"] < 7) & (daily_hosp_data["woy"] > 1))
        # ]

        # Assign week based on sim timevec
        temp_indices = (
            np.searchsorted(temp_sim.results.rsv.timevec, daily_hosp_data["date"], side="right")
            - 1
        )
        daily_hosp_data["sim_week"] = temp_sim.results.rsv.timevec[temp_indices]

        # Sum data by year-week
        year_week_hosp_data_temp = (
            daily_hosp_data.groupby(["sim_week"])["hosp_0to11m"].sum().reset_index()
        )

        # Format for use in calibration components
        year_week_hosp_data = pd.DataFrame(
            {
                "x": year_week_hosp_data_temp["hosp_0to11m"].astype(int),
                # Divide by 52 to get person time in weeks
                # TODO: require denominator here?
                "n": np.round(kilifi_age_year_counts[0] / 52).astype(int),
                "t": year_week_hosp_data_temp["sim_week"],
                "t1": 1,
            },
        )

        # Set index separately (when setting in pd.DataFrame, x becomes missing)
        year_week_hosp_data = year_week_hosp_data.set_index("t")

        year_week_hosp_data
        ```

        **Cumulative hospitalizations 2010-2016 by age in months, 0-11m**

        ```py
        # | label: age_hosp_data
        age_hosp_data_temp = daily_hosp_data[cols_0to11m].sum()

        age_hosp_data_denom = (
            kilifi_age_month_counts[range(0, 12)] * 6
        )  # 6 person-years at risk

        age_hosp_data = pd.DataFrame(
            {
                "x": age_hosp_data_temp.astype(int),
                "age_months": age_hosp_data_temp.index.astype(int),
                "t": 1,
                # "t": age_hosp_data_temp.index.astype(int),
                "t1": 1,
            }
        )

        age_hosp_data["n"] = age_hosp_data["age_months"].map(age_hosp_data_denom).astype(int)
        age_hosp_data = age_hosp_data.set_index(["t", "age_months"])

        age_hosp_data
        ```

        **Distribution of neutralizing antibodies at birth**

        Cord blood antibody levels were sourced from an interim analysis of Phase 2b trials for RSVpreF ([Simoes et al., 2022](https://www.nejm.org/doi/10.1056/NEJMoa2106062)). The values below come directly from Appendix Table S16 (placebo arm, combined A/B).

        ```py
        # | label: nab_birth_data
        nab_birth_gmt = 2246
        nab_birth_gmt_log = np.log(2246)
        nab_birth_u95 = 2808.5
        nab_birth_l95 = 1795.6
        nab_birth_sd_log = (np.log(nab_birth_u95) - np.log(nab_birth_gmt)) / norm.ppf(0.975)

        assert np.round(nab_birth_sd_log, decimals=3) == np.round(
            (np.log(nab_birth_l95) - np.log(nab_birth_gmt)) / norm.ppf(0.025), decimals=3
        ), "Standard deviation for nAbs at birth does not match"

        print(
            f"Log mean neutralizing antibodies at birth = {np.round(nab_birth_gmt_log, 3)}; SD on log scale = {np.round(nab_birth_sd_log, 3)}"
        )
        ```
    ///

6. Define simulation components that extract and compare (using a statistical model) observed and simulated data on:
    - Weekly hospitalizations
    - Cumulative hospitalizations by age in months
    - Neutralizing antibody levels at birth (means and standard deviations)

    /// details | Code example: define simulation components

        **Weekly hospitalizations 2010-2016 among children 0-11m**

        ```py
        # | label: component-year-week-hosp-data


        def extract_year_week_hosp_data(sim):

            temp_hosp = pd.DataFrame(
                {
                    "t": sim.results.rsv.timevec,
                    "x": sum(
                        getattr(sim.results.rsv, f"new_hospitalizations_{x}") for x in range(12)
                    ),
                }
            )

            temp_py = pd.DataFrame(
                {
                    "t": sim.results.susceptiblebyagetracker.timevec,
                    "n": sum(
                        getattr(sim.results.susceptiblebyagetracker, f"n_susceptible_{x}")
                        for x in range(12)
                    ),
                }
            )

            ret = pd.merge(temp_hosp, temp_py, on="t", how="inner")

            ret["t1"] = 1

            ret = ret.set_index("t")

            assert (len(temp_hosp) == len(ret)) & (
                len(temp_py) == len(ret)
            ), "timevec of hospitalizations and person-years do not match"

            return ret


        comp_year_week_hosp = ss.GammaPoisson(
            name="Hospitalizations by week, 2010-2016, children 0-11m",
            conform="step_containing",
            expected=year_week_hosp_data,
            extract_fn=lambda sim: extract_year_week_hosp_data(sim),
        )

        comp_year_week_hosp
        ```

        **Cumulative hospitalizations 2010-2016 by age in months, 0-11m**

        ```py
        # | label: component-age-hosp-data


        def extract_age_hosp_data(sim):

            # limit to 2010-2016
            time_incl = (temp_sim.results.rsv.timevec >= pd.Timestamp("2010-01-01")) & (
                temp_sim.results.rsv.timevec <= pd.Timestamp("2017-01-01")
            )

            ret = pd.DataFrame(
                {
                    "age_months": list(range(12)),
                    "t": 1,
                    "t1": 1,
                    "x": [
                        sum(getattr(sim.results.rsv, f"new_hospitalizations_{x}")[time_incl])
                        for x in range(12)
                    ],
                    "n": [
                        sum(
                            getattr(sim.results.susceptiblebyagetracker, f"n_susceptible_{x}")[
                                time_incl
                            ]
                        )
                        for x in range(12)
                    ],
                }
            )

            ret["t"] = ret["t"].astype(int)
            ret = ret.set_index(["t", "age_months"])

            return ret


        comp_age_hosp_data = ss.GammaPoisson(
            name="Cumulative hospitalizations 2010-2016 by age in months",
            conform="prevalent",
            expected=age_hosp_data,
            extract_fn=lambda sim: extract_age_hosp_data(sim),
        )

        comp_age_hosp_data
        ```

        **Distribution of neutralizing antibodies at birth**

        ```py
        # | label: component-nab-birth-gmt-log
        def extract_nab_birth_data(sim):
            mat_child_igg = sim.results.pregnantiggtracker
            child_keys = [x for x in mat_child_igg.keys() if "child" in x]
            birth_igg = dict()
            for c in child_keys:
                child_igg = mat_child_igg[c]
                child_uid = ss.uids(c.split("_")[2])
                child_igg_notnan = child_igg[~np.isnan(child_igg)]
                if len(child_igg_notnan) > 0:
                    birth_igg[str(child_uid)] = (
                        child_igg_notnan[0] + 1
                    )  # TODO: fix zero value, added 1 as quickfix
                    # TODO: check values - why all 1?
            gmt_log = np.mean(np.log(list(birth_igg.values())))
            sd_log = np.std(np.log(list(birth_igg.values())))
            return {"gmt_log": gmt_log, "sd_log": sd_log}


        comp_nab_birth_gmt_log = ss.Normal(
            name="GMT combined A/B neutralizing antibodies at birth on log scale",
            conform="step_containing",
            expected=pd.DataFrame(
                {
                    "x": nab_birth_gmt_log,
                },
                index=pd.Index(
                    [0], name="t"
                ),  # arbitrary, component considers entire simulated timeframe,
            ),
            extract_fn=lambda sim: pd.DataFrame(
                {
                    "x": extract_nab_birth_data(sim)["gmt_log"],
                },
                index=pd.Index(
                    [0], name="t"
                ),  # arbitrary, component considers entire simulated timeframe,
            ),
        )
        ```

        ```py
        # | label: component-nab-birth-sd-log
        comp_nab_birth_sd_log = ss.Normal(
            name="Standard deviation of combined A/B neutralizing antibodies at birth on log scale",
            conform="step_containing",
            expected=pd.DataFrame(
                {
                    "x": nab_birth_sd_log,
                },
                index=pd.Index(
                    [0], name="t"
                ),  # arbitrary, component considers entire simulated timeframe,
            ),
            extract_fn=lambda sim: pd.DataFrame(
                {
                    "x": extract_nab_birth_data(sim)["sd_log"],
                },
                index=pd.Index(
                    [0], name="t"
                ),  # arbitrary, component considers entire simulated timeframe,
            ),
        )
        ```

        **Combine components**
        ```py
        # | label: combine-components
        components = [
            comp_year_week_hosp,
            comp_age_hosp_data,
            comp_nab_birth_gmt_log,
            comp_nab_birth_sd_log,
        ]
        ```

        **Create callback function**
        ```py
        # | label: callback-function
        def clean_name(s):
            ret = re.sub(r"[^A-Za-z0-9]+", "_", s)
            return ret

        class SaveResults:
            def __init__(self, components, resdir):
                self.comps = components
                self.resdir = resdir
                return

            def __call__(self, study, trial):
                for comp in self.comps:
                    actual = comp.actual
                    actual["trial"] = (
                        trial.number
                    )  # Add the trial number to the actuals for reference
                    actual["nll"] = (
                        comp.nll
                    )  # groupby should preserve the order when computing nll, so results *should* align here

                    # Write directly to file - works for single thread, but may cause issues with parallel workers
                    #file_path = os.path.join(self.resdir, f"{clean_name(comp.name)}.csv")
                    #file_exists = os.path.exists(file_path)
                    #actual.to_csv(file_path, mode="a", header=not file_exists, index=False)

                    file_path = os.path.join(
                        self.resdir, f"tmp__{clean_name(comp.name)}__{trial.number}.csv"
                    )
                    actual.to_csv(file_path)  # Save to a temporary file
                return


        callback = SaveResults(components, resdir)
        ```
    ///

7. Execute calibration using [Starsim's Calibration class](https://starsim.org/starsim/user_guide/workflows_calibration.html)

    /// details | Code example: execute calibration

        **Define calibration parameters**

        ```py
        # | label: define-calibration-parameters
        calib_pars = dict(
            rsv_max_exposure=dict(low=0.1, high=0.8, guess=0.2),
            rsv_intercept_igg=dict(low=10, high=40, guess=28),
            rsv_alpha_igg=dict(low=-10, high=0, guess=-4.6528),
            rsv_hosp_prob_0=dict(low=0, high=0.5, guess=0.33),
            rsv_hosp_prob_3=dict(low=0, high=0.5, guess=0.2),
            rsv_hosp_prob_6=dict(low=0, high=0.5, guess=0.11),
            rsv_hosp_prob_9=dict(low=0, high=0.5, guess=0.10),
        )
        ```

        **Calibrate**

        ```py
        # | label: calibrate
        # | output: false

        calib = ss.Calibration(
            calib_pars=calib_pars,
            build_fn=modify_sim,
            sim=sim,
            components=components,
            total_trials=calib_params["n_trials"],
            n_workers=num_workers,
            die=True,
            continue_db=False,  # remove DB if already exists
            keep_db=True,  # keep DB after calibration
            reseed=False,
            verbose=True,
            callbacks=[callback],
        )

        # Calibrate!
        calib.calibrate()
        ```

        The best-fitting parameters from calibration are:

        ```py
        # | label: best-pars
        calib.best_pars
        ```

        ```py
        # | label: combine-callback-files
        for c in components:
            df_list = []
            filename_list = glob.glob(os.path.join(resdir, f"tmp__{clean_name(c.name)}__*.csv"))
            for fn in filename_list:
                temp = pd.read_csv(fn)
                df_list.append(temp)

            result = pd.concat(df_list, ignore_index=True)
            file_path = os.path.join(resdir, f"{clean_name(c.name)}.csv")
            result.to_csv(file_path)  # Save to a file for future use

            # Clean up
            for fn in filename_list:
                if os.path.exists(fn):
                    os.remove(fn)
        ```
    ///

8. Explore and visualize results on:
    - Optimization history
    - Parameter importance
    - Parameter density distributions
    - Actual vs expected results for key metrics (Using Dan Klein's GammaPoisson calibration component, but may switch to Normal which is similar to a mean standard error comparison)

    /// details | Code example: explore results

        **Optimization history**
        ```py
        # | label: plot_optimization_history
        calib.plot_optuna(methods=["plot_optimization_history"])
        ```

        **Parameter importances**

        ```py
        # | label: plot_param_importances
        calib.plot_optuna(methods=["plot_param_importances"])
        ```

        **Slice plot**

        ```py
        # | label: plot_slice
        calib.plot_optuna(methods=["plot_slice"])
        ```

        **Parameter distributions**

        ```py
        # | label: plot_parameter_distributions
        def plot_par_densities(cols, df, best_pars=None):
            # Reshape data to long format
            df_long = df[cols].melt(var_name="parameter", value_name="value")

            # Create faceted density plots
            g = sns.FacetGrid(
                df_long,
                col="parameter",
                col_wrap=3,
                height=4,
                aspect=1.2,
                sharex=False,
                # sharey=False,
            )
            g.map(
                sns.kdeplot,
                "value",
                fill=True,
                alpha=0.5,
                color="steelblue",
                linewidth=2,
                edgecolor="black",
            )

            # Add vertical lines for best fit values
            for ax, col in zip(g.axes.flat, cols):
                if best_pars is not None:
                    if col in best_pars:
                        ax.axvline(best_pars[col], color="red", linestyle="--", linewidth=2)
                        ax.text(
                            best_pars[col],
                            ax.get_ylim()[1] * 0.9,
                            f"{best_pars[col]:.3f}",
                            ha="right",
                            va="top",
                            color="red",
                        )
                ax.grid(True, alpha=0.3)

            g.set_axis_labels("Value", "Density")
            g.set_titles("{col_name}")
            plt.tight_layout()
            plt.show()


        plot_par_densities(
            cols=[col for col in calib.df.columns if col not in ["index", "mismatch"]],
            df=calib.df,
            best_pars=calib.best_pars,
        )
        ```

        **Actual vs. expected**

        ```py
        # | label: plot-actual-vs-expected
        def convert_t_to_str(df):
            df["t_str"] = df["t"].dt.strftime("%Y-%m-%d")
            # keep date ordering
            df["t_str"] = pd.Categorical(
                df["t_str"], categories=df["t_str"].unique(), ordered=True
            )
            return df


        def plot_result(component, results, ax):

            ex = component.expected.reset_index()
            x_var = "t"

            # Prepare data depending on component
            if component.name == "Hospitalizations by week, 2010-2016, children 0-11m":
                results["outcome"] = results["x"] / results["n"]
                results["t_str"] = results["t"]
                # results = convert_t_to_str(results)
                ex["outcome"] = ex["x"] / ex["n"]
                ex = convert_t_to_str(ex)
                x_var = "t_str"
            elif component.name == "Cumulative hospitalizations 2010-2016 by age in months":
                results["outcome"] = results["x"] / results["n"]
                ex["outcome"] = ex["x"] / ex["n"]
                x_var = "age_months"
            elif (
                component.name
                == "GMT combined A/B neutralizing antibodies at birth on log scale"
            ):
                results["outcome"] = results["x"]
                ex["outcome"] = ex["x"]
            elif (
                component.name
                == "Standard deviation of combined A/B neutralizing antibodies at birth on log scale"
            ):
                results["outcome"] = results["x"]
                ex["outcome"] = ex["x"]

            sns.boxplot(
                data=results,
                x=x_var,
                y="outcome",
                ax=ax,
                boxprops=dict(facecolor="white", edgecolor="black", alpha=0.3),
                medianprops=dict(color="black"),
            )
            ax.scatter(x=ex[x_var], y=ex["outcome"].values, color="red", s=50, alpha=0.7)
            ax.set_title(component.name)
            return


        # Plot actual vs. expected for each component
        fig = plt.figure(figsize=(15, 12))
        mosaic = [
            [components[0].name, components[0].name],  # First plot spans full width
            [components[1].name, components[1].name],  # Second plot spans full width
            [components[2].name, components[3].name],  # Third and fourth plots share row
        ]
        axes = fig.subplot_mosaic(mosaic)
        for i, c in enumerate(components):
            ax = axes[c.name]
            ret = []
            print(c.name)
            results = pd.read_csv(os.path.join(resdir, f"{clean_name(c.name)}.csv"))
            plot_result(c, results, ax)
        fig.tight_layout(pad=2.0, h_pad=2.0)
        fig.show()
        ```
    ///

9. "Sense check" where best model parameter outputs are compared to published data to look for congruency.

    /// details | Code example: sense check results

        ```py
        # | label: best-pars-sim
        # | output: false
        best_pars = {key: {"value": value} for key, value in calib.best_pars.items()}
        best_pars_sim = modify_sim(sim, best_pars)
        best_pars_sim.run()
        ```

        **RSV disease statistics**

        From [Nokes, et al. 2008](https://academic.oup.com/cid/article-abstract/46/1/50/338323?redirectedFrom=PDF), active surveillance in Kilifi from 2002-2005:

        * Incidence of sympomatic RSV among children: 261 cases per 1000 CYO
        * Incidence of RSV-LRTI among children: 90 cases per 1000 CYO
        * Incidence of severe RSV-LRTI among children: 90 cases per 1000 CYO
        * Incidence of RSV hospitalization among children: 10 cases per 1000 CYO

        * Incidence of RSV-LRTI among infants: 104 cases per 1000 CYO
        * Incidence of severe RSV-LRTI among infants: 66 cases per 1000 CYO
        * Incidence of RSV hospitalization among infants: 13 cases per 1000 CYO

        * 55-65% of RSV-associated LRTI and severe LRTI was in children >6 months

        ```py
        # | label: rsv-disease-stats
        age_bins_child = [x for x in best_pars_sim.diseases["rsv"].pars.age_bins if ((x < 60))]
        age_bins_infant = [x for x in best_pars_sim.diseases["rsv"].pars.age_bins if ((x < 12))]


        def get_total(obj, prefix, age_bins):
            ret = sum(
                sum(
                    getattr(
                        obj,
                        f"{prefix}_{age_bin}",
                    )
                    for age_bin in age_bins
                )
            )
            return ret


        infant_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_infections",
            age_bins=age_bins_infant,
        )
        infant_severe_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_severe_infections",
            age_bins=age_bins_infant,
        )
        infant_hosp_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_hospitalizations",
            age_bins=age_bins_infant,
        )

        child_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_infections",
            age_bins=age_bins_child,
        )
        child_severe_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_severe_infections",
            age_bins=age_bins_child,
        )
        child_hosp_rsv = get_total(
            obj=best_pars_sim.diseases["rsv"].results,
            prefix="new_hospitalizations",
            age_bins=age_bins_child,
        )

        infant_susceptible_py = (
            get_total(
                obj=best_pars_sim.results["susceptiblebyagetracker"],
                prefix="n_susceptible",
                age_bins=age_bins_infant,
            )
            / len(best_pars_sim.results.timevec)
            * 52
            * (2016 - 2005 + 1)
        )

        child_susceptible_py = (
            get_total(
                obj=best_pars_sim.results["susceptiblebyagetracker"],
                prefix="n_susceptible",
                age_bins=age_bins_child,
            )
            / len(best_pars_sim.results.timevec)
            * 52
            * (2016 - 2005 + 1)
        )
        temp = [
            {
                "Outcome": "Symptomatic RSV",
                "Age Group": "Children",
                "Observed": 261,
                "Modeled": round(child_rsv / child_susceptible_py * 1000, 0),
            },
            {
                "Outcome": "RSV-LRTI",
                "Age Group": "Children",
                "Observed": 90,
                "Modeled": np.nan,
            },
            {
                "Outcome": "Severe RSV-LRTI",
                "Age Group": "Children",
                "Observed": 90,
                "Modeled": round(child_severe_rsv / child_susceptible_py * 1000, 0),
            },
            {
                "Outcome": "RSV Hospitalization",
                "Age Group": "Children",
                "Observed": 10,
                "Modeled": round(child_hosp_rsv / child_susceptible_py * 1000, 0),
            },
            {
                "Outcome": "RSV-LRTI",
                "Age Group": "Infants",
                "Observed": 104,
                "Modeled": np.nan,
            },
            {
                "Outcome": "Severe RSV-LRTI",
                "Age Group": "Infants",
                "Observed": 66,
                "Modeled": round(infant_severe_rsv / infant_susceptible_py * 1000.0),
            },
            {
                "Outcome": "RSV Hospitalization",
                "Age Group": "Infants",
                "Observed": 13,
                "Modeled": round(infant_hosp_rsv / infant_susceptible_py * 1000, 0),
            },
            {
                "Outcome": "% RSV-LRTI/severe LRTI in <6m",
                "Age Group": "Children",
                "Observed": 0.40,
                "Modeled": round(
                    # all severe cases in 0-6m
                    sum(
                        sum(
                            getattr(
                                best_pars_sim.diseases["rsv"].results,
                                f"new_severe_infections_{age_bin}",
                            )
                            for age_bin in [0, 1, 2, 3, 4, 5]
                        )
                    )
                    # all severe cases in children <5yo
                    / sum(
                        sum(
                            getattr(
                                best_pars_sim.diseases["rsv"].results,
                                f"new_severe_infections_{age_bin}",
                            )
                            for age_bin in age_bins_child
                        )
                    ),
                    2,
                ),
            },
        ]

        pd.DataFrame(temp)
        ```

        **Severe cases among 1-59 month olds over time**

        Compare to [Wambua, et al. 2022 Fig 4](https://journals.plos.org/plosone/article/figure?id=10.1371/journal.pone.0278066.g004)

        ```py
        # | label: severe-cases
        age_bins_to_incl = [
            x for x in best_pars_sim.diseases["rsv"].pars.age_bins if ((x != 0) & (x < 60))
        ]

        new_severe_infections_1_59_m = sum(
            getattr(best_pars_sim.diseases["rsv"].results, f"new_severe_infections_{age_bin}")
            for age_bin in age_bins_to_incl
        )

        # Get time vector and convert to pandas datetime if not already
        timevec = best_pars_sim.diseases["rsv"].timevec
        if not isinstance(timevec[0], pd.Timestamp):
            timevec = pd.to_datetime(timevec)

        # Limit to 2010-2016
        mask = (timevec >= pd.Timestamp("2010-01-01")) & (timevec <= pd.Timestamp("2016-12-31"))
        timevec = timevec[mask]
        new_severe_infections_1_59_m = new_severe_infections_1_59_m[mask]

        # plot
        plt.figure(figsize=(10, 5))
        plt.plot(timevec, new_severe_infections_1_59_m, color="steelblue")
        plt.xlabel("Year")
        plt.ylabel("New severe infections (1-59m)")
        plt.title("New severe infections among children 1-59m from 2010-2016")
        plt.gca().xaxis.set_major_locator(plt.matplotlib.dates.YearLocator())
        plt.gca().xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter("%Y"))
        plt.tight_layout()
        plt.show()
        ```

        **Distribution of nAbs at birth based on maternal health status**
        ```py
        # | label: nabs-birth
        # Get all nAbs for children
        child_keys = [
            k for k in best_pars_sim.results["pregnantiggtracker"].keys() if "child" in k
        ]
        child_igg = {k: best_pars_sim.results["pregnantiggtracker"][k] for k in child_keys}

        # Create dataframe from results
        rows = []
        for k, v in child_igg.items():
            # Extract mother_uid and child_uid from key (format: mother_child_childuid_igg)
            parts = k.split("_")
            mother_uid = int(parts[0])
            child_uid = int(parts[2])

            # Get the first non-nan value from the result array
            arr = np.array(v)
            birth_igg = arr[~np.isnan(arr)][0] if np.any(~np.isnan(arr)) else np.nan
            rows.append(
                {
                    "mother_uid": mother_uid,
                    "mother_any_comorbidity": best_pars_sim.diseases["rsv"].any_comorbidity[
                        mother_uid
                    ],
                    "child_uid": child_uid,
                    "birth_igg": birth_igg,
                }
            )

        temp = pd.DataFrame(rows)

        # Remove rows where child has not been born yet
        temp = temp[~np.isnan(temp["birth_igg"])]

        # Keep only the first row per mother_uid
        # temp = temp.sort_values("child_uid").drop_duplicates(subset="mother_uid", keep="first")
        plt.figure(figsize=(8, 6))
        sns.boxplot(
            data=temp,
            x="mother_any_comorbidity",
            y="birth_igg",
            showfliers=False,
            medianprops=dict(color="black", linewidth=2),
            boxprops=dict(
                facecolor="white", alpha=0.7, edgecolor="black"
            ),  # fill white, add alpha
        )
        plt.xlabel("Mother has any comorbidity")
        plt.ylabel("Birth nAb titer")
        plt.title("Birth nAb titer by maternal comorbidity status")
        # plt.yscale("log")
        plt.tight_layout()
        plt.show()
        ```

        **Distribution of nAbs at birth by gestational age**
        ```py
        # | label: nabs-mother-child-dyad
        # Keep only the last row per mother_uid (gestational_age_delivery not saved per child individual)
        temp_last_child = temp.sort_values("child_uid").drop_duplicates(
            subset="mother_uid", keep="last"
        )

        # Add gestational age at delivery
        temp_last_child["gestational_age_delivery"] = temp_last_child["mother_uid"].apply(
            lambda uid: np.floor(
                best_pars_sim.demographics["pregnancy"].gestational_age_delivery[uid]
            )
        )

        plt.figure(figsize=(8, 6))
        sns.boxplot(
            data=temp_last_child,
            x="gestational_age_delivery",
            y="birth_igg",
            showfliers=False,
            medianprops=dict(color="black", linewidth=2),
            boxprops=dict(
                facecolor="white", alpha=0.7, edgecolor="black"
            ),  # fill white, add alpha
        )
        plt.xlabel("Gestational age at delivery")
        plt.ylabel("Birth nAb titer")
        plt.title("Birth nAb titer by gestational age")
        # plt.yscale("log")
        plt.tight_layout()
        plt.show()
        ```

        **Distribution of nAbs among infected and non-infected, 0-5yo**
        ```py
        # | label: nabs-by-infection-status
        temp = pd.DataFrame(
            {
                "weeks_since_last_infection": (len(best_pars_sim.timevec) - 1)
                - best_pars_sim.diseases["rsv"].ti_infected,
                "curr_igg": best_pars_sim.diseases["rsv"].igg,
                "age": best_pars_sim.people.age,
            }
        )

        temp = temp[temp["age"] < 5]

        # Bin weeks_since_last_infection, treating NaN as a separate category
        temp["weeks_since_last_infection_cat"] = temp["weeks_since_last_infection"].copy()
        temp["weeks_since_last_infection_cat"] = temp["weeks_since_last_infection_cat"].astype(
            "float"
        )
        temp["weeks_since_last_infection_cat"] = temp["weeks_since_last_infection_cat"].where(
            ~np.isnan(temp["weeks_since_last_infection_cat"]), "Never infected"
        )

        # Reorder so that "Never infected" category appears on left
        cats = ["Never infected"] + sorted(
            [
                int(x)
                for x in temp["weeks_since_last_infection_cat"].unique()
                if x != "Never infected"
            ]
        )
        temp["weeks_since_last_infection_cat"] = pd.Categorical(
            temp["weeks_since_last_infection_cat"], categories=cats, ordered=True
        )

        plt.figure(figsize=(12, 6))
        sns.boxplot(
            data=temp,
            x="weeks_since_last_infection_cat",
            y="curr_igg",
            showfliers=False,
        )
        plt.xlabel("Weeks since last infection")
        plt.ylabel("nAb titer")
        # plt.yscale("log")
        plt.tight_layout()
        plt.show()
        ```
    ///


[TBD]: <> (truncate these code examples...simplify so they can just be examples and not all of the code)

[TBD]: <> (pulled out the "current findings" section but may want to add in to the "lessons learned" section a bit about how the iterative process helped identify better calib targets, since some of the antibody data is lacking & model fitting was wonky)


## Lessons learned and best practices

This workflow is an excellent example of the power of documentation:

- The detailed parameter spreadsheet, which captures all relevant parameters, where they can be found in the literature, values from the literature, and confidence in those values will help maintain confidence in model output and provide transparency in model dynamics. Knowing the confidence level in parameters and knowing where information is lacking can help guide future policy in data collection. Further, sensitivity analyses for the model can help show where further research is needed if parameters with low confidence in their values have high model impact.

- The Quarto document, similarly to a Jupyter notebook, provides a repeatable and shareable method for calibration. Modifications and changes are captured and documented, saving time for future analyses. Integrated plots and visualization help with immediate assessment of progress.


This workflow also exemplifies how to do parameter selection well.  Fitting parameters in agent-based models is a difficult process, due in part to the large number of parameters as well as difficulty in acquiring the data needed to fit them. Tracking all of the desired parameters with sources of data and confidence in reported values helps narrow the selection process, as well as to pick the best parameters to use as calibration targets.

