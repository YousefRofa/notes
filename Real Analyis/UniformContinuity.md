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

## 2. Continuous on a compact set means uniformly continuous

The trouble with $x^2$ came from the domain running off to infinity. On a compact set ([Compact Sets](CompactSets.md)) that can't happen, and ordinary continuity is automatically upgraded.

**Theorem.** If $f$ is continuous on a compact set $K$, then $f$ is uniformly continuous on $K$.

_Proof._ Suppose not. Negating the definition, there's an $\varepsilon_0 > 0$ such that no $\delta$ works. In particular $\delta = \frac1n$ fails for each $n$, so there are $x_n, y_n \in K$ with
$$|x_n - y_n| < \tfrac1n \qquad \text{but} \qquad |f(x_n) - f(y_n)| \ge \varepsilon_0.$$
Since $K$ is compact, $(x_n)$ has a subsequence $x_{n_k} \to x$ with $x \in K$. The partners follow along: $|y_{n_k} - x| \le |y_{n_k} - x_{n_k}| + |x_{n_k} - x| < \frac{1}{n_k} + |x_{n_k} - x| \to 0$, so $y_{n_k} \to x$ too. Now $f$ is continuous at $x \in K$, so by the sequential criterion ([Topology and Continuity §5.2](TopologyAndContinuity.md)) both $f(x_{n_k}) \to f(x)$ and $f(y_{n_k}) \to f(x)$. By the ALT, $f(x_{n_k}) - f(y_{n_k}) \to 0$, which contradicts $|f(x_{n_k}) - f(y_{n_k})| \ge \varepsilon_0$ for every $k$. $\blacksquare$

The picture: the bad pairs have to pile up somewhere, compactness makes sure that somewhere is a point of $K$, and continuity at that one point means they can't stay $\varepsilon_0$ apart.

**Example: $\sqrt x$ on $[0, 1]$.** This one is a good test, because the graph becomes **vertical** at $0$ (the slope $\frac{1}{2\sqrt x}$ blows up), so "bounded steepness" can't be the reason it works. But $\sqrt x$ is continuous and $[0, 1]$ is compact, so the theorem says it's uniformly continuous anyway. I can even find the $\delta$. For $0 \le y \le x$, since $\sqrt x - \sqrt y \le \sqrt x + \sqrt y$,
$$(\sqrt x - \sqrt y)^2 \le (\sqrt x - \sqrt y)(\sqrt x + \sqrt y) = x - y,$$
so $|\sqrt x - \sqrt y| \le \sqrt{|x - y|}$. Given $\varepsilon > 0$, $\delta = \varepsilon^2$ works for every pair at once. $\blacksquare$

The vertical bit at $0$ just makes $\delta$ smaller ($\varepsilon^2$ instead of a multiple of $\varepsilon$), not zero. Compare $\frac1x$ on $(0, 1]$, which is continuous but has the hole at $0$: the pairs $x_n = \frac1n$, $y_n = \frac{1}{n+1}$ get closer while $\frac{1}{y_n} - \frac{1}{x_n} = 1$, so by the lemma in §1 it is **not** uniformly continuous. The missing endpoint is exactly where the bad pairs pile up.

### 2.1 The converse is false

The theorem says compact domain $\Rightarrow$ uniformly continuous. It's tempting to also read it the other way, "uniform continuity only happens on compact sets", but $3x + 1$ on $\mathbb{R}$ (§1) already breaks that. A more interesting example is $\sqrt x$ again, now on the whole half-line.

**Claim.** $\sqrt x$ is uniformly continuous on $[0, \infty)$, which is not compact (it isn't bounded).

_Proof._ Look back at the inequality $|\sqrt x - \sqrt y| \le \sqrt{|x - y|}$ from §2. Its proof only used $0 \le y \le x$, never $x \le 1$, so it holds for **all** $x, y \ge 0$. Hence $\delta = \varepsilon^2$ works on all of $[0, \infty)$: if $|x - y| < \varepsilon^2$, then $|\sqrt x - \sqrt y| \le \sqrt{|x - y|} < \varepsilon$. $\blacksquare$

Compare with $x^2$, which fails on the same domain: the pairs $n + \frac1n$ and $n$ from §1 all live in $[0, \infty)$. The difference is which way the steepness goes. The slope of $\sqrt x$ is $\frac{1}{2\sqrt x}$, which **shrinks** as $x \to \infty$, so far out the graph is flatter and any $\delta$ that works near $0$ works there too. The slope of $x^2$ grows without bound.

| Function     | Domain          | Compact? | Uniformly continuous?  |
| ------------ | --------------- | -------- | ---------------------- |
| $\sqrt x$    | $[0, 1]$        | yes      | yes (by §2)            |
| $\sqrt x$    | $[0, \infty)$   | no       | yes, $\delta = \varepsilon^2$ |
| $3x + 1$     | $\mathbb{R}$    | no       | yes, $\delta = \frac\varepsilon3$ |
| $x^2$        | $[0, \infty)$   | no       | no                     |
| $\frac1x$    | $(0, 1]$        | no       | no                     |

So compactness is a **sufficient** condition, not a necessary one. When it's missing, I have to look at the function itself.

## Summary

- **Uniformly continuous:** one $\delta$ for each $\varepsilon$ that works at every point. Same ingredients as continuity, but $\delta$ is chosen before the point.
- To disprove it, find $|x_n - y_n| \to 0$ with $|f(x_n) - f(y_n)| \ge \varepsilon_0$: e.g. $x^2$ on $\mathbb{R}$, $\frac1x$ on $(0, 1]$.
- Continuous on a compact set $\Rightarrow$ uniformly continuous, e.g. $\sqrt x$ on $[0, 1]$ with $\delta = \varepsilon^2$.
- Not conversely: $\sqrt x$ is uniformly continuous on the non-compact $[0, \infty)$.
