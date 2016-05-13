There was a [model fitting toolbox in Brian 1](http://brian.readthedocs.io/en/1.4.3/modelfitting.html) but it has not been ported. It used vectorized and parallelized simulation on GPU and multiple CPUs, using [Playdoh](https://github.com/rossant/playdoh). It was mainly for fitting models to spike trains and used non-gradient optimization algorithms (e.g. CMAES). It might be possible to port it to Brian 2. But it would be nice in any case to have a simple toolbox to optimize models to continuous traces. A typical use case is to fit channel models (Hodgkin-Huxley or Markov models) to voltage-clamp recordings. Or to optimize a entire neuron model to current-clamp recordings.

## Typical use scenarios

