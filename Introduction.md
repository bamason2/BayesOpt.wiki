Formally, BO is a class of machine learning techniques designed to solve the problem:

$$ (\underset{x \in A}{max})  f(x) $$

With $\mathcal A \in \mathbb R^d$, the so-called search space, $f(x)$ is a black-box, expensive and multi-extremal function. Maximisation is considered without loss of generality since the solution to  $max{f(x)}$ is the same as the solution to $min\{-f(x)\} [vi]$. BO is relevant in scenarios where a data budget or maximum number of function evaluations is applicable. In practice, $f(x)$ may be unknown and all we may have available is some points, $x\in\mathcal{T}\subset\mathcal{A}$, at which $f(x)$ has been queried. Hence, $\mathcal{T}$ denotes the set of training data at the current iteration.  As $f(x)$ is costly to evaluate and we have a fixed data budget, we require an intelligent strategy to determine the next point at which to query $f(x)$. BO is one such strategy.
