# Models

Disease models simulate the progression and transmission of biological diseases to better understand disease processes, predict outcomes in particular contexts, and evaluate the impact of interventions such as diagnostic tests, treatments, or vaccines. Disease models are a valuable tool in designing effective disease control programs. Similar models can be applied to simulating biological processes such as pregnancy or nutrition to influence family planning or nutrition programs.

There are many different types of disease models and the appropriate model for a given context will depend on many factors:

* Available data and data quality
* Specific research or policy questions 
* Complexity of the biological process
* Available compute resources

[TBD]: <> (Remove the info about this being in-progress once the ABM and stats model section in built out.)

The content in this section is in progress, but will describe the basics of three classes: 

* Compartmental models
* Agent-based models (ABMs)
* Statistical models

There will also be links to additional resources for you to learn more about each of the model classes, and examples of different open-source models provided by IDM that you can use.

## Model comparison

The following table provides a brief comparison of the three model types to be discussed; please note that these are generalizations, and there are many models that can (a) overcome the listed disadvantages, or (b) do not have the listed advantages:

| Model type | Model features | Advantages | Disadvantages | Example use case |
| ---------- | -------------- | ---------- | ------------- | ---------------- |
| Compartmental | <ul><li>Models populations</li><li>Population divided into compartments (disease states)</li><li>Everyone in a compartment is identical</li><li>Can be deterministic or stochastic</li><li>Mechanistic</li></ul> | <ul><li>Quickly evaluates disease dynamics</li><li>Simple and fast to run</li><li>Excellent building block/starting point to understand disease dynamics</li><li>Can include waning immunity, vaccination, some demographic heterogeneity</li></ul>| <ul><li>Cannot include individual level heterogeneity</li><li>Cannot create realistic contact networks</li><li>Model becomes unwieldy when trying to account for detailed data or complex interventions</li></ul> | How many COVID-19 cases will there be in 1 year if there's 95% vaccination? |
| Agent-based | <ul><li>Models individuals</li><li>Can assign individual properties to each agent (individual)</li><li>Typically stochastic</li></ul> | <ul><li>Easy to account for variation in individual behavior or characteristics</li><li>Can define contact networks</li><li>Complex or realistic interventions can be easiliy applied</li></ul> | <ul><li>Computationally expensive</li><li>Difficult to build/code, calibrate, and troubleshoot </li><li>Requires detailed data to run</li><li>May be difficult to understand emergent properties or how features interact (or "what's under the hood"</li><li>Difficult to parameterize</li></ul> | What coverage of mass drug administration and bed net usage do we need in this location to reduce malaria cases by 85%? |
| Statistical | <ul><li>Models correlations between transmission drivers and outcomes</li><li>May incorporate temporal correlations (e.g., time series analysis) in outcomes</li><li>Typically stochastic, incorporating noise</li><li>Does not include dynamic processes</li></ul> | <ul><li>Predictive relationships are transparent (e.g., "increase in factor N results in X% increase in outcome."</li><li>Relatively easy to fit models to data, with lots of existing software packages</li><li>Straightforward to interpret results and approaches are well-understood by the modeling community</li></ul> | <ul><li>Depletions in pool of susceptibles tends to be ignored, resulting in over-estimates of transmission intensity</li><li>Often fail to incorporate knock-on impact of interventions (e.g., prevention of infection results in prevention of resulting secondary infections)</li><li>Difficult to incorporate heteroskedasticity</li><li>Similarly to compartmental models, difficult to incorporate complex interventions or realistic contact networks</li></ul> | What is the correlation between the presence or absence of mask usage and the number of reported cases of COVID-19? |
