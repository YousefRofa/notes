# The Intermediate Value Theorem

Continuity is defined one point at a time ([Topology and Continuity §5](TopologyAndContinuity.md)), and that function continuous at exactly one point showed how little a single point tells me. But if a function is continuous at **every** point of an interval, something global happens: it can't jump over any value. That's the Intermediate Value Theorem, the "you can draw it without lifting your pen" picture finally made precise. These notes follow section 4.5 of Abbott.

## 1. The theorem

**Intermediate Value Theorem (IVT).** Let $f : [a, b] \to \mathbb{R}$ be continuous, and let $L$ be strictly between $f(a)$ and $f(b)$. Then there is some $c \in (a, b)$ with $f(c) = L$.

_Proof._ First two simplifications. If $f(a) > L > f(b)$, apply the other case to $-f$ and $-L$, so assume $f(a) < L < f(b)$. Then let $g(x) = f(x) - L$, which is continuous, with $g(a) < 0 < g(b)$. I need a $c$ with $g(c) = 0$.

Let $K = \{x \in [a, b] : g(x) \le 0\}$. It's nonempty ($a \in K$) and bounded above by $b$, so by the Axiom of Completeness ([The Real Numbers §3](TheRealNumbers.md)) it has a supremum $c = \sup K$, with $a \le c \le b$. I'll rule out $g(c) > 0$ and $g(c) < 0$.

_Suppose $g(c) > 0$._ Continuity at $c$ with $\varepsilon = g(c)$ gives $\delta > 0$ such that $x \in [a, b]$ and $|x - c| < \delta$ imply $|g(x) - g(c)| < g(c)$, so $g(x) > 0$. But $c - \delta$ is not an upper bound for $K$ (Lemma 1.3.8, [The Real Numbers §2.1](TheRealNumbers.md)), so some $x \in K$ has $c - \delta < x \le c$. That $x$ has $g(x) \le 0$ and $g(x) > 0$. Contradiction.

_Suppose $g(c) < 0$._ Then $c \ne b$ (since $g(b) > 0$), so $c < b$. Continuity with $\varepsilon = -g(c)$ gives $\delta > 0$ such that $x \in [a, b]$ and $|x - c| < \delta$ imply $g(x) < 0$. Take $x = \min\{c + \frac\delta2, b\}$. Then $x \in [a, b]$, $c < x$ and $|x - c| < \delta$, so $g(x) < 0$ and $x \in K$. But $x > c = \sup K$. Contradiction.

So $g(c) = 0$, i.e. $f(c) = L$, and $c \ne a, b$ because $g(a), g(b) \ne 0$. $\blacksquare$

The picture: $c$ is the **last moment the graph is at or below the line $y = L$**. Just after $c$ the graph is above the line, and continuity won't let $g(c)$ be far from those nearby values, so it must sit exactly on the line.

Completeness is doing real work here. Over $\mathbb{Q}$, $f(x) = x^2 - 2$ on $[0, 2] \cap \mathbb{Q}$ is continuous with $f(0) < 0 < f(2)$, but it never hits $0$, since $\sqrt 2$ is missing. The proof breaks exactly at "$K$ has a supremum".

**Example: $x^3 + x - 1$ has a root in $(0, 1)$.** Polynomials are continuous, and $p(0) = -1 < 0 < 1 = p(1)$, so the IVT gives a root. And it actually tells me how to hunt for it: check the midpoint, keep the half where the sign changes, repeat.

| Interval          | Midpoint $m$ | $p(m)$    | Keep              |
| ----------------- | ------------ | --------- | ----------------- |
| $[0, 1]$          | $0.5$        | $-0.375$  | $[0.5, 1]$        |
| $[0.5, 1]$        | $0.75$       | $0.172$   | $[0.5, 0.75]$     |
| $[0.5, 0.75]$     | $0.625$      | $-0.131$  | $[0.625, 0.75]$   |
| $[0.625, 0.75]$   | $0.6875$     | $0.012$   | $[0.625, 0.6875]$ |

