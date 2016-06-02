This is the wiki for composable state space models, continuous time partially observed markov process models with inference using Particle MCMC methods.

## Quickstart with SBT

Add the following to `build.sbt` file in the project root.

```scala
libraryDependencies += "com.github.jonnylaw" %% "composablestatespacemodels" % "1.0.0"
```

## Contents

* [[Simulating the state space|Simulating-State-Space]]
* [[Simulating from a model|Simulating-from-a-Model]]
  - Adding a custom Model
  - Plotting
* [[Simulating a model as a stream|]]
* [[Filtering Data in a Stream|The-Particle-Filter]]
  - [[Filtering for the Log-Gaussian Cox-Process|The-Log-Gaussian-Cox-Process]]
* [[Streaming MCMC|Streaming-MCMC]]