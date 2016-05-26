Markov Chain Monte Carlo (MCMC) is a method used to sample from an intractable posterior probability distributions. In general it is used to approximate high-dimensional integrals that can't be calculated analytically.

In order to estimate the parameters of a Partially Observed Markov Process (POMP) model, we use Particle MCMC methods (see [Doucet et al 2010](http://www.stats.ox.ac.uk/~doucet/andrieu_doucet_holenstein_PMCMC.pdf)). This involves estimating the marginal likelihood of the process using a Particle Filter, then using the likelihood in a [Metropolis hastings](https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) algorithm. 

## PMMH as a Stream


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