Each kept interval still has a sign change, so the IVT puts a root inside it. These nested intervals close in on the root $c \approx 0.6823$, and it's the only one, since $x^3 + x$ is strictly increasing. It's the same bisection idea as the proof of Bolzano–Weierstrass ([Monotone Sequences and Subsequences §2.2](MonotoneAndSubsequences.md)).

### 1.1 The converse is false

Say $f$ has the **intermediate value property** if whenever $x < y$ and $L$ is between $f(x)$ and $f(y)$, there's some $c \in [x, y]$ with $f(c) = L$. The IVT says continuous functions have it. It's tempting to think "never skips a value" is just another way of saying "continuous", but it isn't, and the counterexample is the wiggliest function I know:
$$f(x) = \begin{cases} \sin(1/x) & x \neq 0, \\ 0 & x = 0. \end{cases}$$

**Claim.** $f$ has the intermediate value property on $\mathbb{R}$, but it is not continuous at $0$.

_Proof._ _Not continuous:_ let $x_n = \frac{1}{\pi/2 + 2\pi n}$. Then $x_n \to 0$, but $f(x_n) = \sin\left(\frac\pi2 + 2\pi n\right) = 1$ for every $n$, which doesn't tend to $f(0) = 0$. So the sequential criterion ([Topology and Continuity §5.2](TopologyAndContinuity.md)) fails at $0$.

_Intermediate values:_ take $x < y$ and $L$ between $f(x)$ and $f(y)$. If $L$ equals $f(x)$ or $f(y)$, take $c$ to be that endpoint. Otherwise there are two cases.

- If $0 \notin [x, y]$, then $f(t) = \sin(1/t)$ is continuous on $[x, y]$ (a composition of continuous functions), and the IVT (§1) gives $c$.
- If $0 \in [x, y]$, then $y > 0$ or $x < 0$. Say $y > 0$. Pick $n \in \mathbb{N}$ with $2\pi n > \frac1y$. As $t$ runs over $[2\pi n, 2\pi n + 2\pi]$, $\sin t$ takes every value in $[-1, 1]$, and $\frac1t \in (0, y) \subseteq [x, y]$. Since $L$ sits between two values of $f$, $L \in [-1, 1]$, so $L = \sin t = f\left(\frac1t\right)$ for some such $t$. The case $x < 0$ is the same, because $f(-t) = -f(t)$. $\blacksquare$

The picture: as $x \to 0^+$ the graph does full oscillations from $1$ down to $-1$ and back, squeezed into shorter and shorter intervals.

| $x$         | $\frac2\pi \approx 0.637$ | $\frac1\pi \approx 0.318$ | $\frac{2}{3\pi} \approx 0.212$ | $\frac{1}{2\pi} \approx 0.159$ | $\frac{2}{5\pi} \approx 0.127$ |
| ----------- | ------------------------- | ------------------------- | ------------------------------ | ------------------------------ | ------------------------------ |
| $f(x)$      | $1$                       | $0$                       | $-1$                           | $0$                            | $1$                            |

So any interval touching $0$, however tiny, already contains **every** value in $[-1, 1]$. That's why $f$ can't skip anything, and also why it can't settle down to $f(0)$, or to any other value. Continuity is strictly stronger than the intermediate value property.

### 1.2 No continuous path through the rationals only

Here's a fun consequence: a continuous function can't get from one value to another while staying rational the whole time.

**Claim.** If $f : [a, b] \to \mathbb{R}$ is continuous and $f(x) \in \mathbb{Q}$ for every $x$, then $f$ is constant.

_Proof._ Suppose not, so $f(x) \neq f(y)$ for some $a \le x < y \le b$. The irrationals are dense ([The Real Numbers §4.4](TheRealNumbers.md)), so there's an irrational $t$ strictly between $f(x)$ and $f(y)$. Now $f$ is continuous on $[x, y]$, so the IVT (§1) gives $c \in (x, y)$ with $f(c) = t \notin \mathbb{Q}$. Contradiction. $\blacksquare$

