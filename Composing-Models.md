There are six main functions which all models share in common and can be used to represent a single model in the Scala language:

\begin{enumerate}
1. A stochastic observation function: `val observation: Eta => Rand[Observation]`
2. A deterministic, non-linear linking function: `val link: Gamma => Eta`
3. A deterministic linear transformation function: `val f: (State, Time) => Gamma`
4. A stochastic function to advance the state: `val stepFun: (State, TimeIncrement) => Rand[State]`
5. A definition of the distribution of the initial state: `val x0: Rand[State]`
6. A likelihood function: `val dataLikelihood: (Time, State, Observation) => LogLikelihood`
\end{enumerate}

The observation function is a random draw from an observation distribution, represented by a function from `Eta` to a `Rand` monad. This ensures the observation is a pure function. The `Rand` monad has an associated `draw` method which produces pseudo-random numbers. The `Rand` monad, along with many common discrete and continuous distributions are implemented in [Scala Breeze](https://github.com/scalanlp/breeze). Probabilistic programming with monads is an active area of research, [Ghahramani et al.](http://mlg.eng.cam.ac.uk/pub/pdf/SciGhaGor15.pdf) have developed an approach to Bayesian inference using monads in [Haskell](https://www.haskell.org/) (a general purpose functional programming language).

The linking function ensures the value of `Eta` is appropriate for the observation distribution. The Step Function, `stepFun` is a function from `State` and `TimeIncrement` to `Rand[State]`, this has an associated `draw` method representing a random draw from the transition kernel of the Markov Process governing the state evolution. `x0` returns a `Rand[State]` monad, with a `draw` method, representing a random draw from the distribution of the initial state of the system. The likelihood function is used for the bootstrap particle filter and the Particle Marginal Metropolis Hastings algorithm (PMMH, see Section~\ref{sec:pmmh}), and returns the log-likelihood of an observation given a value of the state.

In order to compose models, define an associative binary operation called `op` which combines two models at a time. `op` accepts two unparameterised models (parameterisation is described in the next section), `mod1` and `mod2` and returns a third model representing the sum of the two models. The function `op` has the following method signature `def op(mod1: Parameters => Model, mod2: Parameters => Model): Parameters => Model`.

Firstly, consider combining the state space of two models: A binary tree is used in order to represent the state space of a model, this is depicted in the following figure. For a single model, the state space is called a \lstinline[language=scala]{LeafState}. In order to represent the state of two models, the state of each model is combined into a \lstinline{BranchState} with the left and right branch corresponding to the \lstinline{LeafState} of each model. The binary tree is defined in Scala as:

```scala
sealed trait State
case class LeafState(x: Vector[Double]) extends State
case class BranchState(left: State, right: State) extends State
```

Since the \lstinline{LeafState} and \lstinline{BranchState} both extend the \lstinline{State}, when a function accepts a parameter of type \lstinline{State} it can be either a \lstinline{LeafState} or a \lstinline{BranchState}. Pattern matching is used in order to decompose the state trees and perform functions on the correct values contained in the leaf nodes.

![State Space](https://www.github.com/jonnylaw/ComposableStateSpaceModels/Figures/StateSpace.png)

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

\begin{lstlisting}
val x0 = p match {
    case BranchParameter(leftParam, rightParam) => 
       for {
          l <- mod1(lp).x0
          r <- mod2(rp).x0
        } yield l |+| r
\end{lstlisting}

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

The figure below shows a simulation from the seasonal Poisson model.

![Seasonal Poisson](https://github.com/jonnylaw/ComposableStateSpaceModels/Figures/SeasonalPoisson.png)