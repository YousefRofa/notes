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

## 2. The Extreme Value Theorem

**Extreme Value Theorem.** Let $f$ be continuous on a nonempty compact set $K$. Then $f$ attains a maximum and a minimum on $K$: there are $x_0, x_1 \in K$ with
$$f(x_0) \le f(x) \le f(x_1) \qquad \text{for all } x \in K.$$

_Proof._ By §1, $f(K)$ is compact, so it's closed and bounded ([Compact Sets §2](CompactSets.md)). It's nonempty and bounded above, so $s = \sup f(K)$ exists by the Axiom of Completeness. I claim $s \in f(K)$. For each $n$, $s - \frac1n$ is not an upper bound (Lemma 1.3.8, [The Real Numbers §2.1](TheRealNumbers.md)), so there's $y_n \in f(K)$ with $s - \frac1n < y_n \le s$. Then $|y_n - s| < \frac1n$, so $y_n \to s$, and since $f(K)$ is closed, $s \in f(K)$. So $s = f(x_1)$ for some $x_1 \in K$, which is the maximum. For the minimum, apply the same argument to $-f$. $\blacksquare$

The key step is that **the sup of a closed set is a limit of points of the set**, so the set can't leave it out. "Bounded" gives me a sup, "closed" makes sure it's actually a value.

**Example: $f(x) = x(1 - x)$ on $[0, 1]$.** Completing the square,
$$x(1 - x) = \frac14 - \left(x - \frac12\right)^2 \le \frac14,$$
with equality exactly at $x = \frac12$. So the maximum is $\frac14$. For the minimum, $x \ge 0$ and $1 - x \ge 0$ on $[0, 1]$, so $f(x) \ge 0$, with equality at both $x = 0$ and $x = 1$. (The theorem promises a minimum, not a unique place where it happens.)

Now chop off the endpoints and look at the same function on $(0, 1)$. The maximum $\frac14$ survives, but the minimum is gone: $f(x) > 0$ everywhere on $(0, 1)$, yet $f\left(\frac1n\right) = \frac1n\left(1 - \frac1n\right) \to 0$, so $\inf f((0, 1)) = 0$ and nothing attains it. Each hypothesis can fail like that:

| $f$                                      | Domain        | What goes wrong                       |
| ---------------------------------------- | ------------- | ------------------------------------- |
| $x(1 - x)$                               | $(0, 1)$      | $\inf = 0$ is never attained          |
| $x$                                      | $[0, \infty)$ | unbounded above, no maximum           |
| $\frac1x$                                | $(0, 1]$      | unbounded above, no maximum           |
| $x$ on $[0, 1)$, and $f(1) = 0$          | $[0, 1]$      | not continuous at $1$; $\sup = 1$ is never attained |

The first three have a non-compact domain; the last has a compact domain but jumps away from its sup at the last moment.

## Summary

- **Preservation:** if $f$ is continuous and $K$ is compact, then $f(K)$ is compact. Proof: pull a sequence back to $K$, take a convergent subsequence, push it forward.
- **Extreme Value Theorem:** a continuous function on a nonempty compact set attains a maximum and a minimum, because $f(K)$ is closed and bounded and so contains its sup and inf.
- Both compactness and continuity are needed: $x(1 - x)$ on $(0, 1)$ has no minimum, $\frac1x$ on $(0, 1]$ has no maximum.
