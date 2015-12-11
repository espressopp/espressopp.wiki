The roadmap is a plan that contains both short- and long-term goals of the project. 

A very general description can be found [here](https://en.wikipedia.org/wiki/Technology_roadmap), and a much more colorful [here](https://trello.com/c/0e0L0alW/65-how-does-this-roadmap-work-click-here-to-find-out).

# LB-Module roadmap
## Short-term
* refactoring of the coupling: adding a function ```setCoupling``` to simultaneously set # of MD steps between LB update (```nSteps```), viscosities (and, correspondingly, gammas)
* setting gammas to zero (always) and determine needed MD timestep and ```nSteps``` out of viscosities and ```maxMDTimestep```

## Long-term
* Fully independent implementation without gammas!