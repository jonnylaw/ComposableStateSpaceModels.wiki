
In order to model more complex phenomena, such as the traffic example presented in section~\ref{sec:example} then simple models must be combined to produce a suitable model for the process. If the traffic is considered as count data, the observation distribution should be Poisson. Since the traffic data also displays daily and weekly seasonal cycles, then the instantaneous hazard, $\lambda(t)$ must vary periodically with time. In order to account for the two periods of seasonality with a Poisson observation model, the Poisson model can be composed with two seasonal models corresponding to a weekly period a daily period. 

Consider an arbitrary model, with its associated functions, and state space indexed by $j$.

\begin{align*}
	Y(t) &\sim \pi_j(y(t) | \eta^{(j)}(t)) \\
	\eta^{(j)}(t) &= g_j( f_{j}(t, x^{(j)}(t))) \\
	X^{(j)}(t) &\sim p_j(x^{(j)}(t), \theta). \numberthis \label{eqn:generalmodel}
\end{align*}

Note, the Markov transition kernel is written without the dependence on the previous state, this is for brevity when presenting the composed model in Figure~\ref{fig:pompComposed}. Now define the composition of model $\mathcal{M}_1$ and $\mathcal{M}_2$ as $\mathcal{M}_3 = \mathcal{M}_1 \star \mathcal{M}_2$. The observation model will be that of the left-hand model in the composition, $\pi_1(y(t) | \eta(t))$. As such, the non-linear link-function will be that of the left-hand model, $g_1: \mathbb{R} \rightarrow \mathbb{R}$. In order to compose the linear deterministic transformations, $f_j(t)$, $j = \{1,2\}$, add the results of the function application to each model's state space: $f_{3}(t, x(t)) = f_1(t, x^{(1)}(t)) + f_2(t, x^{(2)}(t))$. To compose the state space;

\begin{equation*}
p_3(x(t),\theta) = \begin{pmatrix}
p_1(x^{(1)}(t), \theta) \\
    p_2(x^{(2)}(t), \theta)
\end{pmatrix}.
\end{equation*}

The full composed model, $\mathcal{M}_3$ can then be expressed as follows:

\begin{align*}
	Y(t) &\sim \pi_1(y(t) | \eta(t)), \\
	\eta(t) &= g_1(f_1(t, x^{(1)}(t)) + f_2(t, x^{(2)}(t))),  \\
	X(t)&\sim \begin{pmatrix}
	p_1(x^{(1)}(t), \theta) \\
    p_2(x^{(2)}(t), \theta)
\end{pmatrix}.
\end{align*}

It is also represented in the DAG in Figure~\ref{fig:pompComposed}.

