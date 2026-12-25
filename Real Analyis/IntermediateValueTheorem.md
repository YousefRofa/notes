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
