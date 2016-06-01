Markov Chain Monte Carlo (MCMC) is a method used to sample from an intractable posterior probability distributions. In general it is used to approximate high-dimensional integrals that can't be calculated analytically.

In order to estimate the parameters of a Partially Observed Markov Process (POMP) model, we use Particle MCMC methods (see [Doucet et al 2010](http://www.stats.ox.ac.uk/~doucet/andrieu_doucet_holenstein_PMCMC.pdf)). This involves estimating the marginal likelihood of the process using a Particle Filter, then using the likelihood in a [Metropolis hastings](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) algorithm. 

## A Metropolis Hastings Algorithm

MCMC iterations are generated sequentially, and depend on the previous iteration. Assume the observation distribution is Gaussian, and the measurement noise and mean of the observation distribution is unknown. A general [Metropolis-Hastings](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) algorithm to recover the parameter posterior is presented in illustrative purposes:

* Represent the parameters as a case class:

```scala
case class Parameter(mu: Double, sigma: Double)
```

* Propose a new set of parameters from a proposal distribution `propParams = propose(params)`, a simple proposal is a random walk around the parameter space:

```scala
import breeze.stats.distributions.Gaussian

def propose(p: Parameter): Parameter = {
    Parameter(Gaussian(p.mu, 0.1).draw, p.sigma * math.exp(Gaussian(0, 0.1).draw))
  }
```

This will propose a new parameter in a location around the previous parameter. Not the sigma parameter is proposed as a symmetric perturbation around the current parameter value and as such will always be positive.

* Determine the probability of moving to and from proposed parameters

```scala
def logTransition(from: Parameter, to: Parameter): Parameter = {
  Gaussian(from, 0.1).logPdf(to)
}
```

* The new parameters are used to calculate the marginal-likelihood of an observation:

```scala
def likelihood(y: Double): Parameter => Double = p => {
    Gaussian(p.mu, p.sigma).logPdf(y)
  }

// calculate the likelihood of a list of points
def allLikelihood(data: List[Double]): Parameter => Double = p => {
  data.foldLeft(0.0)((l, y) => l + likelihood(y)(p))
}
```

* The new parameters are rejected or accepted with probability `a` as in the following expression:

```scala
import breeze.stats.distributions.Uniform
import Stream._

  def mh(likelihood: Parameter => Double, initParam: Parameter): Stream[Parameter] = {

    Stream.iterate(initParam)(p => {
      val propParam = propose(p)
      val a = likelihood(propParam) - likelihood(p) + logTransition(propParams, p) - logTransition(p, propParams)
      val logu = math.log(Uniform(0, 1).draw
        
      if (logu < a) { propParam } else { s }
    })
  }
```

`a` represents the Metropolis-Hastings acceptance ratio, note that the acceptance ratio can been simplified by removing the `logTransition` terms, since the proposal distribution is symmetric. If we now simulate data from a Gaussian distribution with fixed mean and variance, we can recover the mean and variance using this Metropolis-Hastings algorithm:

```scala
def sims(n: Int, params: Parameter): List[Double] = {
  List.fill(n)(Gaussian(params.mu, params.sigma).draw)
}

val p = Parameter(0.0, 1.0)
val data = sims(100, p)

val iters = mh(allLikelihood(data), p, 0.1).take(10000)
```

In order to ensure convergence to the correct posterior distribution, the acceptance ratio can be monitored, as a rule of thumb and acceptance ratio of 0.3 is acceptable. In order to control the acceptance ratio, the variance of the proposal distribution can be modified. The full code, with acceptance recording and an adaptive variance for the proposal distribution is in a [gist](https://gist.github.com/jonnylaw/0d01e2b67a5d4499ecd3674f97092aba#file-metropolishastings-scala) and requires [Breeze](https://github.com/scalanlp/breeze) as a dependency in order to simulate from the Gaussian and Uniform distributions.

Common diagnostics are plotted below, including trace-plots, empirical distributions, auto-correlation function and running means. Here we can see the chain mixing well, with low auto-correlation. The distributions are tightly packed around 0.0 and 1.0 as expected.

![MCMC Diagnostics](https://raw.githubusercontent.com/jonnylaw/ComposableStateSpaceModels/master/Figures/MetropolisHastingsOutput.png)

## The PMMH Algorithm

In order to calculate the full-posterior of a latent variable model, we must approximate the marginal-likelihood with an unbiased estimate. It turns out an unbiased estimate of the marginal-likelihood can be obtained from the [[bootstrap particle filter|Filtering-Online]].

## The PMMH Algorithm as a Stream

## PMMH Diagnostics

In practice it is desirable to run multiple chains from different starting values (with different prior distributions), with different proposal distributions or with different number of particles in order to establish whether the chain will converge on the correct posterior distribution (see [Darren's Blog Post](https://darrenjw.wordpress.com/2014/06/08/tuning-particle-mcmc-algorithms/)). Since individual chains are independent, we can run them in parallel, which is easy using [Akka Streams](https://akka.io).

```scala
val particles = Vector(100, 200, 500, 1000)
val params = Vector(p1, p2) // a vector of two sets of parameters

val input = for {
 n <- particles
 p <- params
} yield (n, p) // cross product, (100, p1), (200, p1), ...

val iterations = 10000

Source(input).
  mapAsync(parallism = 4).
  map { case (particles, params) => 

    ParticleMetropolis(mll(particles), gaussianPerturb(0.1, 0.1)).iters(params).
      zip(Source(Stream.from(1))).
      map{ case (x, i) => (i, x.params) }.
      take(iterations).
      map{ case (i, p) => ByteString(s"$i, $p\n") }.
      runWith(FileIO.toFile(new File(s"$fileOut-$iterations-$particles-$chain.csv")))
  }.
  runWith(Sink.onComplete { _ =>
    system.shutdown()
  })
```