# Welcome to the PN Projects **Waveform Tasks** page! 🛠️ 🌊 

On this page, we'll keep track of the weekly tasks for the waveforms project (i.e., Daniel's) that we'll to try to achieve.

## May 25 - June 1

- [ ] Go through the [Onboarding Tutorial](https://github.com/keefemitman/AstroComNYCPNProjects/wiki/Onboarding-Tutorial)
- [ ] Check out some of the papers on the [Gravitational Wave Resources page](https://github.com/keefemitman/AstroComNYCPNProjects/wiki/Gravitational-Wave-Resources), especially the chapters on solving ODEs
- [ ] Look through [PNpedia](https://github.com/davidtrestini/PNpedia); can you find the non-spinning equations for the "binding energy" and the "energy flux" in terms of the PN parameter "x"? What do these correspond to?
- [ ] Can you figure out how to write $\frac{dx}{dt}$ in terms of $\frac{dE}{dx}$ and $F_{E}$ for $E$ the binding energy and $F_{E}$ the energy flux? Why do we want to know $\frac{dx}{dt}$? What does this physically represent for a binary black hole?
- [ ] In [PNpedia](https://github.com/davidtrestini/PNpedia), can you find the formulas for the gravitational wave strain $h$ in terms of the PN parameter $x$?

## June 1 - June 8

- [ ] Understand differential equations in python paper
- [ ] Write your own differential equation solver and compare it to analytic expectations / using RK45 (`scipy.integrate.solve_ivp`)
- [ ] Write skeleton code for solving PN equations
- [ ] Try solving for $x(t)$ from $dx/dt=F(x)/(dE/dt)(x)$