Moving continuously from one rational to another, I'd have to sweep past every irrational in between, and there's always one. The same argument (with a non-integer between two integers) shows a continuous integer-valued function on an interval is constant. Both hypotheses are needed:

| $f$                                          | Domain                  | Values          | Why it isn't constant        |
| -------------------------------------------- | ----------------------- | --------------- | ---------------------------- |
| $\lfloor x \rfloor$                          | $[0, 2]$                | $\{0, 1, 2\}$   | jumps at $1$ and $2$         |
| $0$ on $[0, 1]$, $1$ on $[2, 3]$             | $[0, 1] \cup [2, 3]$    | $\{0, 1\}$      | the domain has a gap         |

The second one is continuous at every point of its domain (near each point it's locally constant), so what breaks is that the domain isn't an interval: the IVT needs all of $[x, y]$ to be in the domain, and here $[1, 2]$ isn't.

## 2. Application: a fixed point theorem

A **fixed point** of $f$ is a point $c$ with $f(c) = c$: the function leaves it where it is. The IVT says a fixed point is forced to exist in a very natural situation.

**Theorem.** If $f : [0, 1] \to [0, 1]$ is continuous, then $f$ has a fixed point.

The picture: draw the unit square and its diagonal $y = x$. The graph of $f$ starts somewhere on the left edge and ends somewhere on the right edge, never leaving the square. Without lifting my pen, I can't get from one side of the diagonal to the other without crossing it.

_Proof._ Let $g(x) = f(x) - x$, which is continuous on $[0, 1]$. Because $f$ takes values in $[0, 1]$,
$$g(0) = f(0) \ge 0 \qquad \text{and} \qquad g(1) = f(1) - 1 \le 0.$$
If $g(0) = 0$ or $g(1) = 0$, then $0$ or $1$ is a fixed point. Otherwise $g(0) > 0 > g(1)$, and the IVT (§1) gives $c \in (0, 1)$ with $g(c) = 0$, i.e. $f(c) = c$. $\blacksquare$

**Example: $\cos x = x$ has a solution in $[0, 1]$.** $\cos$ is continuous and decreasing on $[0, 1]$, so it maps $[0, 1]$ onto $[\cos 1, 1] \approx [0.540, 1]$, which sits inside $[0, 1]$. So the theorem applies, and there's a $c$ with $\cos c = c$. You can find it by mashing the $\cos$ button on a calculator, starting from $1$:

| Presses   | 1        | 2        | 3        | 4        | 5        | 6        |
| --------- | -------- | -------- | -------- | -------- | -------- | -------- |
| Display   | 0.5403   | 0.8576   | 0.6543   | 0.7935   | 0.7014   | 0.7640   |

The values zig-zag in on $c \approx 0.7391$. (The theorem only promises that $c$ **exists**; why button-mashing actually converges to it is a different story.)

Both hypotheses matter. On the open interval, $f(x) = \frac x2$ maps $(0, 1)$ into $(0, 1)$, but $\frac x2 = x$ only at $x = 0$, which isn't there: the fixed point leaked out through the missing endpoint. And a discontinuous $f$ on $[0, 1]$, like $f(x) = 1$ for $x < \frac12$ and $f(x) = 0$ for $x \ge \frac12$, jumps straight over the diagonal.

## Summary

- **IVT:** a continuous $f$ on $[a, b]$ takes every value strictly between $f(a)$ and $f(b)$. The proof takes $c = \sup\{x : f(x) \le L\}$, so it relies on completeness and fails over $\mathbb{Q}$.
- Sign changes trap roots, and bisection hunts them down.
- The converse fails: $\sin(1/x)$ (with $f(0) = 0$) never skips a value but isn't continuous at $0$.
- A continuous rational-valued function on an interval is constant: otherwise it would have to pass through an irrational.
- **Fixed points:** every continuous $f : [0, 1] \to [0, 1]$ has one (apply the IVT to $f(x) - x$). Closed endpoints and continuity are both needed.
