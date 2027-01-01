# Derivatives

Continuity says the graph has no jumps ([Topology and Continuity §5](TopologyAndContinuity.md)). Differentiability asks for more: zoom in on the graph at a point and it should look like a straight line, whose slope is the derivative. These notes follow sections 5.2 and 5.3 of Abbott.

## 1. The derivative

**Definition.** Let $g : A \to \mathbb{R}$, where $A$ is an interval, and let $c \in A$. The **derivative** of $g$ at $c$ is
$$g'(c) = \lim_{x \to c} \frac{g(x) - g(c)}{x - c},$$
provided this limit exists. In that case $g$ is **differentiable at $c$**.

This is a functional limit ([Topology and Continuity §4](TopologyAndContinuity.md)): the difference quotient is undefined at $x = c$ (it's $\frac00$), but every point of an interval is a limit point, so the limit makes sense. In fact I've already computed one! The example $\lim_{x \to 2} \frac{x^2 - 4}{x - 2} = 4$ is exactly the derivative of $x^2$ at $2$. In general $\frac{x^2 - c^2}{x - c} = x + c \to 2c$, so $(x^2)' = 2x$, as expected.

**Theorem.** If $g$ is differentiable at $c$, then $g$ is continuous at $c$.

_Proof._ For $x \in A$ with $x \neq c$,
$$g(x) - g(c) = \frac{g(x) - g(c)}{x - c} \cdot (x - c).$$
As $x \to c$ the first factor tends to $g'(c)$ and the second to $0$, so by the Algebraic Limit Theorem for functional limits, $g(x) - g(c) \to g'(c) \cdot 0 = 0$. So $\lim_{x \to c} g(x) = g(c)$, which is continuity at $c$ ([Topology and Continuity §5.1](TopologyAndContinuity.md)). $\blacksquare$

The converse is false, and the classic culprit is a corner.

**Example: $|x|$ is continuous at $0$ but not differentiable there.** Continuity is easy: $\big||x| - 0\big| = |x|$, so $\delta = \varepsilon$ works. But the difference quotient at $0$ is
$$\frac{|x| - 0}{x - 0} = \frac{|x|}{x} = \begin{cases} 1 & x > 0, \\ -1 & x < 0. \end{cases}$$

_Proof that there's no limit._ Suppose $\frac{|x|}{x} \to L$. With $\varepsilon = 1$ there's a $\delta > 0$ that works, and plugging in $x = \frac\delta2$ and $x = -\frac\delta2$ gives $|1 - L| < 1$ and $|-1 - L| < 1$. Then
$$2 = |1 - (-1)| \le |1 - L| + |L - (-1)| < 1 + 1 = 2,$$
a contradiction. $\blacksquare$

| $x$                              | $-0.1$ | $-0.01$ | $0.01$ | $0.1$ |
| -------------------------------- | ------ | ------- | ------ | ----- |
| $\frac{\lvert x \rvert}{x}$      | $-1$   | $-1$    | $1$    | $1$   |

However far I zoom in on the origin, the graph stays a "V": slope $-1$ on the left, $+1$ on the right, and no single tangent line. So differentiable $\Rightarrow$ continuous, but not the other way round.
