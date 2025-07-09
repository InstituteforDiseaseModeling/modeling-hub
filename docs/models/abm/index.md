# Agent-based models

While traditional compartmental models are powerful and relatively simple to implement, they may not be the best solution for every modeling problem. As the complexity of the research question or the biological systems involved increases, the limitations of compartmental models can become apparent. Agent-based models (ABMs) simulate the behavior and interactions of individuals, or agents, through time to answer questions about complex systems.

In their simplest forms, agent-based models can be configured to mimic compartmental models. Agents can be largely homogeneous, and move through the disease states of susceptible - infected - recovered. The strength of ABMs becomes clear when heterogeneity is necessary to understand the dynamics of the system: by tracking individuals instead of populations, each agent can have a suite of individual characteristics that impact how they interact with other agents or the environment. Individual risk factors and complex contact networks can be added to the models, such that the impact of interventions can be assessed under realistic scenarios. This enables modeling of location-specific scenarios to evaluate the most likely outcome for a given suite of interventions, such as to understand the impact of a new vaccine, or a mix of pharmaceutical and non-pharmaceutical interventions, on a particular pathogen within in a community.

Overall, ABMs are incredibly flexible and powerful. Their ability to incorporate heterogeneity, complex dynamics, and cascades of events allows them to be used to model almost any scenario. However, that flexibility comes with costs. ABMs often contain complex code bases, and are computationally expensive and often slow to run. Further, ABMs are stochastic, so each scenario requires numerous model runs to examine potential outcomes. A common complaint about ABMs is that they tend to be "black boxes," where underlying processes and model dynamics are difficult to understand or not well-defined. It can also be difficult to test ABMs, as unexpected model outcomes may be due to emergent properties of agent interactions or faulty code. Calibration is also notoriously difficult, as ABMs tend to have high numbers of parameters and parameter selection is very difficult. Finally, ABMs require large amounts of data, which may not be available for many questions of interest.




heterogeneity in people, contacts
contact networks
multiple types of agents (people, vectors)
migration patterns and spatial complexity
variation in risk factors
implementation of interventions, multiple interventions
co-infection
easy to build in complex dynamics, probabilities of events happening

typically stochastic


use when you require levels of heterogeneity, contact structures, individual-level interventions such as precision medicine, contact tracing, active case detection, etc
Great for testing "real world" impacts of interventions or outbreaks


computationally expensive & slow to run
difficult to code
black box problem
emergent properties can be difficult to understand or explain
difficult to test--hard to know if odd outcomes are bad code or actual emergent properties
difficult to calibrate (parameter selection is hard)




## IDM's agent-based models:

- [EMOD generic](https://www.idmod.org/tool/emod-generic/)
- [EMOD malaria](https://www.idmod.org/tool/emod-malaria/)
- [Starsim](https://www.idmod.org/tool/starsim/)

[TBD]: <> (add laser when there's something public to link to)