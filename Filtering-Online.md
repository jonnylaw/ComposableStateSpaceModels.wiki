In order to filter information arriving in real-time, given we have access to the marginal posterior distribution of the parameters given the data so far, we simply apply the particle filter to each new observation arriving. However, the particle filter relies on the previous value of the particle cloud and the time difference between each observation since our models allow the possibility of irregularly observed data.

This means we need to store state in the stream, let's first consider how to construct a stream of simulated data. We can use `Source.unfold` from [Akka streaming](https://akka.io) which allows us to construct infinite streams, as long as the function returns a `Some`. The function starts with a zero value, then passes the first value of the tuple inside the `Some` back into the function. In this way we can easily construct Markov chains as streams.

```scala
val mod: Model = // a parameterised model
val dt = 0.1 // the time step for the simulation
val d0 = simStep(mod.x0.draw, 0.0, dt, mod)

val sims = Source.unfold(d0)(x => Some((simStep(x.sdeState, x.t + dt, dt, mod), x))) 
```

Now we can simulate values from any model as a stream. Now we must apply a particle filter to the stream, assuming we don't know the values of the latent variables, which of course we do because the data is simulated. In order to keep track of state, we can use a `fold`.

```scala
val n = 1000
val t0 = 0.0
val particleCloud = Vector.fill(n)(mod.x0.draw)
val initState = Vector(PfState(t0, None, particleCloud, State.zero, IndexedSeq[CredibleInterval]()))

observations.
  fold(initState)((d, y) => filterStep(y, d, mod, 200))
```