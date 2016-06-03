A typical analysis pipeline involves data arriving as a stream, [[filtering online|The-Particle-Filter]] to determine the state space using parameters determined in a batch computation using the pseudo-marginal MCMC scheme [[Particle Marginal Metropolis Hastings|Streaming-MCMC]]. 

One way of performing inference is to refresh the parameters once enough new observations have arrived:


```scala
val data = Source() // An Akka stream of incoming data
val mod = // An unparameterised POMP Model
val params = // previously determined parameters

data.
  grouped(1000).
  map(d => {
         val mll = pfMll(d, mod)
         ParticleMetropolis(mll, params, Parameter.perturb(0.1)).iters

         iters.
            map(a => ByteString(s"$a\n")).
            runWith(FileIO.toFile(new File("iters.csv")))
         })
```

This will write to the file `iters.csv` every 1,000 observations of the data source. We can the read and parse the parameters from the `iters.csv` to use in the particle filter, to incorporate uncertainty in the parameter estimates we can run several particle filters at different values of the parameter posterior, not just the mean.