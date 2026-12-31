# Continuous Functions on Compact Sets and the Extreme Value Theorem

Compact sets trap sequences ([Compact Sets](CompactSets.md)), and continuous functions turn convergent sequences into convergent sequences ([Topology and Continuity §5.2](TopologyAndContinuity.md)). Put those together and continuous functions carry compact sets to compact sets, which is what makes "a continuous function on $[a, b]$ has a maximum" true. These notes follow section 4.4 of Abbott; the other half of that section, uniform continuity, has its own note ([Uniform Continuity §2](UniformContinuity.md)).

## 1. Continuous images of compact sets are compact

**Theorem (Preservation of compact sets).** Let $f : A \to \mathbb{R}$ be continuous on $A$, and let $K \subseteq A$ be compact. Then
$$f(K) = \{\, f(x) : x \in K \,\}$$
is compact.

_Proof._ Let $(y_n)$ be any sequence in $f(K)$. Each $y_n$ is a value of $f$, so I can pick $x_n \in K$ with $f(x_n) = y_n$. Since $K$ is compact, $(x_n)$ has a subsequence $x_{n_k} \to x$ with $x \in K$. Now $f$ is continuous at $x$, so by the sequential criterion $f(x_{n_k}) \to f(x)$, i.e.
$$y_{n_k} \to f(x) \in f(K).$$
So every sequence in $f(K)$ has a subsequence converging to a point of $f(K)$. $\blacksquare$

The picture: pull the sequence back into $K$, let compactness trap it at a point, then push that point forward with $f$. Continuity makes sure the trapped point upstairs is where the image sequence ends up downstairs.

**Example: $x^2$ on $[-1, 2]$.** For $x \in [-1, 2]$ I have $|x| \le 2$, so $0 \le x^2 \le 4$. And every $y \in [0, 4]$ is hit, by $x = \sqrt y \in [0, 2]$. So
$$f([-1, 2]) = [0, 4],$$
which is compact, as promised. Notice it is **not** $[f(-1), f(2)] = [1, 4]$: the smallest value $0$ comes from the inside point $x = 0$, where the parabola turns around. Images don't just go "endpoints to endpoints".

The theorem only goes one way, and compactness of the starting set is the part that matters:

| $f$         | Set            | Image           | Image compact? |
| ----------- | -------------- | --------------- | -------------- |
| $x^2$       | $[-1, 2]$      | $[0, 4]$        | yes            |
| $\frac1x$   | $(0, 1]$       | $[1, \infty)$   | no             |
| $x^2$       | $(-1, 1)$      | $[0, 1)$        | no             |
| $\sin x$    | $\mathbb{R}$   | $[-1, 1]$       | yes            |

The last row shows a non-compact set can still have a compact image. So knowing $f(K)$ is compact tells me nothing about $K$.
