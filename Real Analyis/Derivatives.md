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

## 2. The Interior Extremum Theorem

The Extreme Value Theorem says a continuous function on $[a, b]$ has a maximum ([Extreme Value Theorem §2](ExtremeValueTheorem.md)), but not **where**. Derivatives narrow it down.

**Interior Extremum Theorem.** Let $f$ be differentiable on an open interval $(a, b)$. If $f$ attains a maximum at some $c \in (a, b)$, meaning $f(c) \ge f(x)$ for all $x \in (a, b)$, then $f'(c) = 0$. The same holds for a minimum.

_Proof._ Because $c$ is inside $(a, b)$, I can approach it from both sides. If $x_n \to c$ with $x_n \neq c$, then the difference quotients at $x_n$ tend to $f'(c)$ (given $\varepsilon$, take the $\delta$ from the definition; eventually $0 < |x_n - c| < \delta$).

_From the right:_ take $x_n = c + \frac{b - c}{n + 1}$, so $c < x_n < b$. Then $f(x_n) - f(c) \le 0$ and $x_n - c > 0$, so every quotient $\frac{f(x_n) - f(c)}{x_n - c}$ is $\le 0$, and by the Order Limit Theorem ([Sequences and Series §3](SequencesAndSeries.md)), $f'(c) \le 0$.

_From the left:_ take $x_n = c - \frac{c - a}{n + 1}$. Now the numerator is $\le 0$ and the denominator is $< 0$, so every quotient is $\ge 0$, and $f'(c) \ge 0$.

So $f'(c) = 0$. For a minimum, apply this to $-f$. $\blacksquare$

The picture: at the top of a hill, chords to the right slope down and chords to the left slope up. The tangent is squeezed between them, so it has to be flat.

**Example: $f(x) = x(1 - x)$ on $[0, 1]$.** Its difference quotient is
$$\frac{f(x) - f(c)}{x - c} = \frac{(x - c) - (x^2 - c^2)}{x - c} = 1 - (x + c) \to 1 - 2c,$$
so $f'(c) = 1 - 2c$. The maximum $\frac14$ is at the interior point $\frac12$, and sure enough $f'\left(\frac12\right) = 0$. The minimum $0$ is at the endpoints, where $f'(0) = 1$ and $f'(1) = -1$: the theorem says nothing there, since I can only approach an endpoint from one side.

| Function and point     | Extremum? | Interior? | Derivative       |
| ---------------------- | --------- | --------- | ---------------- |
| $x(1 - x)$ at $\frac12$ | max      | yes       | $0$              |
| $x(1 - x)$ at $0$       | min      | no        | $1$              |
| $\lvert x \rvert$ at $0$ | min     | yes       | doesn't exist (§1) |
| $x^3$ at $0$            | neither  | yes       | $0$              |

The last row is the converse failing: $\frac{x^3 - 0}{x - 0} = x^2 \to 0$, so $(x^3)'(0) = 0$, but $x^3$ is negative to the left of $0$ and positive to the right. So the maximum of a continuous $f$ on $[a, b]$ can only be at an endpoint, at a point where $f' = 0$, or at a point where $f'$ doesn't exist. (The proof only ever used differentiability at $c$ itself, so this works even if $f$ misbehaves elsewhere.)

## 3. Rolle's Theorem

**Rolle's Theorem.** Let $f$ be continuous on $[a, b]$ and differentiable on $(a, b)$, with $f(a) = f(b)$. Then there is some $c \in (a, b)$ with $f'(c) = 0$.

The picture: if I start and finish at the same height, somewhere in between I'm at a flat spot, at the top of a bump or the bottom of a dip.

_Proof._ $[a, b]$ is compact, so by the Extreme Value Theorem $f$ attains a maximum $M$ and a minimum $m$ on $[a, b]$.

- If both are attained only at the endpoints, then $M = m = f(a)$, because $f(a) = f(b)$. So $f$ is constant on $[a, b]$, every difference quotient is $0$, and $f'(c) = 0$ for every $c \in (a, b)$.
- Otherwise one of them is attained at some $c \in (a, b)$. It's a maximum (or minimum) over all of $[a, b]$, so in particular over $(a, b)$, and the Interior Extremum Theorem (§2) gives $f'(c) = 0$. $\blacksquare$

**Example: $p(x) = x^3 + x - 1$ has exactly one real root.** The IVT already found a root in $(0, 1)$ ([Intermediate Value Theorem §1](IntermediateValueTheorem.md)). There I got uniqueness from $x^3 + x$ being increasing; Rolle gives a different route. The derivative is
$$\frac{p(x) - p(c)}{x - c} = \frac{x^3 - c^3}{x - c} + \frac{x - c}{x - c} = x^2 + xc + c^2 + 1 \to 3c^2 + 1.$$

_Proof._ Suppose $p(r) = p(s) = 0$ with $r < s$. Polynomials are continuous and differentiable everywhere, so Rolle on $[r, s]$ gives $c$ with $p'(c) = 3c^2 + 1 = 0$. But $3c^2 + 1 \ge 1$. Contradiction, so there's at most one root, and the IVT says there's at least one. $\blacksquare$

The general lesson: **between any two roots of $f$ there's a root of $f'$**. So if $f'$ is never $0$, then $f$ has at most one root.

Every hypothesis matters:

| $f$                                   | Interval    | $f(a) = f(b)$? | What fails                 | $f'$ on $(a, b)$          |
| ------------------------------------- | ----------- | -------------- | -------------------------- | ------------------------- |
| $\lvert x \rvert$                     | $[-1, 1]$   | yes            | not differentiable at $0$  | $\pm 1$, never $0$        |
| $x$ on $[0, 1)$, $f(1) = 0$           | $[0, 1]$    | yes            | not continuous at $1$      | $1$, never $0$            |
| $x$                                   | $[0, 1]$    | no             | endpoints at different heights | $1$, never $0$        |
