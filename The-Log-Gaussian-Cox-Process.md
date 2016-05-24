The Log-Gaussian Cox Process (LGCP) models the time taken to the next event. It is closely related to an inhomogeneous Poisson process. To understand the motivation for the LGCP, first consider a homogeneous Poisson process with a constant rate parameter, ![lambda](http://mathurl.com/74znu3n.png). Consider the interval (0,T]$ then divide the interval into n equal parts of size T/n, assign probability of an event in each subinterval to be p. The number of events in the interval, N can be modelled as a Binomial distribution,

![Binomial](http://mathurl.com/gm27zw2.png)

The probability mass function of the binomial distribution is ![binomialpmf](http://mathurl.com/hts9mvr.png), where k represents the number of successes in an interval. If the grid is large, then n is large and p is small. Let ![](http://mathurl.com/jsuwfpe.png) then,

![Binomial to Poisson](http://mathurl.com/z4csdh7.png)

This is true because ![](http://mathurl.com/zamouk7.png). This corresponds to the Poisson Probability Mass Function, the expectation of a Poisson distributed random variable is given by it's rate, ![lambda](http://mathurl.com/74znu3n.png):

![Derivation of CDF](http://mathurl.com/gskdlyw.png)

This means, if ![](http://mathurl.com/jx2g9ky.png), then the expected number of events in the interval (0, t] is ![](http://mathurl.com/hg4dhwx.png), since the rate ![lambda](http://mathurl.com/74znu3n.png) is constant on (0, T]. The distribution for the time to the first event can be found be calculating the probability of no events occurring in a generic interval (0,t], ![](http://mathurl.com/hcaqsu8.png). Consider the probability of the event at time t occurring outside of the interval of interest (0, T],

![](http://mathurl.com/jyl772a.png)

Therefore the density, f(t) is given by ![](http://mathurl.com/hw7qkm7.png). This is the density function of the Exponential distribution.

## Simulating from the Log-Gaussian Cox-Process

In order to simulate from the LGCP, we use the `simLGCP` function. The `simLGCP` function requires the start time, end time, the model used to generate the LGCP sims (if a composed model, the `LogGaussianCox` must be the left-hand model) and a precision parameter. The precision is given as an integer, 2 in this case, and relates to a step size of `math.pow(10 -2) = 0.01`. In this example then, the state space of the LGCP function will be simulated at increments of 0.01 from 0.0 to 3.0. 

```scala
val params = LeafParameter(
  GaussianParameter(0.0, 1.0),
  None,
  BrownianParameter(0.0, 1.0))

val mod = LogGaussianCox(stepBrownian)

val sims = simLGCP(0.0, 3.0, mod(params), 2)
```

An example of a simulation from the Log-Gaussian Cox Process is given in the figure below:

![Simulated LGCP](https://github.com/jonnylaw/ComposableStateSpaceModels/blob/master/Figures/LgcpSims.png)

## Filtering For the LGCP

In order to filter for the LGCP, we must calculate the cumulative hazard between successive events. If we consider the first event to occur at time t, the cumulative hazard at that time is given by ![](http://mathurl.com/znd278s.png). To approximate this integral, we can simulate on a fine grid and use the [rectangle method](https://en.wikipedia.org/wiki/Rectangle_method). This is a crude approximation, and requires simulating the state at many more times than there are observations. 

As such we have defined a separate particle filtering function for the LGCP, called `pfLGCP`. To filter for the state space of the model we have just generated:

```scala

  val data = // Lgcp Data

  val params = LeafParameter(
    GaussianParameter(0.0, 1.0),
    None,
    BrownianParameter(0.0, 1.0))

  val mod = LogGaussianCox(stepBrownian)

  val filtered = pfLGCP(1000, data, mod, 2)(params)
```

The filtered state space, along with confidence intervals, note the state space is only computed at observation times

![Filtered LGCP](https://github.com/jonnylaw/ComposableStateSpaceModels/blob/master/Figures/LgcpFiltered.png)

## Recovering the Parameters of Simulated LGCP Data using PMMH

Now, we can give an example of the PMMH algorithm, using the simulated LGCP data.

```scala
  import scala.concurrent.ExecutionContext.Implicits.global
  implicit val system = ActorSystem("SimBernoulliParameters")
  implicit val materializer = ActorMaterializer()

  val data = scala.io.Source.fromFile("lgcpsims.csv").getLines.
    map(a => a.split(",")).
    map(rs => Data(rs.head.toDouble, rs(1).toDouble, None, None, None)).
    toVector

  val params = LeafParameter(
    GaussianParameter(0.0, 1.0),
    None,
    BrownianParameter(0.0, 1.0))

  val mod = LogGaussianCox(stepBrownian)

  val mll = pfLGCPmll(data.sortBy(_.t), mod, 2)(200)

  val iterations = 10000

    // the PMMH algorithm is defined as an Akka stream,
  // this means we can write the iterations to a file as they are generated
  // therefore we use constant time memory even for large MCMC runs
  val iters = ParticleMetropolis(mll, gaussianPerturb(0.1, 0.05)).iters(params)
```