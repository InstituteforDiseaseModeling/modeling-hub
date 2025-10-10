### 3. Example: Disease Recovery

Consider a closed population of a large number of individuals that have just been infected with a disease. The state of this system at any point in time is two numbers representing 1. the number of individuals that are still infectious and 2. the number of individuals that have recovered, denoted by $I$ and $R$, respectively. The system can be described by the following ordinary differential equations (ODEs):

$$
\begin{align}
\frac{dI}{dt} &= -\lambda I \\
\frac{dR}{dt} &= \lambda I
\end{align}
$$

The solution to this differential equation is:

$$I(t) = e^{-\lambda t} I(0) $$
$$R(t) = \left(1 - e^{-\lambda t}\right) I(0) $$

assuming that no individuals were recovered at time $t=0$.

We can use this solution to write a discrete time difference equation for this system denoting by $dt$ the time step:

$$I_{t+dt} = \left(1 - p\right) I_t $$
$$R_{t+dt} = p I_t$$

Importantly,

$$p=1-e^{-\lambda dt}$$

is fraction of individuals that recover during the time step of length $dt$.

Finally, note these equations treat both $I$ and $R$ as continuous variables, meaning we might have fractional numbers of individuals in each state. In the next section, we will see how to extend these dynamics to states that are discrete in the number of individuals.