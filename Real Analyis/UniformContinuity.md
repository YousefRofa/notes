# Uniform Continuity

When I proved $x^2$ is continuous ([Topology and Continuity §5](TopologyAndContinuity.md)), my $\delta$ depended on the point $c$: steeper parts of the parabola needed smaller windows. Uniform continuity asks for something stronger, **one $\delta$ that works everywhere at once**. These notes follow section 4.4 of Abbott.

## 1. Definition

**Definition.** $f : A \to \mathbb{R}$ is **uniformly continuous** on $A$ if
$$\forall\, \varepsilon > 0,\ \exists\, \delta > 0 : \quad x, y \in A \text{ and } |x - y| < \delta \implies |f(x) - f(y)| < \varepsilon.$$

The only change from ordinary continuity is the order of the quantifiers. In plain continuity, the point $c$ is chosen **before** $\delta$, so $\delta$ may depend on it. Here $\delta$ is chosen first, and then it has to work for every pair of points. I picture a fixed-width window sliding along the whole graph: wherever I put it, the graph never rises or falls by more than $\varepsilon$ inside it.

For instance $f(x) = 3x + 1$ is uniformly continuous on $\mathbb{R}$: $|f(x) - f(y)| = 3|x - y|$, so $\delta = \frac\varepsilon3$ works no matter where $x$ and $y$ are.

To show a function is **not** uniformly continuous, I just need pairs of points that get closer and closer while their values don't.

**Lemma.** Suppose there's an $\varepsilon_0 > 0$ and sequences $(x_n), (y_n)$ in $A$ with $|x_n - y_n| \to 0$ but $|f(x_n) - f(y_n)| \ge \varepsilon_0$ for all $n$. Then $f$ is not uniformly continuous on $A$.

_Proof._ Let $\delta > 0$. Since $|x_n - y_n| \to 0$, some $n$ has $|x_n - y_n| < \delta$, yet $|f(x_n) - f(y_n)| \ge \varepsilon_0$. So no $\delta$ works for $\varepsilon = \varepsilon_0$. $\blacksquare$

**Example: $x^2$ is not uniformly continuous on $\mathbb{R}$.** Take $x_n = n + \frac1n$ and $y_n = n$. Then $|x_n - y_n| = \frac1n \to 0$, but
$$x_n^2 - y_n^2 = \left(n^2 + 2 + \tfrac{1}{n^2}\right) - n^2 = 2 + \tfrac{1}{n^2} \ge 2.$$
So the lemma applies with $\varepsilon_0 = 2$. $\blacksquare$

Out on the far right, the parabola is so steep that even a step of $\frac1n$ makes it climb by more than $2$:

| $n$                     | 1      | 2       | 10       | 100        |
| ----------------------- | ------ | ------- | -------- | ---------- |
| $x_n - y_n$             | $1$    | $0.5$   | $0.1$    | $0.01$     |
| $x_n^2 - y_n^2$         | $3$    | $2.25$  | $2.01$   | $2.0001$   |

So the problem with $x^2$ isn't any single point: it's continuous at each one. What breaks is that the steepness has no upper limit across the whole domain.
