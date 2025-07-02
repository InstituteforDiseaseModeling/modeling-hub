# Compartmental Models

The simplest way to model epidemic spread in populations is to classify people into different
population groups or compartments. Compartmental models are governed by a system of ordinary
differential equations (ODEs) that track the population as a function of time, stratifying it into
a different groups based on risk or infection status. The models track the number of people using
the following categories:

Susceptible
: Individual is able to become infected.

Exposed
: Individual has been infected with a pathogen, but due to the pathogen’s incubation period,
is not yet infectious.

Infectious
: Individual is infected with a pathogen and is capable of transmitting the pathogen to others.

Recovered
: Individual is either no longer infectious or “removed” from the population.

Different diseases are represented by different compartmental models. For example, a disease without
an incubation period, such as *Staphylococcus aureus*, is represented by an SIR model and a disease
that has lifelong infectiousness, such as Epstein-Barr virus, is represented by an SI model.
Each of these models are discussed in more detail in the topics in this section.

Compartmental models are deterministic; that is, given the same inputs, they produce the
same results every time. They are able to predict the various properties of pathogen spread, can
estimate the duration of epidemics, and can be used to understand how different situations or
interventions can impact the outcome of pathogen spread.

## Parameter table

The following table describes the parameters used by the ODEs for each of the compartmental models described further in this section. 

| Symbol      | Description                                      |
|-------------|--------------------------------------------------|
| $S$         | Number of susceptible individuals                |
| $E$         | Number of exposed (infected, not infectious)     |
| $I$         | Number of infectious individuals                 |
| $R$         | Number of recovered individuals                  |
| $\beta$     | Transmission (infection) rate                    |
| $\sigma$    | Incubation (progression) rate                    |
| $\gamma$    | Recovery rate                                    |
| $\xi$       | Rate of loss of immunity (SEIRS only)            |
| $\mu, \nu$  | Birth and death rates (vital dynamics)           |

 <!-- want to include:
want to go through all the properties of CMs:
deterministic, fractional people
homogenous populations
well-mixed populations
difficult to include realistic interventions
(go through drawbacks, "solutions")
add figures, equations
talk more about strengths, what they're good at -->