\begin{figure}
\tikzstyle{line} = [draw, -latex']
\tikzstyle{state} = [draw, circle, text width=1.3cm, align=center]

\begin{center} 
\begin{tikzpicture}[node distance = 2cm, auto]
    % Place nodes
    \node (1) {};
    \node [state, right of=1] (2) {$x^{(2)}(t_{i-1})$};
    \node [state, right of=2, node distance=3cm] (3) {$x^{(2)}(t_i)$};
    \node [state, right of=3, node distance=3cm] (4) {$x^{(2)}(t_{i+1})$};
    \node [right of=4, align=center, node distance=3cm] (5) {};
    \node [state, below of=2,node distance=3cm] (6) {$\eta(t_{i-1})$};
    \node [state, below of=3,node distance=3cm] (7) {$\eta(t_i)$};
    \node [state, below of=4, node distance=3cm] (8) {$\eta(t_{i+1})$};
    \node [state, below of=6, node distance=3cm] (9) {$y(t_{i-1})$};
    \node [state, below of=7, node distance=3cm] (10) {$y(t_i)$};
    \node [state, below of=8, node distance=3cm] (11) {$y(t_{i+1})$};
    \node [state, above of=2] (12) {$x^{(1)}(t_{i-1})$};
    \node [state, right of=12, node distance=3cm] (13) {$x^{(1)}(t_i)$};
    \node [state, right of=13, node distance=3cm] (14) {$x^{(1)}(t_{i+1})$};
    \node [right of=14, node distance=3cm] (15) {};
    \node [left of=12, node distance=3cm] (16) {};
    
    % Draw edges 
    \draw [->] (12) to[out=225, in=135] (6);
    \draw [->] (13) to[out=225, in=135] (7);
    \draw [->] (14) to[out=225, in=135] (8);
    \path [line] (2) -- (3);
    \path [line] (3) -- (4);
    \path [line] (1) -- (2);
    \path [line] (4) -- (5);
    \path [line] (2) -- (6);
    \path [line] (3) -- (7);
    \path [line] (4) -- (8);
    \path [line] (6) -- (9);
    \path [line] (7) -- (10);
    \path [line] (8) -- (11);
    \path [line] (12) -- (13);
    \path [line] (13) -- (14);
    \path [line] (14) -- (15);
    \path [line] (16) -- (12);
    
    % label arrows
    \node [above right=0.1cm and -0.1cm of 2, node distance=1.5cm, fill=white] {$p_2(x^{(2)}(t), \theta)$};
    \node [above right=0.1cm and -0.1cm of 3, node distance=1.5cm, fill=white] {$p_2(x^{(2)}(t), \theta)$};
    \node [above right=0.1cm and -0.1cm of 12, node distance=1.5cm, fill=white] {$p_1(x^{(1)}(t), \theta)$};
    \node [above right=0.1cm and -0.1cm of 13, node distance=1.5cm, fill=white] {$p_1(x^{(1)}(t), \theta)$};
    \node [rectangle, below left=0.75cm and -1cm of 2, fill=white] {$g_1(f_1(t_{i-1}, x^{(1)}(t_{i-1})) + f_2(t_{i-1}, x_2(t_{i-1}))$};
    \node [rectangle, below=0.75cm of 3, fill=white] {$g_1(f_1(t_{i}, x^{(1)}(t_{i})) + f_2(t_{i}, x_2(t_{i}))$};
    \node [rectangle, below right=0.75cm and -1cm of 4, fill=white] {$g_1(f_1(t_{i+1}, x^{(1)}(t_{i+1})) + f_2(t_{i+1}, x_2(t_{i+1}))$};
    \node [rectangle, below of=6, node distance=1.5cm, fill=white] {$\pi_1(y_{t-1}|\eta_{t-1})$};
    \node [rectangle, below of=7, node distance=1.5cm, fill=white] {$\pi_1(y_{t}|\eta_{t})$};
    \node [rectangle, below of=8, node distance=1.5cm, fill=white] {$\pi_1(y_{t+1}|\eta_{t+1})$};
    
    
\end{tikzpicture}
\end{center}
\caption{A directed acyclical graph representing a composition of two models, we represent the state space as advancing according to each models transition kernel $p_i$, $i = 1, 2$ \label{fig:pompComposed}}
\end{figure}

\subsection{Computing With Composed Models}

The models are programmed using Scala, a language which runs on the JVM (Java Virtual Machine) and has good support for functional  and concurrent programming, see~\cite{chiusano2014functional}. A single model, $\mathcal{M}_i$, is given in equation~\ref{eqn:generalmodel}. First, consider a fully specified model. There are five main functions which all models share in common and can be used to represent a single model in the Scala language:

\begin{enumerate}
\item A stochastic observation function: \\ \lstinline[language=scala]{val observation: Eta => Rand[Observation]}
\item A deterministic, non-linear linking function: \\ \lstinline[language=scala]{val link: Gamma => Eta}
\item A deterministic linear transformation function: \\ \lstinline[language=scala]{val f: (State, Time) => Gamma}
\item A stochastic function to advance the state: \\ \lstinline[language=scala]{val stepFun: (State, TimeIncrement) => Rand[State]}
\item A definition of the distribution of the initial state: \\ \lstinline[language=scala]{val x0: Rand[State]}
\item A likelihood function: \\ \lstinline[language=scala]{val dataLikelihood: (Time, State, Observation) => LogLikelihood}
\end{enumerate}

The observation function is a random draw from an observation distribution, represented by a function from \lstinline[language=scala]{Eta} to a \lstinline[language=scala]{Rand} monad. This ensures the observation is a pure function. The \lstinline[language=scala]{Rand} monad has an associated \lstinline[language=scala]{draw} method which produces pseudo-random numbers. The \lstinline[language=scala]{Rand} method, along with many common discrete and continuous distributions are implemented in Scala Breeze\footnote{https://github.com/scalanlp/breeze}. Probabilistic programming with monads is an active area of research, \cite{Pfeffer2015} have developed an approach to Bayesian Inference using monads in Haskell (a popular general purpose functional programming language). They develop a representation of a probability distribution as a Generalised Algebraic Data Type (GADT), then implement the particle MCMC algorithm Particle Independent Metropolis Hastings.

The linking function ensures the value of $\eta(t)$ is appropriate for the observation distribution. The Step Function (\lstinline{stepFun}) is a function from \lstinline[language=scala]{State} and \lstinline[language=scala]{TimeIncrement} to the next \lstinline[language=scala]{Rand[State]}, this is a random draw from the transition kernel of the Markov Process governing the state evolution. \lstinline[language=scala]{x0} returns a \lstinline[language=scala]{Rand} monad, with a \lstinline[language=scala]{draw} method, representing a random draw from the distribution of the initial state of the system. The likelihood function is used for the bootstrap particle filter and the Particle Marginal Metropolis Hastings algorithm (PMMH, see Section~\ref{sec:pmmh}), and returns the log-likelihood of an observation given a value of the state.

In order to compose models, define an associative binary operation called \lstinline[language=scala]{op} which combines two models at a time. \lstinline[language=scala]{op} accepts two unparameterised models (parameterisation is described in Section~\ref{sec:params}, \lstinline[language=scala]{mod1} and \lstinline[language=scala]{mod2} and returns a third model representing the sum of the two models. The function \lstinline[language=scala]{op} has the following method signature \lstinline[language=scala]{def op(mod1: Parameters => Model, mod2: Parameters => Model): Parameters => Model}. Each model is function from \lstinline{Parameters => Model}, representing an unparameterised model.

Firstly, consider combining the state space of two models: A binary tree is used in order to represent the state space of a model, this is depicted in figure~\ref{fig:binTree}. For a single model, the state space is called a \lstinline[language=scala]{LeafState}. In order to represent the state of two models, the state of each model is combined into a \lstinline{BranchState} with the left and right branch corresponding to the \lstinline{LeafState} of each model. The binary tree is defined in Scala as:

\begin{lstlisting}
sealed trait State
case class LeafState(x: Vector[Double]) extends State
case class BranchState(left: State, right: State) extends State
\end{lstlisting}

Since the \lstinline{LeafState} and \lstinline{BranchState} both extend the \lstinline{State}, when a function accepts a parameter of type \lstinline{State} it can be either a \lstinline{LeafState} or a \lstinline{BranchState}. Pattern matching is used in order to decompose the state trees and perform functions on the correct values contained in the leaf nodes.

\begin{figure}
\centering
\includegraphics[width=0.5\textwidth]{Figures/StateBinaryTree}
\caption{State Space as a Binary Tree, this model is composed from three models\label{fig:binTree}}
\end{figure}

Now, consider advancing the state space of a combined model, by drawing from the transition kernel using \lstinline[language=scala]{stepFun}. Each model in the combined model has a corresponding \lstinline{LeafState} and step function, each step function must act on the corresponding state. To advance the state of a composed model of two, we use the left-hand (right-hand) model's state space along with the left-hand (right-hand) models step function to advance the left-hand (right-hand) state.

\begin{lstlisting}
val stepFunction = (s: State, dt: TimeIncrement) => s match {
      case BranchState(leftState, rightState) =>
        BranchState(mod1.stepFunction(leftState, dt), mod2.stepFunction(rightState, dt))
    }
\end{lstlisting}

The method signature for the linear deterministic function, $f(t, x): \mathbb{R}^n \rightarrow \mathbb{R}$ is, \lstinline[language=scala]{def f: (State, Time) => Observation}. For two models, this function expects a \lstinline{BranchState}, which can be decomposed using pattern matching:

\begin{lstlisting}
val f = (s: State, t: Time) => s match {
      case BranchState(leftState, rightState) =>
        mod1.f(leftState, t) + mod2.f(rightState, t)
    }
\end{lstlisting}

The observation function is taken to be that of the left-hand model, \lstinline[language=scala]{def observation = eta => mod1.observation(eta)}. Which means the linking function must also be that of the left-hand model \lstinline[language=scala]{def link = x => mod1.link(x)}.

In order to simulate a model or initialise a particle filter, there must be an initial distribution for the state, this is given by the \lstinline{x0} function. Adding two models will result in a \lstinline{BranchState} for the initial state:

\begin{lstlisting}
val x0 = BranchState(mod1.x0, mod2.x0)
\end{lstlisting}

Finally, the data likelihood is that of the left-hand model in a combined model: 

\begin{lstlisting}
val dataLikelihood = (t: Time, s: State, y: Observation) => 
	mod1.dataLikelihood(t, s, y)
\end{lstlisting}

\subsection{Parameterising the Model}
\label{sec:params}

The parameters of a model given in Equation~\ref{eqn:genpomp}, are that of the Markov transition for the state space, $\theta$ in $p_\theta(x(t_i)|x(t_{i-1}))$, the parameters of the initial system state $x(0)$ and any additional parameters for the observation and likelihood function. An unparameterised model is defined as a function from \lstinline{Parameters => Model}, which can then be supplied with appropriate parameters to form a Model.

When composing two models, a set of parameters for each model must be combined into a new set of parameters for the new model. It is natural to model the parameters as a a binary tree, with the parameters of a single model occupying a leaf of the tree. A single model is parameterised by a \lstinline[language=scala]{LeafParameter}. When composing two models, leaf parameters will be combined into a branch, termed \lstinline[language=scala]{BranchParameter}. Branch parameters have a left and a right branch, in the case of a composition of two models, each branch corresponds to a single \lstinline[language=scala]{LeafParameter} object. Parameters must be combined in the same order as models are combined, ie. combining parameters is not commutative. There is an associative infix operator, \lstinline[language=scala]{|+|}, for creating \lstinline[language=scala]{BranchParameter} objects:

\begin{lstlisting}
val (p, p1, p2) = (LeafParameter(.), LeafParameter(.), LeafParameter(.))
val combParams = p |+| p1 |+| p2
\end{lstlisting}

This is equivalent to constructing the parameters as nested branch parameters:

\begin{lstlisting}
val combParams = BranchParameter(BranchParameter(p, p1), p2)
\end{lstlisting}

Consider a composed model consisting of two single models, this means the state will be a \lstinline{BranchState} containing two \lstinline{LeafState}s. The Parameters of the model will be a \lstinline{BranchParameter} containing two \lstinline{LeafParameter}s. In order to advance the state pattern matching is used to decompose the both the parameters and the state simultaneously:

\begin{lstlisting}
def stepFunction = (s: State, dt: TimeIncrement) => (s: State, p: Parameters) match {
	case (BranchState(leftState, rightState), BranchParameter(leftParameter, rightParameter)) =>
		BranchState(mod1(leftParameter).stepFunction(leftState, dt), mod2(rightParameter).stepFunction(rightState, dt))
\end{lstlisting}

\subsection{Example: A Seasonal Poisson Model}

To illustrate model composition, consider a Poisson Process with an inhomogeneous rate parameter $\lambda(t)$ which varies seasonally. This model is the composition of two models, a single Poisson model, $\mathcal{M}_1$, and a single seasonal model, $\mathcal{M}_2$, to make $\mathcal{M}_3 = \mathcal{M}_1 \star \mathcal{M}_2$. This model could represent the flow of traffic through a city, as in Example~\ref{sec:example}. The composed model is:

\begin{align*}
N(t) &\sim \pi(Y(t)|\lambda_t) \\
\lambda(t) &= \exp(f(t, x(t)))  \\
X(t) &\sim p(x(t), \delta t, \theta)
\end{align*}

Where $f(t, x(t)): \mathbb{R}^n \rightarrow \mathbb{R}$ is a time-dependent seasonal function:

\begin{equation}
\label{eqn:ft}
f(t, x(t)) = \begin{pmatrix}
\cos \omega t \\
\sin \omega t \\
\vdots \\
\cos h\omega t \\
\sin h\omega t \\
\end{pmatrix} \cdot x(t)
\end{equation}

where $h \in \mathbb{N}$ represents the harmonic, and $\omega = 2\pi/T$ is the frequency and $T$ is the period of the seasonality. The Poisson model and parameters can be created in Scala as follows:

\begin{lstlisting}
val poissonMod = PoissonModel(stepFunction)
val poissonParam = LeafParameter(InitialStateParameters, None, MarkovParameters)
\end{lstlisting}

Where the \lstinline{stepFunction} can be any Markov Process transition kernel, the \lstinline{LeafParameter} contains the parameters for the initial state and Markov transition kernel, the None in the middle corresponds to additional parameters required by the observation model and likelihood (not required for the Poisson model). Now define a single seasonal model:

\begin{lstlisting}
val seasonalMod = SeasonalModel(period = 24, harmonics = 3, stepFunction)
val seasonalParam = LeafParameter(InitialStateParameters, None, MarkovParameters)
\end{lstlisting}

The seasonal model has a Gaussian observation model, in order to use the seasonal model by itself the measurement noise for the Gaussian observation model must be specified in the additional parameters (currently set as None). Now, composing the parameters and model:

\begin{lstlisting}
val combinedParams: Parameters = poissonParam |+| seasonalParam
val combinedModel: Parameters => Model = op(poissonMod, seasonalMod)
val parameterisedModel: Model = combinedModel(combinedParams)
\end{lstlisting}

Now, consider how the \lstinline{op} composes these two models, starting with the state space. When composing two models, the parameters supplied should be a \lstinline{BranchParameter}. Decompose the parameters supplied to the model using pattern matching and define the initial state as a \lstinline{BranchState} with the Poisson model state on the left and the seasonal model state on the right:

\begin{lstlisting}
val x0 = p match {
	case BranchParameter(leftParam, rightParam) => BranchState(mod1(leftParam).x0, mod2(rightParam).x0)
\end{lstlisting}

In order to advance the state, the \lstinline{stepFunction} must act on the each \lstinline{LeafState} with the corresponding \lstinline{LeafParameter}. Pattern matching is used to ensure the correct \lstinline{LeafParameter}s act on the corresponding \lstinline{LeafState} using the correct \lstinline{stepFunction}:

\begin{lstlisting}
val stepFunction = (s: State, dt: TimeIncrement) => (s, p) match {
      case (BranchState(leftState, rightState), BranchParameter(leftParam, rightParam) =>
        BranchState(mod1(leftParam).stepFunction(leftState, dt), mod2(rightParam).stepFunction(rightState, dt))
    }
\end{lstlisting}

Next, each state is transformed by the linear function, $f(t, x(t)): \mathbb{R}^n \rightarrow \mathbb{R}$, taken from each individual model and added together. The function $f_1$ corresponding to the poisson model is the identity function, $f_2(t, x(t))$ is the dot product between the fourier components and the state at time $t$ as in equation~\ref{eqn:ft}. 

\begin{lstlisting}
val f: (State, Time) => Gamma = (s: State, t: Time) => s match {
      case BranchState(leftState, rightState) =>
        mod1(p).f(leftState, t) + mod2(p).f(rightState, t)
    }
\end{lstlisting}

Note that both models need to be parameterised (\lstinline{mod1(p)}), since a model is defined unparameterised as a function from \lstinline{Parameters => Model}. The link function is taken from the left hand model, $\mathcal{M}_1$, the Poisson model. This is the exponential function:

\begin{lstlisting}
def link: Gamma => Eta = x => mod1(p).link(x)
\end{lstlisting}

After the link function has been applied, the observation or likelihood function from the left-hand model, $\mathcal{M}_1$, can be applied. The observation function requires the left-hand parameters, since the observation function can often have additional parameters supplied to the left-hand \lstinline{LeafParameter}. The observation function is given as:

\begin{lstlisting}
def observation = x => p match {
	case BranchParameter(leftParam, _) => mod1(leftParam).observation(x)
\end{lstlisting}

Figure~\ref{fig:seaspois} shows a simulation from this composed model.

\begin{figure}
\centering
\includegraphics[width=0.75\textwidth]{Figures/seasonalPoisson}
\caption{Simulation from a seasonal-Poisson model with discrete observations (plotted on a log-scale) every other integer time \label{fig:seaspois}}
\end{figure}