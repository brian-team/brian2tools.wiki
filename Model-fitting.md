There was a [model fitting toolbox in Brian 1](http://brian.readthedocs.io/en/1.4.3/modelfitting.html) but it has not been ported. It used vectorized and parallelized simulation on GPU and multiple CPUs, using [Playdoh](https://github.com/rossant/playdoh). It was mainly for fitting models to spike trains and used non-gradient optimization algorithms (e.g. CMAES). It might be possible to port it to Brian 2. But it would be nice in any case to have a simple toolbox to optimize models to continuous traces. A typical use case is to fit channel models (Hodgkin-Huxley or Markov models) to voltage-clamp recordings. Or to optimize a entire neuron model to current-clamp recordings.

## Typical use scenarios

A typical dataset is a set of voltage-clamp recordings of pharmacologically isolated currents, for example Na currents. The command (input) is typically a sequence of voltage steps, and the recordings are currents. Sometimes the command can be an action potential waveform. Typically we have a parametric model of the current that we want to fit to the data. Everyone uses least-square fitting, either on the current or on the conductance. But we might well want to use other criteria, and in particular we might want to put more weight on some part of the data than on others. For example if we are interested in spike initiation, then we might want to put more weight on low-voltage data. So generally we have:

* A set of voltage and corresponding current traces.
* A criterion, defined by: a distance function between currents (which would allow quadratic or Lp criteria, for example), and possibly weights for the different traces (alternatively, a weight function of voltage, but this is less general).
* A model, defined as an Equations object with parameters.
* A target variable to fit (e.g. current I).
* Constraints on the parameters.

Here is an example of a model:

    eqs=Equations('''
    I = -g*n**8*(EK-v(t,i)) : amp
    dn/dt = alphan*(1-n) - betan*n : 1
    alphan = a*(v(t,i)-vn)/(exp(d*(v(t,i)-vn))-1) : 1/second
    betan = b*exp(c*v(t,i)) : 1/second

    a : 1/volt/second (constant, shared)
    b : 1/second (constant, shared)
    c : 1/volt (constant, shared)
    d : 1/volt (constant, shared)
    g : siemens (constant, shared)
    vn : volt (constant, shared)
    ''')

Here EK is an external, fixed variable. The input command is `v(t,i)` and would correspond to a
`TimedArray`. Another `TimedArray` would store the measured current.

## Initialization

An important issue is initialization. There are two ways to deal with this:

1. Initial values are fixed (e.g. to 0). The fitting criterion applies only after a certain duration.
2. Initial values are calculated before running the model, as the steady-state value for a given value of the input.
For example in the case above, we would use the first value `v(0*ms,i)` and calculate the steady-state value of `I`. This can be done in several ways: running the model for a long time (in fact for this specific case, a single very large time step with exponential Euler would work), using a symbolic equation solver, or using a nonlinear root solver.

Obviously the first idea is simpler.

## Pre-processing

Traces are often quite noisy. We could ignore this, or we might want to provide ways to reduce noise. The spectrum of the noise could be analyzed on the initial part of the recordings, and used to filter the traces.

It would be nice to be able to use a relative criterion, for example `((I-Imeasured)/I_measured)**2`, but this won't be feasible if the traces are too noisy. Apart from filtering the traces, we could also preprocess traces by curve fitting, e.g. fitting splines to each individual trace.

## Optimization algorithms

### Non-gradient population-based algorithms

The simplest way would be to use algorithms that are not based on gradients.
Preliminary work shows that Scipy's `differential_evolution` gives ok results.
However, Scipy uses a sequential algorithm, and this is costly. We would need to edit the code
to allow vectorized simulation of the population, and perhaps even multi-core simulation.

### Gradient algorithms

Gradient algorithms might be adapted for this kind of problem, and they are generally faster.
But in this case we need to automatically calculate gradients. This is actually possible using sympy,
although not trivial. Then we can directly plug into Scipy's optimization algorithms with constraints.

## Technical issues

* Ideally we would want to use the standalone mode, but a major limitation currently is that it is not trivial to run a model several times with different parameter values. This needs to be solved.
* Criterion calculation could be done with an equation `dE/dt = criterion` but unfortunately this forbids the use of exponential Euler integration. For bad reason, because it is still linear in E. A trick is to add `- epsilon*E`, but this is not very clean. It is a general issue that this type of equation should be considered linear by Brian.

## General procedure

