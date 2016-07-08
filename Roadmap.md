The roadmap is a plan that contains both short- and long-term goals of the project. 

A very general description can be found [here](https://en.wikipedia.org/wiki/Technology_roadmap), and a much more colorful [here](https://trello.com/c/0e0L0alW/65-how-does-this-roadmap-work-click-here-to-find-out).

# General <sup>1</sup>

* energy minimization: module to run energy minimization (algorithms: [steepest descent](https://en.wikipedia.org/wiki/Gradient_descent), [conjugate gradients](https://en.wikipedia.org/wiki/Conjugate_gradient_method) )

* constraints (e.g. [P-LINCS](http://pubs.acs.org/doi/abs/10.1021/ct700200b))

<sup>1</sup> *perhaps this should be sorted into groups*

# LB-Module roadmap
## Short-term
* refactoring of the coupling: adding a function ```setCoupling``` to simultaneously set # of MD steps between LB update (```nSteps```), viscosities (and, correspondingly, gammas)
* setting gammas to zero (always) and determine needed MD timestep and ```nSteps``` out of viscosities and ```maxMDTimestep```

## Long-term
* Fully independent implementation without gammas!