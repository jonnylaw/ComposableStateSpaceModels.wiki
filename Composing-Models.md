There are six main functions which all models share in common and can be used to represent a single model in the Scala language:

1. A stochastic observation function: `val observation: Eta => Rand[Observation]`
2. A deterministic, non-linear linking function: `val link: Gamma => Eta`
3. A deterministic linear transformation function: `val f: (State, Time) => Gamma`
4. A stochastic function to advance the state: `val stepFun: (State, TimeIncrement) => Rand[State]`
5. A definition of the distribution of the initial state: `val x0: Rand[State]`
6. A likelihood function: `val dataLikelihood: (Time, State, Observation) => LogLikelihood`

The observation function is a random draw from an observation distribution, represented by a function from `Eta` to a `Rand` monad. This ensures the observation is a pure function. The `Rand` monad has an associated `draw` method which produces pseudo-random numbers. The `Rand` monad, along with many common discrete and continuous distributions are implemented in [Scala Breeze](https://github.com/scalanlp/breeze). Probabilistic programming with monads is an active area of research, [Ghahramani et al.](http://mlg.eng.cam.ac.uk/pub/pdf/SciGhaGor15.pdf) have developed an approach to Bayesian inference using monads in [Haskell](https://www.haskell.org/) (a general purpose functional programming language).

The linking function ensures the value of `Eta` is appropriate for the observation distribution. The Step Function, `stepFun` is a function from `State` and `TimeIncrement` to `Rand[State]`, this has an associated `draw` method representing a random draw from the transition kernel of the Markov Process governing the state evolution. `x0` returns a `Rand[State]` monad, with a `draw` method, representing a random draw from the distribution of the initial state of the system. The likelihood function is used for the bootstrap particle filter and the Particle Marginal Metropolis Hastings algorithm (PMMH), and returns the log-likelihood of an observation given a value of the state.

In order to compose models, define an associative binary operation called `op` which combines two models at a time. `op` accepts two unparameterised models (parameterisation is described in the next section), `mod1` and `mod2` and returns a third model representing the sum of the two models. The function `op` has the following method signature `def op(mod1: Parameters => Model, mod2: Parameters => Model): Parameters => Model`.

Firstly, consider combining the state space of two models: A binary tree is used in order to represent the state space of a model, this is depicted in the following figure. For a single model, the state space is called a `LeafState`. In order to represent the state of two models, the state of each model is combined into a `BranchState` with the left and right branch corresponding to the `LeafState` of each model. The binary tree is defined in Scala as:

```scala
sealed trait State
case class LeafState(x: Vector[Double]) extends State
case class BranchState(left: State, right: State) extends State
```

Since the `LeafState` and `BranchState` both extend the `State`, when a function accepts a parameter of type `State` it can be either a `LeafState` or a `BranchState`. Pattern matching is used in order to decompose the state trees and perform functions on the correct values contained in the leaf nodes.

![State Space](https://github.com/jonnylaw/ComposableStateSpaceModels/raw/master/Figures/StateSpace.png)

Now, consider advancing the state space of a combined model, by drawing from the transition kernel using `stepFun.draw`. Each model in the combined model has a corresponding `LeafState` and step function, each step function must act on the corresponding state. To advance the state of a composed model of two, we act on the left-hand (right-hand) model's state space with the left-hand (right-hand) model's step function.

```scala
val stepFunction = (s: State, dt: TimeIncrement) => s match {
      case BranchState(ls, rs) =>
        for {
          l <- mod1.stepFunction(ls, dt)
          r <- mod2.stepFunction(rs, dt)
        } yield BranchState(l, r)
```

The method signature for the linear deterministic function, f, is, `def f: (State, Time) => Observation`. For two models, this function expects a `BranchState`, which can be decomposed using pattern matching:

```scala
val f = (s: State, t: Time) => s match {
      case BranchState(leftState, rightState) =>
        mod1.f(leftState, t) + mod2.f(rightState, t)
    }
```

The observation function is taken to be that of the left-hand model, `def observation = eta => mod1.observation(eta)`. Which means the linking function must also be that of the left-hand model `def link = x => mod1.link(x)`.

In order to simulate a model or initialise a particle filter, there must be an initial distribution for the state, this is given by the `x0` function. Adding two models will result in a `BranchState` for the initial state:

```scala
val x0 = for {
  l <- mod1.x0
  r <- mod2.x0
} yield BranchState(l, r)
```

Finally, the data likelihood is that of the left-hand model in a combined model: 

```scala
val dataLikelihood = (t: Time, s: State, y: Observation) => 
	mod1.dataLikelihood(t, s, y)
```

## Parameterising the Model

The parameters of a single model are that of the Markov transition for the state space, ie the `stepFun`, the parameters of the initial system state `x0` and any additional parameters for the observation distribution and likelihood function. An unparameterised model is defined as a function from `Parameters => Model`, which can then be supplied with appropriate parameters to form a Model.

When composing two models, a set of parameters for each model must be combined into a new set of parameters for the new model. It is natural to model the parameters as a a binary tree, with the parameters of a single model occupying a leaf of the tree. A single model is parameterised by a `LeafParameter`. When composing two models, leaf parameters will be combined into a branch, termed a `BranchParameter`. Branch parameters have a left and a right branch, in the case of a composition of two models, each branch corresponds to a single `LeafParameter` object. Parameters must be combined in the same order as models are combined, ie. combining parameters is not commutative. There is an associative infix operator, `|+|`, for creating `BranchParameter` objects:

```scala
val (p, p1, p2) = (LeafParameter(.), LeafParameter(.), LeafParameter(.))
val combParams = p |+| p1 |+| p2
```

This is equivalent to constructing the parameters as nested branch parameters:

```scala
val combParams = BranchParameter(BranchParameter(p, p1), p2)
```

Consider a composed model consisting of two single models, this means the state will be a `BranchState` containing two `LeafState`s. The Parameters of the model will be a `BranchParameter` containing two `LeafParameter`s. In order to advance the state pattern matching is used to decompose the both the parameters and the state simultaneously:

```scala
def stepFunction = (s: State, dt: TimeIncrement) => (s: State, p: Parameters) match {
    case (BranchState(ls, rs), BranchParameter(lp, rp)) =>
        for {
          l <- mod1(lp).stepFunction(ls, dt)
          r <- mod2(rp).stepFunction(rs, dt)
        } yield BranchState(l, r)
```

## Example: A Seasonal Poisson Model

To illustrate model composition, consider a Poisson Process with an inhomogeneous rate parameter $\lambda(t)$ which varies seasonally. This model is the composition of two models, a single Poisson model, and a single seasonal model. This model could represent the flow of traffic through a city.

The Poisson model and parameters can be created in Scala as follows:

```scala
val poissonMod = PoissonModel(stepFunction)
val poissonParam = LeafParameter(InitialStateParameters, None, MarkovParameters)
```

Where the `stepFunction` can be any Markov process transition kernel, the `LeafParameter` contains the parameters for the initial state and Markov transition kernel, the None in the middle corresponds to additional parameters required by the observation model and likelihood (not required for the Poisson model). Now define a single seasonal model:

```scala
val seasonalMod = SeasonalModel(period = 24, harmonics = 3, stepFunction)
val seasonalParam = LeafParameter(InitialStateParameters, None, MarkovParameters)
```

The seasonal model has a Gaussian observation model, in order to use the seasonal model by itself the measurement noise for the Gaussian observation model must be specified in the additional parameters (currently set as None). Now, composing the parameters and model:

```scala
val combinedParams: Parameters = poissonParam |+| seasonalParam
val combinedModel: Parameters => Model = op(poissonMod, seasonalMod)
val parameterisedModel: Model = combinedModel(combinedParams)
```

Now, consider how the `op` composes these two models, starting with the state space. When composing two models, the parameters supplied should be a `BranchParameter`. Decompose the parameters supplied to the model using pattern matching and define the initial state as a `BranchState` with the Poisson model state on the left and the seasonal model state on the right:

```scala
val x0 = p match {
    case BranchParameter(leftParam, rightParam) => 
       for {
          l <- mod1(lp).x0
          r <- mod2(rp).x0
        } yield l |+| r
```

Here `|+|` represents the combine operation for the state space.

In order to advance the state, the `stepFunction` must act on the each `LeafState` with the corresponding `LeafParameter`. Pattern matching is used to ensure the correct `stepFun`s act on the corresponding `LeafState` using the correct `LeafParameter`s:

```scala
val stepFunction = (s: State, dt: TimeIncrement) => (s, p) match {
    case (BranchState(ls, rs), BranchParameter(lp, rp)) =>
        for {
          l <- mod1(lp).stepFunction(ls, dt)
          r <- mod2(rp).stepFunction(rs, dt)
        } yield BranchState(l, r)
    }
```

Next, each state is transformed by the linear deterministic function, f, taken from each individual model and added together. The function f_1 corresponding to the poisson model is the identity function, f_2(t, x(t)) is the dot product between the Fourier components representing seasonality, (see [Seasonlity](https://github.com/jonnylaw/ComposableStateSpaceModels/wiki/Seasonality)) and the state at time t: 

```scala
val f: (State, Time) => Gamma = (s: State, t: Time) => s match {
      case BranchState(leftState, rightState) =>
        mod1(p).f(leftState, t) + mod2(p).f(rightState, t)
    }
```

The link function is taken from the left-hand model, in this case the exponential function for the Poisson model.

```scala
def link: Gamma => Eta = x => mod1(p).link(x)
```

After the link function has been applied, the observation or likelihood function from the left-hand model, can be applied. The observation function requires the left-hand parameters, since the observation function can often have additional parameters supplied to the left-hand `LeafParameter`. The observation function is given as:

```scala
def observation = x => p match {
	case BranchParameter(leftParam, _) => mod1(leftParam).observation(x)
```

The figure below shows a simulation from the seasonal Poisson model, the Scala used to simulate this model can be found in the file [Composed Model Inference](https://github.com/jonnylaw/ComposableStateSpaceModels/blob/master/src/main/scala/examples/ComposedModelInference.scala)

![Seasonal Poisson](https://github.com/jonnylaw/ComposableStateSpaceModels/raw/master/Figures/SeasonalPoisson.png)

### Filtering the seasonal Poisson Model

We have defined and simulated from a seasonal Poisson model, as such we know the value of the latent state, representing the mean of the Poisson distribution at each time point. But if this data was collected in the real world, we would need to determine the value of the latent state. We will perform statistical inference for the state space using the [Bootstrap Particle Filter](http://www.ece.iastate.edu/~namrata/EE520/Gordonnovelapproach.pdf). It is useful to test inference algorithms on simulated data, in order to check for implementation errors.

Firstly we need to define the particle filter we wish to use on the data, for every model by the Log-Gaussian Cox-Process, the standard `Filter` is used:

```scala
  // Define the particle filter
  val filter = Filter(model, ParticleFilter.multinomialResampling, data.map(_.t).min)

  // Run the particle filter over the observed data using 1,000 particles
  val filtered = filter.filterWithIntervals(data)(1000)(params)
```
There are several methods associated with the `Filter`, the one we have chosen outputs the mean of the filtering distribution and associated 99% credible intervals. There is a method to determine the pseudo-marginal likelihood for use in the [Particle Marginal Metropolis Hastings](http://www.stats.ox.ac.uk/~doucet/andrieu_doucet_holenstein_PMCMC.pdf) algorithm, `llFilter`, for log-likelihood filter. There is also a method which outputs all particles and weights for each timepoint.

The figure below shows the filtering distribution with associated 99% credible intervals, plotted alongside the actual rate of the Poisson process.

![Seasonal Poisson Filtered](https://github.com/jonnylaw/ComposableStateSpaceModels/raw/master/Figures/FilteredPoisson.pdf)

### Determine the Parameters

In order to filter a set of observed data, it is necessary to determine the correct parameters for the model. In the framework of Bayesian analysis, we express our prior knowledge about the parameters by specifying a likely distribution over the parameters. Then we specify a likelihood of the observed data given the parameters. We can then apply [Bayes theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem) to determine the posterior distribution, namely the parameters given the observed data. 

However, in general partially observed Markov process (POMP) models the likelihood is intractable. Except in a certain case, when the observation distribution is Gaussian, the system state is Gaussian and the system is linear, in which case the [Kalman Filter](https://en.wikipedia.org/wiki/Kalman_filter) can be applied. 

In order to determine the likelihood of the observations in a POMP model with a non-Gaussian observation model, we can use the simulation method the [bootstrap particle filter](https://github.com/jonnylaw/ComposableStateSpaceModels/wiki/The-Particle-Filter). Roughly, the state distribution at each time point is approximated by a particle cloud, each particle has an associated weight which corresponds the the likelihood of an observation given the associated particle value. The average of the unnormalised weights at time t is an approximation of the likelihood up to time t. The product of this average at all observation times gives an estimate of the pseudo-marginal likelihood, the likelihood of observing the data, given the current system-state and parameter values:

![Likelihood](http://mathurl.com/z7sw2sw.png)

In our package, `llFilter` can be used to determine the pseudo-marginal likelihood of a series of observations, given a proposed set of parameters for the model. The estimate of the likelihood is unbiased, meaning the expectation of the estimate is equal to the actual value and consistent, meaning that as the number of particles in the filter is increased the estimate converges in probability to the actual value. Since the estimate is unbiased, it can be used in a Metropolis Hastings algorithm. We will illustrate a Metropolis update below:

```scala
// specify the filter, including the model, resampling method and the first observed data point
val filter = Filter(model, ParticleFilter.multinomialResampling, data.map(_.t).min)

// specify the metropolis algorithm, including the pseudo-marginal likelihood estimate (Parameters => LogLikelihood)
// the initial params and a method to move the parameters around the parameter space
val iters = ParticleMetropolis(filter.llFilter(data)(200), params, Parameters.perturb(0.05)).iters
```

`llFilter` is a function from `Parameters => LogLikelihood`, at each iteration the Metropolis algorithm proposes a new set of parameters from a symmetric proposal distribution (![proposal distribution](http://mathurl.com/hqjfr92.png) `Parameters.perturb(0.05)`), the proposed parameters are used to calculate a new value of the likelihood. The proposed parameters are then accepted with probability:

![Metropolis Update](http://mathurl.com/hvds6b9.png)

This means, if the proposed likelihood at ![](http://mathurl.com/h4qkw2e.png) is greater than the previous likelihood at ![](http://mathurl.com/3y5zgdu.png) then the move is always accepted, some moves to areas of lower probability density are also accepted. In this way, the Metropolis algorithm is guaranteed to explore the full parameter posterior if enough iterations are run. Note, Bayesian statisticians are interested in the full distribution of the parameter posterior and not just a single point estimate, in this way we can determine the uncertainty of the estimate. Hence, the metropolis algorithm converges to a distribution of values, not to a single point.

Diagnostic plots of the parameters of the Brownian motion state space are below. The empirical distributions are plotted in the top left, trace plots of each parameter in the top right, autocorrelation in the bottom left and running mean plots in the bottom right. The empirical densities are focused around the actual parameters, the trace plots are indicative of a well mixing Markov chain with an appropriately selected covariance matrix for the proposal distribution. 

![Seasonal Poisson Parameters](https://github.com/jonnylaw/ComposableStateSpaceModels/blob/main/Figures/SeasonalPoissonParams.pdf)